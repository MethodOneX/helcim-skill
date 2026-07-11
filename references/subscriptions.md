# Recurring API — subscriptions, add-ons, procedures, errors

A `subscription` = one customer's enrolment in a payment plan. A customer can hold
multiple subscriptions (even to the same plan). Base `/v2/subscriptions`. **Always charges
the customer's DEFAULT card or bank** (per `paymentMethod`) — so capture + default a card
first (HelcimPay.js `paymentType:verify`, or Helcim.js verify → `customerCode`).

## Create is WRAPPED + needs idempotency-key
`POST /v2/subscriptions`, header `idempotency-key`, body `{ "subscriptions": [ {…} ] }`.
Per-sub fields: `customerCode`, `paymentPlanId`, `dateActivated`
(YYYY-MM-DD), `recurringAmount` (float), **`paymentMethod`** (`card`|`bank`). Optional:
`useCustomSetupAmount`+`setupAmount`, `withFreeTrialPeriod`, **`maxCycles`** (required if
the plan `termType:'expires'`), add-ons array.
> Prose calls it `activationDate`, but the object field is **`dateActivated`** — use that.

## The `subscription` object
```json
{ "id": 19980, "dateActivated": "2024-10-07", "dateBilling": "2024-10-08",
  "status": "active", "paymentPlanId": 6395, "customerCode": "CST1044",
  "timesBilled": 1, "recurringAmount": 75, "freeTrialPeriod": 0,
  "hasFailedPayments": "no",
  "payments": [ { "id":90116,"amount":75,"taxAmount":5,"status":"approved",
      "dateDue":"2024-10-07 00:00:00","dateProcessed":"2024-10-07 14:27:03",
      "paymentNumber":1,"numberOfRetries":0 }, … ],
  "subscriptionAddOns": [ { "addOnId":429,"amount":25,"frequency":"one_time","quantity":1,
      "isActive":0,"firstProcessedPaymentNumber":1,"lastProcessedPaymentNumber":1 } ] }
```
- **`recurringAmount` can differ from the plan's** — this is what makes intro pricing work
  (e.g. a lower intro amount on a standard-priced plan). Bump it later via `PATCH
  /subscriptions`.
- `timesBilled`, `dateBilling` (next charge), `hasFailedPayments` (`"no"`/`>0`), `status`.
- Retrieving payments needs `GET /subscriptions/{id}?includeSubObjects=true` (a.k.a.
  `subObjects`) — the collection endpoint returns the shallow object without `payments`.

## Payments sub-object + how charges are scheduled
Each processed/queued charge is a `payment` with a **`status`**:
| status | meaning | action |
|---|---|---|
| `approved` | processed OK | — |
| `declined` | **soft** fail (e.g. NSF) | retry via **Process-payment** procedure; if persistent, get new card |
| `failed` | **hard** fail (bad/expired card, invalid data) | fix billing info, THEN retry via procedure |
| `waiting` | queued future charge (`dateProcessed` = `0000-…`) | — |

On subscribe, Helcim **bills immediately** when: setup fee is `billSetupImmediately:immediate`,
OR plan `type:subscription` and `dateActivated` = today. Otherwise it **queues waiting**.
Waiting-payment count: **`maxCycles` set → creates ALL future payments** up front;
**no maxCycles (forever) → creates only the NEXT one**.

A processed charge spawns a **separate `transaction` object** (independent of the
`payment` sub-object). To reconcile a sub payment ↔ transaction: `GET
/card-transactions?customerCode=…&dateFrom=…&dateTo=…` and match amount/date (ACH: no
query params, filter client-side).

## Changing the card a subscription bills
It always follows the customer's **default** card/bank. To switch: set a new default via
`POST …/cards/{id}/setDefault` (see `customers-cards.md`) or re-capture with HelcimPay.js
`verify` + `setAsDefaultPaymentMethod:'1'`. There is no per-subscription card pointer.

## Add-ons
Optional extra charges (`one_time` or `recurring`) available on a plan then applied to a
sub. Object: `{ id, name, amount, frequency, isQuantityEditable }`.
- Must be linked to the **plan** (`addOnIds:[…]`) BEFORE it can be applied to a sub —
  linking to the plan does **not** auto-apply to existing subscribers.
- Apply to a sub at create, or via **Link add-ons to a subscription**; pass `addOnId`
  (+ optional `quantity` if `isQuantityEditable`).
- **One of each `addOnId` per subscription** (use quantity for more). A `one_time` add-on
  bills once on the next billing date then auto-removes from the sub (re-appliable);
  `recurring` bills every cycle.
- Remove/stop: **Delete linked subscription add-on(s)** (removes the sub-object, not the
  `add-on` object). Unlinking from the plan doesn't stop already-applied subscribers.

## Procedure: Process a subscription payment (native dunning retry)
Retries a **`declined` or `failed`** payment (an `approved`/`waiting` payment will
decline if attempted). Flow: find subs where `hasFailedPayments>0` (collection) → `GET
/subscriptions/{id}?includeSubObjects=true` for the `paymentNumber` → call the procedure
with `subscriptionId` + `paymentNumber` (one request per payment) after fixing the cause.
- **Mark payment paid** (`PATCH …/subscription-payment`) — flip a declined payment to
  approved when collected **outside** Helcim (cash/cheque); NOT for re-charging a card.
> Helcim does **not** auto-retry on a dunning schedule — you orchestrate retries yourself
> (webhook on failure → fix/notify → call this procedure). This is the involuntary-churn
> lever to build.

## Subscriber endpoints
`POST /subscriptions` (create, wrapped, idempotency-key) · `GET /subscriptions`
(collection, query) · `GET /subscriptions/{id}?includeSubObjects=true` (single + payments/
add-ons) · `PATCH /subscriptions` (partial update — e.g. bump `recurringAmount`) · `DELETE
/subscriptions/{id}`. Add-ons: Link / Patch-quantity / Delete-one / Delete-all. Plus
Mark-payment-paid and the Process-payment procedure.

## Recurring API error format (applies to plans + subs + add-ons)
JSON `{ timestamp (UTC), status:"error", errors:{ ERR_CODE:[{code,message,source,data}] } }`.
`source` = the offending field, `data` = the bad value / why.
| HTTP | code | cause |
|---|---|---|
| 400 | `ERR_VALIDATION_FAILED` | invalid/missing body param (`source` names it) |
| 400 | `ERR_INVALID_REQUEST` | malformed / wrong data type |
| 401 | `ERR_UNAUTHENTICATED` | missing/invalid `api-token` |
| 403 | `ERR_UNAUTHORIZED` | token lacks permission for this resource |
| 409 | (idempotency) | `idempotency-key` reused on a prior request → GET the object to see the outcome |
| 500 | `ERR_INTERNAL` | Helcim server error → contact Tier 2 with full payloads |
