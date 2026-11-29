# Follow Me on the Serial (R/T) Bus — Cross-Bus Analysis

> **Source Status — Own Hardware Observations**
> Based on logic analyzer captures from the `blaueis-hvacshark-traces` repository
> (Midea-XtremeSaveBlue-logicanalyzer Sessions 1–15). All findings verified
> with tshark + blaueis-hvacshark Lua dissector against CRC-valid frames only.
> The frame counts and timings in §3.5, §4.4 and §4.5 come from a byte-level
> re-parse of the R/T channel in the session CSV exports.

## 1. Summary

Follow Me on the R/T serial bus uses **two separate frames** from the busadapter
(R/T master) to the AC display board (R/T slave):

1. **R/T 0x40 Set** (busadapter → display): carries the Follow Me **enable flag**
   in `body[8] bit 7` (bodySense). Event-driven — only sent on operator actions.
2. **R/T 0x41 Query** (busadapter → display): carries the Follow Me
   **temperature** in `body[4]=0x01, body[5]=T*2+50`. Sent as a pair after
   nearly every 0x40 Set that carries the flag and otherwise only occasionally; the regular ~5.5 s
   status poll in between is the plain query (`body[4]=0x00`), and Follow Me
   stays active across it (§3.5).

The display board reflects both back to the busadapter in R/T 0xC0 responses
(display → busadapter, ~every 5.5s): `body[8] bit 7` = Follow Me active flag,
`body[11]` = T1 indoor temperature (Follow Me sensor when active, unit's own
thermistor when disabled).

**R/T bus variant**: The R/T 0x41 uses the **standard query format**
(`body[1]=0x81`, 38-byte frame) with `body[4]` repurposed to carry the
optCommand — not the extended query format (`body[1]=0x21`, 24-byte frame)
documented in community protocol research. The extended format was never
observed on the R/T bus. See §5 for details.

---

## 2. R/T Bus Topology and Direction

The R/T bus on CN1 connects the **busadapter** (master) to the **AC display
board** (slave). This was determined from the channels.yaml configuration
(`connectedComponents: ACdisplay-busadapter_HAHB`) and confirmed by frame role
analysis:

```
  busadapter                                 AC display board
  (R/T master, start=0xAA)                   (R/T slave, start=0x55)
        |                                          |
        |──── 0x41 Query (576x) ──────────────────>|
        |──── 0x40 Set Status (61x) ──────────────>|
        |──── 0x93 Ext Status request (184x) ─────>|
        |                                          |
        |<──── 0xC0 Status Response (245x) ────────|
        |<──── 0xC1 Group Page Response (344x) ────|
        |<──── 0x93 Ext Status response (184x) ────|
```

**For Follow Me**, the relevant frame pair is:
- **busadapter → display** (0xAA): `0x40 Set Status` — carries `body[8] bit 7` (FM enable flag) and the user setpoint
- **display → busadapter** (0x55): `0xC0 Status Response` — carries `body[8] bit 7` (FM readback) and `body[11]` (indoor temperature T1 = FM sensor when active)

The busadapter in these captures is the MFB-X board with a KJR-120M wall
controller on the HA/HB bus. The MFB-C board for XYE controllers (KJR-120X) is
the same PCB with partly different components; only one of the two can be
connected to the R/T pin at a time. The R/T side was captured with the MFB-X
only. Where this document says "XYE C6", the frame was recorded on the HA/HB
bus, which carries the XYE command set in a different encoding
(`protocol_xye.md` §3).

---

## 3. R/T Bus Polling Cycle and Frame Sequence

The R/T bus operates a fixed polling cycle. Understanding this cycle is
essential because the 0x40 Set (which carries the FM flag) is **not
continuously repeated** — it only appears as an event-driven interruption.

### 3.1 Idle polling cycle (no operator actions)

The base cycle repeats every **~5.5s** and contains no 0x40 Set commands:

```
Slot 1:  busadapter → display  0x41 (Query)  →  display → busadapter  0xC1 (Group response)  +0.9s
Slot 2:  busadapter → display  0x41 (Query)  →  display → busadapter  0xC1 (Group response)  +0.9s
Slot 3:  busadapter → display  0x41 (Query)  →  display → busadapter  0xC1 (Group response)  +0.9s
Slot 4:  busadapter → display  0x41 (Query)  →  display → busadapter  0xC0 (Status) ←── FM flag + T1
Slot 5:  busadapter → display  0x93 (ExtSts) →  display → busadapter  0x93 (ExtSts)          +0.9s
───── cycle repeats (~5.5s total) ─────
```

Each request→response pair takes ~0.2s. Spacing between pairs is ~0.9s.
The 0xC0 Status Response (display → busadapter) appears **once per cycle** (~every
5.5s) and always carries:
- `body[8] bit 7` = Follow Me active flag (mirrors current FM state)
- `body[11]` = Indoor temperature T1 (FM sensor when FM=ON, own thermistor when FM=OFF)

The cycle has the same slots regardless of FM state. While Follow Me is
active, some of the status queries carry the temperature and are sent as a
pair (§3.5); otherwise only the _values_ in the 0xC0 response differ.

### 3.2 Event-driven R/T 0x40 Set injection (FM enable/disable)

When the operator presses a button on the KJR-120M (mode, setpoint, fan,
Follow Me toggle), the busadapter **inserts** a R/T 0x40 Set command into the
cycle. The injection creates an additional slot pair:

```
... busadapter → display 0x41 → display → busadapter 0xC1 ...
    busadapter → display 0x40 (Set) → display → busadapter 0xC0 (Status) ←── event-driven injection
    busadapter → display 0x93 → display → busadapter 0x93 ...
... busadapter → display 0x41 → display → busadapter 0xC0 ...  (regular cycle continues)
```

The R/T 0x40 Set (busadapter → display) carries all current settings (mode,
setpoint, fan, swing) plus the FM flag in `body[8]`. Each operator action
triggers one R/T 0x40 injection. **Between actions, no R/T 0x40 frames are
sent** — the FM enable flag (`body[8]=0x80`) is **not continuously reinforced**.

Session 7 timing confirms:
- **FM-ON, operator active** (t=29-44s): R/T 0x40 every ~2.5s (one per setpoint step)
- **FM-ON, operator idle** (t=67.3-174.9s): **zero** R/T 0x40 frames in 108 seconds
- **FM-OFF, operator idle** (t=469.1-516.0s): **zero** R/T 0x40 frames in 47 seconds
- **FM-ON, operator idle** (t=663.0-755.9s): **zero** R/T 0x40 frames in 93 seconds
- **FM-OFF, operator active** (t=755-762s): R/T 0x40 appears with each button press

### 3.3 Continuous R/T 0xC0 temperature reporting

After FM is enabled via R/T 0x40, the **room controller's sensor temperature**
is continuously reported in the R/T 0xC0 Status Response (display → busadapter)
in slot 4 of the idle cycle (~every 5.5s). This happens via the R/T 0xC0
`body[11]` field regardless of whether a R/T 0x40 Set was recently sent.

The full temperature path through the system:

```
room controller  →[XYE C6]→  busadapter  →[R/T]→  display  →[internal]→  mainboard
(FM temp sensor)              (relays)             (reports T1)           (own thermistor)
```

1. **XYE:** KJR-120M room controller sends its sensor temperature to the
   busadapter via XYE C6 byte[11] (direct Celsius, every XYE C3+C6 pair
   and periodic XYE C6 UPDATE every ~3-5 minutes)
2. **R/T:** Busadapter sends the temperature to the display board via R/T 0x41
   query (busadapter → display) with `body[4]=0x01` and `body[5]=T*2+50`.
   This is a **standard query** (`body[1]=0x81`, 38-byte frame) with the
   optCommand piggybacked in body[4] — not the extended query format
   (`body[1]=0x21`, 24-byte frame) documented in serial_protocol.md §3.1.4
   and community protocol research. The extended format never appears on the R/T bus.
3. **R/T:** The display board reflects the temperature in every R/T 0xC0
   response (display → busadapter, `body[11]` = `T*2+50`, ~every 5.5s
   continuously)
4. **Internal bus:** The display board also forwards T1 to the mainboard via the
   CN1 internal bus (display → mainboard). When Follow Me is active, T1
   **overrides** the mainboard's own thermistor — the mainboard uses the room
   controller's sensor as its control reference.

When Follow Me is disabled, the override is removed and T1 in R/T 0xC0
`body[11]` switches back to the mainboard's own thermistor reading (e.g., 21.5°C
in Session 7) in the direct reply or the next 0xC0 (§4.4).

**Summary of the two R/T Follow Me mechanisms:**
- **R/T 0x40 Set** (busadapter → display): carries the Follow Me **flag** in
  `body[8] bit 7` — event-driven, sent once per operator action
- **R/T 0x41 query** (busadapter → display): carries the Follow Me
  **temperature** in `body[4]=0x01, body[5]=T*2+50` — sent as a pair after
  nearly every 0x40 Set that carries the flag and otherwise only occasionally (§3.5)

### 3.4 Cross-bus synchronization of temperature updates

The R/T and XYE buses are **not synchronized**. When the room controller sends
a new temperature via XYE C6, the R/T 0xC0 and XYE C0 polling responses
reflect the change independently, on their own polling cycles.

**Session 5 — temperature change 11°C → 10°C (cross-bus timeline):**

```
t=10.33  XYE C0                       T1=11°C  (last XYE C0 at 11°C)
t=11.52  R/T 0x40  busadapter→display          (operator action, FM flag set)
t=11.58  XYE C6   M→S                 temp=10°C ← room controller sends new temperature
t=11.60  XYE C6   S→M                 response
t=11.72  R/T 0xC0 display→busadapter  T1=11°C  (R/T response still 11°C — old value)
t=11.97  R/T 0x93 busadapter→display            (ext status request)
t=12.20  XYE C0                       T1=11°C  (XYE C0 also still 11°C)
t=12.42  R/T 0x41 busadapter→display  body[4]=0x01 body[5]=0x46 (10°C) ← first R/T frame with new temp
t=13.40  XYE C0                       T1=11°C  (XYE C0 still 11°C)
t=13.78  R/T 0xC0 display→busadapter  T1=10°C  ← display reflects the new temp (1.4s after R/T 0x41)
t=14.00  XYE C0                       T1=11°C  (XYE C0 still at 11°C!)
t=14.60  XYE C0                       T1=10°C  ← XYE C0 finally catches up (3.0s after XYE C6)
```

The sequence shows:
1. **XYE C6** delivers 10°C from the room controller at t=11.58
2. **R/T 0x41** (busadapter → display) carries 10°C at t=12.42 — 0.84s after XYE C6
3. **R/T 0xC0** (display → busadapter) reflects 10°C at t=13.78 — 1.36s after R/T 0x41
4. **XYE C0** finally shows 10°C at t=14.60 — 3.0s after XYE C6

The R/T 0x41 is the first frame to carry the new temperature after the XYE C6
delivers it. The display board then reflects it in its next R/T 0xC0 response.
The XYE C0 polling response updates independently and happened to be slower in
this case. There is no synchronization mechanism between buses.

### 3.5 When the temperature frame is sent

The status query `41 81 00 FF` goes out once per ~5.5 s cycle, but only some
of those queries carry the Follow Me temperature (`body[4]=0x01`). Counts for
Sessions 3, 4, 5, 7, 10 and 12, R/T channel:

| Session | 0x40 Sets | Status queries | of which FM temperature | FM temperature within 3 s after a Set |
|---------|-----------|----------------|-------------------------|----------------------------------------|
| 3  | 3  | 10  | 6  | 6  |
| 4  | 9  | 37  | 16 | 16 |
| 5  | 4  | 24  | 10 | 8  |
| 7  | 61 | 232 | 96 | 90 |
| 10 | 8  | 139 | 10 | 6  |
| 12 | 4  | 123 | 2  | 2  |

The 140 temperature frames form 70 pairs, the two frames of a pair 1.16 s
apart. The display board answers only the second frame of each pair with a
0xC0; the first frame is unanswered in all 70 pairs, so the second frame may
be a retry. 64 pairs start 0.45 or 0.9 s after a 0x40 Set. Of the 71 Sets that carry
the flag, 64 get their own pair, 4 get none (Session 7: 13.95, 44.28, 453.62,
468.15 s), and for 3 the next pair belongs to a later Set. None of the 18 Sets
with the flag cleared is followed by a pair. The other 6 pairs each follow a
C6 UPDATE from the wall controller within 0.4 s, about every 3 min. Every pair
lies within 2.4 s after a C6 START or UPDATE, and the four flagged Sets
without a pair had no new C6, so the pair is probably the relay of each
controller report, slotted after the Set that the same button press produced.
**[Hypothesis]** While the 0xC0 response kept reporting Follow Me active, the gaps
between temperature frames reached 77 s and 83 s in Session 7 and 143 s in
Session 10; the plain status queries sent in between did not end Follow Me.
**[Confirmed]**

No temperature frame was sent while the most recent 0x40 Set had the Follow Me
flag cleared (all six sessions).

Sessions 1 and 6 contain a further 4 and 2 temperature frames on R/T (146 in
Sessions 1–15); they are not part of the counts above. Session 1 also has one
0xC0 (t=44.93 s) in which bit 7 goes from 1 to 0 and `body[11]` from 25.0 to
24.0 C without an R/T 0x40 Set. It is the first R/T status after a 0x40 Set
that the Wi-Fi stick sent on CN3 at 39.82 s. That Set changed the mode from
heat to auto with `body[8]` bit 7 = 1; its CN3 reply at 39.92 s already had
bit 7 = 0 with `body[11]` still at 25.0 C. No temperature frame followed until
the R/T Set at 56.18 s, and the stick's next Set (46.09 s) went out with bit 7
= 0. Session 13 shows the same at 24.45 s after a mode change by IR remote
(bit 7 1→0, `body[11]` 24.0→21.0 C, no Set and no temperature frame in that
session). Both fit §4.5: after a mode change Follow Me ends unless a
temperature frame follows. **[Hypothesis]**

---

## 4. Protocol Mechanism — Frame Details

### 4.1 Follow Me enable/disable — 0x40 Set body[8] bit 7 (busadapter → display)

The busadapter sends R/T 0x40 Set Status to the AC display board (start=0xAA,
direction: toACdisplay). When Follow Me is active, `body[8] bit 7 = 1` (0x80).
When disabled, `body[8] bit 7 = 0`.

**FM enabled (t=468.15s, Session 7):**
```
aa bc 22 ac 00 00 00 00 00 03 02  40 01 69 66 00 00 00 30 80 00 00 00 ...
[start][dev][ln][app][--reserved--][p][mt] b0 b1 b2 b3 b4 b5 b6 b7 b8 b9
                                           ^Set              ^swing ^^ body[8]=0x80
                                                                       FollowMe=YES
```

**FM disabled (t=469.05s, Session 7):**
```
aa bc 22 ac 00 00 00 00 00 03 02  40 01 69 66 00 00 00 30 00 00 00 00 ...
                                                                ^^ body[8]=0x00
                                                                   FollowMe=NO
```

The only byte that changes between the two frames is `body[8]`: 0x80 → 0x00.
All other fields (mode, temperature, fan, swing) remain identical.

### 4.2 Follow Me readback — 0xC0 Response body[8] bit 7 (display → busadapter)

The AC display board responds with 0xC0 Status Response (start=0x55,
direction: fromACdisplay). The same bit 7 of body[8] reflects the current
Follow Me state.

**FM active (t=465.67s, Session 7):**
```
55 bc 28 ac 00 00 00 00 00 03 03  c0 01 49 66 7f 7f 00 00 80 00 00 62 3b ...
                                   ^RSP                         ^^ b8=0x80 FM=YES
                                                                      ^^ b11=0x62
                                                                 IndoorT=(98-50)/2=24.0C
```

**FM disabled (t=468.35s, Session 7):**
```
55 bc 28 ac 00 00 00 00 00 03 02  c0 01 69 65 7f 7f 00 00 00 00 00 62 3b ...
                                                            ^^ b8=0x00 FM=NO
                                                                 ^^ b11=0x62
                                                            IndoorT=24.0C (not yet switched)
```

### 4.3 0x40 Set carries setpoint, not FM temperature (busadapter → display)

The temperature field in the 0x40 Set (`body[2]` bits[3:0] + bit[4]) encodes the
**user setpoint**, not the Follow Me sensor temperature. Session 7 confirms this:

| Time | FM | Set Temp | FM Sensor | Mode |
|------|-----|----------|-----------|------|
| 3.91s | YES | 22.0 C | 23 C | Heat |
| 6.42s | YES | 20.0 C | 24 C | Heat |
| 8.93s | YES | 18.0 C | 24 C | Heat |
| 11.44s | YES | 16.0 C | 24 C | Heat |
| 29.23s | YES | 17.0 C | 24 C | Heat |

The setpoint changes (operator stepping through 22→20→18→16→17) while the FM
sensor temperature stays at 24 C (read from 0xC0 body[11]). The 0x40 Set does
not carry the FM room temperature at all — only the setpoint and the FM
enable/disable flag.

### 4.4 Indoor temperature (T1) source switch (in 0xC0, display → busadapter)

When Follow Me is active, `body[11]` in 0xC0 responses (display → busadapter) reports
the **Follow Me sensor temperature** (from the wall controller), not the indoor
unit's own thermistor. When Follow Me is disabled, T1 switches to the unit's
own sensor.

**Session 7 — FM disable at t=468s:**

| Time (s) | body[8] bit 7 | body[11] | Indoor Temp | Source |
|----------|---------------|----------|-------------|--------|
| 465.67 | 0x80 (FM=YES) | 0x62 | 24.0 C | KJR-120M wall controller sensor |
| 468.35 | 0x00 (FM=NO)  | 0x62 | 24.0 C | transitional (not yet switched) |
| 469.25 | 0x00 (FM=NO)  | 0x5D | 21.5 C | indoor unit's own thermistor |
| 469.70+ | 0x00 (FM=NO) | 0x5D | 21.5 C | indoor unit's own thermistor |

The temperature source switch happens within **one R/T polling cycle** (~1s)
after the FM flag clears. The 2.5 C drop (24 → 21.5 C) is consistent with the
KJR-120M reading the room near the controller (warmer area) while the indoor
unit's thermistor reads a lower ambient.

**Session 4 — FM active at 13 C (constant):**

| body[11] | Indoor Temp | Expected (FM sensor) |
|----------|-------------|---------------------|
| 0x4C     | 13.0 C      | 13 C (matches KJR-120M display) |

**Session 5 — FM active, controller outside (temp drifting):**

| Time (s) | body[11] | Indoor Temp | KJR-120M display |
|----------|----------|-------------|-------------------|
| 1.52     | 0x48     | 11.0 C      | ~11 C             |
| 13.78    | 0x46     | 10.0 C      | ~10 C             |

The indoor unit's own thermistor read ~15 C during this session, but body[11]
tracked the wall controller's sensor (11 → 10 C), confirming T1 is the Follow
Me source, not the unit's local sensor.

**Session 8 — FM disabled (control group):**

| body[8] bit 7 | body[11] | Indoor Temp | Source |
|---------------|----------|-------------|--------|
| 0x00 (FM=NO) throughout | varies | 27.0 C | indoor unit's own thermistor |

**Disable latency — every 0x40 Set that cleared the flag while Follow Me was active (Sessions 3, 4, 5, 7, 10, 12):**

| Session | 0x40 Set, body[8] bit 7 = 0 | First 0xC0 with own thermistor | body[11] before → after |
|---------|-----------------------------|--------------------------------|-------------------------|
| 7  | 175.81 s | 176.01 s | 24.0 → 28.5 C |
| 7  | 469.05 s | 469.25 s | 24.0 → 21.5 C |
| 7  | 518.58 s | 519.68 s | 24.0 → 21.0 C |
| 7  | 755.89 s | 756.53 s | 24.0 → 20.5 C |
| 10 | 347.37 s | 353.49 s at the latest | 24.0 → 24.5 C |
| 10 | 367.28 s | 367.92 s | 24.0 → 24.5 C |

The first 0xC0 after the Set (0.2 s later) can still carry the Follow Me value;
the one after it carries the thermistor value. In five of six cases the switch
is complete within 1.1 s. In the first Session 10 case the two values are only
0.5 C apart, and the table lists the first response that differs. **[Confirmed]**

### 4.5 0xC0 directly after a Set can report bit 7 = 0

In 12 cases a 0x40 Set had `body[8] bit 7 = 1`, and the 0xC0 response that
followed it 0.2 s later had `body[8] bit 7 = 0`:

| Situation | Cases | 0xC0 bit 7 directly after |
|-----------|-------|---------------------------|
| Set changes the operating mode (`body[2]` bits 7:5), Follow Me active before | 6 (Session 7: 174.91, 178.77, 468.15, 597.34, 599.85, 602.36 s) | 0 in all 6 |
| Set changes the mode and is the first with the flag after a Set without it | 3 (Session 7: 176.26, 516.07, 584.04 s) | 0 in all 3 |
| Set keeps the mode and is the first with the flag after a Set without it | 3 (Session 4: 40.01 s; Session 10: 354.19 s; Session 12: 627.56 s) | 0 in all 3 |
| Set keeps the mode, Follow Me active before (setpoint, fan and similar) | 59 (Sessions 3, 4, 5, 7, 10) | 1 in all 59 |

In 10 of the 12 bit-7-=-0 cases the two temperature frames followed within
3 s, and the next 0xC0 (about 2 s after the Set) reported bit 7 = 1. In
the other two (174.91 and 468.15 s) the next Set cleared the flag instead.
Where Follow Me had been active before the Set, `body[11]` kept the Follow Me
value in the bit-7-=-0 response.

Reading: the 0xC0 bit 7 turns on only in a reply to a temperature frame. The
bit-7-=-0 response is always the direct reply to the Set, 0.2 s after it, and
the temperature pair starts 0.45 to 0.9 s after the Set, so the captures do
not show whether the flag alone would turn the bit on after more than 0.2 s.
Of the six mode-change cases with Follow Me active, two (174.91 and 468.15 s)
coincide with a C6 STOP on the controller bus (§6.2); four have no other
explanation. One further case is on CN3: the Wi-Fi stick's mode-change Set
in Session 1 (39.82 s, §3.5) was answered with bit 7 = 0 as well.
**[Hypothesis]**

---

## 5. R/T Follow Me Temperature Frame — Standard Query Variant

The Follow Me temperature on the R/T bus is carried by **R/T 0x41 query
(busadapter → display)** with `body[4]=0x01, body[5]=T*2+50`. This uses the
**standard query format** (`body[1]=0x81`, 38-byte frame) — not the extended
query format (`body[1]=0x21`, 24-byte frame) documented in serial_protocol.md
§3.1.4 and community protocol research.

### 5.1 R/T 0x41 query variants (Session 7, complete)

| body[1] | body[2] | body[3] | body[4] | Count | Purpose |
|---------|---------|---------|---------|-------|---------|
| 0x81 | 0x00 | 0xFF | 0x00 | 136 | R/T standard status query → R/T 0xC0 |
| 0x81 | 0x01 | 0x41 | 0x00 | 120 | R/T group page 0x41 → R/T 0xC1 |
| 0x81 | 0x01 | 0x42 | 0x00 | 115 | R/T group page 0x42 → R/T 0xC1 |
| 0x81 | 0x01 | 0x43 | 0x00 | 109 | R/T group page 0x43 → R/T 0xC1 |
| 0x81 | 0x00 | 0xFF | **0x01** | 96 | **R/T Follow Me temp** (`body[5]=T*2+50`) → R/T 0xC0 |

The Follow Me variant is identical to the standard status query (`b2=0x00,
b3=0xFF`) except `body[4]=0x01` and `body[5]` carries the encoded temperature.
No other optCommand values (0x02–0x06) were observed on the R/T bus.

### 5.2 Discrepancy with UART documentation

Protocol_serial.md §3.1.4 states that in the standard 0x41 query
(`body[1]=0x81`), body[4] is "0x00 (unused)". The optCommand field is
documented only for the extended 0x41 (`body[1]=0x21`). **The R/T bus
contradicts this**: it uses the standard format with `body[4]` repurposed to
carry the optCommand.

The extended query format (`body[1]=0x21`) was **never observed** on the R/T
bus in any session. All R/T 0x41 frames use `body[1]=0x81`.

### 5.3 Verification across sessions

| Session | Follow Me state | R/T 0x41 body[4]=0x01 | body[5] | Decoded temp | Expected |
|---------|----------------|----------------------|---------|-------------|----------|
| 4 | ON (13°C) | 16 frames | 0x4C | 13°C | 13°C |
| 5 | ON (11→10°C) | 10 frames | 0x48→0x46 | 11→10°C | 11→10°C |
| 7 | ON, with several OFF/ON toggles (24°C) | 96 frames | 0x62 | 24°C | 24°C |
| 8 | OFF (never active) | **0 frames** | — | — | correct |

Session 8 (Follow Me never active) has zero `body[4]=0x01` frames — confirming
this variant only appears when Follow Me is active. All 96 frames in Session 7
follow a 0x40 Set that carried the flag; none was sent after a Set that cleared
it (§3.5). An earlier version of this document counted 22 "stale" frames after
the disable; the byte-level re-parse does not reproduce them.

### 5.4 Wi-Fi UART — no active Follow Me temperature observed

No capture session (1–15) contains a Follow Me temperature frame
(`body[4]=0x01`) on the CN3 UART. The dongle does send ordinary 0x41 queries
there in Sessions 1, 8, 10, 11 and 12 (status `41 81 00 FF 00`, group pages
`41 21 01 44/45`, display toggle `41 61 00 FF 02`). Follow Me was driven from
the wall controller in every session, so no temperature frame was sent on
CN3. The stick's own 0x40 Sets there carry bit 7 as last reported in the
status (Sessions 1 and 10); §3.5 describes the one CN3 mode change.

---

## 6. Cross-Bus Translation: XYE C6 → R/T 0x40

### 6.1 Translation mapping

| XYE event | R/T equivalent | Direction | Mechanism |
|-----------|---------------|-----------|-----------|
| C6 START (byte[10]=0x46) | R/T 0x40 Set `body[8]` bit 7 = 1 | busadapter → display | Follow Me flag relay |
| C6 STOP (byte[10]=0x44) | R/T 0x40 Set `body[8]` bit 7 = 0 | busadapter → display | Follow Me flag relay |
| C6 byte[11] = room temp (direct C) | R/T 0x41 `body[4]=0x01, body[5]=T*2+50` | busadapter → display | Temperature relay (encoding conversion) |
| C6 UPDATE (byte[10]=0x42) | R/T 0x41 `body[4]=0x01` with updated temp | busadapter → display | Periodic temperature refresh |
| (all of the above) | R/T 0xC0 `body[11]` = T * 2 + 50 | display → busadapter | Display reflects T1 back continuously |

The busadapter performs three functions:
1. **Follow Me flag relay**: XYE C6 START/STOP → R/T 0x40 `body[8]` bit 7 (busadapter → display)
2. **Temperature relay**: XYE C6 room temp → R/T 0x41 `body[4]=0x01, body[5]=T*2+50` (busadapter → display)
3. **Encoding conversion**: XYE uses direct Celsius in C6 byte[11]; R/T uses `T * 2 + 50` in both 0x41 body[5] and 0xC0 body[11]

### 6.2 Timing and asynchronous relay

The R/T bus and XYE bus are **not synchronized**. The R/T bus polls on its own
cycle, independent of XYE. Frame-level timing analysis from Session 7:

**R/T polling pattern:**
- Each R/T request→response pair (busadapter → display → busadapter) takes ~0.2s
- Pair-to-pair interval is ~0.9–1.2s; full cycle ~5.5s
- The R/T bus uses a multi-slot cycle: R/T 0x41 queries + R/T 0xC0/0xC1 responses + R/T 0x93 ext status, with R/T 0x40 Set injected only on operator actions

**Cross-bus relay delay — FM disable event (Session 7, t=468s):**

```
t=465.67  R/T  display→busadapter  0xC0  FM=YES  (last FM-active response)
t=468.15  R/T  busadapter→display  0x40  FM=YES  (Set in-flight — busadapter hasn't processed XYE C6 STOP yet)
t=468.20  XYE  C6 M→S        STOP          (KJR-120M sends C6 STOP on XYE bus)
t=468.22  XYE  C6 S→M        response      (adapter board acknowledges STOP)
t=468.35  R/T  display→busadapter  0xC0  FM=NO   (display responds FM=NO — 0.15s after C6 STOP)
t=469.05  R/T  busadapter→display  0x40  FM=NO   (busadapter sends updated FM=NO — 0.85s after XYE C6 STOP)
t=469.25  R/T  display→busadapter  0xC0  FM=NO   (confirmed, stays NO from here)
```

**Key observations:**
- The R/T 0x40 (busadapter → display) at t=468.15 was already in-flight when the XYE C6 STOP arrived at t=468.20 — it still carries FM=YES (stale state)
- The R/T 0xC0 (display → busadapter) at t=468.35 shows FM=NO 0.15s after the XYE C6 STOP. It is the direct reply to the mode-change Set at t=468.15; such replies carry bit 7 = 0 (§4.5, and the note at the end of this section)
- The busadapter updates its R/T 0x40 Set to FM=NO at t=469.05, 0.85s after the XYE C6 STOP
- **Typical relay delay: 0.8–0.9s** (one R/T polling cycle)
- A R/T 0x40 Set sent before a XYE C6 event reflects the previous state (the Set at t=468.15 precedes the C6 STOP)

**Brief FM toggle (Session 7, t=175s):**

```
t=174.91  R/T  busadapter→display  0x40  FM=YES  (in-flight before C6 STOP)
t=174.97  XYE  C6 M→S        STOP
t=175.11  R/T  display→busadapter  0xC0  FM=NO   (display responds FM=NO, 0.14s later)
t=175.81  R/T  busadapter→display  0x40  FM=NO   (busadapter relays FM=NO, 0.84s later)
t=176.01  R/T  display→busadapter  0xC0  FM=NO
t=176.17  XYE  C6 M→S        START         (re-enabled 1.2s later)
t=176.26  R/T  busadapter→display  0x40  FM=YES  (busadapter relays FM=YES, 0.09s later — fast!)
t=176.46  R/T  display→busadapter  0xC0  FM=NO   (direct reply to the Set: bit 7 = 0, §4.5)
t=177.37  XYE  C6 M→S        START         (reinforcement)
t=178.52  R/T  display→busadapter  0xC0  FM=YES  (reply to the second temperature frame, 2.3s after first START)
```

This shows the asymmetric timing: the busadapter can relay a XYE C6 START into a
R/T 0x40 very quickly (0.09s) if the R/T cycle happens to align. The 0xC0
reports Follow Me active only in the reply to the second temperature frame
(§4.5), about 2 s after the Set.

**Note on the "FM=NO before the Set" responses.** The 0x40 Sets at t=468.15
and t=174.91 both change the operating mode. All nine mode-change Sets in
Session 7 are answered with bit 7 = 0 (§4.5); four of them have no C6 STOP or
first-enable nearby. The 0xC0 at t=468.35 and t=175.11 can therefore be
explained by the mode change, without the display board having seen the XYE
event. The display board has no XYE connection in the topology of §2.
**[Hypothesis]**

---

## 7. Follow Me Lifecycle on R/T Bus

### 7.1 Activation (START)

1. Operator enables Follow Me on the KJR-120M wall controller
2. **XYE:** KJR-120M sends C6 to the busadapter with byte[10]=0x46 (START), byte[11]=room temp in direct Celsius
3. **XYE:** Busadapter receives XYE C6, sets its internal FM flag, stores the room temperature
4. **R/T:** Busadapter sends the next R/T 0x40 Set (busadapter → display) with `body[8] bit 7 = 1` (0x80) — FM enabled
5. **R/T:** Display board responds with 0xC0 (display → busadapter) — `body[8] bit 7` is still 0 in this direct reply (§4.5)
6. **R/T:** Busadapter sends the 0x41 temperature pair (`body[4]=0x01, body[5]=T*2+50`); the reply to the second frame has `body[8] bit 7 = 1` (FM active) and `body[11]` = FM sensor temperature

### 7.2 Steady state

- **R/T:** The 0x40 Set (busadapter → display) with `body[8]=0x80` is **not continuously
  repeated**. It only appears when the operator changes a setting (mode/fan/setpoint).
  Between actions: zero R/T 0x40 frames.
- **R/T:** The display board retains the FM state internally once it is active
  (after the temperature frames, §4.5) — it does not need the 0x40 repeated.
- **R/T:** The 0xC0 Status Response (display → busadapter) **is** continuous (~every 5.5s,
  part of the idle R/T polling cycle). It always carries the current FM flag in
  `body[8] bit 7` and the FM sensor temperature in `body[11]`.
- **XYE:** Every operator action triggers a C3+C6 START pair on the XYE bus.
  Periodic XYE C6 UPDATE (every ~3-5 minutes) refreshes the temperature.
- **XYE→R/T:** When the busadapter receives a XYE C6 UPDATE, it relays the
  updated temperature in the next R/T 0x41 query (busadapter → display) with
  `body[4]=0x01, body[5]=T*2+50`. The display board then reflects it in the
  next R/T 0xC0 response (display → busadapter) in `body[11]`.
- **R/T:** Between those events the status query is the plain one
  (`body[4]=0x00`). The display board keeps the last Follow Me temperature and
  keeps reporting Follow Me active; gaps of up to 143 s without a temperature
  frame were observed (§3.5). How long it would hold the value without any
  refresh was not captured.

### 7.3 Deactivation (STOP)

1. Operator disables Follow Me on the KJR-120M wall controller
2. **XYE:** KJR-120M sends C6 to the busadapter with byte[10]=0x44 (STOP)
3. **XYE:** Busadapter receives XYE C6, clears its internal FM flag
4. **R/T:** Busadapter sends the next R/T 0x40 Set (busadapter → display) with `body[8] bit 7 = 0` (0x00) — FM disabled
5. **R/T:** Display board responds with 0xC0 (display → busadapter) — `body[8] bit 7 = 0` (FM inactive); `body[11]` switches to the unit's own thermistor in this or the next 0xC0 (§4.4)
6. **R/T:** The T1 source switch in `body[11]` of the 0xC0 response (display → busadapter) happens within one R/T polling cycle (~1s)

---

## 8. Open Question Updates

### OQ-16: Follow Me at body[8] bit 7 of the 0x40 Set (Open → Confirmed)

The position of the Follow Me flag (`bodySense`) in the 0x40 Set command was
open; body[8] bit 7 was the candidate.

**Own hardware captures confirm body[8] bit 7 = Follow Me**:
- Session 7: R/T 0x40 body[8] transitions from 0x80 (FM=YES) to 0x00 (FM=NO)
  in exact correlation with XYE C6 STOP events
- Sessions 3-5: R/T 0x40 body[8]=0x80 consistently throughout all FM-active captures
- Session 8: R/T 0x40 body[8]=0x00 consistently when Follow Me is disabled
- Both R/T 0x40 Set (busadapter → display) and R/T 0xC0 Response (display →
  busadapter) show the same bit

**Resolution**: on the tested Midea XtremeSave Blue, body[8] bit 7 = Follow
Me. Other device types or firmware variants were not tested.

### OQ-17: localBodySense at body[9] bit 7 (Unknown → Not Observed)

`serial_protocol.md` §3.2 lists R/T 0xC0 `body[9] bit 7 = localBodySense` (unit's
own body-sense active). This was not specifically tested but R/T 0xC0 body[9]
was consistently 0x00 in Session 7 captures regardless of Follow Me state. May
require a unit with built-in occupancy/body-sense detection to observe.

---

## 9. Evidence Summary

| Finding | Sessions | Confidence |
|---------|----------|------------|
| R/T 0x40 Follow Me flag: `body[8]` bit 7 (busadapter → display) | 3, 4, 5, 7, 8 | **Confirmed** |
| R/T 0xC0 Follow Me readback: `body[8]` bit 7 (display → busadapter) | 7, 8 | **Confirmed** |
| R/T 0x41 Follow Me temp: `body[4]=0x01, body[5]=T*2+50` (busadapter → display) | 4, 5, 7, 8 | **Confirmed** |
| R/T 0x41 uses standard format (`body[1]=0x81`), not extended (`body[1]=0x21`) | 4, 5, 7, 8 | **Confirmed** |
| R/T 0xC0 `body[11]` T1 = FM sensor when Follow Me active (display → busadapter) | 4, 5, 7 | **Confirmed** |
| R/T 0xC0 `body[11]` T1 = mainboard thermistor when Follow Me disabled | 7, 8 | **Confirmed** |
| R/T 0x40 Set is event-driven, not continuous (busadapter → display) | 4, 7 | **Confirmed** |
| R/T 0x40 Set carries setpoint, not Follow Me temperature | 7 | **Confirmed** |
| R/T 0xC0 response repeats every ~5.5s (display → busadapter, idle cycle) | 4, 7 | **Confirmed** |
| R/T 0x41 FM temperature is sent as a pair (1.16 s apart, only the second answered) after 64 of 71 flagged 0x40 Sets and after periodic controller reports; FM stays active across gaps of up to 143 s | 3, 4, 5, 7, 10, 12 | **Confirmed** |
| No R/T 0x41 FM temperature after a 0x40 Set that cleared the flag | 3, 4, 5, 7, 10, 12 | **Confirmed** |
| 0x40 Set with the flag cleared: 0xC0 `body[11]` back on the thermistor within 1.1 s in 5 of 6 cases | 7, 10 | **Confirmed** |
| 0xC0 directly after a mode-change Set or a first-enable Set reports bit 7 = 0 until the temperature frames follow; same on CN3 in Session 1 | 1, 4, 7, 10, 12 | **Hypothesis** |
| CN3 UART: no Follow Me temperature frame in any session; ordinary 0x41 queries present | 1–15 | **Observed** |
| XYE→R/T relay delay: ~0.8-0.9s (one R/T cycle) | 7 | **Observed** |
| A R/T 0x40 Set sent just before a XYE event still carries the previous flag | 7 | **Observed** |
| ~~No R/T 0x41 optCmd=0x01 on R/T bus~~ | — | **Corrected** (searched for wrong format) |

---

## 10. Architecture Diagram

```
KJR-120M                    busadapter                       AC display board
  (wall controller)          (R/T master)                    (R/T slave)
        |                         |                               |
        |--- XYE C6 START ------>|                               |
        |    byte[10]=0x46       |--- R/T 0x40 Set (0xAA) ------>|  Follow Me flag
        |    byte[11]=room_temp  |    body[8]=0x80 (FM=YES)      |
        |                        |                               |
        |                        |--- R/T 0x41 Query (0xAA) ---->|  Follow Me temperature
        |                        |    body[4]=0x01               |
        |                        |    body[5]=room_temp*2+50     |
        |                        |                               |
        |                        |<-- R/T 0xC0 Response (0x55) --|  continuous readback
        |                        |    body[8]=0x80 (FM=YES)      |
        |                        |    body[11]=room_temp*2+50    |
        |                        |                               |
        |--- XYE C6 UPDATE ----->|--- R/T 0x41 Query (0xAA) ---->|  updated temperature
        |    byte[10]=0x42       |    body[4]=0x01               |
        |    byte[11]=new_temp   |    body[5]=new_temp*2+50      |
        |                        |                               |
        |--- XYE C6 STOP ------>|--- R/T 0x40 Set (0xAA) ------>|  Follow Me flag clear
        |    byte[10]=0x44       |    body[8]=0x00 (FM=NO)       |
        |                        |                               |
        |                        |<-- R/T 0xC0 Response (0x55) --|  T1 switches source
        |                        |    body[8]=0x00 (FM=NO)       |
        |                        |    body[11] → own thermistor  |
        |                        |                               |
        |  (FM disabled)         |--- R/T 0x41 Query (0xAA) ---->|  body[4]=0x00 (no FM temp)
        |                        |    normal idle cycle           |
```

While Follow Me is active, the 0x41 with `body[4]=0x01` is not sent in every
cycle: it follows nearly every flagged 0x40 Set as a pair and otherwise appears
only occasionally (§3.5). The idle cycle in between uses `body[4]=0x00`.

Note: The R/T bus is asynchronous relative to XYE. The busadapter relays each
XYE C6 event on the next R/T polling slot (~0.8-0.9s delay). In-flight R/T
frames sent before a XYE C6 event carry the previous state.

---

## Appendix A — Alternative Follow Me Paths

### A.1 IR path

ESPHome's midea component (dudanov/esphome, open-source) sends Follow Me via
**IR transmission**, not serial. It constructs an IR frame containing the
temperature and transmits it via an IR LED, emulating a physical Midea remote.
This bypasses the serial bus entirely. The IR approach does not require a
wired controller or busadapter.

### A.2 UART extended query — not yet captured

The serial protocol documentation (serial_protocol.md §3.1.4.6) describes a
UART Follow Me temperature push using the **extended 0x41 query** format
(`body[1]=0x21`, 24-byte frame, `body[4]=0x01, body[5]=T*2+50`). This is the
form documented for the Wi-Fi path in community protocol research.

Comparison with the R/T variant we captured:

| Aspect | R/T (own captures) | UART extended (documented, not captured) |
|--------|-------------------|----------------------------------------|
| body[1] | `0x81` (standard query) | `0x21` (extended query) |
| Frame length | 38 bytes | 24 bytes |
| body[4] | `0x01` (optCommand) | `0x01` (optCommand) |
| body[5] | `T * 2 + 50` | `T * 2 + 50` |
| Temperature encoding | identical | identical |
| Response | 0xC0 status | 0xC1 extended state |

The payload encoding is the same — only the frame format and expected response
differ. We have not captured the UART extended variant: Follow Me was driven
from the wall controller in every session, never from the app (§5.4).

No capture session contains a Follow Me temperature frame on the CN3 UART in
either form; all 146 frames in Sessions 1–15 are on the R/T channel. Separately from these
captures, the `blaueis-libmidea` gateway sends the standard-query form
(`body[1]=0x81`, `body[4]=0x01`) on CN3 together with the 0x40 flag, and the
unit accepts it; see that project's documentation. Whether this unit accepts
the `0x21` form on CN3 has not been tested. The query sweep in Session 14
used a different byte layout (`body[3]=0x00`) and did not include
optCommand 0x01, so it does not answer that question.
