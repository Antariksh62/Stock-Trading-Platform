# Razorpay Payment Architecture & Financial Processing Deep Dive

## 1. End-to-End Payment Flow & Lifecycle

The payment infrastructure is architected as an idempotent, dual-entry financial state machine spanning the frontend trading terminal, the backend Express gateway, MongoDB Atlas, and Razorpay APIs.

```
[ Frontend: React Trading Terminal ]
       |
       | 1. User enters deposit (e.g. ₹5,000)
       | 2. POST /api/payments/create-order { amount: 5000, idempotencyKey }
       v
[ Backend: PaymentController.js / paymentService.js ]
       |
       | 3. validateDepositAmount: checks integer, >=₹100, <=₹1,00,000
       | 4. INR-to-Paise conversion: 5000 * 100 = 500,000 paise (integer arithmetic)
       | 5. Idempotency Check: queries PaymentModel for existing { userId, idempotencyKey }
       | 6. Serializes user via acquireUserLock(userId)
       | 7. Calls Razorpay API: razorpayClient.orders.create({ amount: 500000, currency: "INR", receipt: "PAY_..." })
       | 8. Persists PaymentModel document: status = "CREATED", internalPaymentId = "PAY_...", razorpayOrderId = "order_..."
       v
[ Frontend: Razorpay Checkout Modal ]
       |
       | 9. Opens Razorpay SDK modal; user enters test card (Mastercard 5555...)
       | 10. Gateway captures payment
       +------------------------------------+------------------------------------+
       |                                                                         |
       | [Path A: Synchronous Checkout Verification]                             | [Path B: Asynchronous Gateway Webhook]
       v                                                                         v
[ POST /api/payments/verify ]                                             [ POST /api/webhooks/razorpay ]
       |                                                                         |
 11. Validates JWT user ownership (payment.userId === req.userId)          11. Captures raw unparsed body buffer (req.rawBody)
 12. Validates HMAC signature via crypto.timingSafeEqual                   12. Computes HMAC-SHA256 with RAZORPAY_WEBHOOK_SECRET
 13. Fetches live payment from Razorpay SDK (status === "captured")        13. Atomically records event in WebhookEventModel
 14. acquireUserLock(userId)                                               14. Atomically claims event: status = "PROCESSING"
       |                                                                         |
       +------------------------------------+------------------------------------+
                                            |
                                            v
                     [ Central Crediting Service: processCapturedPayment ]
                                            |
                       15. Validates status === "CAPTURED"
                       16. Ledger check: checks WalletTransactionModel for paymentId
                       17. acquireUserLock(payment.userId)
                       18. Opens MongoDB Session & starts ACID Transaction (session.startTransaction())
                       19. Re-checks payment.status !== "CREDITED" under transaction isolation
                       20. Atomic $inc on FundsModel (availableCash += 5000, availableMargin += 5000, payin += 5000)
                       21. Inserts immutable audit record into WalletTransactionModel (type: "DEPOSIT")
                       22. Transitions PaymentModel status to "CREDITED" with walletTransactionId
                       23. Commits MongoDB transaction (session.commitTransaction())
                       24. Emits real-time funds_update to user room (user_<id>) via Socket.IO
```

---

## 2. Step-by-Step Implementation Files & Methods

| Step | Operation | Source File | Method / Function | Database / API Interactions |
|:---:|:---|:---|:---|:---|
| **1–2** | Deposit Initiation | `dashboard/src/components/Funds.js` | `handleRazorpayCheckout(amount)` | Validates UI state, initiates deposit workflow |
| **3–4** | Amount & Paise Validation | `backend/services/paymentService.js` | `validateDepositAmount(amountRupees)` | Enforces integer boundaries [100, 100000]; converts `amount * 100` |
| **5–6** | Order Generation & Lock | `backend/services/paymentService.js` | `createPaymentOrder(...)` | `acquireUserLock(userId)`, queries existing `idempotencyKey` |
| **7** | Gateway Order Call | `backend/services/paymentService.js` | `razorpayClient.orders.create(...)` | External HTTPS POST to `https://api.razorpay.com/v1/orders` |
| **8** | Internal Payment Persistence | `backend/model/PaymentModel.js` | `PaymentModel.create(...)` | Creates document (`status: "CREATED"`, `internalPaymentId`, `razorpayOrderId`) |
| **9** | Client Checkout Modal | `dashboard/src/services/razorpayService.js` | `openRazorpayCheckout(options)` | Loads `checkout.js`, initializes `new window.Razorpay(options)` |
| **10–13** | Verification & Ownership | `backend/services/paymentService.js` | `verifyPayment(...)` | Checks `payment.userId === userId`, `verifyCheckoutSignature()`, queries gateway |
| **11–13** | Webhook Processing | `backend/services/webhookService.js` | `receiveAndProcessWebhook(...)` | HMAC constant-time verify, `WebhookEventModel.create()`, event deduplication |
| **14–23** | ACID Wallet Crediting | `backend/services/paymentProcessingService.js`| `processCapturedPayment(...)` | `session.startTransaction()`, atomic `$inc` on `FundsModel`, `WalletTransactionModel` insert, `PaymentModel` update |
| **24** | Real-Time Sync | `backend/services/socketService.js` | `notifyUserFundsUpdated(userId)` | `io.to("user_" + userId).emit("funds_update", ...)` |

---

## 3. Cryptographic Signature & Webhook Verification

### A. Raw Body Handling & Timing Attacks
- **Raw Buffer Preservation:** In `backend/index.js`, the Express JSON parser captures the exact raw unparsed byte stream via a verify callback:
  ```javascript
  app.use(express.json({
    verify: (req, res, buf) => {
      req.rawBody = buf;
    }
  }));
  ```
- **Constant-Time Verification:** Webhook signatures are compared using `crypto.timingSafeEqual` to prevent timing side-channel attacks:
  ```javascript
  const expectedSignature = crypto
    .createHmac("sha256", process.env.RAZORPAY_WEBHOOK_SECRET)
    .update(rawBody)
    .digest("hex");
  const isValid = crypto.timingSafeEqual(
    Buffer.from(signature, "hex"),
    Buffer.from(expectedSignature, "hex")
  );
  ```

### B. Out-of-Order Webhook Event Handling
Network delays can cause webhooks to arrive out of order (e.g. `payment.authorized` arriving *after* `payment.captured`). The state machine enforces strict non-downgrade transitions:
- `payment.captured`: Transitions `CREATED`/`PENDING` -> `CAPTURED`. If already `CAPTURED` or `CREDITED`, it is an idempotent no-op.
- `payment.authorized`: Only transitions `CREATED` -> `PENDING`. If the payment is already `CAPTURED` or `CREDITED`, the event is ignored.
- `payment.failed`: Only transitions `CREATED`/`PENDING` -> `FAILED`. A delayed failure notification **never** downgrades or revokes a `CAPTURED` or `CREDITED` transaction.

---

## 4. Exactly-Once Wallet Crediting Under Concurrency

The system achieves application-level **exactly-once wallet crediting** under concurrent webhook and verification requests through 5 complementary barriers:

1. **Unique Deduplication Index on Webhooks:** `WebhookEventModel` has a unique index on `razorpayEventId`. Duplicate deliveries fail immediately at the database constraint layer.
2. **State Machine Barrier:** If `payment.status === "CREDITED"`, `processCapturedPayment` immediately aborts without touching the wallet.
3. **Ledger Audit Verification:** Queries `WalletTransactionModel` for any pre-existing entry associated with `paymentId` or `razorpayPaymentId`.
4. **Per-User Mutex Queue (`acquireUserLock`):** Serializes parallel executions for the same user in Node.js, ensuring concurrent requests queue rather than conflict.
5. **MongoDB Multi-Document ACID Transaction (`withTransaction`):** Re-queries the fresh payment state under transaction isolation. Whichever request commits first atomically increments the wallet balance, logs the immutable ledger transaction, and sets `status = "CREDITED"`. The second request detects `status === "CREDITED"` and aborts.
