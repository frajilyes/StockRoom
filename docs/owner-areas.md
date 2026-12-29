# Owner areas for Release 2.0

> **The task:** five owner areas — orders, reservations, allocation rules,
> fulfilment, alerts and emails — each signed up for by one named member, every
> member in exactly one area, each confirmed in the team chat.
>
> **Status on 29 December 2026: the five areas are written down and scoped; not
> one has a name against it.** No member name exists anywhere in this
> repository — `team-phase-1.md` still reads `_to fill in_` for A, B and C, and
> the whole history has a single author account — and the team chat cannot be
> reached from this machine, so nobody's confirmation can be recorded. The
> table below is the sign-up sheet, ready to fill in; the names are the one
> thing it cannot supply for itself.

## The five areas

What each area changes in the data model and the API is in
[`design-update-phase-2.md`](design-update-phase-2.md), which is the design this
split carries.

One row per area, as the task asks. The scope column is what the area covers in
**this** codebase, so that signing up for a row means knowing what is in it.

| Name | Area | What the area covers here | What exists today |
| ---- | ---- | ------------------------- | ----------------- |
| _unclaimed_ | Orders | Supplier purchase orders and their lines, part receipts, over-receipt refusal, short-closing an order (R14 to R16, acceptance point 5) | **Most of it.** `PurchaseOrder` and `PurchaseOrderLine` are modelled and the routes run; over-receipt is refused and proved. Open: a cost price per line (Q12), who may short-close (Q13), ordering in sets (Q14) |
| _unclaimed_ | Reservations | A piece kept aside for a named customer: placing, extending, releasing, expiry, and keeping it out of what is sellable (R31 to R34, acceptance point 2) | **The table only.** `Hold` is in the schema with status, expiry, customer and the site, and `available` already subtracts holds — but there is no route in `server/routes` that places one, so acceptance point 2 cannot be shown at all |
| _unclaimed_ | Allocation rules | Which site a reserved or ordered piece is taken from, and in what order: site priority, godown before store, how a shortfall is split across sites | **Nothing.** No code, no model, no BRD requirement number. This area is scope the Release 2.0 Requirements is expected to define |
| _unclaimed_ | Fulfilment | Turning a reservation or an order into a movement the stockroom acts on: picking, handing over, the paperwork, and the ledger entries behind it | **Nothing of its own.** The ledger underneath it is frozen and proved (27 checks), and transfers already do a two-sided movement, so this area builds on both rather than beside them |
| _unclaimed_ | Alerts and emails | Low-stock and expiry alerts, and anything the system sends out: who is told, on what event, through which transport | **Nothing, including the transport.** There is no mail dependency in `package.json`, and nothing in the code sends anything. BullMQ and Redis are already there and already carry the stock-load job, so the queue this area needs exists |

## Why no name is in the first column

Three separate blocks, and only the third is about this task:

1. **The names were never written down.** [`team-phase-1.md`](team-phase-1.md)
   says "Team of 3 people" and lists A, B and C with `_to fill in_` where the
   first names go. That has been open since the BRD arrived and is **Q27** in
   the [decision log](decision-log.md) — the same question annexure A.4 asks,
   because the client expects each member to present the part they built.
2. **The history has one author.** All sixteen commits on `main` and `v2.0.0`
   carry the same account, `frajilyes`. So the repository cannot even infer who
   built what, let alone who should own what next.
3. **The team chat is not reachable from here.** It is in the Team Workspace,
   like the week-3 change request (D67) and the Release 2.0 Requirements (Q32).
   Nothing on this machine can post to it or read a confirmation out of it.

Writing five plausible first names into that column would satisfy the letter of
the task and nothing else: the table's only purpose is to tell a reader whom to
ask, and invented names answer that wrongly rather than not at all.

## Five areas against three members

The task asks for one named member per area **and** every member in exactly one
area. With the team of three that `team-phase-1.md` describes, those two cannot
both hold: three members cover at most three of the five rows, and two rows stay
unclaimed.

So one of these has to be decided at the meeting, and it is not a decision this
page can take:

| Option | What it costs |
| ------ | ------------- |
| The team is larger than three | Then `team-phase-1.md` is out of date and the five rows each get a name. This is the only option that satisfies the task as written |
| Three members, two areas doubled up | "Exactly one area each" breaks. Two people own two rows; the pairing has to follow the dependencies below, not convenience |
| Three areas now, two later | Allocation rules and fulfilment wait. Defensible while Release 1.0's gaps are open, but then nobody answers questions about them |

**A proposal, to accept or redraw at the meeting**, mapping the areas onto the
roles that already exist rather than onto people who are not named yet:

| Role in `team-phase-1.md` | Proposed areas | Why |
| ------------------------- | -------------- | --- |
| A — data and reference data | Allocation rules | They are rules over the schema A owns and freezes; a rule that picks a site is a data decision before it is a screen |
| B — stock flows | Reservations, Fulfilment | Both write movements, which is exactly B's half of Release 1.0 — and a reservation that cannot be fulfilled is one person's bug, not two |
| C — interface and client-side real time | Orders, Alerts and emails | Orders are nearly built behind the API and need the screen that is missing; alerts are the other thing a user receives rather than queries |

The dependency order is the reason the pairings are not free: **allocation rules
need reservations to exist** before they have anything to allocate, **fulfilment
needs allocation rules** to know where a piece comes from, and **alerts sit on
top of all three** because what they announce is low stock, an expiring
reservation or a shipment that did not move.

## How a member signs up

So that criteria 2 and 3 are closed the moment the meeting happens, and not
re-litigated afterwards:

1. The member writes their own first name into the **Name** cell of their row,
   in a commit from **their own account** — annexure A.4 asks for exactly that,
   and the history today cannot show it.
2. They post the same line in the **team chat** in the Team Workspace, in the
   thread the areas were agreed in, so confirmation 3 has a timestamp.
3. The date of that confirmation goes in the row's Name cell beside the name —
   `Priya, confirmed 30 December` — because a name with no date does not say
   whether it was agreed or assigned in their absence.
4. If a member ends up owning two rows, that is written in both rows, not
   implied by a blank one. A blank Name cell means **nobody is answering
   questions about that area**, which is the only state this table must never
   hide.
5. [`team-phase-1.md`](team-phase-1.md) is updated in the same commit: A, B and
   C stop being placeholders there too.

## Questions

| No. | Question | Why it blocks |
| --- | -------- | ------------- |
| Q36 | What are the names of the team members, and is the team still three people? | Both criteria of this task turn on it: five rows cannot carry one name each while `team-phase-1.md` says three, and nothing in the repository can supply a single name. Q27 has asked the same thing since 18 December and is still open |
| Q37 | Do the five areas come from the Release 2.0 Requirements, and in the client's own words? | Orders and reservations map onto R14 to R16 and R31 to R34, but allocation rules, fulfilment, and alerts and emails match nothing in BRD v1.0. Their scope above is this team's reading, not the client's, until the document in Q32 is in hand |
| Q38 | Which mail transport may the alerts area use, and does the client accept mail going out of a free staging service? | The area has no transport at all today. Choosing one is a dependency and a deployment decision, and on the free Render plan the service sleeps, so anything scheduled has to survive the service not being awake |
