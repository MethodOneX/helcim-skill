---
name: helcim
description: Reference for integrating Helcim payments — the v2 API (customers, cards, payments, payment plans, subscriptions) and the two browser SDKs (HelcimPay.js modal, Helcim.js inline fields). Use whenever building or debugging Helcim checkout, card-on-file, recurring subscriptions, tokenization, or "why is Helcim returning 400/404". Hard-won from a real production recurring-billing integration.
---

# Helcim integration reference

## Detailed references (read these for full schemas)
- `references/helcim-js.md` — Helcim.js inline: config, form fields, request+response fields, testing, errors. **✅**
- `references/payment-api.md` — payment types, transaction/batch/terminal objects, cardData, idempotency + suspected-duplicate, L2/L3. **✅**
- `references/customers-cards.md` — customer object, card-on-file, **default card = the one subscriptions bill**, bank/PAD (ACH, deferred). **✅**
- `references/invoice-api.md` — invoice object, status rules, lineItems, online-view URL, paying an invoice. **✅** (one-off billing, not the sub path)
- `references/payment-plans.md` — plan object, `type` subscription vs cycle, frequency, `dateBilling`, setup fees, `termType`, tax, proration. **✅**
- `references/subscriptions.md` — subscribe flow, payment statuses (declined=soft/failed=hard), add-ons, **Process-payment dunning procedure**, Recurring API error codes. **✅**
- `references/webhooks.md` — event types (`cardTransaction`/`terminalCancel`), HMAC-SHA256 verify, retry schedule. **✅** (drives the dunning signal)
- `references/errors.md` — general (non-Recurring) error shapes + the specific messages you're likely to hit. **✅**
- `references/ach.md` — ACH bank rail: withdraw/void/cancel by status, `currencyId`, batches. **✅** (bank rail; card is the common path)
- `references/payment-hardware.md` — in-person POS device API (register/pair/purchase/refund/webhooks). **✅** (not needed for online/recurring)
- `references/helcimpay-js.md` — HelcimPay.js **modal** checkout: initialize (backend-only), render, validate-hash, `customerRequest`/`invoiceRequest`, verify+default card, Fee Saver, errors. **✅**

**Recommended recurring path:** create plan (`payment-plans.md`) → capture+default a card on a customer (`customers-cards.md` / Helcim.js verify in `helcim-js.md`) → create subscription with a per-sub `recurringAmount` override (`subscriptions.md`) → watch `cardTransaction` webhooks for failed charges → dunning via Process-payment procedure (`webhooks.md` + `subscriptions.md`).

---

Two account platforms coexist: the **v2 API** (`https://api.helcim.com/v2`, auth header `api-token`) and the **legacy Commerce** (`*.myhelcim.com`, where Helcim.js configs live). They interoperate — a Helcim.js card token is usable by the v2 Payment API.

## Reading the docs
The HTML doc pages at `devdocs.helcim.com` are **JS-rendered** — `WebFetch` gets half-empty content. **Append `.md`** to get clean markdown: `https://devdocs.helcim.com/reference/<name>.md` and `.../docs/<name>.md`. The index is `devdocs.helcim.com/llms.txt`. Always read the `.md` reference for a schema before writing a request body — do NOT guess field names.

Key `.md` refs: `/reference/preauth.md`, `/reference/purchase.md`, `/reference/verify.md`, `/reference/reverse.md`, `/reference/createcustomer.md`, `/reference/setcustomercarddefault.md`, `/reference/payment-plan-create.md`, `/reference/subscription-create.md`, `/docs/processing-with-card-tokens.md`, `/docs/request-fields.md`.

---

## Choosing a capture method

| | HelcimPay.js | Helcim.js |
|---|---|---|
| UI | prebuilt **modal** (branded: logo/color/corner/CTA/dark via `customStyling`; "Powered by Helcim" badge stays) | **your own inline HTML fields** (no modal, no badge) |
| PCI | SAQ-A (fully hosted iframe) | SAQ-A-EP (fields on your page) |
| Card→customer | **automatic** if you pass `customerCode` + `setAsDefaultPaymentMethod:'1'` to `/helcim-pay/initialize` | **manual** — you must attach the token yourself (see flow below) |
| Script | `https://secure.helcim.app/helcim-pay/services/start.js` → `appendHelcimPayIframe(checkoutToken, true)` | `https://secure.myhelcim.com/js/version2.js` → `helcimProcess()` |

HelcimPay is far less backend work (it does the customer/card/default plumbing). Helcim.js gives an inline branded form but you build the card-attach dance manually.

---

## Helcim.js (inline) — setup + gotchas

**Config:** `<account>.myhelcim.com` → All Tools → Integrations → **Helcim.js Configurations** → create one. Set **Transaction Type = "Card Verify (Tokenize Only)"** for card-on-file (else it demands an amount). Add your domains to **Website URLs**. The **token** is client-side/public/domain-locked/tokenize-only — safe to ship in page source; not a secret. There's also a separate **secret** (only needed if "Enforce Hashing" is on).

**Form:** `<form id="helcimForm" name="helcimForm">` with input **ids** (no `name` on card fields): `token` (hidden = config token), `amount` (hidden; `0` is treated as MISSING → for Verify configs the field isn't required, but a Purchase/Preauth config will error "Missing Amount"), `cardHolderName`, `cardNumber`, `cardExpiryMonth`+`cardExpiryYear` (or `cardExpiry` MMYY), `cardCVV`, `cardHolderAddress`, `cardHolderPostalCode`. Plus a `<div id="helcimResults">`. Trigger `window.helcimProcess()`. Response fields are injected into `#helcimResults` as elements with ids `response` (`"1"`=ok), `responseMessage`, `cardToken`, etc.

**GOTCHAS (each cost hours):**
1. **SPA navigation:** `helcimProcess()` calls `form.submit()` internally, which navigates and blows away React state (`e.preventDefault()` does NOT stop it). Fix: before calling `helcimProcess()`, set `formEl.submit = () => {}` (no-op the instance method) and/or target the form at a hidden iframe. Then poll `#helcimResults` for `cardToken`.
2. **"Missing Amount" on tokenize** = the config's Transaction Type is Purchase/Preauth, not Card Verify. Fix the config, not the code.
3. **Test Mode token ≠ production API.** Helcim.js Test Mode produces a *test* token. The v2 Payment API has **no test mode** and rejects it: `"Invalid card token / Card is not verified"`. To test the full backend you need a **real card with Test Mode OFF** (or a separate Helcim developer test account). Test cards only work in test mode (Helcim's is Mastercard **5413330089099130** / CVV 100 / future expiry — NOT `4242…`).
4. Helcim.js "removes and obscures" the card fields after tokenizing — capture the billing address values BEFORE `helcimProcess()`.

---

## v2 Payment API — using a card token

`POST /v2/payment/preauth` (and `/purchase`). Headers: `api-token`, `idempotency-key` (25 alnum incl `-_`). Required body: `amount`, `currency`, `ipAddress`, `cardData`. `cardData` is EITHER `{cardNumber,cardExpiry(MMYY),cardCVV,cardHolderName}` OR `{cardToken}`. `billingAddress` `{name,street1,postalCode}` required (province required if country CAN/USA). Optional `customerCode`.

**THE key gotcha:** a `cardToken` passed WITH a `customerCode` **must already be owned by that customer**. A fresh Helcim.js token is unowned → passing a customerCode you just created → `"Invalid card token"`. **Correct flow: preauth the fresh token with NO customerCode; Helcim ties the card to a (new) customer and returns `customerCode` in the response.** `/payment/verify` does NOT accept a token (raw card only) — use preauth/purchase.

---

## v2 Payment Plans + Subscriptions

**Create plan** `POST /v2/payment-plans`. Body **must be wrapped**: `{ paymentPlans: [ {...} ] }`. Required per plan: `name`(3-100), `type`(`subscription`|`cycle`), `recurringAmount`, `billingPeriod`(`daily`|`weekly`|`monthly`|`yearly`), `billingPeriodIncrements`(int), **`dateBilling`** (`Sign-up`|`Daily`|weekday|`DD`|`MM-DD`), `termType`(`forever`|`expires`), `paymentMethod`(`card`|`bank`|`card_bank`). Optional: `currency`, `setupAmount`, `taxType`(`no_tax`|…), `freeTrialPeriod`, `termLength`(req if expires). Helcim has **no native multi-phase pricing** — model "intro then standard" as a plan at the standard amount + a per-subscription `recurringAmount` override, bumped later by a scheduled job.

**Create subscription** `POST /v2/subscriptions`, header `idempotency-key`. Wrapped: `{ subscriptions: [ {...} ] }`. Required per sub: `dateActivated`(YYYY-MM-DD), `paymentPlanId`(int), `customerCode`, `recurringAmount`(float), **`paymentMethod`** (`card`|`bank` — bills the customer's DEFAULT card of that method). Optional: `useCustomSetupAmount`, `setupAmount`, `withFreeTrialPeriod`, `maxCycles`(req if expiring).

Response envelopes vary — parse `body.paymentPlans?.[0] ?? body.data?.[0] ?? body.data ?? body`.

---

## Canonical inline card-on-file → subscription flow (what works)

1. Client: inline Helcim.js form (Card Verify config), no-op `form.submit`, `helcimProcess()`, read `cardToken` + capture billing.
2. Server-side (holds the `api-token` secret, has the caller's `ipAddress`):
   a. `POST /payment/preauth` with `{amount:1, currency, ipAddress, cardData:{cardToken}, billingAddress}` and **NO customerCode** → read `customerCode` + `transactionId` from response.
   b. `POST /payment/reverse` `{cardTransactionId: transactionId}` (best-effort — release the $1 hold; card stays saved).
   c. Ensure payment plan exists (`/payment-plans`), get its id.
   d. `POST /subscriptions` `{dateActivated, paymentPlanId, customerCode, recurringAmount, paymentMethod:'card'}`.
3. Store `customerCode` + subscription id server-side; the card is the customer's default for renewals.

For recurring **dunning/retries** and card-updater, build a subscription webhook — Helcim's native dunning is weak (biggest involuntary-churn lever).
