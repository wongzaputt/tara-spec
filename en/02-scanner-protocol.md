# 02. Scanner protocol

The scanners speak the ZKTeco "standalone" protocol over **TCP port 4370**. Everything below was confirmed by reading real scanners (firmware `Ver 6.60`, fingerprint algorithm version 10). Writes marked *simulator only* have been tested against a fake scanner but not yet on real hardware — treat them as unproven on yours.

Public references used while building: the C SDK sources (`zkemsdk.c`, `commpro.c`) as quoted in open-source libraries, and the Python library `pyzk`. Use them to compare, but **write your own client** — see §9 for why.

> ⚠️ **Read §8 (the safe-command policy) before you send anything but a read.**

## 1. Frames

Every message, both directions:

| Offset | Size | Value |
| :--- | :--- | :--- |
| 0 | 2 | `0x5050` (little-endian) |
| 2 | 2 | `0x7D82` |
| 4 | 4 | length of the body that follows |
| 8 | 2 | command / reply code |
| 10 | 2 | checksum |
| 12 | 2 | session id |
| 14 | 2 | reply counter |
| 16 | … | data |

All numbers are little-endian.

**Checksum** (16-bit, over the body with the checksum field set to 0): add the body as 16-bit words (an odd last byte is added as a byte), folding any sum above 65535 by subtracting 65535; then take the bitwise NOT, and add 65535 while negative.

**Reply counter:** start at 65534. When building a packet, compute the checksum with the *current* counter in the body, then write counter+1 (wrapping at 65535) into the body. After each answer, take the counter from the answer.

**Session id:** 0 in the connect command; take it from the connect answer and use it in every later packet.

Reject an answer whose magic numbers are wrong or whose length is under 8 or over a sane limit (e.g. 8 MB). A malformed answer must be an error, never a crash.

## 2. Answer codes

| Code | Meaning |
| :--- | :--- |
| 2000 | OK |
| 2001 | error |
| 2005 | unauthorised — send the Comm Key |
| 1500 | "prepare data": the data follows in further frames; first 4 bytes of this answer = total size |
| 1501 | data frame |

## 3. Connecting and the Comm Key

1. Send `1000` (connect). Answer 2000 → connected. Keep the session id.
2. Answer 2005 → the scanner has a Comm Key. Send `1102` with the scrambled key:
   - reverse the 32 bits of the key;
   - add the session id;
   - write as 4 little-endian bytes `b0..b3`, XOR them with `'Z','K','S','O'`;
   - swap to `b2,b3,b0,b1`;
   - with `t = 50`: send `[b0^t, b1^t, t, b3^t]`.
3. Still 2005 → wrong key; stop.
4. End every session with `1001` (disconnect).

Timeouts used: 8 s per answer, 40 s per whole session; cancel the socket if the request is cancelled.

## 4. Reading

| Command | What | Notes |
| :--- | :--- | :--- |
| 50 | counters | answer ≥ 80 bytes, 4-byte signed ints: index 4 = users, 6 = fingerprints, 8 = scans, 15 = user capacity, 16 = scan capacity |
| 201 | clock | 4 bytes, packed time (§6) |
| 1100 | firmware version | text |
| 11 | read one setting | data = `Name\0`; answer `Name=value`; not-OK = the scanner does not know the name |
| 1503 / 1504 / 1502 | buffered read: prepare / read chunk / free buffer | §4.1 |

### 4.1 Buffered read (users, scans, fingerprints)

1. Send `1503` with 11 bytes: `[1] [what: 2 bytes] [fct: 4 bytes] [0,0,0,0]`.
   - users: what = 9, fct = 5
   - scans: what = 13, fct = 0
   - fingerprint templates: what = 7, fct = 2
2. The answer is either 1501 (all data at once), 1500 (data frames follow until a 2000), or 2000 with the total size at `data[1:5]`.
3. In the last case, read in chunks with `1504`, data = `[start: 4 bytes][size: 4 bytes]`, size at most `0xFFC0`. Each chunk answer is 1501 with data, or 1500 followed by data frames and a closing 2000.
4. Always send `1502` at the end, also after an error.
5. The whole buffer starts with 4 bytes = length of what follows; trust the smaller of that and what you received.

Read the counters (50) first: if a count is 0, skip the read.

## 5. Record layouts

### 5.1 Scans (command 13)

The size of a record depends on firmware. Pick it so that `bytes = count × size`; if somebody scanned between the counter and the read, pick the size (40, 16 or 8) that divides the length and gives the fewest unreadable times.

| Size | badge | verify | time | in/out |
| :--- | :--- | :--- | :--- | :--- |
| 40 | text at 2..26 | byte 26 | uint32 at 27 | byte 31 |
| 16 | uint32 at 0 | byte 8 | uint32 at 4 | byte 9 |
| 8 | uid (uint16 at 0) → look up badge in the user list | byte 2 | uint32 at 3 | byte 7 |

In/out state → the old program's letters: 0 → `I`, 1 → `O`, 4 → `i` (OT in), 5 → `o` (OT out), 2/3 → `0`/`1` (break). Verify = how the person was recognised (finger, password, card…); store it raw.

Strip leading zeros from badges. A record whose time is not a real date, or has no badge, is counted as unreadable and skipped.

### 5.2 Users (command 9)

72 bytes (newer firmware) or 28 bytes (older). Pick by `bytes = users × size`.

| Field | 72-byte | 28-byte |
| :--- | :--- | :--- |
| uid | uint16 at 0 | uint16 at 0 |
| privilege (0 = user, other = scanner admin) | byte 2 | byte 2 |
| password (digits, NUL-ended) | 3..11 | 3..8 |
| name | 11..35 | 8..16 |
| card number | uint32 at 35 | uint32 at 16 |
| group / time zones | 39..48 (keep unchanged) | 20..24 (keep unchanged) |
| badge | text at 48..72 | uint32 at 24 |

**Keep the raw record.** When you write a person back you start from it, so bytes you do not understand go back unchanged.

### 5.3 Fingerprint templates (what = 7)

A sequence of `[size: uint16][uid: uint16][finger 0–9: byte][flag: byte][template: size−6 bytes]`. Flag 1 = valid, 3 = duress finger.

Templates can be copied between scanners **only if both report the same algorithm** (setting `~ZKFPVersion`, e.g. 10). Even then, a different sensor may match the copy less well — always let the person try the copied finger.

The scanner does **not** store when a finger was enrolled. If you need "which copy is newest", record yourself when a template first appears or changes between two reads.

## 6. Time and names

**Packed time** (scanner local time, no zone):
`t = ((year%100)*12*31 + (month−1)*31 + (day−1)) * 86400 + (hour*60 + minute)*60 + second`.
Decoding: seconds, minutes, hours, then `day = t%31+1`, `month = t%12+1`, `year = t + 2000`. The packing has room for impossible dates (31 Feb) — reject them.

**Thai names** are stored either as UTF-8 or, on older firmware, in the Thai code page **TIS-620** (one byte per letter: byte = code point − 0x0E00 + 0xA0, for 0x0E01–0x0E5B except 0x0E3B–0x0E3E).
- When reading: believe UTF-8 only if every non-ASCII letter is Thai (0x0E00–0x0E7F); TIS-620 bytes are often valid UTF-8 of other alphabets. A name cut at the field width may end in half a UTF-8 letter — drop it.
- When writing: use the encoding the scanner already uses (count which encoding its names read as; no evidence → TIS-620). Cut to the field width without splitting a letter, keep one byte for the terminating NUL (72-byte record: 23 bytes; 28-byte: 7).

## 7. Writes (only with §8 in force)

General rules for every write:
- One person / one scanner / one button press. Nothing automatic, nothing in bulk.
- **Read everything first** from every scanner involved; if any cannot be read, write nothing.
- **Read back after writing** and compare: the target changed exactly as intended, **every other person's record is byte-identical**, the fingerprint count is unchanged (unless that was the point). Failure → stop; do not go on to the next scanner.
- A scanner that answers "not OK" and changed nothing is reported and the next scanner may follow.
- Log who, when, which scanner, which fields (never secret values), result.
- Do **not** pause the scanner (1003) for these writes: if the connection dies, it stays unusable.

| Job | Commands | Details | Status |
| :--- | :--- | :--- | :--- |
| Set clock | 202 with packed time, then 1013 | Read drift first, set, read back. Some firmware takes only the hour and minute and keeps its own seconds, so a few seconds may remain: ≥1 minute off = failed; seconds left = set, say so on screen. Never automatic. Refuse years outside 2020–2099 | real scanners (to the minute) |
| Write one user | 8 with the record, then 1013 (reload) | Start from the raw record (§5.2); change only name, password, card. New person: lowest free uid, privilege 0, group bytes copied from an ordinary user on the same scanner. Empty password/card in your data → keep the scanner's value | real scanners: name change kept the fingerprints; new people added, others unchanged |
| Send one person's fingerprints | 1500 (size) → 1501 (data, 1024-byte pieces) → 110 with `[12,0,0,0,0,0,8,0]` → 1013 | Data = 12-byte header `[len(user), len(table), len(prints)]` + user record prefixed by `2` (72-byte form: byte 1+39 set to 1) + one 8-byte row per finger `[2][uid:2][0x10+finger][offset:4]` + `[size:2][template]` per finger. Send the person's **whole** set (existing + added): some firmware replaces, some adds | real scanners: accepted and read back right; let the person try the copied finger |
| Enrol a finger at the scanner | 500 with `0xFFFF` (events on) → 62 (cancel) → 61 with 26 bytes `[badge text 24][finger][1]` | Acknowledge **every** event with 2000. Event 500, first 2 bytes: `0x64` = one press, `0` = done (after ≥1 press), `5` = duplicate, `4`/`6` = failed. Always finish with 500 `0` (events off) → 62 → 60 (back to clocking), then reconnect and read: success = the finger is really there. Wait ≤35 s | simulator only |
| Delete one fingerprint | 19 with `[uid:2][finger]` → 1013 | Only for: a template left in an empty slot before reusing it; re-enrolling a finger (put the old one back if enrolment fails); templates without an owner | simulator only |
| Clear the scan log | 1003 (pause) → read all → 15 → 1002 (resume) | Full flow in §7.1 | real scanners: two scanners cleared, users and fingerprints unchanged |
| Restart / power off | 1004 / 1005 | The scanner may drop the connection without answering — report "sent, probably taken". Power off cannot be undone remotely | simulator only |
| Clear operation log ("S Log") | 33 → 1013 | The scanner's record of menu use, not scans. Compare counters before/after: users, fingers, scans must not change | simulator only |
| Set settings | 12 with `Name=value\0` per value → 1014 | Only the names in §8; only values that differ; validate first; IP address **last** (some firmware applies it at once and drops the link); read back each | simulator only (read: real) |

### 7.1 Clearing a scanner's scan log safely

Why: capacity is limited and every pull reads the whole log. Why careful: command 15 deletes **all** scans on the scanner, there is no partial delete, and it cannot be undone.

1. Admin only, one scanner, the admin types the scanner's name to confirm.
2. If another program still reads this scanner, it must have read first.
3. Connect, read counters. No scans → stop.
4. Pause (1003). Not accepted → stop.
5. Read the whole log, read the counters again; counts differ → stop.
6. Write the log to disk (CSV + the raw bytes), fsync, copy to the second backup folder.
7. Insert the scans into the database and verify **every one** is there. One missing → stop.
8. Back up the database. Failed → stop.
9. Send 15. Read counters: scans must be 0, users and fingerprints unchanged.
10. **Always** resume (1002), whatever failed; reconnect if needed. (The scanner also resumes when the session ends.)
11. Record the result: cleared / not cleared + reason / acknowledged but log still there / cleared but counts changed (**stop and check before touching another scanner**) / may still be paused.

Before offering the button, offer a read-only **check**: read the log and report "all n scans are in the database" or "k are missing".

## 8. Safe-command policy

Keep an **allow-list** of command numbers inside the protocol package, refuse anything else before it reaches the socket, and have a unit test that fails if a dangerous command appears in it.

| Never send | Why |
| :--- | :--- |
| 14 — clear all data | wipes users, fingerprints and scans |
| 20 — clear administrators | removes scanner admins; someone may be locked out of the menu |
| 18 — delete user | the policy is: people who leave stay on the scanners; a badge is never reused |
| writing the Comm Key | if the scanner and your database disagree, nothing can connect any more |
| "delete scans after reading" on pull | the old program (and you, later) may still need them |
| pause (1003) for anything but §7.1 | a dropped connection leaves the scanner unusable |

Settings allowed to be set in the reference build (each with a check): `IPAddress`, `NetMask` (contiguous), `GATEIPAddress` (same network or 0.0.0.0), `DeviceID` (1–254), `RS232BaudRate` (9600/19200/38400/57600/115200), `RS232On`, `RS485On`, `VoiceOn` (0/1), `DtFmt` (0–9). Refuse every other name in the protocol package, including `COMKey`.

Settings worth **reading** (no risk): `IPAddress NetMask GATEIPAddress DNS DHCP MAC TCPPort UDPPort DeviceID RS232BaudRate RS232On RS485On ~SerialNumber ~DeviceName ~Platform ~OEMVendor ~ProductTime ~ZKFPVersion ~OS ~MaxUserCount ~MaxFingerCount ~MaxAttLogCount ~MaxUserFingerCount ~PIN2Width`. Do not read `COMKey`.

**Rule for adding a write:** the business owner agrees in writing → fake scanner test → one real scanner with a test badge that is not a real employee → real employees.

## 9. Pitfalls found

- An open-source Go library tried first could connect and read scans but **could not read user names or the in/out state**, failed on 8/16-byte records, and could panic on malformed answers. A small own client (≈1,000 lines) was simpler to make safe.
- Libraries often **pause the scanner while reading**. If re-enabling fails, nobody can clock in. Do not pause for reading.
- Scanner clocks drift by minutes (seen: −11 min, −7 min, +1.5 min), which changes "late" decisions. Show scanner clock vs server clock on every connection; offer a manual "set clock" button. Keep the server on NTP.
- The old program and the new one should not connect to the same scanner at the same moment.
- The same physical scanner may appear in old data under two numbers (renamed/renumbered); the serial number tells.
- **Open issue:** once, after writing one person, the read-back showed that *another* person's record had changed (cause not found; perhaps the scanner rewrites bytes when that person scans). The reference build now reads twice before writing (to detect a record that is changing on its own) and reports exactly which bytes changed. Until you understand it on your hardware, use write buttons with a test badge only.
