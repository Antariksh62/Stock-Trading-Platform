# Zerodha Clone – End-to-End QA Test Plan

## 1. Test Strategy Overview
This test plan provides comprehensive validation of the platform across 8 core dimensions:
1. **Authentication & Session Lifecycle**
2. **Stock Trading Engine (Market & Limit Orders, Matching, Cancellation)**
3. **Razorpay Payment Gateway & Test Card Workflows**
4. **Idempotency, Concurrency & ACID Ledger Accounting**
5. **Real-Time WebSocket Streams & Multi-Client Isolation**
6. **AI Portfolio Analyst Service (Google Gemini API)**
7. **Cross-Viewport Responsive UI & Browser Automation**
8. **Live Deployment Verification on Render**

---

## 2. Test Execution Matrix

### Section 1: Authentication & User Accounts
- **TC-AUTH-01:** Valid user registration with email, username, and password. Expected: HTTP 201 Created, JWT returned, user persisted.
- **TC-AUTH-02:** Duplicate email registration rejection. Expected: HTTP 400 Bad Request.
- **TC-AUTH-03:** Valid user login. Expected: HTTP 200 OK, token cookie set, profile returned.
- **TC-AUTH-04:** Invalid password login. Expected: HTTP 400/401 Unauthorized.
- **TC-AUTH-05:** Protected endpoint access without token. Expected: HTTP 401 Unauthorized.
- **TC-AUTH-06:** Authoritative logout. Expected: Cookies cleared, storage purged, redirected to home (`/`).

### Section 2: Trading Engine
- **TC-TRADE-01:** Market BUY order with sufficient margin. Expected: Margin deducted, order FILLED, holding created/updated.
- **TC-TRADE-02:** Market BUY order with insufficient margin. Expected: HTTP 400 Rejection, margin untouched.
- **TC-TRADE-03:** Market SELL order with owned holdings. Expected: Holdings decremented, proceeds credited.
- **TC-TRADE-04:** Market SELL order with zero holdings. Expected: Rejected with clear reason.
- **TC-TRADE-05:** Limit BUY order below market price. Expected: Placed as PENDING, margin reserved.
- **TC-TRADE-06:** Limit BUY order matching when market drops. Expected: Transitions to FILLED, price improvement refund credited.
- **TC-TRADE-07:** Limit order cancellation. Expected: Status CANCELLED, reserved margin refunded to available cash.

### Section 3: Razorpay Payment Processing & Ledger
- **TC-PAY-01:** Order creation for deposit within bounds (₹100 to ₹1,00,000). Expected: HTTP 201 Created, integer paise amount, Razorpay order ID.
- **TC-PAY-02:** Out-of-bounds deposit creation (<₹100 or >₹1,00,000). Expected: HTTP 400 Bad Request.
- **TC-PAY-03:** Webhook `payment.captured` signature verification. Expected: Valid signature accepted, invalid rejected with HTTP 400.
- **TC-PAY-04:** Webhook idempotency and deduplication. Expected: Duplicate webhook deliveries return HTTP 200 without second wallet credit.
- **TC-PAY-05:** Multi-document ACID crediting. Expected: Atomic `$inc` on funds + immutable ledger entry + status CREDITED.
- **TC-PAY-06:** Race condition: Webhook arrives before client checkout verification. Expected: Handled gracefully, wallet credited exactly once.
- **TC-PAY-07:** Race condition: Client checkout verification arrives before webhook. Expected: Handled gracefully, wallet credited exactly once.
- **TC-PAY-08:** Payment status recovery after page refresh. Expected: Automated reconciliation synchronizes wallet.

### Section 4: Real-Time WebSockets
- **TC-WS-01:** Authenticated client joins personal room `user_${userId}`. Expected: Joined room verified.
- **TC-WS-02:** Unauthenticated socket connection rejection. Expected: Handshake rejected with authentication error.
- **TC-WS-03:** Financial update emission after trade/deposit. Expected: `funds_update` emitted strictly to target user room.
- **TC-WS-04:** Live ticker broadcast. Expected: All connected clients receive quote tick.

### Section 5: Real Browser Automation & DevTools
- **TC-UI-01:** 9 routes direct navigation test.
- **TC-UI-02:** Interactive stock search and tab switching.
- **TC-UI-03:** Interactive Buy action window launch and form interaction.
- **TC-UI-04:** Funds modal and Razorpay test card notice verification.
- **TC-UI-05:** 11 Viewports responsive audit (1920x1080 to 320x700) with zero horizontal scroll and zero layout collisions.
