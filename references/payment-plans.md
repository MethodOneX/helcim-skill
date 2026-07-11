# Recurring API — payment plans

The `payment plan` is the **foundation** of recurring billing: it defines billing
behaviour (frequency, dates, fees, term, tax) that subscriptions inherit. Base
`/v2/payment-plans`. Recommended flow: **(1)** create plans → **(2)** create customers +
capture default card (HelcimPay.js `paymentType:verify`) → **(3)** create subscriptions.

## The `payment plan` object
```json
{ "id": 6395, "name": "Test Payment Plan", "description": "…", "type": "subscription",
  "status": "active", "currency": "CAD", "cardTerminalId": 54181,
  "setupAmount": 0, "recurringAmount": 75, "billingPeriod": "daily",
  "billingPeriodIncrements": 1, "dateBilling": "Sign-up", "termType": "forever",
  "freeTrialPeriod": 0, "taxType": "customer", "termLength": 1, "paymentMethod": "card",
  "addOnIds": [429,430,431,432] }
```
A plan **activates immediately on creation** — you control *when a subscriber is charged*
via the subscription's activation date, not the plan.

## Create is WRAPPED + returns wrapped
`POST /v2/payment-plans` body **must** be `{ "paymentPlans": [ {…} ] }` (create one or
more). Remember to unwrap the response the same way (the created plan's `id` is nested).

## Billing behaviour parameters

### `type` — when the first recurring charge lands
- **`subscription`** — bills on **sign-up**; each subscriber recurs from *their own*
  subscription date (e.g. every 30 days from signup). First recurring amount processes on
  the subscription's **activation date**. Requires `dateBilling:"Sign-up"`.
- **`cycle`** — bills on a **fixed calendar date** shared by all subscribers (e.g. the 1st
  of each month regardless of signup). First recurring amount processes on the plan's next
  billing date. Supports **proration** (below).

### Frequency — `billingPeriod` × `billingPeriodIncrements`
`billingPeriod` = `daily|weekly|monthly|yearly`; `billingPeriodIncrements` = every-N.
Examples: daily×7 = every 7 days; monthly×6 = every 6 months.

### `dateBilling` — which date (for cycle / fixed-date plans)
- Sign-up plans: **must be `"Sign-up"`** (Helcim derives the actual date from
  period/increments).
- weekly → weekday name (`"Monday"`). monthly → day-of-month (`15`). yearly → `MM-DD`
  (`"01-01"`). daily → inherently daily.

### Setup fees — `setupAmount` + `billSetupImmediately`
One-time fee. `billSetupImmediately`: `"immediate"` charges at subscription creation (even
if recurring doesn't bill on sign-up); `"first_billing"` folds it into the first bill.
Per-subscriber override: subscription's `setupAmount` + `useCustomSetupAmount`.

### Term — `termType`
- **`forever`** — bills until made inactive (no max). Subscriptions must be non-expiring.
- **`expires`** — bills a max number of cycles then goes inactive; subscription supplies
  **`maxCycles`** (e.g. 12 on a monthly plan = 12 months).
> A subscriber must match the plan's `termType` — can't put an expiring sub on a forever
> plan or vice-versa.

### Tax — `taxType` + `taxCalculation`
- `taxType`: **`no_tax`** (default), `customer` (needs customer country + province/state),
  `merchant`. `taxCalculation`: `province_only|country_only|country_province`. Rates come
  from your Helcim account tax settings; tax is computed **at processing time** (waiting
  payments won't show tax until processed).

### Proration — `isProrated` (cycle plans only)
`"yes"` prorates the **first** charge to the next billing date (partial recurringAmount +
partial add-on amounts). Notes: applies to *new* subs only (not updates); does **not**
auto-refund on mid-period cancel; excludes `setupAmount` + one-time add-ons.

## Add-ons on a plan
Link add-ons to a plan via `addOnIds:[…]` on create/patch — but linking to the plan does
**not** auto-apply them to subscribers; they must be added per-subscription (see
`subscriptions.md`).

## Endpoints
`POST /v2/payment-plans` (create, wrapped) · `GET /v2/payment-plans` (collection, query
params) · `GET /v2/payment-plans/{id}` (single, incl. add-ons) · `PATCH
/v2/payment-plans` (partial update) · `DELETE /v2/payment-plans/{id}` (**also deletes its
subscriptions** + unlinks from payment links).

## A proven flat-rate subscription config
- `type:'subscription'`, `dateBilling:'Sign-up'`, `termType:'forever'`,
  `paymentMethod:'card'`, `taxType:'no_tax'` — a valid combo for a simple card-billed
  recurring plan.
- **Intro pricing** (e.g. N cycles at a lower rate, then standard): Helcim plans have **no
  native multi-phase price** → create one plan at the *standard* amount, set each
  subscription's `recurringAmount` to the *intro* amount, then bump it to standard after
  cycle N via `PATCH /subscriptions` (the subscription amount is allowed to differ from
  the plan amount — see `subscriptions.md`).
