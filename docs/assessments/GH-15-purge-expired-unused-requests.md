# Assessment: #15 Purge expected name and address from requests that expire unused

- **Issue:** #15 (idea in epic #7, raised by the owner at G2 for #8)
- **Author:** Claude Code agent session (owner's main chat) · **Date:** 2026-11-29
- **Recommendation:** Approve option A, together with the `secure_delete` fix (§4) · **Suggested priority:** Medium (it stays as triaged; the `secure_delete` part could go higher, see question 3)
- **Size:** S

## 1. Problem and users
ADR 0003 deletes the expected name and address a business supplies only once a yes/no result exists (#11). Since #14, every new request has a client link that expires 24 hours after creation. A request whose link expires unused never gets a result, so its expected values stay in `request_claims.expected_value` with no end date. Requests created under #8, before links existed, have no link at all and are in the same position. This benefits the clients whose details a business typed in, and the businesses, who shouldn't hold them longer than the purpose needs (data minimisation and storage limitation, built as if UK GDPR applies).

## 2. Value
- It closes a gap in a `PRODUCT.md` non-negotiable: *collect and disclose only the details the request asked for, and never return or keep more*. It isn't one of the three current priorities, hence Medium.
- The gap is real now: #14 shipped on 2026-11-29, so its links start expiring 24 hours later. #8-era requests, which have no link at all, already have it. There's nothing in the app or the schema that will ever remove those values.
- Evidence: the owner raised it. There's no customer evidence; this is a demo with synthetic data only.
- **A finding that widens the value (verified, §4):** with SQLite's default settings, values set to NULL or deleted rows are still readable in the database file. So "deleted" in ADR 0003 (#11) and in this idea wouldn't really mean deleted without one connection setting.

## 3. Options
| Option | Description | Size | Pros | Cons |
|---|---|---|---|---|
| **A** | **Strip, don't delete:** set `expected_value` to NULL for every request whose link expired unused (`used_at` is NULL, `expires_at` ≤ now), and for requests with no link at all (#8-era). Keep the request, its claim list and its link row. Run it at app startup and at the start of each `POST /verification-requests`, in its own transaction. Plus `PRAGMA secure_delete = ON` in `connect()` | S (about 40 lines of app code, about 100 of tests) | Smallest change. Keeps the request id, so #12's audit record and #11's result endpoint can still say "expired". No schema change. The same code path will serve #11's deletion | Leaves non-personal rows behind (ids, claim types, timestamps) indefinitely |
| B | **Delete the whole request:** claims, link and request row, at expiry (or after a grace period) | S–M | The most minimal: nothing is left | Breaks what #12 needs: the audit record must survive and refers to the request (ADR 0003), and the foreign keys have no `ON DELETE CASCADE`. The business can't tell "expired" from "never existed". Needs a schema change or careful delete order |
| C | **Purge lazily**, only when something reads the request (#9 open, #11 result) | S | No timing code | Doesn't solve the problem: a request nobody looks at again keeps its values forever |
| D | **A or B on a timer:** a background task in the app's lifespan runs every few minutes | M | Values go within minutes of expiry, even with no traffic | Background tasks, cancellation and their tests; more than a demo needs. Can be added to A later |
| Do nothing | Keep the values until a result exists | – | No work | The non-negotiable isn't met for every request that expires; values pile up in `var/verify-my-client.sqlite3` |

## 4. Technical feasibility
- **Modules affected:**
  - `app/privacy/retention.py` (new): `purge_expired_expected_values(conn, now) -> int`, one parameterised `UPDATE`.
  - `app/main.py`: the lifespan calls it after `init_schema`.
  - `app/api/verification_requests.py`: calls it before inserting.
  - `app/models/database.py`: `connect()` adds `PRAGMA secure_delete = ON`.
  - Tests: `tests/test_retention.py`. Docs: `docs/product/ARCHITECTURE.md`.
- **Data / migrations:** none for option A. `expected_value` is already nullable for `name` and `confirmed_address` (#8's schema, written for #11). Option B would need foreign-key changes (`0003_…`).
- **External services:** none.
- **Protected areas touched (AGENTS.md §4):** `**/privacy/**`, `**/models/**`, `app/api/**` → `human-review`, owner's code review, no no-UAT lane.
- **Production code:** all of it is `app/**`.
- **Verified in this assessment (scratch probes on the locked Python 3.13.14 / SQLite 3.53.3, synthetic strings only):**
  - **Default settings leave personal data in the file.** 200 rows of synthetic name-and-address text, then `UPDATE … SET v = NULL` on 100 of them: **34 of the 100 nulled values were still readable in the raw file.** `DELETE` likewise left deleted text readable.
  - **With `PRAGMA secure_delete = ON` (per connection), 0 of 100 were readable**, for both `UPDATE` and `DELETE`.
  - So without it, #11's deletion under ADR 0003, this idea and any future delete would remove values from queries but not from the file.
- **How the timestamps compare:** `expires_at` is stored as `datetime.isoformat()` in UTC (`2026-11-29T10:00:00.123456+00:00`). Comparing those strings in SQL works only while every timestamp uses the same format. The safer choice is to compare with `julianday(expires_at) <= julianday(?)`, or in Python, and to test the exact boundary.
- **Unknowns:**
  - What #11's result endpoint shows for an expired request, and what #12's audit record says about it. Neither slice has a spec yet. Option A keeps both possible; question 5.
  - Whether the purge should also cover requests whose consent started but never finished. Today #10 isn't built, so "used but no result" can't happen. #10's spec should make "used" and "result stored" one transaction, so it never does.
- **Spike:** not needed beyond the probes above. They resolved the one unknown that reading couldn't (whether nulling really removes the data).

## 5. Risks
| # | Risk | Area | Likelihood | Impact | Mitigation |
|---|---|---|---|---|---|
| R1 | **A purge races a consent at the moment of expiry**, so #11 compares a claim against a NULL expected value and records a wrong "not matched" | correctness | Low | High (a wrong result harms the client) | #10/#11 check expiry and read the expected values in the same write transaction (SQLite serialises writes). A NULL expected value must never count as a mismatch: fail closed (refuse as expired). This becomes a rule in #10's and #11's specs |
| R2 | **"Deleted" values stay readable in the database file** (verified: 34/100 by default) | data protection | High without the fix | High | `PRAGMA secure_delete = ON` in `connect()`, with a test that reads the raw file bytes after a purge. Applies to #11 too |
| R3 | Boundary errors comparing ISO timestamps as text | correctness | Low–medium | Medium | `julianday()` or Python comparison; tests one microsecond before, at, and after `expires_at` with a fixed clock |
| R4 | The purge never runs while the app sits idle (no restart, no new requests) | data protection | Medium in a demo | Low (synthetic data) | Startup plus every create. Option D's timer if that's not enough |
| R5 | The rollback journal (`*.sqlite3-journal`) briefly holds old page content during a write | data protection | Low | Low | The journal is deleted at commit. Acceptable for the demo; noted in ARCHITECTURE.md. A real deployment would also need encrypted storage |
| R6 | Owner's existing demo file has #8-era requests with no link | operational | Certain | Low | Option A strips those too, on the first start after the change |

## 6. Recommendation
**Approve option A, priority Medium, size S**, with `PRAGMA secure_delete = ON` in `connect()`. Strip the values at expiry (no grace period, because an expired link can't be used), at startup and on every create. Keep the request skeleton, so #11 and #12 can report "expired".

**Order:** the rule from R1 (fail closed on a missing expected value; check expiry in the same transaction) belongs in #10's and #11's specs, whichever order things are built in. #15 itself can be built any time after #14.

I'd change my mind towards B if the owner wants no trace of expired requests at all, accepting that #12's audit can't then refer to them. Towards D if values must go within minutes even when the app is idle.

**Separate from the option choice:** `secure_delete` is a one-line fix that every deletion needs, starting with #11. It could ship before #15 as a small bug fix (question 3).

## 7. Questions for the decision maker
1. **Strip or delete:** (a) strip only the expected values and keep the request skeleton (recommended), or (b) delete the whole request?
2. **Grace period:** strip at expiry (recommended: an expired link can't be used), or keep the values for a while (e.g. 7 days)?
3. **`secure_delete`:** (a) log it now as a `/bug` (High: without it, every deletion leaves the data in the file) and fix it on its own, before #11 (recommended), or (b) fold it into #15, or (c) into #11's spec?
4. **Requests with no link** (made under #8, before #14): strip their expected values too (recommended), or leave them?
5. **Direction for #11 and #12** (decided in their specs, flagged now): the result endpoint says the request expired, and the audit records that it expired and when its values were stripped, with no personal data. Agree?
