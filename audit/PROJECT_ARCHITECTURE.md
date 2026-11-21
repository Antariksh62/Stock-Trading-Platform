# Zerodha Clone – System Architecture & Engineering Review

## 1. System Overview
The **Zerodha Clone** (Stock Trading Platform) is an enterprise-grade full-stack financial technology application inspired by Zerodha's Kite trading terminal and Console back-office. The platform provides real-time stock quotes, order placement (Market & Limit orders for CNC Equity Delivery and MIS Intraday), portfolio analytics, automated risk insights via Google Gemini AI, and an idempotent payment gateway and ledger system powered by Razorpay.

---

## 2. High-Level Architecture Diagram

```
+-----------------------------------------------------------------------------------+
|                                  CLIENT LAYER                                     |
|                                                                                   |
|  +-------------------------------------+   +------------------------------------+ |
|  |     Vite + React Marketing SPA      |   |   React 18 Trading Terminal SPA    | |
|  |  (Home, Pricing, Products, Support) |   | (Watchlist, Orders, Funds, Canvas) | |
|  +-------------------------------------+   +------------------------------------+ |
+------------------------------------------+----------------------------------------+
                                           | HTTP / REST (JWT Cookies & Bearer)
                                           | WebSockets (Socket.IO Real-Time Stream)
                                           v
+-----------------------------------------------------------------------------------+
|                             API & GATEWAY LAYER (Node.js/Express)                 |
|                                                                                   |
|  - Auth Middleware (JWT Verification, HttpOnly Cookie Extraction)                 |
|  - Rate Limiting & Helmet Security Headers                                        |
|  - Request Validation & Idempotency Key Interceptors                              |
|  - Static Single-Page App (SPA) Catch-all Routing                                 |
+-------------------+----------------------+--------------------+-------------------+
                    |                      |                    |
                    v                      v                    v
+-----------------------+  +-----------------------+  +-----------------------+
|    TRADING ENGINE     |  |    PAYMENT SERVICE    |  |  REAL-TIME & AI SVCS  |
|                       |  |                       |  |                       |
| - Order Placement     |  | - Razorpay SDK Client |  | - Socket.IO Service   |
| - Limit Order Matcher |  | - Webhook HMAC Verify |  | - User Room Isolation |
| - 10-State MIS Engine |  | - Idempotent Crediter |  | - Gemini 2.5 Flash AI |
| - Mutex User Locking  |  | - Ledger Journalizer  |  | - Real-Time Ticker    |
| - Portfolio Valuation |  | - Auto-Reconciliation |  | - Sector Classifier   |
+-------------------+---+  +-----------+-----------+  +-----------+-----------+
                    |                  |                          |
                    +----------+-------+--------------------------+
                               |
                               v
+-----------------------------------------------------------------------------------+
|                            DATABASE & PERSISTENCE LAYER                           |
|                                                                                   |
|  MongoDB Atlas Multi-Document ACID Transactions (withTransaction sessions)         |
|                                                                                   |
|  - UserModel (Credentials, Bcrypt Hashing)                                        |
|  - OrdersModel (Market/Limit Orders, Status Lifecycle)                            |
|  - HoldingsModel (CNC Equity Positions, Average Buy Cost)                         |
|  - PositionsModel (MIS Intraday Positions, Realized P&L)                          |
|  - FundsModel (Available Margin, Used Margin, Cash Balances)                      |
|  - PaymentModel (Internal & Gateway Payment Status Machine)                       |
|  - WalletTransactionModel (Append-Only Immutable Ledger)                          |
|  - RefundModel (Compound Unique Index Idempotency)                                |
|  - WebhookEventModel (Durable Event Storage & Deduplication)                      |
+-----------------------------------------------------------------------------------+
```

---

## 3. Core Subsystems

### A. Authentication & Tenancy Isolation
- **Authentication:** Stateless JSON Web Tokens (JWT) signed with HMAC-SHA256. Tokens are transmitted via `HttpOnly`, `SameSite=None/Lax`, `Secure` cookies or the `Authorization: Bearer <token>` header.
- **Strict Tenancy (Zero IDOR):** All controllers extract the user identity directly from the cryptographically verified token (`req.userId = String(decoded.id)`). Client-supplied `userId` parameters in bodies or query strings are ignored for authorization, preventing Insecure Direct Object References (IDOR).

### B. Trading Engine & Concurrency Control
- **Per-User Mutex Locking (`acquireUserLock` / `releaseUserLock`):** Serializes concurrent order placement and balance mutations for a given user in-memory while delegating global invariants to database-level atomicity.
- **Order Execution Lifecycle:**
  - **Market Orders:** Immediate validation against available margin; atomic fund deduction and immediate creation/update of CNC Holdings or MIS Positions.
  - **Limit Orders:** Validated and placed into `PENDING` state with margin reserved. The background matching engine checks pending orders against incoming market quotes. If market price reaches or improves upon the limit, the order fills, and any price improvement delta is automatically refunded to available cash.
  - **MIS Intraday Settlement:** Formally models all 10 standard position transitions (Open Long, Increase Long, Reduce Long, Close Long, Open Short, Increase Short, Reduce Short, Close Short, Long-to-Short Reversal, and Short-to-Long Reversal).

### C. Razorpay Payment Processing & Immutable Ledger
- **Order Creation:** Generates a deterministic internal payment record (`PAY_<timestamp>_<uuid>`) and pairs it with a Razorpay Order ID. Converts INR amounts into integer paise (multiplying by 100) to prevent floating-point rounding errors.
- **Webhook Deduplication & Verification:** Webhooks sent to `/api/webhooks/razorpay` are verified using raw request buffers against `process.env.RAZORPAY_WEBHOOK_SECRET` via `crypto.createHmac("sha256")`. Incoming events are persisted to `WebhookEventModel` with unique event ID indexes. Duplicate webhook deliveries are detected and acknowledged (`HTTP 200`) without re-processing.
- **ACID Transaction Crediting:** Centralized in `paymentProcessingService.js`. Executes within a MongoDB session:
  1. Validates status (`CAPTURED`).
  2. Executes atomic `$inc` on `FundsModel` (`availableCash`, `availableMargin`, `payin`).
  3. Inserts an immutable audit record into `WalletTransactionModel` (`type: "DEPOSIT"`).
  4. Transitions `PaymentModel` status to `CREDITED`.
  5. Emits real-time WebSocket update to the user.
- **Automated Reconciliation Worker:** `paymentReconciliationService.js` periodically queries stale in-flight transactions (`CREATED`, `PENDING`), queries Razorpay's REST API, validates amounts, and automatically executes wallet crediting if captured at the gateway.

### D. Real-Time WebSocket Infrastructure
- **Engine:** Socket.IO v4 with WebSocket and polling fallbacks.
- **Connection Handshake:** Enforces JWT verification during handshake. Unauthenticated socket requests are rejected.
- **Room Isolation:** Clients join a personal room named `user_${socket.userId}`. Financial and portfolio broadcasts are targeted exclusively to this room.
- **Market Ticker:** A decoupled ticker service broadcasts live quote ticks (`ticker_update`) across all connected clients.

### E. AI Portfolio Analyst (Google Gemini 2.5 Flash)
- **Engine:** `@google/genai` integrating `gemini-2.5-flash`.
- **Deterministic Pre-Calculation:** The server computes exact mathematical metrics (total investment, current value, total P&L, P&L percentage, cash ratio, sector allocations, and top holdings) in Node.js before prompting the model.
- **Structured Response Generation:** Gemini receives the pre-calculated financial facts and returns a structured analysis covering portfolio health, diversification evaluation, risk factors, and actionable suggestions, concluding with a SEBI-compliant regulatory disclaimer.
