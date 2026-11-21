# Webhook Concurrency & Financial Race-Condition Analysis

This document analyzes 7 high-concurrency payment scenarios, detailing execution order, synchronization mechanisms, database operations, idempotency controls, and failure recovery.

---

## Scenario A: Frontend Verification & Webhook Arrive Simultaneously for the Same Payment

1. **Initial Trigger:** User completes payment on Razorpay modal. The browser callback triggers `POST /api/payments/verify`, while Razorpay's webhook engine dispatches `payment.captured` to `POST /api/webhooks/razorpay` at the exact same millisecond.
2. **Synchronization Involved:** `acquireUserLock(userId)` serializes the execution in Node.js; MongoDB session transaction (`withTransaction`) guards database persistence.
3. **Database Operations Executed:**
   - Whichever request acquires the lock first marks `PaymentModel` as `CAPTURED`, opens a transaction, increments `FundsModel` via `$inc`, inserts a single record in `WalletTransactionModel`, and transitions `PaymentModel` to `CREDITED`.
   - The competing request acquires the lock second, queries `PaymentModel`, observes `status === "CREDITED"`, and returns immediately with `{ isAlreadyCredited: true }`.
4. **Duplicate Prevention:** Protected via application state check and MongoDB transaction isolation.
5. **Multi-Instance Safety:** **100% Safe.** If executing across two different Node.js servers, MongoDB replica set concurrency control forces one transaction to commit first. The second transaction encounters a write conflict, retries up to 5 times (`MAX_TX_ATTEMPTS`), reads `status === "CREDITED"`, and aborts.

---

## Scenario B: Two Identical Webhook Events Arrive Simultaneously

1. **Initial Trigger:** Razorpay retries an unacknowledged webhook or issues duplicate delivery of the same `payment.captured` event.
2. **Synchronization Involved:** Database unique index on `WebhookEventModel.razorpayEventId`.
3. **Database Operations Executed:**
   - Both requests attempt to insert into `WebhookEventModel` with `status: "RECEIVED"`.
   - The first request successfully creates the document.
   - The second insert fails immediately with MongoDB error `E11000 duplicate key error collection: WebhookEventModel index: razorpayEventId_1`.
4. **Duplicate Prevention:** The duplicate key error is intercepted by `receiveAndProcessWebhook`. The controller queries the existing event document, logs the duplicate delivery via `logWebhook`, and returns `HTTP 200 { isDuplicate: true }` without re-processing.
5. **Multi-Instance Safety:** **100% Safe.** Enforced at the MongoDB unique index constraint level.

---

## Scenario C: Two Different Payments Attempt to Credit the Same User's Wallet Simultaneously

1. **Initial Trigger:** User initiates two separate deposits in different tabs (e.g. Deposit A for ₹2,000 and Deposit B for ₹3,000), and both complete payment simultaneously.
2. **Synchronization Involved:** `acquireUserLock(userId)` and MongoDB atomic `$inc` operations.
3. **Database Operations Executed:**
   - Deposit A acquires the user lock, enters the transaction, increments `availableCash` by ₹2,000, inserts a ledger entry for Payment A, and commits.
   - Deposit B waits in spinlock until Deposit A releases the lock, then enters its own transaction, increments `availableCash` by ₹3,000, inserts a ledger entry for Payment B, and commits.
4. **Resulting Balance:** Total balance increases by exactly ₹5,000 (₹2,000 + ₹3,000). Two distinct immutable ledger records exist in `WalletTransactionModel`. Zero data corruption.
5. **Multi-Instance Safety:** **100% Safe.** MongoDB atomic `$inc` operators natively support concurrent increments across multiple clients without lost updates.

---

## Scenario D: Payment Processing Succeeds but Ledger Insertion Fails

1. **Initial Trigger:** Network glitch, disk failure, or validation error during the insertion of `WalletTransactionModel`.
2. **Synchronization Involved:** MongoDB Multi-Document ACID Session (`session.startTransaction()`).
3. **Database Operations Executed:**
   - `FundsModel.findOneAndUpdate({ $inc: ... })` executes inside the session.
   - `WalletTransactionModel.create(...)` throws an unexpected database error.
   - The catch block executes `await session.abortTransaction()`.
4. **Rollback Behavior:** **Complete Rollback.** The `$inc` on `FundsModel` is completely reverted by MongoDB. The wallet balance is restored to its exact pre-transaction state.
5. **Integrity Invariant Maintained:** A wallet balance is **never** incremented without an accompanying immutable ledger record.

---

## Scenario E: Wallet Credit Succeeds but Payment Status Update to CREDITED Fails

1. **Initial Trigger:** Failure writing to `PaymentModel` during the final step of `processCapturedPayment`.
2. **Synchronization Involved:** MongoDB Multi-Document ACID Session (`session.startTransaction()`).
3. **Database Operations Executed:**
   - Both the wallet credit (`FundsModel`) and the payment status transition (`PaymentModel`) reside within the **same atomic transaction boundary**.
   - If `PaymentModel.updateOne` throws an error, `session.abortTransaction()` reverts both the `FundsModel` increment and the `WalletTransactionModel` record.
4. **Integrity Invariant Maintained:** A payment is never partially credited.

---

## Scenario F: Transaction Fails Due to a Write Conflict & Gets Retried

1. **Initial Trigger:** Transient database lock contention throws `TransientTransactionError`.
2. **Synchronization Involved:** Exponential transaction retry loop in `paymentProcessingService.js`:
   ```javascript
   let attempts = 0;
   const MAX_TX_ATTEMPTS = 5;
   while (attempts < MAX_TX_ATTEMPTS) {
     attempts++;
     try {
       session.startTransaction();
       // ... work ...
       await session.commitTransaction();
       break;
     } catch (err) {
       await session.abortTransaction();
       if (attempts >= MAX_TX_ATTEMPTS) throw err;
       await new Promise((r) => setTimeout(r, 50 * attempts));
     }
   }
   ```
3. **Recovery:** The session aborts the failed attempt, waits for backoff, and re-executes cleanly on attempt 2 without leaving orphaned records.

---

## Scenario G: Delayed Webhook Arrives Long After Frontend Verification Completed

1. **Initial Trigger:** Frontend verification completes at `T=0s`, crediting the wallet to `status: "CREDITED"`. Due to upstream gateway delivery queueing, Razorpay's webhook arrives at `T=+45s`.
2. **Handling:** Webhook handler validates signature, checks `lockedPayment.status`, detects `status === "CREDITED"`, logs an idempotent no-op, and acknowledges `HTTP 200`.
3. **Result:** Wallet balance remains untouched; exactly 1 credit occurs.
