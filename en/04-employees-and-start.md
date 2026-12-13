# 04. Employees, start date, length of service

## 1. Employee record

| Field | Rule |
| :--- | :--- |
| Badge | Digits, no leading zero, set when adding only. Cannot change (UI, API and a trigger). Never reused |
| Name | Owned by your system. Reading scanners or re-importing old data never overwrites a name edited in your system |
| Nickname | Optional; reports show `badge - nickname (name)` |
| Name on scanner | Read-only, refreshed at each pull |
| Department / work group | Group empty = from department |
| Start date (`hired_on`) | **First day of actual work.** Some people also have a later "made permanent after probation" date — length of service counts from the first day of work. Empty = first scan (§2) |
| Active / resignation date | Resignation date is entered by hand; never guessed from scans |
| Card number, phone | |
| Scanner password | Digits, ≤8 (≤5 on old 28-byte firmware). For people whose finger does not read. Plaintext (it must be told to the person), admin/manager only, never in CSV or logs |
| Home scanner | Empty = the scanner of the person's latest scan. Used as the source when scanners disagree |
| National ID | Accept letters (foreign workers' passports). Never shown in tables, never in CSV; history records only "changed" |
| In reports, personal start/late time, rule note | 03-attendance-rules §3 |

- No employee is ever deleted (scans refer to the badge). Mark as resigned.
- Every edit goes to an `employee_changes` history: who, when, field, old → new (secrets: "changed" only).
- Add an employee ahead of time with the badge they will enrol with; suggest the next badge as "highest badge in use + 1", ignoring stray numbers far (>500) from the rest.
- When people disagree with scanners about password/card: once **all** enabled scanners have been read, take the home scanner's value; a field someone typed in your system is never overwritten; people without a home-scanner value get a value only if every scanner agrees and the field is empty.

## 2. Start rule (used by every report)

The recorded start date is usually right, but people often enrol a finger and try a scan when they apply, days before they start; some people leave and come back; and sometimes the recorded date is simply wrong. Decide by looking at scans **before** the recorded start date:

| Case | Scans before the recorded date | Count from | Show |
| :--- | :--- | :--- | :--- |
| None | — | recorded date | — |
| Trial / enrolment | at most **3** days | recorded date | note in a tooltip |
| 🔁 Returned | the earlier scans **ended more than 60 days** before the recorded date | recorded date (**current stint only**) | 🔁 and the earlier stint's dates |
| ⚠ Worked earlier | more than 3 days, running **continuously up to** the recorded date (no gap over 60 days) | **first day of that continuous run** | ⚠ "scanning continuously since <date>" so someone can fix the record |
| \* No date recorded | — | first scan | \* |

- 3 days and 60 days are constants you may tune.
- Every report uses the same function: days before the start are not absent; for a returning person, the time away is not absent, but the earlier stint stays in reports of that time; closed periods do not change.
- A returning person **without** a recorded date cannot be told apart — they count from the first scan (\*). Tell users to record the return date.
- If your scan data begins on a certain date, a \* person whose first scan falls within the first month of data may have started before it; say so.

## 3. Length-of-service report

- Admin/manager only (it shows everyone's scan dates).
- Count from the start rule; up to today for active staff; for leavers up to the resignation date, or the last scan if none.
- Show **years, months, days by the calendar** (whole years, then whole months, then the remaining days; e.g. 31 Jan → 1 Mar = 1 month 1 day) and the total calendar days (not days worked).
- Filters: group, department tree, sort by service or badge, search, ☐ include leavers (off by default), ☐ only people without a recorded start date (a to-do list for HR). People with neither a date nor any scan go last and are left out of averages.
- CSV contains "counted from", "recorded start date", "first scan" and the note.
