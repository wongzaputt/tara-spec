# 05. Leave, days off, absence check

Quotas below follow the **Thai Labour Protection Act** as used by the reference shop. Check your own country's law and your company rules; every quota, paid-days value and minimum-service value must be editable.

## 1. Leave types

| Letter | Type | Quota / year | Notes |
| :---: | :--- | :---: | :--- |
| ป | Sick | 30 days | Warn when ≥3 days without "has doctor's note" |
| ก | Personal business | 3 days | |
| พ | Annual (vacation) | 6 days | After 12 months of service (from the start rule) |
| ค | Maternity | 120 days | Counts **every calendar day**; paid days shown for information |
| ด | Childcare after birth | 15 days | Every calendar day; when the child is ill/disabled, with a doctor's note |
| ช | Helping a spouse who gave birth | 15 days | Every calendar day; within 90 days of the birth |
| ม | Sterilisation | unlimited | As the doctor decides |
| ท | Military service | unlimited | As called up |
| ฝ | Training | unlimited | |
| อ | Working off-site | unlimited | **Counts as a workday** (e.g. working in the field where there is no scanner) |
| ล | Other | unlimited | |

- Quotas count per **calendar year**; a leave spanning New Year is split. (Some laws grant per-birth quotas; the reference build counts per year for simplicity — say so in the UI.)
- Quota, paid days, minimum service and enabled/disabled are editable; the letter and "counts as workday" are fixed in code.
- **Over quota can still be saved**, after the user acknowledges a warning: granting leave is a manager's decision, not the program's.
- Show each type's conditions as a hover tooltip on the type name.

## 2. Counting leave days

- Normal types count only **workdays of the person's group** (no weekly days off, no holidays set by hand). A "shop closed" day detected from the scan count is only known afterwards, so it is still counted — set the holiday by hand if it should not be.
- Maternity / childcare / spouse types count every day in the range.
- Half day (morning/afternoon) = 0.5, only for single-day leave; one day may have two entries if they are different halves.
- Ranges of the same person may not overlap.

## 3. Effect on reports

Applies to company workdays inside the employment span; leave on a day off has no effect.

| Case | Result |
| :--- | :--- |
| Any leave or off-site work | No diligence bonus that day |
| Full-day leave, no scan | Leave letter; worked 0; leave 1; not absent |
| Full-day leave but full normal scans | Counted as worked, **not** as leave — the leave entry stays for someone to fix |
| Half-day leave + scans for the other half | Worked 0.5, leave 0.5; no late/early on the leave half; not "half day" twice |
| Half-day leave, no scan | Leave 0.5, worked 0 |
| Full-day off-site | `อ`, worked 1; no late/early even if there are scans |

## 4. Permissions

HR can add, edit and delete leave, and see quota use; cannot edit quotas. Every action goes to the activity log, shown on the admin/manager home page. HR's employee picker returns only badge and name.

## 5. Days-off summary (months × people)

| Topic | Counting |
| :--- | :--- |
| Days counted | Only company workdays of the group |
| Shop days off | Weekly day off, holidays set by hand, days under the scan threshold — **not** a person's day off |
| No scan on a workday | 1 day off |
| Half day | 0.5 |
| Leave (any type except off-site) | as many days as the leave |
| Off-site | a workday |
| Before start / after leaving | not counted; a month entirely outside is blank |
| From the data end on | not counted yet |

- Uses the same day classification as the period report, so the numbers equal "absent + leave + half days" of the month report.
- Groups with no weekly day off and threshold 0 (daily-paid) and guards: every day is a workday; a day without scans is a day off. Guards count by night (noon→noon).
- Page: group, department tree, month range (≤36 months, shortcuts last 12 months / this year / last year); columns per month showing company workdays; hover shows absent/leave/half; totals row; leavers at the bottom, faded. CSV / PDF / print (A4 landscape).
- **HR may view it** (all groups, read only): names, department, monthly days off, workdays. Not scan times, late, bonus, employee data or settings. HR's group/department pickers come from a dedicated endpoint that returns names only. HR's CSV export is logged.
- Always computed from current data and settings, not from closed periods.

## 6. Absence check (admin/manager)

Purpose: find days people were away **without** a leave entry, and compare real days off against quotas.

Settings per group:
- **Check from date** — empty = do not check this group (e.g. guards and daily-paid groups).
- **Monthly days off allowed** — days a person may be off each month without leave (rotating days off); halves allowed; 0 = every absence needs leave.

For each person and month, sort the unrecorded absences by date:

| Status | When | Action |
| :--- | :--- | :--- |
| Within the monthly allowance | still inside the month's allowance | none (hidden; tick to show) |
| **Needs leave** | beyond the allowance | record leave, or acknowledge |
| Acknowledged | admin/manager clicked "acknowledge" with a reason (e.g. forgot to scan) | not a day off and does not use the allowance; can be undone |

- A half day present = half day away. A half-day leave with the other half absent = half day unrecorded.
- The allowance does not carry over and is not pro-rated for people who start mid-month.
- Leave recorded later makes the item disappear.

**Suggested leave type** (the reference owner's rule — adjust to yours): go through the person's dates in the year; propose **annual leave** if the person has the required service and the remaining quota (minus recorded and already-proposed) covers the day; otherwise **personal leave** with the reason ("annual quota used up" / "not yet N months of service"); if personal leave is used up too, still propose it, marked over quota. The program **never records leave by itself** — a person clicks "record" per item or "record all as proposed" per person, and may change the type first. Half days: scan in before noon → afternoon leave, otherwise morning leave.

**Quota table per person** (from the check-from date, in the chosen year): real days off = recorded leave + within allowance + needs leave; unrecorded days of the latest month vs the allowance; annual/personal/sick used (after the proposals) / quota. Yellow at ≥80%, red over quota.

**Alerts — inside the program only:** a 🔔 bar on the admin/manager home page ("n unrecorded absences (k people) · over quota … · near quota …"), a red count on the menu item, and a warning in the close-period dialog. Recompute at most every 3 minutes and immediately after leave or an acknowledgement. In January include items left over from last year.
