# 03. Attendance rules and reports

Every value below is a **default that the business edits in the web page**, per work group. Nothing is hard-coded. Keep who changed a setting and when.

## 1. Pulling scans

- A manual "pull now" button per scanner, and an automatic pull at set times (default **09:00 and 18:00**; chosen because, in real data, practically everyone has scanned in by 09:00 and out by 18:00).
- A scheduler checks every 20 s: when a time has come and that slot is not done yet, mark the slot done **first**, then pull each enabled scanner one by one. A slot missed by ≤30 min (program restarting) still runs. A failed scanner is retried once after 10 min.
- A pull reads everything and inserts with `INSERT OR IGNORE`. It never sets the clock, never pauses, never deletes.
- An unknown badge creates a new employee with the scanner's name and no department; the employee page warns "no name/department yet". Names of known employees are never overwritten by the scanner (keep the scanner's name in a separate read-only field).

## 2. Period

- A period runs from **the 16th of last month to the 15th of this month** (start day settable per group). A monthly (calendar) report exists as well.
- A period report states: company workdays, company days off, and each person's days worked.

## 3. Work groups

People who share times and a calendar form a group. A department belongs to a group; a person may be moved to another group individually, may be hidden from reports (e.g. owners), and may have **personal start/late times** with a note.

Example groups (from the reference shop):

| Setting | Group A (main shop) | Group B (daily-paid shop) | Guards |
| :--- | :---: | :---: | :---: |
| Start | 07:00 | 07:30 | — |
| Late if in after | 07:15 | 07:45 | — |
| Diligence bonus if in before | 06:45 (or off) | off | — |
| Half-day window | 11:00–14:00 | 11:00–14:00 | — |
| End | 17:00 | 17:30 | — |
| Early leave if out before | 16:45 | 17:15 | — |
| Over time if out after | 17:30 | 18:00 | — |
| Weekly day off | Sunday | none | — |
| "Shop closed" if fewer than N people scan | 5 | 0 (not used) | — |

Guards have their own report (§5.3).

## 4. One person-day

1. Scans less than **30 minutes** apart count as one.
2. **In = first scan of the day, out = last scan of the day.**
3. A single scan: before the half-day window = in (no out); after it = out (no in); inside it = use the scanner's in/out state.
4. **Late:** in after the late time; minutes counted **from the start time** (in at 07:20 with start 07:00 = 20 minutes late).
5. **Early leave:** out before the early time; minutes counted back from the end time.
6. **Half day (0.5):** out inside the half-day window, **or** in at or after the window's start. The half that is missing is not also counted as late/early.
7. **Diligence bonus:** group has it on, and in before the bonus time. Report how many bonus days each person earned.
8. **Over time:** out after the OT time — a warning only; hours are not calculated.
9. No scan on a workday = **absent (A)**. A scan on a day off = **worked on a day off (WW)**, counted as a workday.
10. Missing in or missing out → warnings.

## 5. Day types

Decided in this order:

1. A day set by hand (holiday or workday; for all groups or one group).
2. The group's weekly day off.
3. **Fewer people of the group scanned than the threshold → company day off.** Count only people of that group; guards and other groups do not count. (So you do not have to enter every public holiday: when the shop is shut, nobody scans.)

Other rules:

- **Data end is per group**: the last scan of anyone in the group. Each group scans on a different scanner, pulled at different times.
  - The last day with data = "incomplete": do not decide absent / missing out.
  - Days after it = "no data yet": neither workday nor day off.
- **Shop closed early:** if the **median** out time of the group (at least 3 people) is before the early-leave time, the whole shop closed early. The end time of that day moves to the closing time (early-leave moves with it), so people who left with the shop are not "early". The half-day window does not move: if the shop closed inside it, everyone who left then gets a half day.
- **Employment span:** from the start rule (04-employees §2) to the **resignation date entered by hand**. Do not guess resignation from missing scans — someone working off-site may not scan for a week; they show "absent" until leave/off-site work is recorded. Only people marked resigned without a date (left before the system existed) end at their last scan. Outside the span nothing is absent.

### 5.3 Guards (night shift)

- A night runs **noon to noon**, named by its start date.
- Show first scan, last scan, number of scans and every scan time (times after midnight marked "+1").
- Nights with no scan are shown. Nights not yet started when data ends are hidden. No late / OT decisions.
- Pages by **calendar month**, with shortcuts this month / last month / last 7 nights.

## 6. Reports

| Report | Content |
| :--- | :--- |
| Period report (16→15) and month report | One row per person, one column per day with a status code (late minutes, half day, A, WW, leave letter …); totals: days worked, absent, late count/minutes, early, half days, bonus days, leave by type, off-site |
| Per person | One person over a range, every day with times |
| Guards | §5.3 |
| Days-off summary | 05-leave §5 |
| Length of service | 04-employees §3 |
| Absence check | 05-leave §6 |

Common features: filter by group and by department (tree, including sub-departments), "only people with problems", "only bonus", search; CSV export; PDF by the browser's print dialog (set `@page` A4 landscape for wide tables, portrait otherwise) — no server-side PDF library and Thai fonts needed. Clicking a workday cell in a report opens leave entry for that person and day.

Display: `badge - nickname (name)` when a nickname exists.

## 7. Closing a period

- "Close period" button in the period and month reports, per group. Only **full** periods (16→15 of a group, or a full calendar month) can be closed; custom ranges cannot. Admin and manager may close.
- Checks before closing:
  - ⛔ data does not reach the last day of the period → cannot close (pull first);
  - ⛔ not a full period / already closed → cannot close;
  - ⚠️ last day incomplete → may close (e.g. paying the bonus on the evening of the 15th);
  - ⚠️ absent / missing in / missing out cells remain → may close (record leave first if that is what they are);
  - ⚠️ unrecorded absences (05-leave §6) in the period → warning;
  - ⚠️ people without a department/group → may close; they are in no report.
- Store the **whole report as JSON**: every person, every day, totals, the group settings used, who closed, when.
- A closed period is shown from the copy, with a "closed by … at …" bar; CSV and print use the same numbers.
- Each time it is opened, recompute from current data and compare: "n cells differ from when it was closed" — list them (closed → now) and offer "view with current data".
- Leave may still be recorded inside a closed period (doctor's notes arrive late) with a warning; the frozen numbers do not change. Leave quotas always count real leave records.
- **Reopen**: admin only, with a reason (≥5 characters). The old closing row stays (who reopened, when, why). Triggers forbid deleting closings and editing the frozen copy. Close and reopen go to the activity log.
- Per-person and guard reports always use current data.
