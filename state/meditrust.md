# meditrust — current state

Last updated: 23 December 2026, by Instinct.

## Repositories and branches
- Repo: `mediTrust`.
- `main`: fe5a8a5, which carries today's HANDOFF.md update and nothing else.
- `release/v2.9.0`: eebd975, 37 commits ahead of main. Reviewed and clean. The five backend and contract fixes (bfef523) are on it.
- Live site runs 38c55dc, so it is behind the branch. No v2.9.0 tag exists.

## The contract
`HANDOFF.md` on main is the single source of truth and is rewritten only after a review. Shared Contract v1 (corrected) is the only authority on endpoints, field names, statuses and response shapes. Two things that keep being written wrong: the field is `dependentId`, never `dependantId`; the activation-gate error code is `ACCOUNT_NOT_ACTIVATED`.

## Open items at eebd975, all in `apps/web/src`
1. The slots step has no loading or error branch, so every Book press briefly shows a false "no slots" state and a failed request leaves the patient with no retry.
2. Adding a dependent from inside the booking flow discards the booking, because navigate unmounts the flow; the dependents list is also fetched once and never refreshed.
3. Book on the doctor profile page is gated only on `specialtyId`, so a doctor with `canBook` false still opens the generic no-slots state.

Two smaller observations from an independent review: retry from the slots error lands on the doctor card rather than back on slots, and a newly added dependent is not auto-selected.

## Two things that were reported and do not exist
There is no fee or price anywhere in the code, the schema or the contract, and there is no weekday name anywhere; the date formatter produces date and time only.

## What remains
Deploy eebd975, run the acceptance pass on the live site, then tag. Before tagging: the CI workflow triggers on `release/v2.9.0` by name and on any `v*` tag, and the three missing-file references are guarded, but `flutter test` runs unconditionally in `verify-mobile` and would fail the publish if `apps/mobile` has no test directory.

Live defect still visible to the client: `/v1/plans` serves the literal `[PRICE]` placeholder.
