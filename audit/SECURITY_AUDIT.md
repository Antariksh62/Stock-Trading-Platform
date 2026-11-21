# Zerodha Clone – Application Security Audit Report

## 1. Security Review Scope
- **Authentication & Session Security (JWT, Cookies)**
- **Authorization & Tenancy Isolation (IDOR Prevention)**
- **Financial Gateway & Webhook Cryptographic Verification**
- **Injection Risks (NoSQL Injection, XSS)**
- **CORS, Headers & Secret Management**

---

## 2. Detailed Security Findings

### A. Authentication & JWT Validation
- **Token Secret:** Enforced via `process.env.TOKEN_KEY`. Rejects verification if the key is missing with HTTP 500.
- **Algorithm:** Signed with HMAC-SHA256 (`jsonwebtoken`).
- **Cookie Security:**
  - `httpOnly: true`: Prevents client-side JavaScript access via `document.cookie`, mitigating XSS-based token theft.
  - `secure: process.env.NODE_ENV === "production"`: Enforces HTTPS transmission in production.
  - `sameSite: isProduction ? "none" : "lax"`: Mitigates Cross-Site Request Forgery (CSRF).
- **Password Security:** Hashed with `bcryptjs` with salt rounds before database persistence. Plaintext passwords are never saved.

### B. Tenancy Isolation & IDOR Protection
- **Vulnerability Checked:** Insecure Direct Object References (IDOR). Can User A modify User B's portfolio or funds?
- **Finding:** **ZERO IDOR VULNERABILITIES DETECTED.**
- **Implementation Detail:** In `backend/index.js`, `PaymentController.js`, and `orderExecutionService.js`, the authenticated user ID is derived strictly from the verified JWT:
  ```javascript
  const decoded = jwt.verify(token, tokenSecret);
  req.userId = String(decoded.id);
  ```
  Even if an attacker sends `GET /allHoldings?userId=victim_id` or `POST /api/payments/create-order` with `{ userId: "victim_id" }`, the backend enforces `req.userId` over any client input. Cross-user operations return `403 Forbidden` or filter strictly by `req.userId`.

### C. Razorpay Webhook Cryptographic Verification
- **Vulnerability Checked:** Webhook spoofing or forged payment credits.
- **Finding:** **SECURE.**
- **Implementation Detail:**
  - Webhook route `/api/webhooks/razorpay` captures raw request buffer (`req.rawBody`).
  - Verifies signature using constant-time HMAC-SHA256 comparison:
    ```javascript
    const expectedSignature = crypto
      .createHmac("sha256", process.env.RAZORPAY_WEBHOOK_SECRET)
      .update(rawBody)
      .digest("hex");
    ```
  - Unsigned or invalidly signed webhooks are rejected with `HTTP 400 Bad Request`.

### D. Input Sanitization & Injection Defense
- **NoSQL Injection:** Mongoose strict schema casting prevents operator injection (e.g. `{"$gt": ""}`).
- **Monetary Validation:** Strict type checking verifies amounts are integer numbers in paise greater than zero and within platform limits (₹100 to ₹1,00,000).

### E. Secret Protection
- Secrets (`TOKEN_KEY`, `MONGO_URL`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`, `GEMINI_API_KEY`) are managed exclusively via environment variables and excluded from source control (`.gitignore`).
- Client-facing bundles only receive public test keys (`REACT_APP_RAZORPAY_KEY_ID`).
