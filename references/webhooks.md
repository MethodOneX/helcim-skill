# Webhooks

Real-time POST notifications when a payment is processed through **any** Helcim tool
(online Payment API, HelcimPay.js, hardware). For recurring billing this is the signal that
drives **dunning** — a `cardTransaction` webhook on a failed recurring charge is what
triggers "fix card → call Process-payment procedure" (see `subscriptions.md`).

## Configuring
All Tools → Integrations → Webhooks → toggle ON → set **Deliver URL** → pick events →
Save. **URL requirements:** must be **`https`** and must **not contain the word "helcim"**.
The **`verifierToken`** (for signature checks) lives in this same settings section.

## Events
POST to your URL with a minimal body — `{ id, type }` (or a `data` object for cancels).
Known `type`s:
- **`cardTransaction`** — any card transaction happened (approved OR declined), incl.
  hardware. Body `{ "id":"25764674", "type":"cardTransaction" }`.
- **`terminalCancel`** — in-person payment cancelled on the device. Body carries `data`
  `{ cancelledAt, currency, customerCode, deviceCode, invoiceNumber, transactionAmount }`.

The body does **not** include amount/card detail — take the `id` and call **`GET
/card-transactions/{id}`** to pull the full record (amount, cardType, status, etc.).

## Verifying the signature (do this before trusting any event)
Every event is signed **HMAC-SHA256**. Headers: `webhook-id`, `webhook-timestamp`,
`webhook-signature` (space-delimited list of `v1,<sig>` entries — usually one, possibly
several across key versions).
1. `signedContent = "${webhook-id}.${webhook-timestamp}.${rawBody}"`
2. key = **base64-decode** your `verifierToken`.
3. `sig = HMAC_SHA256(key, signedContent)` → base64.
4. It must equal one of the signatures in `webhook-signature`; else **drop the event**.
```node
const crypto = require('crypto');
const signedContent = `${id}.${timestamp}.${rawBody}`;
const key = Buffer.from(verifierToken, 'base64');
const sig = crypto.createHmac('sha256', key).update(signedContent).digest('base64');
// compare sig against each "vN,<sig>" in the webhook-signature header
```
Verify against the **raw** body bytes (not a re-serialized JSON) or the HMAC won't match.

## Retry schedule (idempotency on your side)
If you don't return a `2xx`, Helcim retries: immediately, +5s, +5m, +30m, +2h, +5h, +10h,
+10h again (up to ~10h total). So the **same event can arrive multiple times** — make your
handler idempotent (dedupe on `webhook-id` / transaction `id`). Ack fast (`200`), process
async.
