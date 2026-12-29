# Design update — Phase 2

> **The task:** send this update to the client contact, get a written approval
> by day 3, and log the approval with its date, the client's name and a link to
> the approved files.
>
> **Status on 29 December 2026: the update is written and it has not been sent.
> There is no approval, so the approval record below is empty on purpose.** The
> client contact named in the BRD is *Nikhil Jain, through the Team Workspace* —
> a channel this machine cannot reach, and the only addresses in the repository
> are the `@kashvi.example` placeholders in `prisma/seed.ts`, which go nowhere.
> Sending it, and the reply, are the two steps that need someone with that
> workspace open.

## 1. What this updates

The design of Release 1.0 is in three pages already in the repository, and they
stay in force: [`data-model.md`](data-model.md), [`api.md`](api.md) and
[`data-loading.md`](data-loading.md), with `prisma/schema.prisma` as the model of
record. Phase 2 adds the five owner areas of
[`owner-areas.md`](owner-areas.md) — orders, reservations, allocation rules,
fulfilment, alerts and emails — and this page is what changes in the design to
carry them.

The BRD asks for exactly this: *"It is not a design document. How the
requirements are met is for the project team to propose in its own design
document"*, with measurable targets agreed with the client contact (section 10).
Section 4 below is that agreement, in a form that can be ticked.

## 2. What does not change

- **The ledger stays frozen.** Every Phase 2 change is an additive migration.
  Nothing re-shapes `stock_movement`, and `stock_now()` keeps meaning physical
  stock — the sum of movements, holds not subtracted. Four modules pass through
  the ledger and 27 of its checks are the only reason the stock figures are
  trusted.
- **`available` already exists.** `server/services/ledger.ts` computes
  `onHand - held` per SKU and site, and `GET /api/v1/stock` already returns
  `onHand`, `held` and `available`. Reservations have their read side; what they
  lack is a way to create one.
- **Company isolation is unchanged.** Every new table carries `company_id` and
  every new route answers `404` across companies, as annexure A.2 requires and
  `company:check` proves on 25 checks.

## 3. The change, area by area

### Orders

Two gaps the client has already been asked about, both small:

| Change | Shape | Open question |
| ------ | ----- | ------------- |
| Cost price per order line | `cost_price` on `purchase_order_line`, nullable, so existing orders stay valid | Q12 — accounts may want purchase value |
| Short-closing an order the supplier will never complete | `SHORT_CLOSED` added to `PurchaseOrderStatus`, plus `POST /purchase-orders/{id}/short-close` with a reason, written as a document event and not as a stock movement | Q13 — who may do it |

### Reservations

`Hold` is already modelled with customer, site, quantity, expiry, and a status of
`ACTIVE`, `COLLECTED`, `RELEASED` or `CANCELLED`. Phase 2 gives it routes and an
expiry, and enforces acceptance point 2.

- `POST /reservations`, `POST /reservations/{id}/extend`,
  `POST /reservations/{id}/collect`, `POST /reservations/{id}/release`,
  `GET /reservations`.
- **Collecting is the only one that writes to the ledger** — a `SALE` movement
  at the site. Placing, extending and releasing change the hold, not the stock,
  which is why `onHand` is unaffected and `available` moves instead.
- **Expiry is a sweep, not a trigger.** A BullMQ repeatable job releases holds
  past `expires_at`; the queue and Redis are already in the stack and already
  carry the stock load, so nothing new is deployed for it.
- **Acceptance point 2 is enforced where stock leaves**, not in the reservation
  routes: a transfer out and a count both check `available`, so a held piece
  cannot be moved or counted as sellable by any route. That check belongs in the
  movement service, which is the single point of passage.

### Allocation rules

New, with nothing behind it today — no model, and no requirement number in
BRD v1.0, so its scope is the team's reading until the Release 2.0 Requirements
is in hand (Q32, Q37).

The proposal keeps it **data, not code**: a rule table read when a reservation or
an order cannot be met where it was asked for.

| Column | Why |
| ------ | --- |
| `company_id`, `is_active` | isolation, and switching a rule off without deleting it (rule 10: nothing is deleted) |
| scope: `site_id?`, `category_id?` | a rule for one store, or for ethnic wear everywhere |
| `source_site_id`, `priority` | the order sites are drawn from — godown before store is a priority, not a hard-coded rule |
| `allow_partial` | whether a shortfall may be split across sites or has to come from one |

It is read-only against the ledger: a rule chooses *where from*, it never writes
a movement. That is what keeps the frozen ledger out of this area.

### Fulfilment

Turning a reservation or an order into something the stockroom acts on. The
design reuses what exists rather than adding a parallel flow:

- **Same site:** collecting the reservation is the fulfilment — one `SALE`
  movement, no new document.
- **Another site:** fulfilment creates a **transfer**, which already has three
  steps, in-transit state and double entry in the ledger, and already cannot be
  received twice (acceptance point 6).
- A `fulfilment` document ties the two together — `hold_id?`,
  `purchase_order_id?`, `transfer_id?`, and a status of `PLANNED`, `PICKED`,
  `HANDED_OVER` or `CANCELLED` — so the question "what happened to Mrs Sharma's
  piece?" has one row to answer it.

### Alerts and emails

The area with the least behind it: there is no mail transport in
`package.json`, and nothing in the code sends anything.

- `alert_rule` — kind (`LOW_STOCK`, `RESERVATION_EXPIRING`, `TRANSFER_STUCK`),
  a threshold, an optional site, active or not.
- `outbound_message` — an **outbox**: every message is a row with `QUEUED`,
  `SENT` or `FAILED` and the error, written in the same transaction as the event
  that caused it, and sent by a worker afterwards. Nothing is sent and
  forgotten, and a failed send is visible instead of lost.
- The transport is **not chosen here** (Q38). The outbox makes that choice
  reversible: the rows do not change when the transport does.

## 4. Measurable targets, to agree

BRD section 10 asks for its expectations to be turned into numbers and agreed
with the client contact. These are the proposal; a number the client changes is
a better number.

| Target | Proposed | How it would be checked |
| ------ | -------- | ----------------------- |
| Placing or releasing a reservation | under 300 ms at the API | a named check in `api:check`, as the stock lookup has |
| A held piece refused a transfer or a count | always, by both routes | two checks on the boundary, the way rule 6 was pinned after D60 |
| Expiry sweep | every 5 minutes, and a hold never released early | a check that moves the clock, not the wait |
| An alert queued after its event | within 60 seconds | the outbox row, which is testable without sending mail |
| Stock lookup, unchanged | under 1 second on store machines (10.1) | still unmeasured where it matters (Q22) |

## 5. Risks

- **A free staging service sleeps.** The expiry sweep and the outbox worker are
  the first things in this project that must run when nobody is looking. On the
  free Render plan, nothing runs while the service is asleep, so holds would
  expire late and alerts would arrive in a batch at the next visit. Either
  staging moves off free, or the sweep runs on the first request after waking
  and says so.
- **Mail leaving a staging environment.** Real customer phone numbers and names
  are in `hold`. Nothing should send to a real address from staging; the outbox
  makes it easy to see what *would* have been sent, which is the safer default
  until the client decides (Q38).
- **Allocation rules near the ledger.** They are the one area that could be
  built as "clever" writes. Kept read-only, as above, the frozen ledger stays
  frozen.
- **What it displaces.** Three Release 1.0 acceptance points are still unproved —
  2, 8 and 10 ([`acceptance-points.md`](acceptance-points.md)). Reservations
  close point 2 as a by-product; the ageing list and the walkthrough do not
  appear in Phase 2 at all, and will not close themselves.

## 6. The note to send

Short enough to read on a phone, to **Nikhil Jain, Retail Operations Manager**,
in the Team Workspace, in a thread of its own so the reply is findable.

> **Phase 2 design update — approval requested**
>
> Mr Jain,
>
> The Phase 2 design update is in the repository at
> `docs/design-update-phase-2.md`. It covers the five areas of Phase 2 —
> orders, reservations, allocation rules, fulfilment, alerts and emails — and
> sets out what changes in the data model and the API, what deliberately does
> not change, five measurable targets to agree, and the risks.
>
> Two things in it need your decision rather than our proposal: which mail
> transport the alerts may use, and whether anything may be sent from the
> staging environment, where real customer names and numbers sit in the
> reservation table.
>
> Could you reply in writing with your approval, or with what you want changed,
> **by [day 3 date]**? A written reply is what we log against the design, so a
> line in this thread is enough.
>
> [Team member name], for the project team

## 7. The day-3 clock

"By day 3" needs a day 1, and the two readings are a day apart:

| Reading | Day 1 | Reply due |
| ------- | ----- | --------- |
| Day 1 is the day the update is sent | the day it goes into the thread | end of day 1 + 2 |
| Day 1 is the first day of Phase 2 | 28 December 2026, when `v2.0.0` was cut | end of **30 December 2026** |

Worked example, so nobody reasons about it on the day: sent **Tuesday 29
December**, day 1 is Tuesday, so the reply is due by end of **Thursday 31
December**. The second reading, counting from the branch, expires a day earlier.
Which it is, is Q40 — and unlike the week-3 change request, this clock has not
run out yet, so it is worth settling before sending rather than after.

One thing the clock sits inside: the BRD's front matter puts the engagement at
**25 November to 25 December 2026**. Day 3 under either reading falls after that
window closed, so the client's availability is itself a question (Q39).

## 8. Approval record

The entry criteria 2 and 3 ask for. The files are linked now so that the only
thing left to add is the reply itself; the two blank cells are blank because
nothing has been sent and nothing has been approved.

| | |
| --- | --- |
| **What was approved** | Phase 2 design update, this page, sections 1 to 5 |
| **Client's name** | _empty — awaiting the reply_ |
| **Designation** | Retail Operations Manager, Kashvi Apparel Retail (BRD section 16, who signs for Kashvi) |
| **Approval date** | _empty — awaiting the reply_ |
| **Sent on** | _not sent_ |
| **Channel** | Team Workspace thread, as the BRD's client contact line requires |
| **Where the reply is kept** | the text copied into this section, and the original into [`docs/confirmations/`](confirmations/) (D66) |

**The approved design files**, linked from this entry as criterion 3 asks:

1. [`design-update-phase-2.md`](design-update-phase-2.md) — this page, the Phase 2 change.
2. [`data-model.md`](data-model.md) — the data model it extends.
3. [`api.md`](api.md) — the API contract it adds to.
4. [`data-loading.md`](data-loading.md) — the load, unchanged by Phase 2.
5. [`owner-areas.md`](owner-areas.md) — who owns each of the five areas.
6. `prisma/schema.prisma` — the model of record, against which every additive migration is read.

A name and a date go into the two empty cells **only from a reply that exists**,
copied from the thread. An approval logged from a conversation nobody can open
is worth less than a blank cell, because a blank cell is honest about what the
team can show the client at the review.

## Questions

| No. | Question | Why it blocks |
| --- | -------- | ------------- |
| Q39 | How is the client contact reached, and is he still reachable after 25 December? | The BRD gives the channel as "Nikhil Jain, through the Team Workspace" and no address; the only addresses in the repository are `@kashvi.example` placeholders. Nothing can be sent from this machine, and the engagement window the BRD states has already closed |
| Q40 | Does day 1 run from the day the update is sent, or from the first day of Phase 2? | The two readings put the reply a day apart, 31 December against 30 December. The week-3 change request shows what happens when a clock is read after it expires instead of before |
| Q41 | Which of the five measurable targets in section 4 does the client accept? | Section 10 of the BRD asks for them to be agreed, not announced. Unagreed targets cannot be ticked at a review, which is how expectation 10.1 ended up unproved |
