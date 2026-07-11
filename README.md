# Helcim integration skill

A battle-tested reference for integrating [Helcim](https://www.helcim.com/) payments —
packaged as a [Claude Code](https://claude.com/claude-code) **skill**, but just as useful
as a plain set of Markdown docs you read yourself.

It covers the Helcim **v2 API** (customers, cards, payments, invoices, payment plans,
subscriptions, ACH, webhooks) and both browser SDKs (**HelcimPay.js** modal and
**Helcim.js** inline fields) — with a focus on the **gotchas the official docs don't warn
you about**: the ones that cost hours the first time you hit them.

## Why this exists

Helcim's official docs are thorough but (a) JS-rendered, so they're awkward to fetch/grep,
and (b) organized as API reference, not as "here's the working end-to-end flow and the
traps." This distills a real production recurring-billing integration into task-oriented
notes: what actually works, in what order, and where the sharp edges are.

A few examples of what's in here that you won't find spelled out in one place upstream:

- **Helcim.js `form.submit()` navigates your SPA** and wipes React state —
  `e.preventDefault()` doesn't stop it. (Fix inside.)
- A **Card Verify config auto-creates the customer** and returns a `customerCode` — so you
  can skip the whole preauth/reverse/`ipAddress`/`billingAddress` dance for card-on-file.
- **Test-Mode tokens are rejected by the production Payment API** (`"Card is not
  verified"`) — how to actually test the full flow.
- Payment plans have **no native multi-phase pricing** — how to model "intro then
  standard" correctly.
- **Two separate duplicate guards** (idempotency key *and* a card+name+amount check within
  5 minutes) that will both decline you if you don't know about them.
- **Webhook URLs can't contain the word "helcim"**, must be `https`, and events redeliver
  for ~10 hours — so your handler must verify the HMAC signature and be idempotent.

## What's inside

| File | Covers |
|---|---|
| [`SKILL.md`](SKILL.md) | Entry point: capture-method comparison, the recurring path, top gotchas, doc-reading tips |
| [`references/helcim-js.md`](references/helcim-js.md) | Helcim.js **inline** fields: config, form ids, request/response, testing, errors |
| [`references/helcimpay-js.md`](references/helcimpay-js.md) | HelcimPay.js **modal**: initialize, render, validate-hash, customer/invoice requests, Fee Saver |
| [`references/payment-api.md`](references/payment-api.md) | Payments, batches, terminals, `cardData`, idempotency + suspected-duplicate, L2/L3 |
| [`references/customers-cards.md`](references/customers-cards.md) | Customer object, card-on-file, **default card = what subscriptions bill**, bank/PAD |
| [`references/payment-plans.md`](references/payment-plans.md) | Plan object, `subscription` vs `cycle`, frequency, `dateBilling`, fees, term, tax, proration |
| [`references/subscriptions.md`](references/subscriptions.md) | Subscribe flow, payment statuses, add-ons, dunning procedure, Recurring API error codes |
| [`references/invoice-api.md`](references/invoice-api.md) | Invoice object, status rules, line items, online-view URL |
| [`references/webhooks.md`](references/webhooks.md) | Event types, HMAC-SHA256 verification, retry schedule |
| [`references/ach.md`](references/ach.md) | ACH bank rail: withdraw/void/cancel by status, `currencyId`, batches |
| [`references/errors.md`](references/errors.md) | General error shapes + the specific messages you're likely to hit |
| [`references/payment-hardware.md`](references/payment-hardware.md) | In-person POS device API (register/pair/purchase/refund/webhooks) |

## Using it as a Claude Code skill

Clone into your Claude Code skills directory:

```bash
git clone https://github.com/MethodOneX/helcim-skill.git ~/.claude/skills/helcim
```

Claude Code auto-discovers it. Then just work on a Helcim integration and ask — the skill
activates on Helcim checkout, card-on-file, recurring subscriptions, tokenization, or
"why is Helcim returning 400/404". You can also invoke it explicitly with `/helcim`.

(Not using Claude Code? Ignore the frontmatter and read the Markdown — it stands on its
own.)

## A note on reading Helcim's docs

The HTML pages at `devdocs.helcim.com` are JavaScript-rendered, so fetchers get half-empty
content. **Append `.md`** for clean Markdown, e.g.
`https://devdocs.helcim.com/reference/preauth.md`. The index is at
`devdocs.helcim.com/llms.txt`. Always confirm a request body against the official `.md`
reference before shipping — Helcim ships changes, and these notes are a snapshot.

## Contributing

Found a fresh gotcha, or something Helcim changed? PRs and issues welcome. Keep entries
task-oriented and cite the failure mode ("X returns 400 when Y") so the next person can
grep for their error.

## Disclaimer

Community reference, **not affiliated with or endorsed by Helcim**. No warranty — always
verify against the [official documentation](https://devdocs.helcim.com/) before relying on
anything here. Nothing in this repo is a secret or credential; never commit API tokens.

## License

[MIT](LICENSE).
