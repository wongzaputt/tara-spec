# TARA spec — Time Attendance Reader Assistant

**English** · [ภาษาไทย](#ภาษาไทย)

This repository is a **specification, not a program.** It describes a web application that reads fingerprint time clocks (ZKTeco-family, TCP 4370), keeps every scan in SQLite, calculates attendance and leave, and replaces the old Windows attendance software — written from a system that is in daily use in a small business with several branches.

There is no code here on purpose. Read it, decide what fits your business, and build your own — by hand or with an AI coding assistant such as Claude.

## Where to start

1. [en/00-overview.md](./en/00-overview.md) — what it is and the ideas that matter.
2. [en/08-build-plan.md](./en/08-build-plan.md) — the order to build it in, and the questions to answer about your own business first.
3. [en/02-scanner-protocol.md](./en/02-scanner-protocol.md) §8 — **the commands you must never send.**
4. Building with Claude? Copy [CLAUDE.md](./CLAUDE.md) into your new project.

| | English | ภาษาไทย |
| :--- | :--- | :--- |
| Overview | [00](./en/00-overview.md) | [00](./th/00-overview.md) |
| Architecture, roles, security | [01](./en/01-architecture.md) | [01](./th/01-architecture.md) |
| Scanner protocol | [02](./en/02-scanner-protocol.md) | [02](./th/02-scanner-protocol.md) |
| Attendance rules and reports | [03](./en/03-attendance-rules.md) | [03](./th/03-attendance-rules.md) |
| Employees, start date, length of service | [04](./en/04-employees-and-start.md) | [04](./th/04-employees-and-start.md) |
| Leave, days off, absence check | [05](./en/05-leave.md) | [05](./th/05-leave.md) |
| Importing the old program's history | [06](./en/06-old-program-import.md) | [06](./th/06-old-program-import.md) |
| Operations and UI conventions | [07](./en/07-operations.md) | [07](./th/07-operations.md) |
| Build plan | [08](./en/08-build-plan.md) | [08](./th/08-build-plan.md) |

## ⚠️ Warnings

- Some scanner commands **destroy data that cannot be recovered** (clear all data, clear the scan log, delete users, clear administrators). A spec cannot protect you; an allow-list in your code and a test can. See 02 §8.
- Never let your program delete scans on the scanner after reading if another program still reads them.
- Write commands marked "simulator only" have not been proven on real scanners. Try them on one scanner with a test badge first.
- Leave quotas follow Thai labour law as the reference shop applied it. Check your own law.
- Fingerprints are biometric personal data. Get consent and protect backups.
- Nothing here is legal advice. Use at your own risk.

## Licence

Text licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE). You may copy and adapt it, including commercially, if you give credit. Code you write from it is yours.

---

## ภาษาไทย

repo นี้เป็น **เอกสารข้อกำหนด (spec) ไม่ใช่โปรแกรม** อธิบายเว็บแอปที่อ่านข้อมูลจากเครื่องสแกนลายนิ้วมือ (ตระกูล ZKTeco พอร์ต TCP 4370) เก็บการสแกนทุกรายการใน SQLite คำนวณการลงเวลาและการลา และใช้แทนโปรแกรมลงเวลาเดิมบน Windows — เขียนจากระบบที่ใช้งานจริงทุกวันในกิจการขนาดเล็กที่มีหลายสาขา

ตั้งใจไม่ใส่โค้ด อ่านแล้วเลือกสิ่งที่เหมาะกับกิจการของคุณ แล้วสร้างเอง — เขียนเองหรือให้ผู้ช่วยเขียนโค้ดอย่าง Claude ช่วย

### เริ่มอ่านจากไหน

1. [th/00-overview.md](./th/00-overview.md) — ระบบคืออะไร และหลักคิดที่สำคัญ
2. [th/08-build-plan.md](./th/08-build-plan.md) — ลำดับการสร้าง และคำถามที่ต้องตอบเรื่องกิจการของคุณก่อน
3. [th/02-scanner-protocol.md](./th/02-scanner-protocol.md) หัวข้อ 8 — **คำสั่งที่ห้ามส่งเด็ดขาด**
4. ถ้าจะสร้างด้วย Claude ให้คัดลอก [CLAUDE.md](./CLAUDE.md) ไปไว้ในโปรเจกต์ใหม่

### ⚠️ ข้อควรระวัง

- คำสั่งบางคำสั่งของเครื่องสแกน **ลบข้อมูลแบบกู้คืนไม่ได้** (ล้างข้อมูลทั้งเครื่อง ล้าง Log การสแกน ลบผู้ใช้ ล้างผู้ดูแลเครื่อง) เอกสารป้องกันคุณไม่ได้ รายการคำสั่งที่อนุญาตในโค้ดพร้อม test ป้องกันได้ — ดู 02 หัวข้อ 8
- ห้ามให้โปรแกรมลบการสแกนบนเครื่องหลังดึง ถ้ายังมีโปรแกรมอื่นดึงข้อมูลจากเครื่องนั้นอยู่
- คำสั่งเขียนที่ระบุว่า "ทดสอบกับเครื่องจำลองเท่านั้น" ยังไม่ได้พิสูจน์กับเครื่องจริง ให้ลองกับเครื่องเดียวด้วยรหัสทดสอบก่อน
- โควตาการลาเป็นไปตามกฎหมายคุ้มครองแรงงานไทยตามที่ร้านต้นแบบใช้ ตรวจกับกฎหมายและข้อบังคับของคุณเอง
- ลายนิ้วมือเป็นข้อมูลชีวภาพ ต้องขอความยินยอม และดูแลไฟล์สำรอง
- เอกสารนี้ไม่ใช่คำแนะนำทางกฎหมาย ใช้ตามความเสี่ยงของคุณเอง

### สัญญาอนุญาต

เนื้อหาใช้สัญญาอนุญาต [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE) คัดลอกและดัดแปลงได้ รวมถึงใช้เชิงพาณิชย์ โดยให้เครดิต โค้ดที่คุณเขียนจากเอกสารนี้เป็นของคุณ
