# CLAUDE.md — building an attendance system from the TARA spec

Copy this file into the root of your new project and edit the parts in <angle brackets>.
The spec lives in `docs/spec/` (copy the `en/` or `th/` folder there). Read `00-overview.md` and `08-build-plan.md` first.

## Project

- <Name of your system>. Reads fingerprint scanners (ZKTeco protocol, TCP 4370), stores scans in SQLite, web reports.
- Stack: <Go + pure-Go SQLite + embedded migrations + server-rendered pages with vanilla JS> (spec 01).
- Docs and UI language: <Thai / English>. Dates on screen: <B.E. dd/mm/yyyy>; ISO in code, API and database.
- Build in the rounds of `08-build-plan.md`. Do not start a round before the previous one passes its checklist.

## Hard rules — never break these

1. **Scanners are read-only unless a write is on the allow-list below.** The protocol package keeps an allow-list of command numbers and refuses everything else before it reaches the socket. A unit test fails if a forbidden command is in the list. Spec 02 §8.
2. **Never send:** 14 (clear all data), 20 (clear administrators), 18 (delete user), anything that writes the Comm Key. Never delete scans on a scanner as part of a pull. Never pause a scanner (1003) except inside the log-clearing flow.
3. **Allowed writes:** <list what your business owner agreed to, e.g. "202 set clock">. Adding one needs the owner's word first, then: fake scanner test → one real scanner with a test badge → real people.
4. Every write: one person / one scanner, on a button press, everything read first, read back and verified afterwards; stop at the first failure.
5. Scans are never edited. Reports are always computed from raw scans. The scan key is `(badge, punch_time)`; insert with `INSERT OR IGNORE`.
6. Badges never change and are never reused. Employees are never deleted.
7. Roles: `admin` everything; `exc` everything except user management and scanner admin; `hr` leave entry and the days-off summary only. New routes are closed to `hr` by default. The owner account is protected in code and by SQLite triggers.
8. Secrets: the Comm Key is stored in the database only — never returned by an API, never logged. Scanner passwords: admin/exc only, never in CSV or logs. Fingerprint templates never leave the server through an API. National ID never in tables, CSV or logs.
9. No real names, IP addresses, Comm Keys, domains or per-person figures in code, tests, docs or commit messages. Use made-up names, `192.0.2.x` and `example.com`.
10. Every data change writes one line to the append-only activity log.
11. Money-like or quota numbers that can be halves: use exact decimals or count in halves, not floats that drift.
12. Schema changes only as new numbered migration files; take a backup before migrating.

## Every change that ships

- Bump the version (new capability → MINOR, fix → PATCH) and add a `## x.y.z — YYYY-MM-DD` entry to the changelog in the same commit. A test checks they match.
- Update the docs of the feature and the roadmap status.
- Run all tests. For scanner code, tests run against the fake scanner and assert which commands it received.

## Working style

- When the user says "plan first" / "analyse", give a plan only, no code.
- Ask before anything that cannot be undone on a real scanner or on real data.
- Report what was confirmed on real scanners separately from what was only tested on the fake one.
