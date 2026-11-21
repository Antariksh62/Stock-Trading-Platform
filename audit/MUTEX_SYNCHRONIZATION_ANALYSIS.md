# Mutex & Synchronization Architecture Analysis

This document provides a comprehensive audit of all concurrency controls, mutual exclusion mechanisms, and database-level synchronization techniques implemented across the platform.

---

## 1. Inventory of Synchronization Mechanisms

| Mechanism | Code Location | Purpose | Concurrency Scope | Architectural Limitations |
|:---|:---|:---|:---|:---|
| **Per-User In-Memory Mutex (`acquireUserLock` / `releaseUserLock`)** | `backend/services/orderExecutionService.js` (lines 14–23) | Serializes concurrent order submissions, wallet deductions, order cancellations, and payment processing per user | **Process-Local (Single Node.js Process)** | Does not synchronize across multiple Node.js instances or clustered microservices; held in-memory via `Map<userId, boolean>` |
| **MongoDB Multi-Document ACID Transactions (`withTransaction`)** | `backend/util/dbTransaction.js`, `backend/services/paymentProcessingService.js` | Enforces all-or-nothing atomicity across multiple collections (`FundsModel`, `WalletTransactionModel`, `PaymentModel`) | **Distributed Database-Wide (MongoDB Replica Set)** | Requires MongoDB replica set; write conflicts throw `TransientTransactionError` requiring a retry loop |
| **Atomic Conditional Updates (`$inc`, `$set`, `$gte`)** | `backend/services/paymentProcessingService.js`, `backend/services/paymentRefundService.js` | Executes atomic balance increments and prevents negative wallet deficits (`availableCash: { $gte: refundRupees }`) | **Distributed Database-Wide (Engine Level)** | Single-document operations only; cannot natively span multiple collections without transactions |
| **Atomic Document Claiming (`findOneAndUpdate`)** | `backend/services/webhookService.js` (lines 39–54), `backend/services/paymentReconciliationService.js` | Prevents multiple workers or threads from processing the same webhook event or reconciliation candidate simultaneously | **Distributed Database-Wide** | Requires query conditions on `processingStatus: { $in: ["RECEIVED", "PROCESSING"] }` |
| **Distributed Lease Locks (`reconciliationLockedUntil`)** | `backend/services/paymentReconciliationService.js` (lines 20–25, 45–55) | Leases reconciliation records to an active worker for 2 minutes, preventing concurrent reconciliation races | **Distributed Multi-Instance Safe** | If a worker crashes, the lease holds until expiry (2 minutes) before another worker can claim it |
| **Unique Compound Database Indexes** | `backend/schemas/PaymentSchema.js`, `backend/schemas/RefundSchema.js`, `backend/schemas/WebhookEventSchema.js` | Enforces exact deduplication for `eventId`, `idempotencyKey`, and `internalPaymentId` | **Distributed Database-Wide** | Throws E11000 duplicate key error which must be handled gracefully by controllers |

---

## 2. In-Memory Mutex vs. Database-Level Protection

### A. The Role of `acquireUserLock`
`acquireUserLock` is implemented as an asynchronous spinlock queue:
```javascript
const userLocks = new Map();

const acquireUserLock = async (userId) => {
  while (userLocks.get(userId)) {
    await new Promise((resolve) => setTimeout(resolve, 30));
  }
  userLocks.set(userId, true);
};

const releaseUserLock = (userId) => {
  userLocks.delete(userId);
};
```
- **Where it is used:**
  1. `orderExecutionService.js`: Concurrent BUY and SELL orders, Limit order placement, Order cancellation.
  2. `paymentService.js`: `createPaymentOrder`, `verifyPayment`.
  3. `webhookService.js`: Webhook status updates.
  4. `paymentProcessingService.js`: Wallet crediting critical section.
  5. `paymentRefundService.js`: Refund balance deductions.
- **Why it is beneficial:**
  Within a single Node.js instance, it prevents simultaneous requests from hammering MongoDB with concurrent writes to the same user's `FundsModel` document, thereby eliminating unnecessary optimistic locking conflicts (`WriteConflict`) and database transaction aborts.

### B. Why Safety Does NOT Depend Exclusively on the Mutex
If the application is scaled horizontally across multiple Node.js processes or containers (e.g. 5 Docker containers on Kubernetes), two requests could hit different containers simultaneously, bypassing the process-local `Map`.

**The database layer independently guarantees safety through 3 mechanisms:**
1. **Multi-Document ACID Transactions:** Both requests open a MongoDB session. When the first container commits `PaymentModel.updateOne({ status: "CREDITED" })`, MongoDB's wiredTiger storage engine detects the concurrent write. The second container's transaction either fails with a write conflict or, upon re-querying, sees `status === "CREDITED"` and aborts.
2. **Immutable Ledger Uniqueness:** `WalletTransactionModel` records the `paymentId`. Attempts to insert a duplicate ledger record are blocked.
3. **Atomic Conditional State Transitions:** Payments can only transition to `CREDITED` from `CAPTURED`. Once `status === "CREDITED"`, matching queries fail.

---

## 3. Simultaneous Checkout Verification & Webhook Processing Trace

When a user completes payment in the browser, the frontend immediately calls `POST /api/payments/verify`, while Razorpay simultaneously dispatches `POST /api/webhooks/razorpay` (`payment.captured`):

```
Time (ms)    POST /api/payments/verify                       POST /api/webhooks/razorpay
  0ms        Validates user ownership & signature            Validates webhook HMAC signature
 10ms        acquireUserLock(userId) [Lock Acquired]         acquireUserLock(userId) [Enters wait loop]
 20ms        Status is CREATED -> updates to CAPTURED        Waiting in spinlock...
 30ms        Invokes processCapturedPayment                  Waiting in spinlock...
 40ms        Starts MongoDB Transaction                      Waiting in spinlock...
 50ms        Atomically increments FundsModel (+$5000)       Waiting in spinlock...
 60ms        Inserts WalletTransactionModel record           Waiting in spinlock...
 70ms        Updates PaymentModel status to CREDITED         Waiting in spinlock...
 80ms        Commits Transaction -> releaseUserLock          [Lock Acquired by Webhook]
 90ms        Returns HTTP 200 { status: "CREDITED" }         Re-queries Payment under lock
 95ms                                                        Detects status === "CREDITED"
100ms                                                        Short-circuits: isAlreadyCredited = true
105ms                                                        Acknowledges HTTP 200 without second credit
```

**Conclusion:** Zero duplicate credits. If both hit simultaneously across separate instances without the shared in-memory lock, the MongoDB multi-document transaction and state checks provide the authoritative, distributed barrier.
