# Payment Hardware API (in-person POS)

Only needed for **in-person** payments — skip it for online/recurring integrations. This
API bridges your POS software ↔ Helcim card devices for in-person debit/credit. Card data
stays on the device. Base `https://api.helcim.com/v2/devices/{code}/…`, header
`api-token`.

## Devices, registration, pairing
Compatible: Smart Terminal GEN1/GEN2, Card Reader GEN3.
- **Register:** turn **API mode** ON in account settings → each device auto-registers on
  next login and shows a **unique 4-char device `code`** (e.g. `DY6L`). Register once;
  the code persists across power-off/sleep/reset unless manually reset. Unlimited devices.
- **Pair:** store each device `code` in your DB; send it with every request. Verify with a
  **Send a Ping Event** (device shows a message). Device codes are validated against your
  account — a code that doesn't exist or belongs to another business → error.
- **Modes** (toggle on-device): Standalone (default Helcim POS) ↔ Pairing/API. Not in
  Pairing mode → requests to it are declined. Settings (receipt printing, Fee Saver)
  persist across modes.

## Start a purchase
`POST /v2/devices/{code}/payment/purchase`, header `api-token`. Body:
- `currency` (match business core currency: CA=CAD, US=USD)
- `transactionAmount` (number, 2dp, e.g. `100.99`)
- `invoiceNumber` (optional — link/create invoice; omit → auto-created)
- `customerCode` (optional — link/create customer; omit → auto-created)
```javascript
fetch('https://api.helcim.com/v2/devices/DY6L/payment/purchase', {
  method:'POST',
  headers:{ accept:'application/json','content-type':'application/json','api-token':'…' },
  body: JSON.stringify({ currency:'CAD', transactionAmount:100.99 })
})
```
Device lights up → customer taps / chip+PIN.
**No queue:** a second request to a busy device is **discarded** — wait for the webhook
before re-sending.

## Start a debit refund (in-person)
`POST /v2/devices/{code}/payment/refund`. Body: `transactionAmount` (≤ original),
`originalTransactionId` (int). Customer must tap/insert their **original** card. Only for a
successful txn in a **closed** batch.
> **Credit-card refunds do NOT need the device** — use the standard Payment API
> `/payment/refund`. Only **Interac Debit** (Canada, `cardType:'DB'`) must refund
> in-person. Store `cardType` from the original sale to know which path applies.

## Responses (both purchase + refund)
`202 Accepted` = request well-formed + dispatched (**not** that the payment completed —
outcome comes via webhook). `403` = bad/insufficient `api-token`. `404 Device Not Found` =
bad/unregistered `code`. `409 Device Not Listening` = device off/asleep/logged-out.
`500` = server error. Txns appear in Payments with source **"Helcim Card Reader"**.

## Hardware webhooks
Same mechanism as the general webhooks (see `webhooks.md`). Events: **`cardTransaction`**
(any hardware txn, approved or declined) and **`terminalCancel`** (customer cancelled /
device disconnected). The `cardTransaction` body is just `{id, type}` → fetch full detail
via `GET /card-transactions/{id}`.

## Testing (dev test account)
Set test at the terminal; trigger responses by the amount's **cents ending** (a webhook
fires either way). Disable in-person **Fee Saver** while testing (it alters the amount).
Go to production by swapping the `api-token` to the production account's.
| ends in | response |
|---|---|
| `.00`–`.50` | APPROVAL |
| `.51` PICK UP CARD | `.52` INCORRECT PIN | `.53` AMOUNT ERROR | `.54` EXPIRED CARD |
| `.55` DECLINED/Do Not Honor | `.56` CALL AUTH CENTER | `.57` SERV NOT ALLOWED |
| `.58` AMT OVER SVC LMT | `.59` INVALID CARD | `.60` INVALID CAVV | `.61` INVALID TERM ID |
| `.62` NETWORK ERROR | `.63` PLEASE RETRY | `.64` REQ EXCEEDS BAL | `.65`–`.99` GENERIC DECLINE |

**Decline UX:** default to a generic "try another card"; surface a specific reason only
when the cardholder can fix it on the spot (e.g. re-enter PIN).
