# 08. Build plan

Build in rounds. Each round is usable on its own, and nothing in the first three rounds can change a scanner.

## Round 0 — prove you can talk to the scanner (half a day)

- A tiny command-line probe: connect (with Comm Key if set), print firmware, counters, clock, the last 10 scans (badge + time only), disconnect. Output `RESULT: OK / PARTIAL / FAILED`.
- Stop the old program's connection first. Compare counts with what the old program shows **at about the same time** (scans change every minute).
- Note per scanner: firmware, record size, user/scan capacity, clock drift.

## Round 1 — read and store

- Project skeleton: config, SQLite + migrations, login with the owner account, roles, activity log, version + About page.
- Protocol package with the **allow-list containing read commands only**, and its test.
- A **fake scanner** for tests (§Testing) — every test asserts that only allowed commands were received.
- Scanner page: add/edit scanner (address, port, Comm Key never returned), test connection, pull now, pull log, scanner clock vs server clock.
- Automatic pull at set times.
- Import the old program's history (06).
- Employees and departments pages.

Checklist: two pulls in a row add 0 new scans; counts match the old program; Thai names read correctly; the Comm Key is not in any API response or log.

## Round 2 — reports

- Work groups and settings page; day overrides.
- Period, month, per-person and guard reports; CSV; print/PDF.
- Compare one full period with the old program's report for the same group, person by person, and write down every difference with its reason before trusting it.
- Period closing.

## Round 3 — leave and HR

- Leave types, quotas, leave entry (HR role), effect on reports.
- Days-off summary (HR may view), absence check (admin/manager), length of service, start rule.
- Home-page alerts.
- Backups with the second folder.

## Round 4 — writing to scanners (only if you need it)

Each step needs the business owner's written agreement, then: fake scanner → one real scanner with a **test badge that is not an employee** → real employees.

1. Set clock (button).
2. Read users and fingerprints from all scanners; a comparison page: missing on some scanners, on no scanner, on a scanner but unknown, names/passwords/cards differ, finger counts differ, no way to clock in, resigned but still on the scanner (information only), different uid per scanner (normal).
3. Write one person (name/password/card) to the chosen scanners.
4. Copy missing fingers from another scanner (only fingers the target lacks; overwrite only when ticked).
5. Enrol a finger at a scanner from the web page.
6. Delete one fingerprint (the three cases in 02 §7).
7. Scanner admin page (admin only): check/clear the scan log, read settings, set chosen settings, restart, power off, clear the operation log.

Before step 3 is used on real people, resolve or at least understand the "other record changed" issue (02 §9) on your hardware.

## Testing without real scanners

- Write a **fake scanner**: a TCP server that speaks the frame format, holds users, templates and scans in memory, and **records every command it receives**. Options to make it misbehave: no Comm Key / wrong key, refuses a command, says OK but changes nothing, changes another person's record, replaces instead of adding fingerprints, drops the connection after restart/power off, scans arriving during a read.
- Unit tests for: checksum and reply counter, Comm Key scrambling, time packing, all record sizes, TIS-620 / UTF-8 names (including names cut in half), the start rule's five cases, length-of-service arithmetic (month ends, leap years), each day-type rule, half days, early closing, guard nights crossing midnight and month ends.
- Browser tests on a copy of the real database (never the live file).
- Use made-up names and documentation IP addresses in every test.

## Questions to answer for your own business first

- Pay period start day? Which groups, times, weekly days off? Is there a diligence bonus?
- How many people must scan for the shop to count as open?
- Does anyone work nights? Off-site?
- Which leave types and quotas does your law and company give?
- Will the old program keep running alongside for a while? (Then: never delete scans, never pause, one connection at a time.)
- Who may see scan times? Does HR need anything beyond leave?
- Do you need to write to scanners at all, or is reading enough?
