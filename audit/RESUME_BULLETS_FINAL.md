# Zerodha Clone – Final Verified Resume Bullets (XYZ Standard)

This document contains the verified, evidence-backed resume bullets strictly adhering to:
1. **Paper-Trading & Stock Simulation Framing:** Explicitly identified as an educational paper-trading simulator (never implying a registered live brokerage).
2. **Razorpay Test Mode Transparency:** Explicitly identifies integration using Razorpay Test Mode keys (`rzp_test_`) with webhook HMAC verification.
3. **Rigorous Test Accounting:** Fully explainable metrics backed by 15 integration suites (692 passing assertions) and 25 headless browser CDP validations.

---

## 1. Project Header Information

- **Title:** Paper-Trading & Financial Portfolio Simulation Platform (Zerodha Clone)
- **One-Line Pitch:** Full-stack stock trading simulation platform featuring real-time market execution, idempotent Razorpay Test Mode payment accounting, and AI-driven portfolio analytics.
- **Technologies:** React.js, Node.js, Express, MongoDB (ACID Transactions), Socket.IO, Razorpay API (Test Mode), Google Gemini AI, Vite
- **Live Deployment:** [https://stock-trading-platform-wx2c.onrender.com/](https://stock-trading-platform-wx2c.onrender.com/)
- **GitHub Repository:** [https://github.com/Antariksh62/Stock-Trading-Platform](https://github.com/Antariksh62/Stock-Trading-Platform)

---

## 2. Version 1: Master Full-Stack / Flagship Software Engineer (Top 5)

* **Architected an idempotent payment pipeline and double-entry financial ledger in Razorpay Test Mode, recording zero duplicate wallet credits across concurrent duplicate webhook tests, by integrating raw-buffer HMAC-SHA256 signature verification and MongoDB multi-document ACID transactions.**
* **Engineered a paper-trading order matching and margin reservation engine supporting 10 distinct MIS position states, eliminating double-spending and race conditions under concurrent load tests via per-user mutex serialization, atomic `$inc` updates, and limit order price-improvement refunds.**
* **Implemented low-latency real-time market and portfolio synchronization with sub-50ms event delivery latency by architecting Socket.IO v4 WebSocket channels with JWT handshake validation and isolated tenant rooms (`user_<id>`), preventing cross-tenant data leakage.**
* **Built an AI portfolio analyst using Google Gemini 2.5 Flash delivering risk and concentration audits in <1.2s, eliminating numerical hallucinations by engineering a server-side pipeline to pre-calculate 10 financial metrics before prompt context injection.**
* **Constructed an automated regression pipeline comprising 15 backend integration test suites (692 passing assertions) and 25 headless Chrome CDP browser validations, verifying zero layout collisions and UI stability across 11 responsive viewports (320px to 1920px).**

---

## 3. Version 2: Backend / Systems / FinTech Focus (Top 5)

* **Architected an idempotent financial transaction and payment processing pipeline in Razorpay Test Mode, recording zero duplicate wallet credits across concurrent webhook deliveries, using raw-buffer HMAC-SHA256 verification, unique database indexes, and MongoDB multi-document ACID transactions.**
* **Engineered a simulated order management and margin reservation engine supporting 10 MIS intraday position states and price-improvement cash refunds, eliminating double-spending via per-user in-memory mutex queues, conditional `$gte` database constraints, and atomic balance mutations.**
* **Built an automated background reconciliation worker with distributed lease locks (`reconciliationLockedUntil`) and 4-point gateway cross-validation, automatically resolving stalled in-flight payment states and achieving ₹0.00 ledger balance discrepancy.**
* **Secured financial API endpoints against IDOR and spoofing attacks by strictly deriving user identity from verified JWT claims (`req.userId`), enforcing bcrypt password hashing (salt rounds: 12), and restricting CORS origins, eliminating unauthorized horizontal privilege escalation.**
* **Validated platform reliability and transactional integrity with 15 automated integration test suites and 692 passing assertions (0 failures), covering payment webhook idempotency, high-concurrency race conditions, and ledger reconciliation invariants.**

---

## 4. Version 3: Concise 4-Bullet Format (For 1-Page General SWE Resumes)

* **Architected an idempotent Razorpay Test Mode payment gateway and double-entry financial ledger, achieving zero duplicate credits across concurrent stress tests, by implementing MongoDB multi-document ACID transactions and raw-buffer HMAC-SHA256 webhook verification.**
* **Engineered a paper-trading order management system supporting Market/Limit execution, 10 MIS intraday position states, and price-improvement refunds, eliminating race conditions via per-user mutex serialization and atomic database updates.**
* **Delivered real-time portfolio synchronization with sub-50ms event latency using Socket.IO v4 authenticated tenant rooms, integrating Google Gemini 2.5 Flash for automated portfolio diagnostics backed by server-side deterministic pre-calculations.**
* **Constructed an automated regression harness of 15 backend test suites with 692 passing assertions (100% pass rate), paired with Chrome DevTools Protocol automation across 11 responsive viewports to ensure cross-device UI stability.**

---

## 5. Interview Defense: Exactly How the Tests Were Run

If an interviewer asks: *"Explain how the 692 assertions and 25 browser validations were executed"*:

### A. The 692 Backend Assertions (15 Suites)
- **Execution Mechanism:** Written in Node.js using Node's native `assert` module, running against an active MongoDB Atlas multi-document replica set cluster (testing real `session.withTransaction()` behavior, not mocks).
- **Domain Breakdown:**
  1. **Payment & Webhook Lifecycle (7 suites, 313 assertions):** Tested order creation, paise/currency conversion, raw-buffer HMAC-SHA256 validation, duplicate webhook rejections, and concurrent webhook race conditions (`test_payment_lifecycle_master`, `test_razorpay_webhooks`, `test_payment_verification`, etc.).
  2. **Refunds & Ledger Balance Invariants (2 suites, 215 assertions):** Tested partial/full refund limits, preventing negative balances via conditional operators, and paginated ledger retrieval (`test_payment_refunds`, `test_wallet_transaction_history`).
  3. **Order Execution & 10 MIS States (3 suites, 53 assertions):** Tested limit price matching, price-improvement margin refunds, and the 10 MIS intraday position transitions (`limit_orders_and_matching`, `enhancements`, `backend_reliability_audit`).
  4. **Background Reconciliation & Diagnostics (2 suites, 83 assertions):** Tested distributed lease locks (`reconciliationLockedUntil`) and structured webhook observability logs (`test_payment_reconciliation`, `test_webhook_observability`).
  5. **System E2E & AI Integration (1 suite, 28 assertions):** Tested end-to-end user trade journeys, per-user mutex queuing, and Gemini pre-calculation accuracy (`qa_e2e_full_audit`).

### B. The 25 Browser Validations (Headless Chrome CDP)
- **Execution Mechanism:** Automated script driving headless Chrome via Chrome DevTools Protocol (CDP).
- **Scope Covered:**
  1. **9 Core Routes Tested:** `/`, `/login`, `/signup`, `/dashboard`, `/dashboard/orders`, `/dashboard/holdings`, `/dashboard/positions`, `/dashboard/funds`, `/dashboard/apps` (validated HTTP 200, DOM load under 2.1s, zero 4xx/5xx network errors, zero uncaught JavaScript console exceptions).
  2. **5 Interactive Workflows:** Watchlist live search filter (e.g. typing "INFY"), Nifty 50 vs. Nasdaq 100 tab switching, Buy order modal activation, AI portfolio analysis modal generation, and Funds deposit modal with Razorpay test credential copy actions.
  3. **11 Responsive Viewports:** Tested for horizontal overflow and element clipping across 11 specific widths: 320px, 375px, 390px, 430px (mobile phones), 768px, 1024px (tablets), 1280px, 1366px, 1440px, 1920px (laptops/desktops).
