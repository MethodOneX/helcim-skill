# Helcim.js (inline card fields)

Client-side JS that tokenizes card data entered into **your own HTML inputs**, so the
PAN never hits your server (reduces PCI scope to SAQ-A-EP). You keep full control of the
form's look/feel. Supports **purchase**, **preauth**, and **verify (tokenize)** types.

Script: `https://secure.myhelcim.com/js/version2.js`. Base account UI: `<account>.myhelcim.com`.

## How it works
CORS AJAX between the browser and the Helcim API. On form submit, Helcim.js intercepts the
inputs by their `id`, tokenizes the card, obscures the sensitive values, processes the
transaction, then **submits the HTML form back to your site** — results come back as POST
fields (and XML if enabled). ⚠️ That form-submit navigates the page — in a SPA you must
neutralize it (see helcim-js-form.md / no-op `form.submit`).

SSL: Helcim.js requires the page to be served over HTTPS for live processing or it errors.

## Configuration (required)
Every Helcim.js integration needs a **Helcim.js Configuration** (dashboard-controlled
front-end security). Create at: **All Tools → Integrations → Helcim.js Configurations →
New Configuration → Save**. On save, Helcim generates the config's **token** (client-side)
**and a secret key** (server-side, for hashing/validation).

**One config per transaction type** — a purchase and a verify need separate configs.

### Settings
General:
- **Active** — must be ON to process.
- **Include XML on Response** — adds XML alongside the POST response fields.
- **Name** — reference label.
- **Website URLs** — the domains where the form runs (referer allow-list).

Transaction:
- **Currency** — depends on your merchant account.
- **Transaction Type** — `Card Purchase` | `Card Preauth` | `Card Verify (Tokenize Only)`. For card-on-file / subscriptions use **Card Verify**.
- **Terminal** — which processing terminal.
- **Test Mode — DEPRECATED.** For new integrations leave it **disabled**; to test, ask Helcim Support for a **developer test account**. (Test-mode tokens are rejected by the production v2 Payment API — "Invalid card token / Card is not verified".)

Security (purchase/preauth only — not verify):
- **Enforce Hashing** — require amount hashing so the browser can't alter price. Needs the config **secret** server-side.
- **Minimum / Maximum Amount** — anti card-testing bounds (Max `0.00` = no limit).
- **Require Captcha / Captcha Score Threshold** — reCaptcha v3 (1.0 = human, 0.0 = bot).

### Token vs secret
- **token** — public, client-side, in the form's hidden `#token`; domain-locked; tokenize-only. Safe in page source.
- **secret key** — server-side only; used for hashing/response validation (only if Enforce Hashing on).

## Recommended security pattern
Helcim.js **verify** (tokenize) on the client + the **Payment API** for the actual
purchase server-side — lets you gate charging behind a separate API Access token.

## Testing
- **Developer test account (recommended for Helcim.js + Payment API).** Test status is set at the **terminal level** — you do NOT enable Test Mode and do NOT add a `#test` field. Test cards tokenize into a **valid `cardToken` usable through the production Payment API**. (This is the only way to test the full verify→Payment-API flow without real money.) Request one via Helcim's Developer Testing docs.
- **Live account test mode.** Toggle **Test Mode ON** in the config AND add `<input type="hidden" id="test" value="1">` inside `#helcimForm`. Test payments land in Payments → **Test Transactions**. ⚠️ A test-mode token is a *test* token — the production Payment API rejects it ("Invalid card token / Card is not verified"). So live test mode validates the Helcim.js layer only, not a Payment-API handoff.
- Test cards on a **production** account/terminal **decline** (not real cards).
- Helcim's test cards: e.g. Visa `4242424242424242`, MC `5454545454545454` / `5413330089099130`, Amex `378282246310005`; expiry must be future.

## Helcim.js ↔ Payment API (legacy transaction ids)
Helcim.js returns **legacy** transaction ids that are NOT usable in the v2 API. To refund/
reverse/capture a Helcim.js transaction, first fetch the v2 `transactionId` via **Collect
Card Transaction**, filtering by returned values (date, cardHolderName, amount, cardToken).
The returned v2 transaction object includes both **`cardToken`** and **`customerCode`**
(so a verified card is already attached to a customer) — e.g.:
```json
{ "transactionId": 25133280, "status": "APPROVED", "type": "purchase",
  "cardToken": "5c92996b7d573c1b15fc6e", "customerCode": "CST123457143",
  "cardHolderName": "Jessica Smith", "amount": 456, "currency": "CAD" }
```
> **Implication:** if the Helcim.js verify RESPONSE returns `customerCode`, skip the
> preauth and go straight to `createSubscription(customerCode)`. (Confirm in the response-
> fields doc.)

## reCaptcha (optional anti card-testing)
Toggle **Require Captcha** + a **Score Threshold** (start `0.50`) in the config. Then:
`<script src="https://www.google.com/recaptcha/api.js?render=SITE_KEY"></script>` in
`<head>`; a `reCaptcha()` fn that does `grecaptcha.ready(() => grecaptcha.execute(SITE_KEY,
{action:'helcimJSCheckout'}).then(t => { document.getElementById('g-recaptcha-response')
.value = t; helcimProcess(); }))`; the button `onclick="reCaptcha()"`; and a hidden
`<input id="g-recaptcha-response">` inside `#helcimForm`. (Separate test site key exists for
live-test-mode.)

## Amount hashing (purchase/preauth only — NOT verify)
Prevents the browser altering the amount. **Not needed for verify** (you set the amount
server-side via the Payment API). With Enforce Hashing on, pass a hidden
`<input id="amountHash">` = `sha256(secretKey + amount)` where amount is `####.##`
(2 decimals, no commas). Wrong hash → `<responseMessage>Hash Amount Incorrect</...>`.

## HTML form structure + field ids
Card-info inputs must have an **`id` only, NO `name`** (id lets JS read them via
getElementById; no name stops them POSTing to your server). Helcim.js masks sensitive
values before it submits the form back.

**Required elements:**
- `<script src="https://secure.myhelcim.com/js/version2.js">` in `<head>`.
- `<form name="helcimForm" id="helcimForm" method="POST" action="…">` (both name+id = `helcimForm`).
- `<div id="helcimResults">` INSIDE the form (Helcim.js overwrites it with errors/results before submitting).
- `<input type="hidden" id="token" value="CONFIG_TOKEN">`.
- `id="cardNumber"`, `id="cardExpiryMonth"` (MM), `id="cardExpiryYear"` (YY), `id="cardCVV"`.
- `<input type="button" id="buttonProcess" onclick="javascript:helcimProcess();">`.

**Optional inputs (by id):**
- **`customerCode`** — attach the tokenized card to an EXISTING Helcim customer. ← key for card-on-file/subscriptions.
- `cardToken` — process using an existing saved token instead of raw card.
- `cardHolderName`, `cardHolderAddress`, `cardHolderPostalCode` — AVS.
- `amount` (`####.##`) — **ignored for Verify** (verify is always $0). `amountShipping`, `amountTax`.
- `billing_contactName`/`billing_businessName`/`billing_street1`/`billing_street2`/`billing_city`/`billing_province`/`billing_postalCode`/`billing_country`/`billing_phone`/`billing_email`/`billing_fax`.
- `shipping_*` (same set), `orderNumber`, `comments`, `language`, and line items `itemSKU1`/`itemDescription1`/`itemQuantity1`/`itemPrice1`/`itemTotal1`… (numbered).

### The clean card-on-file flow (no preauth!)
1. Server: `POST /v2/customers` → get `customerCode` (reuse if the user already has one).
2. Client: set the form's `#customerCode` to that value, then `helcimProcess()` (Card Verify config). The card is tokenized AND saved to that customer.
3. Client: read `cardToken` from `#helcimResults` (id `cardToken`; `response`==`"1"` = ok).
4. Server: ensure the payment plan exists, then `POST /v2/subscriptions` with that
   `customerCode` + `paymentMethod:'card'`. It bills the customer's now-default card.

> Skips the whole preauth/reverse/ipAddress/billingAddress detour that's needed only when
> you DON'T pre-attach the card to a customer.

## Request fields (full list, set by input `id`)
**Required:** `token`, `cardNumber`, `cardExpiry` (MMYY) — or `cardExpiryMonth`(MM)+`cardExpiryYear`(YY/YYYY) — `cardCVV`. AVS: `cardHolderName`, `cardHolderAddress`, `cardHolderPostalCode` (AVS doesn't change the outcome).
**Optional settings:** `language`(en/fr/sp), `test`("1" + config Test Mode on), `amount`(`####.##`, ignored for Verify), `amountHash` (req if Enforce Hashing), `amountShipping`/`amountTax`/`amountDiscount`, **`customerCode`** (link/attach to an existing customer), `orderNumber` (link to existing invoice), `comments`, `g-recaptcha-response` (req if Require Captcha), `dontSubmit`("1" to NOT submit the form back — then rename the form's `name` away from `helcimForm`).
**Billing/shipping:** `billing_*` and `shipping_*` = `contactName`,`businessName`,`street1`,`street2`,`city`,`province`,`country`,`postalCode`,`phone`,`fax`,`email`.
**Line items:** `itemSKU#`(required per item),`itemDescription#`,`itemSerialNumber#`,`itemQuantity#`,`itemPrice#`,`itemTotal#` (`#` = 1,2,3…).

## Response fields (POST-back + injected into `#helcimResults` as hidden inputs)
Read each by `id` from inside `#helcimResults`. `[xml]` present only if "Include XML on Response" is on.

| id | meaning |
|---|---|
| `response` | **`1`=success, `0`=failure** |
| `responseMessage` | e.g. `APPROVAL` |
| `noticeMessage` | e.g. `New Card Stored - New Customer Created - New Order Created - Order Marked as Paid` |
| `cardToken` | the saved-card token |
| **`customerCode`** | **the customer — created automatically if none was passed in** ← use this to subscribe |
| `transactionId` | **LEGACY** id (NOT usable in v2 API — see below) |
| `type`,`amount`,`currency`,`cardHolderName`,`cardNumber`(masked),`cardExpiry`,`cardType`,`avsResponse`,`cvvResponse`,`approvalCode`,`orderNumber`,`date`,`time` | transaction detail |

→ **Card-on-file done:** a Verify returns both `cardToken` and `customerCode` with the card saved to that customer. Read `customerCode` client-side and hand it to your backend to `createSubscription`.

## Errors
- **`{"errors":{"verification":"Card is not verified"}}`** (from the Payment API when using a Helcim.js token) = the verify was done with **Helcim.js Test Mode ON** — test mode makes a demo token that never hit the processing terminal, so no valid card token exists. **Fix: Test Mode OFF** (dev test account enforces test at the terminal level; or a real card on a live account).
- **`<responseMessage>Hash Amount Incorrect</responseMessage>`** = bad `amountHash`.
- **"Missing Amount"** at tokenize = the config's Transaction Type is Purchase/Preauth (needs `amount`), not Card Verify.
- The Helcim.js `transactionId` is legacy; to refund/reverse/capture via the v2 API, fetch the v2 `transactionId` from **Collect Card Transaction** filtered by date/cardHolderName/amount/cardToken.


