# HelcimPay.js (prebuilt modal)

Hosted **payment modal** in an iFrame overlaid on your page — card/bank data never touches
your server (PCI **SAQ-A**). One backend API call to initialize, then render + validate.
Contrast with **Helcim.js** (inline fields you style yourself, no "Powered by Helcim"
badge). See `helcim-js.md` and the SKILL.md comparison.

Supports `paymentType` **purchase / preauth / verify** and `paymentMethod` **cc / ach /
cc-ach**. Modal script: `https://secure.helcim.app/helcim-pay/services/start.js`.

> **Fastest card-on-file for subscriptions:** HelcimPay.js `verify` + `customerRequest` +
> `setAsDefaultPaymentMethod:'1'` creates the customer, tokenizes, and sets the default
> card in ONE initialize call — far less backend work than the manual Helcim.js token
> dance. Choose Helcim.js only when you need a fully un-branded inline form; otherwise this
> modal is the simpler path.

## 1. Initialize (backend only)
`POST https://api.helcim.com/v2/helcim-pay/initialize`, header `api-token`. **Must be
server-side** — a browser call fails CORS. Returns:
```json
{ "checkoutToken": "49702e8e38d5db9226b54f", "secretToken": "1d4b6437a8aabfe4b0ed93" }
```
Both tokens expire in **60 min** (or once the txn processes). `checkoutToken` renders the
modal; `secretToken` (kept server-side) validates the response hash.

**Requires an API Access Configuration** with your checkout domains whitelisted (the
config's `api-token` is HelcimPay-scoped + domain-locked; domain check is skipped on dev
test accounts, enforced in prod — un-whitelisted domain → modal won't render).

### Initialize body parameters
Required: `paymentType`, `amount`, `currency`. Common optional:
- `paymentMethod` (`cc`|`ach`|`cc-ach`; default `cc`).
- **`customerRequest`** {name,email,address,…} → create a customer on success; or link
  **`customerCode`** to an existing one (loads their saved cards, shows lifetime value).
  Omit both = guest checkout.
- **`invoiceRequest`** {tax, lineItems[…]} → create an invoice (payment amount MUST equal
  line-item total); or link **`invoiceNumber`** to an existing DUE invoice (amount MAY
  differ — tips/discounts/partials). Omit both → Helcim auto-creates one.
- **`setAsDefaultPaymentMethod`** `"1"` (with `verify`) → make the captured card the
  customer's default (what subscriptions bill).
- `hideExistingPaymentDetails` `"1"` → force new card entry (existing default stays, just
  hidden).
- `terminalId` → pick which terminal/bank (multi-terminal merchants).
- `hasConvenienceFee` `1` + `paymentMethod:"cc-ach"` → **Fee Saver** (pass CC fees to
  customer; the ACH off-ramp is *required*, else `"Convenience fee can only be applied
  when both payment methods exist"`). Not compatible with digital wallets.
- `digitalWallet` `{ "google-pay": 1|0 }`.
- `allowPartial` → customer can pay part of a linked DUE invoice (also needs the account
  "Allow Partial Payment" setting).
- **`customStyling`**: `appearance` (`dark`|`light`|`system`), `brandColor` (hex, **no
  #**), `cornerRadius` (`pill`|`rounded`|`rectangular`), `ctaButtonText` (`book`|`buy`|
  `checkout`|`donate`|`order`|`pay`|`subscribe`; verify always shows "Save"; preauth can't
  be "pay").
- `confirmationScreen` (bool — new screen vs legacy toast), `allowExit` (bool, default
  true), full-screen toggle. Logo via the **HelcimPay.js logo upload** endpoint (<2MB
  JPG/PNG).

## 2. Render
```html
<script src="https://secure.helcim.app/helcim-pay/services/start.js"></script>
```
Call `appendHelcimPayIframe(checkoutToken)` (optional 2nd arg / `allowExit`) to show the
modal; `removeHelcimPayIframe()` to destroy it after success. **Mobile:** needs a WebView
in a native app (it's JS). **Localhost is unsupported** — use an https tunnel (ngrok /
Cloudflare Tunnel); HTTPS is required even in testing.

## 3. Validate (capture the iFrame event)
```javascript
window.addEventListener('message', (event) => {
  if (event.data.eventName === 'helcim-pay-js-' + checkoutToken) {
    if (event.data.eventStatus === 'SUCCESS') { /* event.data.eventMessage = txn response */ }
    if (event.data.eventStatus === 'ABORTED') { /* declined; eventMessage = error */ }
    if (event.data.eventStatus === 'HIDE')    { /* modal/confirmation closed */ }
  }
});
```
- `eventStatus`: **SUCCESS** (approved) · **ABORTED** (declined) · **HIDE** (closed modal,
  or closed the confirmation screen after success — a 2nd event after SUCCESS).
- `eventMessage` (on SUCCESS) is a `JSON.stringify`'d `{ data:{…txn…}, hash }`. Card txn
  data includes `transactionId`, `cardToken`, `customerCode`, `invoiceNumber`, `status`,
  `amount`, etc. (ACH gives `bankToken`, `statusAuth`, `statusClearing`).

### Hash verification (recommended)
Send `eventMessage.data` + `secretToken` to your backend and recompute:
`sha256( JSON.stringify(data) + secretToken )` — must equal the response `hash`. JSON-encode
with **no spaces** (`separators=(',',':')` in Python / `json_encode(json_decode(...))` in
PHP) and escape accented chars as JSON unicode, or the hash won't match. `transactionId`
here IS the usable v2 id (unlike Helcim.js's legacy id).

## Errors
- **401 `"Unauthorized"`** — bad/inactive `api-token`. **401 `"No access permission"`** —
  token lacks HelcimPay permission.
- **400 missing required data** — e.g. `{"errors":{"paymentType":"Missing required data
  payment Type"}}`.
- **CORS error** (`api-token ... not allowed by Access-Control-Allow-Headers`) = you
  called initialize from the **frontend**. Move it server-side.
- **"Invalid card transaction request"** = a session param fails on the processing route —
  commonly a `currency` your account doesn't support.
- **Fee Saver:** must pass `paymentMethod:"cc-ach"` (see above).
