# Errors & error handling (general API)

Two error shapes coexist:
- **Legacy flat** (Payment / Invoice / Customer / HelcimPay APIs): `{ "errors": "…" }`
  (string) or `{ "errors": { "<field>": "<why>" } }`. The key echoes the offending field.
- **Structured** (Recurring API, and the go-forward format): `{ timestamp, status:"error",
  errors:{ ERR_CODE:[{code,message,source,data}] } }` — documented in `subscriptions.md`.

One response may carry **multiple** errors, each needing its own fix. Some are fixed in
Helcim **account settings** (permissions, full-card approval), others in your request.

## Auth
- **401 `{"errors":"Unauthorized"}`** — invalid/inactive `api-token`. Check it's correct +
  active in Integrations.
- **`{"errors":"No access permission"}`** — token lacks the permission for this call.
  Widen the API access config's permissions.

## Payment API
- **401 `"Not allowed to send full card number"`** — you sent raw card data without
  full-PAN approval. **Fix: tokenize via HelcimPay.js/Helcim.js and send `cardData.cardToken`.**
  (This is the default, no-approval path.)
- **400 missing `cardData`** — returns all three
  (`cardData[cardNumber]`/`[cardExpiry]`/`[cardCVV]` "Missing required data") *even if you
  intended to send a token*. Fix: send either a full card object OR a `cardToken`.
- **400 missing required data** — usually a missing **`billingAddress`**
  (`{"errors":{"billingAddress":"Missing required data billing Address"}}`). The key names
  what's missing.
- **400 `invalid idempotencyKey`** — no/invalid `idempotency-key` header. Generate a fresh
  25–36-char key (see `payment-api.md`).

## Invoice API
- **400** missing required line-item field, e.g.
  `{"errors":{"lineItems[0][price]":"Missing required data line Items.0.price"}}`.
- **400 `{"errors":{"lineItems":"INVALID LINE ITEMS"}}`** — no `lineItems` array supplied.

## Customer API
- **400** missing required customer field, e.g. `billingAddress[name]` /
  `billingAddress[postalCode]` "Missing required data".
- **400 `{"errors":{"cellPhone":"cell Phone must be a valid Phone Number"}}`** —
  `cellPhone` must be **10–16 chars**.

## Integration-specific gotchas (see helcim-js.md / payment-api.md)
- `"Card is not verified"` from the Payment API on a Helcim.js token = the token was made
  in **Test Mode** → Test Mode OFF (or dev test account).
- `"Missing Amount"` at Helcim.js tokenize = config Transaction Type is Purchase/Preauth,
  not **Card Verify**.
- Suspected-duplicate DECLINE = same cardNumber+name+amount within 5 min (retry later /
  vary amount) — `payment-api.md`.
