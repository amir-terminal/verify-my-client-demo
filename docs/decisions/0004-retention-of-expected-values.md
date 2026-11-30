# ADR 0004: Retention of expected values: strip at expiry, secure deletion, fail closed

- **Status:** Accepted
- **Date:** 2026-11-29
- **Deciders:** Product owner (@amir-terminal), at G1 for #15
- **Issue:** #15 (also #21, and rules for #10, #11, #12)
- **Extends:** [ADR 0003](0003-core-flow-storage-and-data-handling.md)

## Context
ADR 0003 deletes the expected name and address a business supplies once a yes/no result exists (#11). A request whose client link expires unused, or that never had a link (requests created under #
8, before #14), never gets a result, so its expected values would stay forever. The #15 assessment (`docs/assessments/GH-15-purge-expired-unused-requests.md`) also verified that with SQLite's defaults, nulled or deleted values stay readable in the database file (34 of 100 in a probe), and that `PRAGMA secure_delete = ON` removes them (0 of 100).

## Decision
- **Strip, don't delete.** When a request's link has expired unused (`used_at` is NULL and `expires_at` ≤ now), or the request has no link at all, its `expected_value`s are set to NULL. The request row, its claim types and its link row stay, so #11 and #12 can still report it.
- **No grace period:** values are stripped at expiry. An expired link can't be used, so they serve no purpose after it.
- **When it runs:** at app startup and before each new request is stored, in its own transaction (#15). Timestamps are compared as times (`julianday()` or in Python), never as text.
- **Every connection uses `PRAGMA secure_delete = ON`** (set in `app/models/database.py` `connect()`), so deleted and nulled values are removed from the file, not only from queries. This applies to every deletion: #11 (ADR 0003), #15, and any later one. Fixed on its own in #21, before #11.
- **Fail closed on a missing expected value** (rule for #10 and #11): checking a link's expiry, reading the expected values and recording the result happen in one write transaction. A NULL expected value is never treated as "not matched". The consent is refused as expired instead.
- **Reporting** (direction for #11 and #12, detailed in their specs): the result endpoint says the request expired. The audit record notes that it expired and when its values were stripped, with no personal data.

## Consequences
- Every expected name and address has an end: the result (#11) or expiry (#15), whichever comes first.
- Non-personal rows (request id, business id, claim types, timestamps, link hash) are kept indefinitely. A later retention rule for them would be a new decision.
- `secure_delete` makes deletes slightly slower (it overwrites freed space). That doesn't matter at demo scale.
- The rollback journal can briefly hold old page content during a write; it's removed at commit. Acceptable for the demo. A real deployment would also need encrypted storage.
- The purge runs only while the app runs: values of a request that expires while the app is stopped go at the next start.
- Rules out: keeping expected values "for re-checking", deleting whole requests (that would break #12's audit references), and treating a missing expected value as a mismatch.

## Alternatives considered
- Delete the whole request at expiry: the most minimal, but #12's audit record must survive and refers to the request, and the business couldn't tell "expired" from "never existed".
- Purge lazily on read only: a request nobody reads again would keep its values forever.
- A background timer in the app: values would go within minutes even when idle, but it means more moving parts than a demo needs. It can be added later.
- A grace period (e.g. 7 days): no use for the values after expiry.
- Leaving `secure_delete` off: deletion would hide values from queries but not from the file.
