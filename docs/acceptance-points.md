# Acceptance Points

> **The task:** one page listing every acceptance point of the Release 2.0
> Requirements, each with its matching client answer or source beside it,
> reviewed by the team lead.
>
> **Status: the Release 2.0 Requirements document has not been read.** It is
> filed under Documents in the Team Workspace, which is not in this repository
> and not on this machine. The ten points below are the acceptance points that
> exist in writing today — BRD v1.0 section 12, agreed with the client on
> 23 November — and that section accepts **Release 1.0**, not 2.0. The Release
> 2.0 section of this page is laid out and empty.

## What is missing, and why this page stops where it does

Searched for the Release 2.0 Requirements, on 26 December 2026:

- the repository — `docs/` holds three client files and no fourth: the BRD, the
  document formats and the 18 November stock dump;
- `Downloads`, `Documents` and the rest of `OneDrive` — the same three files,
  nothing named for a release, a requirement or an acceptance point;
- the BRD itself — its text contains no "release 2", no "phase 2", no "phase
  two", and section 12 opens with *"Release 1.0 will be accepted when:"*.

So no acceptance point of Release 2.0 can be copied into this page, and the
first requirement heading the task asks to copy is not available to copy. The
rule is the one already taken for the week-3 change request (D67): a point
invented on the team's behalf is worse than a point that is visibly still
missing, because an invented one gets ticked off.

What is filled in below is the half that does not depend on the missing
document: the ten points on record, each against the client's own words or the
question still open behind it, and the shape a Release 2.0 row has to have.

## The acceptance points on record (BRD v1.0, section 12)

Agreed with the client on 23 November. Quoted as written; the check behind each
state is in [`requirements.md`](requirements.md), which is the one place a state
is argued.

| No. | Acceptance point, as the client wrote it | Client answer or source | State |
| --- | --------------------------------------- | ----------------------- | ----- |
| 1 | A user from another company cannot see any Kashvi record. | BRD section 12.1, agreed 23 November; annexure A.2 sets the form of the refusal ("not found", never "forbidden") | ok |
| 2 | A piece on hold cannot be transferred or counted as available by any route. | BRD section 12.2, agreed 23 November; R31 to R34 behind it | no — nothing can place a hold, so there is nothing to refuse |
| 3 | Fifty simultaneous entries on one SKU leave the stock equal to the opening figure plus the entries accepted. | BRD section 12.3, agreed 23 November; R13 | ok |
| 4 | Receiving one set of ratio 1-2-2-2-1 adds exactly eight pieces in the right sizes, and transferring a broken set as a set is refused. | BRD section 12.4, agreed 23 November; R28 for the receipt, R29 for the broken set | part — first half proved, second half blocked on R29 |
| 5 | A receipt beyond the ordered quantity is refused. | BRD section 12.5, agreed 23 November; R16 | ok |
| 6 | A transfer cannot be received twice. | BRD section 12.6, agreed 23 November; R18 to R20 | ok |
| 7 | The stock file, loaded twice, gives the same result and a row report totalling 4,806. | BRD section 12.7, agreed 23 November; R39, R40 and annexure A.4 for the report. **Q30 open:** does the report travel with the release, or beside it? | part — the loader is idempotent, but nothing loads twice and compares |
| 8 | The ageing list for a date chosen at the review matches a hand count. | BRD section 12.8, agreed 23 November; R35 to R37. **Q6 and Q7 open:** 208 rows have no MRP and 804 no first receipt date, so the client has to say where the price and the date come from before any hand count can match | no — blocked on R35 |
| 9 | A large count difference cannot be approved by a store manager. | BRD section 12.9, agreed 23 November; rule 6 sets the limit. **Q9 open:** is "up to 2 pieces per rack" the sum of a count's differences or one line? Taken as the sum, which is the stricter reading | ok |
| 10 | The client's own walkthrough passes: Mr Jain takes the team through five ordinary situations from Kashvi's working week, not shared beforehand. | BRD section 12.10, agreed 23 November; the situations come from BRD section 3. **Q26 and Q28 open:** whether screens beyond the stock grid are expected on the day, and how long the review is | no — rehearsed, not predicted; 3 of 5 rehearsal situations end to end |

Five pass, two are half-proved, three are not proved: **1, 3, 5, 6 and 9 pass;
4 and 7 are half; 2, 8 and 10 do not.** Figures from the suite run of
20 December 2026 — 27, 119 and 25 checks.

## Release 2.0 acceptance points

_Empty until the Release 2.0 Requirements is read._ The first requirement
heading of that document is copied here word for word, and the points under it
go in the table below, one row each, in the document's own order.

| No. | Acceptance point, as the client wrote it | Client answer or source | State |
| --- | --------------------------------------- | ----------------------- | ----- |
| | _one row per point, no row left out, none merged_ | _the section number it comes from, plus the client's answer where one exists and the open question number where one does not_ | _ok, part or no, each against a named check_ |

A row is only finished when its middle column names something a reader can open:
a section of the Release 2.0 Requirements, a dated client reply in the Team
Workspace thread, or a `Q`-number on this page. "Agreed verbally" is not a
source. Where the client has answered, the answer is quoted and dated; where the
answer is still owed, it is numbered in the table at the foot of this page, the
way the week-3 request numbers its own.

## Team lead review

**Not done, and it cannot be done yet:** confirming nothing is missing means
reading this page against the Release 2.0 Requirements point by point, and the
document is not in hand. The review has nothing to check against.

When the document arrives, the confirmation is:

1. the team lead reads the Release 2.0 Requirements and this page side by side,
   and checks that every acceptance point in the document has a row here, in the
   client's own words, with a source;
2. the result is recorded on this page as one line — _Reviewed by `name` on
   `date`: every acceptance point of the Release 2.0 Requirements is listed_ —
   and nowhere else, so there is one place to look;
3. anything written by the client or the lead that carries the confirmation goes
   into [`docs/confirmations/`](confirmations/), committed beside what it
   confirms (D66);
4. if the review moves a requirement's state, the row moves in
   [`requirements.md`](requirements.md) too.

## Questions

| No. | Question | Why it blocks |
| --- | -------- | ------------- |
| Q32 | Where is the Release 2.0 Requirements document, and what does its acceptance section say? | It is in the Team Workspace, which is not in the repository and not on this machine. Without it there is no Release 2.0 acceptance point to list, no first requirement heading to copy, and nothing for the team lead to review this page against |
| Q33 | Are the ten points of BRD section 12 carried into Release 2.0 unchanged? | Three of them are not proved today (2, 8 and 10). If Release 2.0 restates them, they stay open against the new release; if it replaces them, the three gaps close on paper without a line of code being written, and that has to be the client's decision in writing, not the team's reading |
