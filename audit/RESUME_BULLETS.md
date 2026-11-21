# Zerodha Clone – XYZ-Format Resume Engineering

**Formula Applied:**
> **Accomplished [X] as measured by [Y] by doing [Z].**  
> *(Laszlo Bock / Google Recruiter Standard)*

---

## Project Header Information

- **Project Title:** Zerodha Clone – Full-Stack Stock Broking & Trading Platform
- **One-Line Description:** A production-grade web trading application featuring real-time market execution, idempotent Razorpay payment accounting, and AI-driven portfolio analytics.
- **Technologies:** React.js, Node.js, Express, MongoDB (ACID Transactions), Socket.IO, Razorpay API, Google Gemini AI, Docker, Vite
- **Live Deployment:** [https://stock-trading-platform-wx2c.onrender.com/](https://stock-trading-platform-wx2c.onrender.com/)
- **Repository:** [https://github.com/Antariksh62/Stock-Trading-Platform](https://github.com/Antariksh62/Stock-Trading-Platform)

---

## Version A – Concise (1-Page Resume / Internship / Early-Career)

* **Engineered a full-stack stock trading platform** supporting CNC Delivery and MIS Intraday orders for 50+ securities, incorporating interactive financial charts and automated risk insights via Google Gemini AI.
* **Architected an idempotent payment & wallet service** integrating Razorpay Checkout and HMAC-SHA256 verified webhooks, achieving **0% duplicate payments and zero double-crediting** across concurrent simulated deliveries via MongoDB ACID transactions (`withTransaction`).
* **Implemented real-time portfolio synchronization via Socket.IO**, establishing authenticated user-specific rooms (`user_<id>`) to stream live order fills and margin balance updates with **<50ms event delivery latency**.
* **Developed an automated QA & regression suite of 15 test suites and 692 integration assertions (100% pass rate)**, leveraging Chrome DevTools Protocol automation to eliminate layout overflow across 11 responsive viewports.

---

## Version B – Technical (Backend / Distributed Systems / Fintech Focus)

* **Designed high-concurrency order execution & ledger system** handling concurrent Market and Limit orders with in-memory mutex serialization and MongoDB multi-document transactions to guarantee atomicity and eliminate double-spending.
* **Built an enterprise-grade Razorpay payment reconciliation pipeline** utilizing append-only immutable ledgers, compound unique index deduplication, and an automated background worker with distributed lease locks to self-heal in-flight transactions.
* **Secured financial endpoints against IDOR and spoofing attacks** by strictly enforcing token-derived user identity (`req.userId`), HttpOnly/Secure cookie session management, and cryptographic constant-time webhook signature verification.
* **Engineered real-time bidirectional WebSocket infrastructure** using Socket.IO v4, establishing isolated tenant channels to broadcast balance mutations and live market ticks with zero cross-tenant data leakage.
* **Authored a comprehensive test harness comprising 690+ integration assertions and CDP browser test suites**, validating transaction rollbacks, limit order price improvement refunds, and zero layout collision down to 320px mobile screens.

---

## Version C – Quantitative & Achievement-Focused (Senior / Impact Driven)

* **Engineered an idempotent financial payment pipeline** integrating Razorpay and webhook verification, **achieving 100% data consistency and 0 duplicate credits across 60 concurrent stress tests** by implementing MongoDB multi-document ACID transactions.
* **Architected real-time trading state management via Socket.IO**, achieving **sub-50ms balance and order propagation** to active clients through cryptographically authenticated room isolation.
* **Validated platform reliability and financial invariants** by writing and executing **15 automated integration test suites encompassing 692 test assertions with a 100% pass rate**, covering concurrent order matching, rollback recovery, and webhook idempotency.
* **Optimized client responsiveness across 11 device viewports (1920px to 320px)** using Chrome DevTools Protocol headless automation, **reducing layout collisions and horizontal page overflow to zero** while maintaining 60 FPS scrolling.
* **Integrated Google Gemini 2.5 Flash LLM** into portfolio analytics, **delivering structured risk assessments and diversification metrics in <1.2s** using server-side deterministic financial pre-calculations.

---

## Recommended Ordering of Bullets
1. **Financial & Ledger Engineering:** Lead with Razorpay idempotency and MongoDB ACID transactions (demonstrates architectural maturity and financial engineering depth).
2. **Trading Engine & Concurrency:** Highlight the matching engine, limit orders, and mutex serialization.
3. **Real-time Infrastructure:** Show Socket.IO room isolation and sub-50ms latency.
4. **AI & Modern Capabilities:** Detail the Gemini AI portfolio analyst integration with deterministic pre-calculation.
5. **Testing, Reliability & Responsive QA:** Conclude with the 692 passing test suite and 11-viewport CDP browser automation.
