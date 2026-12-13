# 01. Architecture

## 1. Components

```
[Scanners]  --TCP 4370, short sessions, one job per scanner-->  [Collector (Go)]
                                                                      |
                                                            INSERT OR IGNORE
                                                                      v
[Browser]  <------------ HTTP / JSON, session cookie ----------->  [SQLite, WAL]
```

| Part | Choice in the reference build | Notes |
| :--- | :--- | :--- |
| Language | Go, one static binary (`CGO_ENABLED=0`) | A pure-Go SQLite driver (e.g. `modernc.org/sqlite`) keeps the binary static |
| Database | SQLite in WAL mode, one file | Tens of thousands of scans a year is tiny for SQLite |
| Schema changes | Numbered migration files embedded in the binary (`001_core.sql`, `002_auth.sql`, …), applied in order at start | Take a backup before applying a new one (07-operations) |
| Web | Server-rendered pages + vanilla JavaScript + one CSS file, embedded in the binary | No SPA framework needed |
| Deployment | Docker container on a NAS, behind a reverse proxy with HTTPS | Never expose it to the internet without login + HTTPS |
| Time zone | All scan times are the scanner's local time; treat them as your local zone | Times the system creates (logs) are stored in UTC |

Suggested packages: `device` (protocol only), `collector` (reading/writing scanners, the business rules around it), `attendance` (rules and reports), `auth`, `handlers`, `database`, `version`.

## 2. Design principles

1. **Talk to scanners briefly, one at a time.** Connect → do one job → disconnect. These scanners accept few connections at once. Lock per scanner so a scheduled pull and a button press never overlap.
2. **Idempotent reading.** Read *every* scan the scanner holds each time and insert with `INSERT OR IGNORE` on `UNIQUE(badge, punch_time)`. No "last position" to remember.
3. **Raw first, compute later.** No table stores computed attendance. (The one exception is a frozen copy of a closed period — 03-attendance-rules §7.)
4. **Settings in the database, edited in the web page**, with who changed them and when.

## 3. Core tables

| Table | Holds | Key columns |
| :--- | :--- | :--- |
| `departments` | department tree | `id`, `parent_id`, `name`, `work_group_id` |
| `employees` | people | `badge` (unique, never changes), `name`, `nickname`, `department_id`, `work_group_id` (empty = from department), `hired_on`, `resigned_on`, `active`, `card_no`, `device_password`, `national_id`, `phone`, `home_device_id`, `in_reports` |
| `devices` | scanners | `name`, `machine_no` (unique), `host`, `port`, `comm_key` (never returned by the API), `enabled`, `retired` |
| `punches` | raw scans | `badge`, `punch_time`, `machine_no`, `check_type` (I/O), `check_type_raw`, `verify_code`, `source` (device/import) — `UNIQUE(badge, punch_time)` |
| `pull_logs` | every connection to a scanner | when, who, kind (pull/test/time/…), result, counts read/new/existing, scanner clock drift |
| `work_groups` | times and calendar per group | see 03-attendance-rules |
| `day_overrides` | days set by hand as holiday or workday | date, group (or all), kind, note |
| `leave_types`, `leaves`, `leave_quotas` | leave | see 05-leave |
| `device_users`, `device_templates` | copy of each scanner's user list and fingerprints at the last read | see 02-scanner-protocol §7 |
| `users`, `user_sessions`, `auth_logs` | web users | §4 |
| `activity_logs`, `employee_changes` | who changed what | append-only |
| `period_closings` | frozen reports of closed periods | append-only |

Notes:

- **The scan key does not include the scanner.** A person cannot scan twice in the same second, and scanner numbers can change (a scanner renamed and renumbered is still the same scanner). This key also lets old-program history and scanner reads overlap.
- It only works if **badges are the same set on every scanner**. If you ever have scanners with their own numbering, revisit the key.
- `badge` cannot change: no field in the UI, the API refuses it, and a database trigger rejects it.
- Employees are never deleted (scans refer to them). They are marked resigned.

## 4. Users and roles

| Role | Can do |
| :--- | :--- |
| `admin` | everything, and the only role that manages web users and the scanner-admin page |
| `exc` (manager) | everything except managing users and the scanner-admin page |
| `hr` | record leave; view the days-off summary (read only, CSV export is logged). Nothing else: no scan times, no employee records, no settings |

- One **owner** account is created on first start with a default password that must be changed at first login. Nobody (not even the owner) can delete it, disable it, rename it or remove its admin role; other admins cannot reset its password. Enforce this **twice**: in code and with SQLite triggers. If the owner forgets the password, the only way is to edit the database file while the program is stopped — so restrict who can reach the data folder.
- New routes are **closed to `hr` by default**; a route opens to `hr` only by an explicit flag. Pages that show everyone's scan dates (absence check, length of service) are admin/exc only.
- An admin cannot disable, demote or delete their own account.

### Sessions and passwords

- Passwords stored with bcrypt. Minimum 8 characters with letters and digits; the default password is refused as a new one.
- 5 wrong passwords in a row → account locked 15 minutes (an admin can reset to unlock).
- Session cookie: HttpOnly, SameSite=Lax; store only a SHA-256 of the token; sliding 12 hours.
- Users created or reset by an admin must change their password before anything else.
- Changing a password ends the user's other sessions; disable/reset/delete ends all.
- Every request that changes data must carry `X-Requested-With: XMLHttpRequest` (simple CSRF guard).
- Login, logout, password changes and user management go to `auth_logs`, which triggers make **append-only**. Never log passwords.

### Activity log

- `activity_logs`: time, user, the user's role at that moment, subject (leave, quota, employee, department, settings, device, period, report), action, one-line summary, old value. Append-only by trigger.
- Every handler that changes data writes one line after success.
- The home page of admin/exc shows the latest 20 entries of the last 30 days done by **others**, with a "new" tag since the reader's previous login. This is how managers see what HR did.
- Secrets never appear in the log: Comm Key, scanner passwords, national ID — log only "changed".

## 5. Personal data

| Data | Rule |
| :--- | :--- |
| Scanner password (digits typed instead of a finger) | Stored as typed (people need to be told it), visible to admin/exc in the employee form only, never in tables, CSV, change history or logs |
| National ID | Never in tables, CSV or logs; history records only "changed" |
| Fingerprint templates | Never leave the server through any API; used only to send back to a scanner. Biometric data is sensitive personal data in many laws — get written consent |
| Comm Key | Database only; never returned by the API, never logged, never in docs or git |
| Scanner IP addresses | In the database only, not in docs or git |
| Backups | Contain all of the above — admin only |

## 6. Network

- Scanners outside the local network: open port 4370 on the branch router **only to the fixed IP** of the machine running the system. Nothing else may connect.
- Set a **Comm Key** on every scanner as a second lock. The old program and the new system must get the new key on the same day, or one of them stops reading.
- If a branch has no fixed public IP, let `devices.host` accept a DDNS name.
- The web app itself: login on every page except `/login`, static files and a health check that contains no personal data.
