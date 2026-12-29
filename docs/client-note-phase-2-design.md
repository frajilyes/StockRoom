> Everything below this line is the message to paste into the Team Workspace
> thread. Nothing else in this file is part of it. Why it says what it says is in
> [`design-update-phase-2.md`](design-update-phase-2.md).

---

**Phase 2 design update — approval requested by Thursday 31 December**

Mr Jain,

The Phase 2 design update is ready. It covers the five areas Phase 2 is split
into — orders, reservations, allocation rules, fulfilment, and alerts and
emails — and sets out, for each, what changes in the data model and the API,
what deliberately does not change, the targets we propose to be measured
against, and the risks we can see.

Three things in it are yours to decide rather than ours to propose:

1. **Which mail transport the alerts may use**, and whether anything at all may
   be sent from the staging environment. Reservations hold real customer names
   and phone numbers, so our default is that staging records what it *would*
   have sent and sends nothing, until you say otherwise.
2. **The five measurable targets** — a reservation placed or released in under
   300 ms, a held piece always refused a transfer or a count, the expiry sweep
   every 5 minutes, an alert queued within 60 seconds of its event, and the
   stock lookup still under a second on the store machines. Section 10 of the
   BRD asks for these to be agreed with you, not announced to you, so a number
   you change is a better number than ours.
3. **Whether allocation rules are in scope for Phase 2 at all.** Orders and
   reservations map onto the BRD's requirements; allocation rules, fulfilment,
   and alerts do not appear in it, so we have scoped them from how the stockroom
   works rather than from your document, and we would rather be corrected now
   than at the review.

Could you reply in writing — approving it, or saying what you want changed — by
**end of Thursday 31 December**? A line in this thread is enough. We log the
reply against the design, with your name and the date, so that at the review the
approved design and the built system can be read side by side.

The update itself is in the repository at `docs/design-update-phase-2.md`, with
the data model it extends in `docs/data-model.md` and the API contract in
`docs/api.md`.

Ilyes Fraj, for the project team
