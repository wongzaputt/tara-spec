# 06. Importing history from the old program

The vendor's Windows program keeps its data in a Microsoft Access file (`.mdb`) with the standard ZKTeco attendance schema (about 42 tables, most empty). If the old program was set to **delete scans on the scanner after reading**, its database is the only place your history exists — import it once, early.

## 1. Tables that matter

| Table | Use |
| :--- | :--- |
| `CHECKINOUT` | raw scans: `USERID`, `CHECKTIME`, `CHECKTYPE`, `VERIFYCODE`, `SENSORID`, `sn` |
| `USERINFO` | people: `USERID` (internal), `Badgenumber` (the badge), `Name`, `DEFAULTDEPTID`, `privilege`, `CardNo` |
| `DEPARTMENTS` | tree: `DEPTID`, `SUPDEPTID`, `DEPTNAME` |
| `Machines` | scanners: `MachineAlias`, `MachineNumber`, `sn` |
| `SchClass`, `NUM_RUN`, `NUM_RUN_DEIL`, `USER_OF_RUN` | shifts and who uses them — a starting point for your group settings |
| `HOLIDAYS`, `LeaveClass*` | holidays and leave types |
| `TEMPLATE` | fingerprints — do **not** import by default |

## 2. Traps

- **`CHECKINOUT.USERID` is not the badge.** It is the old program's internal number; map it through `USERINFO` to `Badgenumber`.
- `CHECKTYPE` holds `I`/`O` and also lowercase `i`/`o`. Store an upper-case `check_type` and keep the original in `check_type_raw` in case the meaning differs.
- `VERIFYCODE` values (0, 1, 3, 4 …) are how the person was recognised; keep them raw.
- `SENSORID` is the scanner number; old numbers that are no longer in `Machines` may appear, and some rows are empty (store 0 = unknown).
- The same scanner may appear twice with different numbers — compare serial numbers.
- A common convention for leavers is a department named like `zResigned…`; map that to `active = 0`.
- Passwords (`USERINFO.PASSWORD`) and the Comm Key (`Machines.CommPassword`) are stored in plain text in that file. Treat the `.mdb` itself as sensitive.

## 3. How to import

Two steps, so the `.mdb` is only read once and nothing in the build depends on Access:

1. **Export**: a small script reads the `.mdb` read-only and writes one CSV per table plus a manifest (row counts, sha256). By default leave out fingerprints and secrets; add explicit flags to include them.
2. **Import**: your program reads the CSVs into SQLite:
   - copy every table as-is into `oldprog_*` tables (all TEXT) for reference;
   - fill departments, employees, scanners (imported scanners start **disabled**), and scans with `INSERT OR IGNORE`, `source = 'import'`;
   - record the import (file, hash, counts, report) in a table.
   - Re-importing with `-force` must not overwrite records edited in your system (`updated_by <> ''`).

Because the scan key is (badge, time), imported history and scans read from the scanners can overlap safely.

Find out whether there is a gap between the last imported scan and the first scan still on the scanner, and write down whether it is real (nobody scanned) or lost data.
