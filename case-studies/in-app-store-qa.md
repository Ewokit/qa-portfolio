# QA Case Study: Mobile In-App Store & WebView Checkout Flow

## 1. Mini Test Plan

### 1.1 Overview & Objectives
* **Feature:** In-App Store & External WebView Payment Checkout (v2.4.0).
* **Goal:** Verify that players can browse store offers, initiate purchases via native stores (Google Play / App Store) or embedded WebView checkout, receive purchased items accurately, and handle network interruptions or payment failures without currency loss or duplicate charges.

### 1.2 Scope
* **In Scope:**
  * Store UI rendering, item pricing, currency formatting, and discount timers.
  * Purchase flow via WebView payment gateway (card input validation, 3DS redirect, callback handling).
  * Inventory balance update and server-side receipt validation.
  * Purchase state recovery after app crash, backgrounding, or network loss.
* **Out of Scope:**
  * Payment provider internal processing logic and bank settlement delays.
  * Admin panel promotional campaign creation.

### 1.3 Test Environments
* **Mobile Devices:**
  * Android 13 / 14 (mid-range & flagship screen resolutions, 60Hz/120Hz).
  * iOS 16 / 17 (iPhone notch & Dynamic Island layouts).
* **Network Conditions:** Stable Wi-Fi, 4G/LTE, simulated packet loss / throttled 3G, airplane mode toggle.
* **Test Accounts:** New guest account, linked account with existing balance, account with region restrictions.

### 1.4 Key Product Risks
1. **Payment Desync:** Money is charged by the payment gateway, but the item is not credited to the player's inventory due to a dropped callback.
2. **Duplicate Charges (Lack of Idempotency):** Double-tapping the "Pay" button on a slow connection triggers two separate transactions.
3. **WebView Trap / Navigation Lock:** User cannot close the payment WebView or return to the game after canceling payment or failing 3DS verification.

---

## 2. Test Cases & Coverage Matrix

| ID | Category | Test Scenario | Preconditions / Input | Expected Result |
| :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Smoke / Happy Path | Successful purchase of a standard currency bundle via WebView | User is logged in; valid test card details entered; stable Wi-Fi. | Payment succeeds; WebView closes automatically; confirmation popup appears; Gems balance increases by exact bundle amount. |
| **TC-02** | Positive / State | One-time "Starter Pack" disappears after purchase | Account has never bought "Starter Pack". | After successful purchase, "Starter Pack" is removed from the storefront (or marked "Purchased") and cannot be bought again. |
| **TC-03** | Boundary Values | Cardholder name minimum and maximum length validation | Input names with 1 char, 2 chars (min), 50 chars (max), and 51 chars. | 2–50 chars are accepted; 1 char triggers validation error; 51st character is blocked or shows length error. |
| **TC-04** | Negative / Validation | Expired credit card submission | Valid card number, CVV, and expiry date set to last month (`11/26`). | Form highlights expiry field in red with message *"Card has expired"*; "Pay" button does not submit request. |
| **TC-05** | Negative / Security | Attempt to purchase an expired limited-time offer | Store opened at `11:59:50`; offer timer expires at `12:00:00`; user taps "Buy" at `12:00:05`. | Client/server rejects purchase with *"Offer has expired"* alert; store refreshes automatically; no funds charged. |
| **TC-06** | Interruptions / Network | Internet connection lost immediately after tapping "Pay" | Enable Airplane Mode right after submitting payment request. | App displays *"Connection lost. Checking payment status..."* dialog; once reconnected, pending transaction resolves without duplicate charge. |
| **TC-07** | Interruptions / OS | App minimized to background during 3D-Secure verification | Open banking app to confirm 3DS push notification, then return to game. | Game resumes without reloading from splash screen; WebView session remains active and completes the purchase flow. |
| **TC-08** | Concurrency / Idempotency | Rapid double-tap on the "Pay" button | Tap "Pay" twice within 200ms on throttled 3G network. | Button becomes disabled with a loading spinner after the first tap; only one `POST /checkout` request is sent. |
| **TC-09** | Cross-Platform / Deep Link | Redirect back to app via custom URL scheme after external bank auth | Complete payment in external browser/bank app redirecting to `gameapp://payment/callback?status=success`. | App intercepts deep link, closes external redirect cleanly, and credits purchased items within 3 seconds. |

---

## 3. Sample Bug Reports (Jira Standard)

### Bug #1: Duplicate payment request triggered by rapid double-tap on "Pay" button
* **Summary:** `[Android][WebView Checkout] Double-tapping "Pay" button sends duplicate checkout requests on slow network`
* **Environment:** Samsung Galaxy A54, Android 14, App v2.4.0 (Build 412), Throttled 3G network.
* **Preconditions:**
  * User is logged in and has opened the In-App Store.
  * Valid payment card details are filled in the WebView checkout form.
* **Steps to Reproduce:**
  1. Launch the app and navigate to **Store -> Currency Bundles**.
  2. Tap on **"500 Gems ($4.99)"** to open WebView checkout.
  3. Enter valid test card credentials.
  4. Rapidly double-tap the **"Pay $4.99"** button.
* **Actual Result:** The "Pay" button remains active for ~500ms after the first tap, sending two identical `POST /api/v1/payments/charge` requests and charging the test card twice.
* **Expected Result:** The "Pay" button should immediately switch to a disabled/loading state after the first tap, preventing duplicate submissions.
* **Severity / Priority:** Critical / High
* **Attachments:** `double_tap_charles_log.chls`, `screen_recording_android.mp4`

---

### Bug #2: Purchased bundle is not credited after network drop during callback
* **Summary:** `[iOS][In-App Store] Purchased items are not added to balance when Wi-Fi disconnects before callback completes`
* **Environment:** iPhone 13, iOS 17.2, App v2.4.0 (Build 412).
* **Preconditions:**
  * User has `0` Gems on the account balance.
* **Steps to Reproduce:**
  1. Open **Store** and initiate purchase of **"Starter Pack"**.
  2. Complete payment confirmation in the payment sheet.
  3. Immediately disable Wi-Fi on the device before the store loading spinner finishes.
  4. Wait 10 seconds, re-enable Wi-Fi, and restart the app.
* **Actual Result:** Payment status shows `completed` on the payment gateway, but the user's balance remains `0` Gems after app restart.
* **Expected Result:** On app launch or network recovery, the client should sync pending receipts with the server and credit the purchased items automatically.
* **Severity / Priority:** Blocker / Critical
* **Attachments:** `ios_console_log.txt`, `transaction_receipt_screenshot.png`

---

### Bug #3: Hardware Back button closes WebView without confirmation during 3DS check
* **Summary:** `[Android][WebView] Tapping system Back button during 3D-Secure verification cancels flow silently and leaves item locked`
* **Environment:** Xiaomi Redmi Note 12, Android 13, App v2.4.0 (Build 412).
* **Preconditions:**
  * User initiated a purchase requiring 3D-Secure confirmation.
* **Steps to Reproduce:**
  1. Proceed to checkout and submit a card that triggers the 3DS SMS code page.
  2. On the 3DS verification screen, press the Android system **Back** button.
* **Actual Result:** WebView closes immediately without a warning prompt. Attempting to buy the same bundle again shows *"Transaction already in progress"* until the app is restarted.
* **Expected Result:** Pressing Back during active payment processing should display a *"Cancel payment?"* confirmation dialog and properly reset the local transaction lock if confirmed.
* **Severity / Priority:** Major / Medium
* **Attachments:** `back_button_repro.mp4`

---

### Bug #4: Raw HTML tags displayed in payment error popup for invalid CVV
* **Summary:** `[Cross-Platform][Checkout] Raw HTML "<br>" tags appear in error modal when server returns validation error`
* **Environment:** Windows PC Client & Android 14, App v2.4.0 (Build 412).
* **Preconditions:**
  * User is on the checkout screen.
* **Steps to Reproduce:**
  1. Select any item in the **Store** and proceed to payment.
  2. Enter an invalid 2-digit CVV (`12`) and tap **"Pay"**.
* **Actual Result:** Error modal displays raw markup text: `Invalid security code.<br>Please check the 3-digit CVV on the back of your card.`
* **Expected Result:** HTML tags should be parsed properly as line breaks or stripped, displaying clean formatted text to the user.
* **Severity / Priority:** Minor / Low
* **Attachments:** `raw_html_error_popup.png`

---

### Bug #5: Expired promo banner remains clickable and returns HTTP 422 error
* **Summary:** `[iOS][Store] Tapping expired Flash Sale banner sends request with old offer_id and shows generic error`
* **Environment:** iPhone 14 Pro, iOS 17.4, App v2.4.0 (Build 412).
* **Preconditions:**
  * Flash Sale banner is visible on the main lobby screen with less than 1 minute remaining.
* **Steps to Reproduce:**
  1. Stay on the main lobby screen until the Flash Sale countdown reaches `00:00:00`.
  2. Tap on the expired Flash Sale banner.
* **Actual Result:** The banner remains visible with `00:00:00` timer. Tapping it sends `POST /store/offer/buy` with the expired `offer_id`, receives `422 Unprocessable Entity`, and displays *"Something went wrong (#422)"*.
* **Expected Result:** When the countdown reaches `00:00:00`, the banner should automatically hide or update to the active offer without triggering failed API requests.
* **Severity / Priority:** Major / Medium
* **Attachments:** `expired_offer_har.json`, `timer_zero_screenshot.png`
