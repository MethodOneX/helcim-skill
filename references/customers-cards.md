# Customer API — customers, cards, banks, PADs

Create/retrieve/update `customer` objects and their stored payment objects (`card`,
`bank`, `pad`). Base `https://api.helcim.com/v2`, header `api-token`. The `customer` +
its default `card` are the backbone of recurring billing — a subscription charges the
customer's **default card**.

## `customer` object
- **`customerCode`** — the reference used everywhere (Payment API, Subscriptions). Also
  `id` (numeric `customerId`, used by Invoice API + ACH).
- Required: **`contactName` and/or `businessName`**. Optional `cellPhone` (10–16 chars).
- `billingAddress` + `shippingAddress` sub-objects; a valid address needs
  `name`+`street1`+`postalCode`. **province/country**: optional, but if you send either
  (for US/CAN) the other becomes required — used for location-based tax.
- `cards: []` in the object is **not populated** by get-customer — fetch cards via the
  card endpoints below.

```json
{ "id": 24332090, "customerCode": "CST1049", "businessName": "Helcim",
  "contactName": "John Doe", "cellphone": "1234567899",
  "billingAddress": { "name":"John Doe","street1":"123 Test St","city":"Calgary",
    "province":"AB","country":"CAN","postalCode":"H0H0H0","email":"email@example.com" },
  "shippingAddress": { … }, "cards": [] }
```

### Creating a customer
Three ways: `POST /customers`; the `customerRequest` object in a HelcimPay.js initialize;
or **auto-created** by any payment with no linked customer. Min body = `contactName` or
`businessName`. Optional: `customerCode` (else auto-generated from your **Customer
Settings** prefix + number length, under All Tools → Settings), `cellPhone`,
`billingAddress`, `shippingAddress`.

### Linking
Link an existing customer to other objects by:
- Transactions (Payment API / HelcimPay.js) → **`customerCode`**.
- Transactions (ACH) → `customerId`. Invoices → `customerId`. **Subscriptions →
  `customerCode`.**

### Endpoints
`POST /customers` · `GET /customers/{id}` · `GET /customers` · `PATCH /customers/{id}`.

## `card` object (the card-on-file)
Created + stored on a customer whenever a card is processed (Payment API, HelcimPay.js,
Helcim.js, Payment Pages, Virtual Terminal). Non-sensitive only:
```json
{ "id": 21622095, "cardHolderName": "John Doe", "cardF6L4": "5454545454",
  "cardToken": "a63d4eb597114b06bb7a14", "cardExpiry": "0125",
  "dateCreated": "…", "dateUpdated": "…" }
```
- `cardToken` — use to process in the Payment API. `cardF6L4` = first-6+last-4.
- Tokenized cards are stored on the customer (existing or auto-created) **and** in the
  merchant **Card Vault** for later processing.

### Default card ← the one recurring billing uses
Each customer has **one** default card — the primary shown in Helcim tools and **the card
Recurring Payments / Recurring Invoices charge**. Set it either:
- at capture: HelcimPay.js initialize with **`setAsDefaultPaymentMethod:"1"`**, or
- after the fact: `POST /customers/{customerId}/cards/{cardId}/setDefault` (**Set customer
  card as default**).
> For a subscription flow: after Helcim.js verify attaches a card to a (new) customer, the
> **first** card is the default automatically. When a customer updates their card, set the
> new one default (or the subscription keeps billing the old card).

### Card endpoints
`GET /customers/{customerId}/cards/{cardId}` · `GET /customers/{customerId}/cards` ·
`DELETE …/cards/{cardId}` · **Set default** (above). (Exact paths per `/reference/*.md`.)

## `bank` object + PAD (ACH — only if you bill via bank)
If you bill subscriptions on **cards**, skip this. Captured for completeness:
- `bank` object holds `bankToken`, `accountType`, institution/transit (CA) or routing
  (US), `bankAccountNumberL4`, address, and **`verified`** (Helcim validated) +
  **`ready`** (customer approved via PAD) flags. Both must be truthy to process ACH.
- **Create:** `POST /customers/{id}/bank-accounts` needs the customer to have a valid
  **billingAddress.email** — Helcim emails a bank-authorization (PAD) request. CA needs
  `bankAccountNumber`+`bankFinancialNumber`+`bankTransitNumber`; US needs
  `bankAccountNumber`+`bankRouting`. Values must match the bank exactly.
- **Request from customer:** **Request bank account information** endpoint emails the
  customer to enter banking + approve a PAD (no `id` returned → poll **Get customer bank
  accounts**).
- New bank accounts are **not** default automatically → **Set customer bank account as
  default**.
- **`pad`** object = the pre-authorized-debit agreement on a `bank`. ACH won't settle
  without an **accepted + active** PAD (`accepted:1` && `status:1`). `status:2` =
  inactive (never accepted, or revoked). Endpoints: Get PADs, Get PAD by id, Update PAD.
  Created via Create-bank-account email, Request-bank-info email, or HelcimPay.js
  `paymentType:"verify"` + `paymentMethod:"ach"`.
