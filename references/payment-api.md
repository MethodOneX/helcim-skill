# Payment API

Process online card (and ACH) payments through your own site/app. Base
`https://api.helcim.com/v2`, auth header `api-token`, **`idempotency-key` required on
every Payment-API write**. Payment types: **Purchase, Preauth, Capture, Verify, Refund,
Reverse** (+ deprecated ACH Withdraw — use the ACH Payment API instead).

Every successful payment creates a **`transaction`** object. If no `customerCode` /
`invoiceNumber` was supplied, Helcim **creates and returns new ones** from your default
customer/invoice settings — this is what auto-provisions the customer you later subscribe
(see `helcim-js.md` → card-on-file flow).

## Payment types

| Type | Endpoint | What it does |
|---|---|---|
| **Purchase** | `POST /payment/purchase` | Immediate one-time charge (auth + capture). |
| **Preauth** | `POST /payment/preauth` | Hold funds; **must Capture within 7 days or it expires.** |
| **Capture** | `POST /payment/capture` | Capture a preauth, partial or full amount. |
| **Verify** | `POST /payment/verify` | $0 card verification. **Only for merchants approved to process full card numbers.** |
| **Refund** | `POST /payment/refund` | Partial/full refund of a purchase/capture **in a CLOSED batch**. Fees apply. |
| **Reverse** | `POST /payment/reverse` | **Full** void of a purchase/capture **in an OPEN batch**. No fees. |

### Refund vs Reverse (money-back paths)
- **Reverse** — batch still **open** (pre-settlement). Full amount only. No processing
  fee. Falls off the customer's statement in a few business days. **Prefer this** — Helcim
  explicitly encourages reversing over refunding to avoid fees.
- **Refund** — batch **closed** (settlement started/done). Partial or full. Fees still
  apply (settlement already actioned).
- Need a *partial* reverse? Reverse the full amount then re-charge the correct amount from
  the stored card; or settle the batch and refund instead.

## The `transaction` object
Stores: `transactionId` + `cardBatchId`; `type`,`amount`,`status`,`currency`; card type,
first-6/last-4 of PAN, `cardHolderName`, and the card's **`cardToken`**; `customerCode` +
`invoiceNumber` + processing user; `approvalCode`, `avsResponse`, `cvvResponse`.

```json
{ "transactionId": 30537777, "dateCreated": "2024-12-05 04:35:29", "cardBatchId": 4209764,
  "status": "APPROVED", "user": "Helcim System", "type": "purchase", "amount": 52.5,
  "currency": "CAD", "avsResponse": "X", "cvvResponse": "", "cardType": "MC",
  "approvalCode": "T5E8ST", "cardToken": "", "cardNumber": "3852003237",
  "cardHolderName": "John Smith", "customerCode": "CST1000", "invoiceNumber": "INV1788",
  "warning": "" }
```

**Status:** `APPROVED` (charged; settles when the batch closes) or `DECLINED` (transaction
object carries an `errors` attribute with the issuing-bank reason).

## `cardData` (Purchase / Preauth / Verify request body)
- **Purchase & Preauth** `cardData` = EITHER `{cardToken}` OR
  `{cardNumber, cardExpiry(MMYY), cardCVV}` (+ `cardHolderName`).
- **Verify** `cardData` = raw card only (`cardNumber`/`cardExpiry`/`cardCVV`) — **no token**.
- ❗ **Full card numbers are restricted by default.** The Payment API errors on raw
  card/expiry/CVV unless your account is specifically approved. Reduce PCI scope by
  processing with **`cardToken`s** minted via HelcimPay.js / Helcim.js — this is the
  default path and needs no approval.
- **Token-with-customerCode gotcha:** a `cardToken` sent WITH a `customerCode` must
  already be owned by that customer. A fresh Helcim.js token is unowned → send NO
  `customerCode`; Helcim ties the card to a (new) customer and returns `customerCode` +
  `transactionId`. (Or better: use the Helcim.js verify `customerCode` return and skip
  the Payment-API detour entirely.)

## Linking customers & invoices
Pass `customerCode` / `invoiceNumber` to link to existing objects (if both, they must
already be associated with each other). Omit them and Helcim creates + returns new ones.
Purchase/Preauth/Verify also accept an inline `invoice` object to create the associated
invoice with the payment (instead of pre-creating via the Invoice API).

## Idempotency (required)
Header `idempotency-key`, **25–36 chars**, alphanumeric plus hyphens/underscores. Node:
`crypto.randomUUID()`. Behaviour:
- Key **not seen** → request processes normally.
- Key **seen + identical payload** → returns the **first** response (no second charge).
- Key **seen + different payload** → **HTTP 409** + error object.
- Key **new but payload identical** to one from the last 5 min → triggers the **Suspected
  Duplicate** check.
- Keys **expire after 5 minutes** — your retry window; generation/tracking is your
  responsibility.
> A 25-char alphanumeric key is valid — 25 is the floor; `crypto.randomUUID()` (36) works too.

### Suspected-duplicate check (separate from idempotency)
A **secondary** guard that fires **even with a different idempotency key**. Helcim
auto-**DECLINES** any transaction whose `cardNumber` + `cardHolderName` + `amount` match a
prior transaction **within the last 5 minutes**. The response is a real `transaction`
object with `status:"DECLINED"`, `cardBatchId:0`, and
`errors: "Transaction Declined: DECLINED - Suspected duplicate transaction in the last 5
minutes."` — so vary the amount (or wait 5 min) when legitimately re-charging the same
card/name, and treat this decline as retryable-later, not a hard failure.

## Card batches
A `card batch` is created automatically by the first successful payment when none is open;
holds ≥1 transactions; on **close** it settles and deposits to your bank.
- Auto-closes at **5 PM local time** (unless auto-settlement is disabled on the terminal).
- If auto-settlement is **disabled**: settle manually (Payments UI or `POST
  /card-batches/{id}`), else it closes after **24 h** open.
- Once settling begins, payments in it can no longer be **voided/reversed** (only
  refunded).
- Object: `id`(=`cardBatchId`), `dateCreated/Updated/Closed`, `closed`(bool),
  `terminalId`, `batchNumber`, plus (with `?collect-stats`) `netSales`, `totalSales`,
  `totalRefunds`, `totalReversed`, `countTotal/Approved/Declined`.
- Endpoints: `GET /card-batches`, `GET /card-batches/{id}` (both take `collect-stats`),
  `POST /card-batches/{id}` (settle).

## Card terminals
The terminal bridges Helcim ↔ card networks/issuing banks; **every** transaction uses one.
Holds processor network, currency, auto-settlement config.
- Object: `id`(=`terminalId`), `nickname`, `currency`, `status`(ACTIVE/inactive),
  `address{}`.
- **Test vs live is a terminal-level property** — a *developer test account* has a demo
  terminal whose tokens the production Payment API accepts; a live account's Test-Mode
  tokens do NOT (see `helcim-js.md` testing).
- Currency is chosen by the `currency` value you send; Helcim routes to the matching
  terminal. Only pass `terminalId` if you have **>1 terminal of the same currency**.
- CA merchants can have CAD and/or USD terminals; US merchants USD only.
- Endpoint: `GET /card-terminals` (find `terminalId`s; also in the Helcim UI under All
  Tools → Payments → Terminals).

## Endpoint request/response schemas (per-endpoint)
> Filled as the individual `/reference/<name>.md` pages are pasted. Until then read the
> `.md` ref before writing a body — don't guess field names.

### `POST /payment/preauth` · `/payment/purchase`
Headers: `api-token`, `idempotency-key`. Body: `amount`, `currency`, `ipAddress`,
`cardData` (token or raw, above), `billingAddress {name, street1, postalCode[, province]}`
(province required if country CAN/USA). Optional `customerCode`, `invoiceNumber`,
`terminalId`, inline `invoice`.

### `POST /payment/reverse`
Body `{ cardTransactionId }` — the **v2** `transactionId` (not a Helcim.js legacy id).
Releases the hold; card stays saved on the customer. Best-effort in the $1-verify flow.

### `POST /payment/verify`
Raw card only — no `cardToken`; needs full-card-number approval. For token-based
card-on-file use purchase/preauth, or (best) the Helcim.js `customerCode` return.

## Level 2 / Level 3 optimized payments (lower interchange on B2B/B2G cards)
Passing extra tax + line-item data on **business/purchasing/government** cards qualifies
the transaction for **lower interchange rates**. Helcim auto-detects eligible cards and
submits the data; its fee is a **% of the savings** (shown on your monthly statement).
Worth wiring up if your customers pay on corporate/business cards.
- **L2** = standard data + sales-tax amount, customer code, merchant tax ID + postal code.
- **L3** = L2 + per-line-item sku/description/quantity/unit-price + freight/shipping.
- Helcim fills merchant tax ID + postal code from registration, and auto-creates
  invoice/customer if you omit them. **You** supply the `invoice` object with `tax` +
  `lineItems`.
- Supported on **Purchase & Capture** (Payment API), the **Invoice API**, and
  **HelcimPay.js** (`invoiceRequest`).

Payment-API request shape for L2/L3:
```json
{ "amount": 100, "currency": "CAD", "ipAddress": "192.168.1.1",
  "invoice": {
    "tax": { "amount": 5, "details": "GST 5%" },
    "lineItems": [ { "sku": "ITM1434", "description": "Red Hat", "quantity": 1, "price": 95 } ]
  } }
```
(HelcimPay.js uses `invoiceRequest` with the same `tax`+`lineItems`; each line item there
also takes `total`.)
