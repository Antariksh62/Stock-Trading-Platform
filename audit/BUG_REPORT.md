# Zerodha Clone – Comprehensive Bug Report & Remediation Matrix

## 1. Bug Classification Criteria
- **P0 – Critical:** Application crashes, financial inconsistencies, unauthorized funds crediting, data corruption.
- **P1 – High:** Broken core workflows (login, trading, checkout), broken navigation redirects, major layout collisions.
- **P2 – Medium:** Responsive flaws, broken secondary interactions, unnecessary network polling/errors.
- **P3 – Low:** Cosmetic layout quirks, button placement optimizations, minor visual spacing.

---

## 2. Resolved Defects

### BUG-QA-01 (P1 – High): Logout Redirection to `localhost:5173/login`
- **Component:** `dashboard/src/components/Menu.js`, `dashboard/src/config.js`
- **Symptom:** Clicking "Logout" in desktop profile menu or mobile drawer directed the browser to `http://localhost:5173/login`, resulting in `ERR_CONNECTION_REFUSED` on port 5173.
- **Root Cause:** Environment variable `REACT_APP_FRONTEND_URL=http://localhost:5173` was statically compiled into the dashboard bundle, and `handleLogout` targeted `loginUrl` instead of `/`.
- **Fix:**
  - Modified `handleLogout` to authoritative redirect to `/` (home page).
  - Updated `config.js` to dynamically detect unified port 3001 / production environments and set `FRONTEND_URL` to `""` for same-origin navigation.
- **Verification:** Verified via CDP automation. Clicking Logout clears all local/session storage, terminates backend cookies, and lands cleanly on `http://localhost:3001/`.

---

### BUG-QA-02 (P2 – Medium): Guest Mode 401 Polling & Socket.IO Reconnection Spam
- **Component:** `dashboard/src/components/GeneralContext.js`
- **Symptom:** Opening the dashboard in Guest Paper Trading mode generated 4 repeated `401 Unauthorized` network failures (`/allHoldings`, `/allPositions`, `/allOrders`, `/api/funds`) and 18 Socket.IO connection warnings.
- **Root Cause:** `refreshData()` and `socketService.connect()` were called on mount regardless of whether `token` was present.
- **Fix:** Added an active token guard:
  ```javascript
  const token = localStorage.getItem("token");
  if (!token) {
    // Load local virtual balances without dispatching unauthenticated requests
    return;
  }
  ```
  Only connects Socket.IO when a valid session token exists.
- **Verification:** Re-tested in real browser. Network failures dropped from 21 to **0**; console errors dropped to **0**.

---

### BUG-QA-03 (P1 – High): Market Ticker Overlapping & NASDAQ Collision
- **Component:** `dashboard/src/components/TopBar.js`, `dashboard/src/components/Menu.js`, `dashboard/src/index.css`
- **Symptom:** On screen widths between 1024px and 1366px, the NASDAQ/QQQ badge overlapped with the preceding SENSEX numerical index values.
- **Root Cause:** Hardcoded CSS widths and inflexible flexbox shrink rules on `.indices-container`.
- **Fix:** Replaced hardcoded dimensions with dynamic flexbox allocation, added `flex-shrink: 0` to index badges, and established tiered responsive breakpoints (1280px, 991px, 768px, 576px, 360px).
- **Verification:** Tested across 11 viewports with CDP bounding box collision checks (`r1.right < r2.left`). 100% collision-free.

---

### BUG-QA-04 (P2 – Medium): Mobile Navigation Drawer Viewport Overflow
- **Component:** `dashboard/src/components/Menu.js`, `dashboard/src/index.css`
- **Symptom:** Opening the mobile hamburger menu caused the drawer content to overflow the page horizontally.
- **Root Cause:** `.mobile-nav-drawer` used `position: absolute` inside a flex container.
- **Fix:** Switched drawer to `position: fixed; right: 0; top: 58px; width: 280px; max-width: 85vw; height: calc(100vh - 58px);` with a full backdrop overlay (`.mobile-nav-backdrop`).
- **Verification:** Verified smooth open/close interactions on 430px, 390px, 375px, and 320px screens with zero horizontal overflow.

---

### BUG-QA-05 (P3 – Low): Razorpay Modal Action Button Placement
- **Component:** `dashboard/src/components/Funds.js`
- **Symptom:** "Pay with Razorpay" button was separated from the deposit input.
- **Fix:** Repositioned the action button directly beneath the deposit amount input and quick amount pills for optimal conversion flow.
- **Verification:** Confirmed button renders directly below amount and updates its label dynamically (e.g. `Pay with Razorpay (₹500)`).
