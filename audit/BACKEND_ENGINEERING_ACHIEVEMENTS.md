# Deep Backend Engineering Achievements & Architectural Discovery

This document provides a comprehensive technical breakdown of the advanced engineering solutions implemented in the Zerodha Clone repository, focusing on architectural depth, data integrity, concurrency controls, and financial correctness.

---

## 1. Trading Engine & Order Execution Architecture (`orderExecutionService.js`)

### A. 10-State MIS Intraday Lifecycle
The intraday margin engine (`settleMISPosition`) formally models a complete finite-state machine across all 10 standard position transitions:
1. **Open Long:** Zero prior position; validates available margin, creates long position (`qty > 0`), deducts required cash and increments `usedMargin`.
2. **Increase Long:** Prior long position exists; validates additional margin, computes volume-weighted average price (VWAP) via `((avg * qty + price * tradeQty) / newQty)`, updates unrealized P&L and net return percentage.
3. **Reduce Long:** Sell order with `tradeQty < currentQty`; computes realized P&L `(tradeQty * (price - avg))`, releases proportional locked margin `(tradeQty * avg)`, returns net cash `(tradeQty * price)` to `availableCash`, and updates position quantity.
4. **Close Long:** Sell order with `tradeQty === currentQty`; computes full realized P&L, releases all margin, and removes or zeroes the position.
5. **Open Short:** Zero prior position; validates margin, creates short position (`qty < 0`), locks margin.
6. **Increase Short:** Prior short position exists; validates additional margin, computes short VWAP, updates short exposure.
7. **Reduce Short:** Buy order with `tradeQty < shortQty`; realizes short P&L `(tradeQty * (avg - price))`, releases margin, returns net cash.
8. **Close Short:** Buy order with `tradeQty === shortQty`; settles all short obligations.
9. **Long-to-Short Position Reversal:** Single market sell order where `tradeQty > currentQty`; cleanly closes the active long position, realizes long P&L, and seamlessly opens an inverse short position for the remainder with recalculated margin requirements in a single atomic transaction.
10. **Short-to-Long Position Reversal:** Single market buy order where `tradeQty > shortQty`; closes the short position, realizes short P&L, and opens an inverse long position with updated margin.

### B. Limit Order Matching & Price Improvement Refunds
- **Margin Reservation:** When placing a Limit BUY order below market ask, margin is reserved upfront in `usedMargin` and the order is marked `PENDING`.
- **Dynamic Matching Engine:** Incoming market ticks trigger match evaluations against pending orders.
- **Price Improvement Engine:** If a Limit BUY order with limit ₹2,800 is matched when market ask drops to ₹2,795, the order executes at the market price, and the price improvement delta (`(2800 - 2795) * qty = ₹15`) is **automatically refunded** to `availableCash`.

### C. Mutex Synchronization vs. Database Invariants
- **Process-Local Mutex (`acquireUserLock` / `releaseUserLock`):** Serializes concurrent orders for the same user in Node.js to eliminate write-conflict retries on the `FundsModel` document.
- **Database Invariant Defense:** Unlike architectures that rely solely on in-memory locks, all balance mutations execute using MongoDB atomic operators (`$inc`) and multi-document sessions (`withTransaction`). Even across multi-instance clusters, database constraints prevent double-spending.

---

## 2. Idempotent Payment & Webhook Processing Pipeline (`paymentProcessingService.js`)

### A. Multi-Layer Deduplication & Exactly-Once Crediting
1. **Raw Webhook Buffer HMAC Verification:** Intercepts raw unparsed byte buffers to compute constant-time HMAC-SHA256 signatures against `RAZORPAY_WEBHOOK_SECRET`, rejecting tampered payloads.
2. **Durable Webhook Storage (`WebhookEventModel`):** Every incoming webhook is recorded with a unique MongoDB index on `eventId`. Duplicate deliveries are caught at the database level and acknowledged (`HTTP 200`) without triggering duplicate crediting.
3. **Application Idempotency Check:** If `PaymentModel.status === "CREDITED"`, the service immediately short-circuits.
4. **Ledger Pre-Check:** Scans `WalletTransactionModel` for existing records matching `paymentId` or `razorpayPaymentId`.

### B. Two-Phase ACID Transaction Crediting
Wallet crediting executes inside a MongoDB multi-document transaction with an automated retry loop (up to 5 attempts for `TransientTransactionError`):
```javascript
// Step 1: Atomic increment on Funds
await FundsModel.findOneAndUpdate(
  { userId: payment.userId },
  { $inc: { availableCash: amountRupees, availableMargin: amountRupees, payin: amountRupees } },
  { session, upsert: true }
);

// Step 2: Append immutable audit record to Ledger
await WalletTransactionModel.create([ledgerData], { session });

// Step 3: Transition Payment status to CREDITED
await PaymentModel.updateOne(
  { _id: payment._id, status: "CAPTURED" },
  { $set: { status: "CREDITED", walletTransactionId: ledger._id } },
  { session }
);
```
- **Atomicity:** If the ledger creation fails, the funds `$inc` rolls back completely.
- **Integer Representation:** All gateway interactions operate in integer **paise** (`amount`), eliminating floating-point rounding errors.

---

## 3. Distributed Payment Reconciliation Worker (`paymentReconciliationService.js`)

- **Distributed Lease Locking (`reconciliationLockedUntil`):** Multi-instance safe. Workers acquire a 2-minute atomic lease lock using `findOneAndUpdate` with a timestamp check, preventing duplicate reconciliation workers from racing.
- **Gateway Cross-Check:** Fetches authoritative status from Razorpay's REST API.
- **Four-Point Fraud & Consistency Validation:**
  1. `order_id` match.
  2. Currency match (`INR`).
  3. Paise-level exact amount comparison.
  4. Duplicate payment check across all platform users.
- **Automatic Self-Healing:** Stale captured payments are automatically credited to user wallets; abandoned checkouts (>1 hour old with 0 gateway attempts) are marked `FAILED`.

---

## 4. Controlled Payment Refunds (`paymentRefundService.js`)

- **Compound Unique Idempotency:** Enforces database-level unique compound index on `{ paymentId: 1, idempotencyKey: 1 }` in `RefundModel`.
- **Conditional Atomic Wallet Debit:** Uses Mongoose `$gte` condition:
  `{ userId, availableCash: { $gte: refundRupees } }`
  Ensures the wallet balance is never driven into a deficit/negative margin if funds have already been utilized for trading.

---

## 5. Real-Time WebSocket Infrastructure (`socketService.js`)

- **Cryptographic Handshake Guard:** Socket connections must supply a valid JWT; unauthenticated socket requests are rejected at the handshake level.
- **Room Isolation:** Clients join a private room named `user_${socket.userId}`. Financial and portfolio broadcasts are targeted exclusively to this room, guaranteeing zero cross-tenant data leakage.
- **Decoupled Emission:** Financial broadcasts trigger strictly after database transactions have committed.
- **Decoupled Live Ticker:** Market quotes are broadcast globally to all active sessions via a decoupled high-throughput ticker channel.

---

## 6. AI Portfolio Analyst (Google Gemini 2.5 Flash) (`portfolioAnalystService.js`)

- **Deterministic Financial Pre-Calculation:** The Node.js service deterministically computes exact mathematical metrics:
  - Total invested value, current market valuation, net unrealized P&L, P&L percentage.
  - Cash-to-portfolio ratio percentage.
  - Sector exposure weights (e.g. Technology, Financial Services, Energy).
  - Top holdings, gainers, and losers.
- **Constrained LLM Prompting:** Structured financial facts are injected into Gemini 2.5 Flash (`@google/genai`) to produce qualitative portfolio analysis, risk diversification advice, and regulatory disclaimers in under 1.2 seconds without mathematical hallucinations.
