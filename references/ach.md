# ACH Payment API (bank payments)

Online bank (ACH) debits — the cheaper rail at scale (lower per-txn cost than cards), worth
considering for higher-value recurring customers. Requires a **linked/approved merchant
deposit account** (prod AND dev-test) or `/payment/ach/withdraw` errors. Bank/PAD capture
is in `customers-cards.md`.

## Prerequisites + flow (new customer)
ACH needs an existing `customer` + `bank` + an **accepted PAD** to bill against — the
withdraw endpoint will NOT create them.
1. Create customer. 2. Create bank account *or* Request bank info (emails PAD auth).
3. Set bank account as default. 4. Process ACH withdraw.
Returning customer with an existing default bank → skip to step 4. (HelcimPay.js
`paymentType:verify` + `paymentMethod:ach` creates customer + bank + PAD in one.)

## Currency = `currencyId` int (not the 3-letter code)
**`1` = CAD, `2` = USD.** No cross-border ACH — customer must reside in your country;
mismatch → `"Invalid payload: bank account country is invalid"`.

## Response ≠ outcome
A withdraw response only means the ACH txn was **created**; the real outcome finalizes in
settlement and changes status over time. Store the returned `id`, poll **Get ACH
transaction** later. Track two status fields:

**`statusAuth`** (authorization):
| val | meaning |
|---|---|
| 1 | Approved |
| 2 | Declined |
| 4 | Cancelled (voided/cancelled pending) |
| 5 | Pending (awaiting customer PAD authorization) |

**`statusClearing`** (settlement): `0` = settling · `1` = settled+approved · `4` =
settled+declined.

## Refund vs Void vs Cancel (pick by status)
A txn with `statusAuth` 2 or 4 can't be refunded/voided/cancelled.
- **Refund** (`statusBatch=2` closed + `statusAuth=1`): `/payment/ach/refund` — new refund
  txn, settles back to the customer; ≤ original amount. Fees apply.
- **Void** (`statusBatch=1` open + `statusAuth=1`): `/payment/ach/void` — stops settlement,
  no fee. Prefer this.
- **Cancel** (`statusBatch=1` open + `statusAuth=5` pending): `/payment/ach/cancel` — stops
  a pending txn, no fee.

## ACH batches
Every successful ACH txn joins an ACH batch (`batchId`, `statusBatch` 1=open/2=closed,
`dateClosed`). Batches auto-close **daily at 5PM local**. `GET` all ACH batches returns
`{ batches:[{ batchId, statusBatch, amountWithdrawals, countWithdrawals, amountDeposits,
amountReversed, amountRefunded, dateOpened, dateClosed }] }`. **Settle an ACH batch** early
with the `batchId` + an `idempotency-key`.

## Endpoints
`/payment/ach/withdraw` · `/refund` · `/void` · `/cancel` · Get one / Get many ACH txns ·
Get many ACH batches · Settle ACH batch. (ACH `transaction` object shape differs from the
card one — has `statusAuth`/`statusClearing`/`bankAccountId` etc.)
