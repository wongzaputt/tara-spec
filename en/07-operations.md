# 07. Operations and UI conventions

## 1. Backup

| When | File | Kept |
| :--- | :--- | :--- |
| Every night after 02:00 (if the program was off, at start; retry every 30 min on failure) | `daily-YYYY-MM-DD.db` | last 14 + the first of each month for 12 months |
| Before applying a new database migration at start | `before-YYYY-MM-DD_HHMMSS-<old version>.db` | last 5 |
| "Back up now" button | `manual-YYYY-MM-DD_HHMMSS.db` | last 10 |
| Before clearing a scanner's log | `manual-…-before_clear.db` + the log as CSV and raw bytes | not removed automatically |

- Copy with SQLite's `VACUUM INTO` — never copy the live `.db` file while the program runs.
- Open every copy and run `PRAGMA integrity_check` before counting it as done; write to `.tmp` first.
- If the pre-migration backup fails, **do not migrate and do not start**.
- **Second folder:** a setting (e.g. `BACKUP_COPY_DIR`) pointing to a folder that leaves the machine (synced to another NAS or cloud). Mirror the backup files there (new copied, expired removed), never touch other files in it. A failed copy does not fail the backup but shows a warning.
- The admin home page warns when there is no new copy for over 2 days, or a backup/copy failed.
- Backups contain everything (scanner passwords, fingerprints, national IDs). Restrict the folders. Listing, creating and downloading backups is admin only and logged; downloads only for file names the program created.
- **Restore** is not a web button (it overwrites everything). Document it: stop → keep the current file → delete `-wal`/`-shm` → put the copy in place → start (older copies are migrated at start). Then pull the scanners again to recover recent scans. Practise a restore once.

## 2. Versioning

- Semantic versions; `0.x` while in trial. New menu/capability → MINOR; fix/adjustment → PATCH.
- One place for the number (e.g. `internal/version/version.go`) and a `CHANGELOG.md` embedded in the binary, newest first: `## x.y.z — YYYY-MM-DD` and `- …` items written for users.
- A unit test checks: top changelog entry = the number, versions strictly decreasing, dates not increasing.
- Build commit and date injected with `-ldflags` (Docker builds have no `.git`; pass them as build args).
- Show version + build in the start-up log, a `version` command, `/api/health`, and an "About" page that renders the changelog.

## 3. Deployment

- Docker image built from the repository; data folder (`data/`: database, backups, logs) mounted from the host; never in git or the image.
- `.env` for port, environment, backup folders. Real scanner addresses and keys live in the database, not in `.env`.
- A deploy script on the NAS that fetches a `production` branch, resets to it, rebuilds and restarts. Keep `main` for work and merge to `production` to release.
- Reverse proxy with HTTPS in front; the app listens only on the internal network. Mind the proxy timeout (60 s in the reference) — a fingerprint enrolment must finish within it.

## 4. UI conventions (from real use)

- **Thai Buddhist-era dates** everywhere on screen (`dd/mm/yyyy` with year + 543); ISO `YYYY-MM-DD` in code, API and database. Browsers' own date pickers show the Gregorian year, which confused users — the reference build has its **own calendar popup**: Thai month names, B.E. year list, keyboard (arrows, PgUp/PgDn = month, Enter, Esc, Alt+↓ to open), works inside dialogs.
- "Today" = local date, never `toISOString()` (that is UTC).
- **Password fields** have an eye button that shows the password **only while held down** (mouse or touch) and hides it on release.
- Hover tooltips ("balloons") for conditions and codes, e.g. leave-type conditions, what a status letter means, how a start date was decided.
- Every action that changes a scanner asks for confirmation; dangerous ones make the admin **type the scanner's name**.
- Show progress for anything that talks to a scanner (it can take seconds), and the time it took.
- Home page per role: admin/manager see alerts (backup, absences, activity by others); HR goes straight to leave.
- Wide report tables: sticky first column and header, print in A4 landscape.

## 5. Things to keep in the repository

- `CLAUDE.md` with the hard rules (safe commands, roles, no secrets in git, version bump rule).
- `docs/` in the team's language, updated with each feature, including a roadmap with each module's status and a record of what was confirmed on real scanners.
- No real names, IPs, Comm Keys, domain names or per-person figures in docs, tests or commit messages — use made-up names and documentation addresses (`192.0.2.x`, `example.com`).
