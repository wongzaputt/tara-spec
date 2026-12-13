# 00. Overview

## What TARA is

TARA (Time Attendance Reader Assistant) is a small web application that:

1. **reads** scans from fingerprint time clocks on the network (ZKTeco-family protocol, TCP port 4370),
2. **stores** every raw scan in a single SQLite file,
3. **calculates** attendance (late, early leave, half day, diligence bonus, absent, holidays) from the raw scans every time a report is opened,
4. records **leave**, checks days off against leave quotas, and reports length of service,
5. optionally **manages the people on the scanners** (names, passwords, cards, fingerprints) — one person at a time, on a button press.

It was written to replace an old Windows attendance program (here called "the old program") in a shop with a few branches and three scanners. It runs as one Go binary in Docker on a NAS and is used from a browser.

## Who this spec is for

You want a system like this for your own business and you plan to build it yourself, probably with an AI coding assistant such as Claude. This repository contains **no code**. It holds the decisions, rules, data layouts and lessons from a system that is in daily use, written so that a fresh implementation can follow them.

## The ideas that matter most

| Idea | Why |
| :--- | :--- |
| **Read-only by default towards the scanners** | The old program, the scanner itself and your new system can all coexist. Nothing you build can lose a scan. |
| **Never delete scans on the scanner after reading** | Another program may still need them. Deleting is the one mistake that cannot be undone. |
| **Raw scans are never edited; reports are always recalculated** | Change a rule and every past report follows. No stored "results" to fall out of date. |
| **Key of a scan = (badge, time)** | Reading the same scanner twice, or importing old data that overlaps, never creates duplicates. |
| **Every rule value is a setting** | Times, thresholds and quotas change; they must be editable in the web page, not in code. |
| **Every write to a scanner is one person, one button, verified by reading back** | Firmware differs; a write that is not checked is a write you do not know happened. |
| **Who did what is logged, append-only** | People with fewer rights (HR) act; managers see it on the home page. |

## Map of the documents

| File | Contents |
| :--- | :--- |
| [01-architecture.md](./01-architecture.md) | Components, tables, users and roles, security, deployment |
| [02-scanner-protocol.md](./02-scanner-protocol.md) | Packet format, commands, record layouts, Thai names, write flows, the safe-command list |
| [03-attendance-rules.md](./03-attendance-rules.md) | Work groups, day types, one person-day, reports, period closing |
| [04-employees-and-start.md](./04-employees-and-start.md) | Employee record, the start-date rule, length of service |
| [05-leave.md](./05-leave.md) | Leave types and quotas, counting, effect on reports, days-off summary, absence check |
| [06-old-program-import.md](./06-old-program-import.md) | Importing history from the old program's database |
| [07-operations.md](./07-operations.md) | Backup, versioning, activity log, UI conventions |
| [08-build-plan.md](./08-build-plan.md) | The order to build it in, and how to test without touching real scanners |

## Words used

| Word | Meaning |
| :--- | :--- |
| scanner | the fingerprint time clock on the wall |
| badge | the employee number typed or matched at the scanner; the same person has the same badge on every scanner |
| uid | the scanner's own row number for a person; differs from scanner to scanner |
| scan / punch | one record "badge X at time T" |
| work group | people who share one set of times and one calendar (e.g. main shop, daily-paid shop, guards) |
| period | the pay period the reports close on, e.g. 16th of last month → 15th of this month |
| Comm Key | a numeric password set on the scanner; the program must know it to connect |
| the old program | the vendor's Windows attendance software that came with the scanners |
