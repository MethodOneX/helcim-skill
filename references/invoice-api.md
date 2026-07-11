# Invoice API

Create and manage itemized `invoice` objects, then charge them via HelcimPay.js (link by
`invoiceNumber`) or the Payment API (Purchase/Preauth/Verify). Base
`https://api.helcim.com/v2`, header `api-token`.

An invoice is a richer record than a bare transaction receipt (line items, tax, billing/
shipping, discounts) and is also the vehicle for **L2/L3 optimized-payment data** (see
`payment-api.md`).

## The `invoice` object
Stores:
- **`invoiceId`, `invoiceNumber`, `token`** — retrieve/update the invoice, or link it to a
  payment (HelcimPay.js or Payment API) by `invoiceNumber`. `token` renders the online
  invoice view.
- `amount` due, plus `tipAmount`, `depositAmount`.
- `status`, `type`, and `customerId` (if linked to a customer).
- **`lineItems[]`** — itemized products/services (`sku`, `description`, `quantity`,
  `price`, `total`).
- `tax` object, discounts, custom order fields, billing/shipping address, pickup details.

Example object (trimmed): `invoiceId`, `invoiceNumber`, `token`, `status`, `type`,
`amount`, `currency`, `customerId`, `tipAmount`, `depositAmount`, `convenienceFee`,
`orderFields[]`, `billingAddress{}`, `shipping{amount,details,address{}}`, `pickup{}`,
`tax{amount,details}`, `discounts{amount,details}`, `lineItems[{sku,description,quantity,
price,total,taxAmount,discountAmount}]`, date fields (`dateCreated/Updated/Paid/Issued`).

### Status rules
- Default on create = **DUE** (unless you pass another). Valid create statuses: DUE,
  SHIPPED, COMPLETED, CANCELLED.
- **PAID is not settable directly** — Helcim flips status to PAID only when the full
  `amount` is paid via Payment API / HelcimPay.js.
- Partially paid, or after any refund → status stays **DUE**. Refunded with no intent to
  re-charge → set **CANCELLED** via update.
- The UI may show **OVERDUE**, but that's a display-only label; the real `status` is still
  DUE.

### lineItems rules
- **`sku` is required** per item or the item won't appear on the created invoice.
- **Max 20** line items per array.
- Items are independent of the Helcim Products & Services catalog — inventory is yours to
  manage.

### `amount` is auto-calculated
`amount` = Σ `lineItems[].total` + `shipping.amount` + `tax.amount` + `tipAmount` −
`discounts.amount`. Don't set it yourself.

## Paying an invoice
- **Payment API:** the invoice **must** be linked to an existing customer at creation, and
  the `cardToken` used must belong to that customer.
- **HelcimPay.js:** customer can pay with a stored card or a new card (tokenized + stored).
  If no customer is linked, a `customer` is auto-created on success and the card (name,
  AVS, token) is stored against it.
- ⚠️ The Invoice API does **not** return associated transactions. To get payment/txn
  detail for an invoice, call `GET /card-transactions?invoiceNumber=…`.

### Linking a customer
Pass `customerId`. Note: linking a customer does **not** auto-copy their billing/shipping
onto the invoice — read those off the `customer` object and pass them explicitly if you
want them shown.

### Retrieving
- `GET /invoices` → up to 100 basic objects by query params (no params = 100 most recent).
- `GET /invoices/{invoiceId}` → one detailed object. `invoiceId` comes from the create
  response.
- Payment responses return `invoiceNumber` (not `invoiceId`) → query `GET
  /invoices?invoiceNumber=…` to get the basic object / resolve the `invoiceId`.

## Online invoice view
Every invoice's `token` renders a hosted online view. If the invoice is **due**, the
customer can pay it there via HelcimPay.js; if **paid**, it's a downloadable receipt.
- URL pattern: **`https://<your-dba>.myhelcim.com/order/?token=<invoice.token>`** (your
  subdomain = business DBA + `.myhelcim.com`; confirm via any invoice → Actions → View
  Online).
- `token` comes back from create/get invoice endpoints.
- **No "Pay Now" emails via API** — email sending is UI-only. To email a pay link,
  integrate your own email provider and send the online-view URL.

## Two ways to create the invoice for a payment
1. **Pre-create** via `POST /invoices`, then reference its `invoiceNumber` in the payment.
2. **Inline** — pass an `invoice` object directly in a Purchase/Preauth/Verify (or
   HelcimPay.js `invoiceRequest`) body and Helcim creates it during processing. This is
   the L2/L3 path.

If you link both a customer and an invoice to a payment, they must already be associated.
Omit them and Helcim auto-creates + returns `customerCode` + `invoiceNumber`.

## Endpoints
- `POST /invoices` — create.
- `GET /invoices/{id}` — retrieve one.
- `GET /invoices` — retrieve many.
- `PATCH /invoices/{id}` (update an existing invoice).

> Per-endpoint request/response field schemas fill in as the `/reference/*.md` pages are
> pasted. Read the `.md` ref before writing a body.

## When to use it
Not on the subscription critical path — recurring billing runs off payment plans +
subscriptions, not per-invoice. Reach for the Invoice API for **one-off** charges (setup
fees, add-ons, professional services) that need a real itemized invoice, and to attach
L2/L3 line-item data for lower interchange on business-card payments.
