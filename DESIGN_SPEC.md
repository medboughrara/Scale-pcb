# Chicken Scale PCB: Design Specification and Power Report (rev 5, updated to the built board)

Battery-powered Wi-Fi/MQTT scale for weighing chickens on a farm. 2 strain load cells, user's LG HG2 18650 cell, >= 40 days continuous.
**[DS]** = read from the manufacturer datasheet. **[EST]** = engineering estimate, to be measured on the prototype.

## 1. Use case and decisions

| Topic | Decision |
|:--|:--|
| Animal | Chickens step on and off by themselves. Design case 500 visits/day, limit 900/day |
| Load cells | 2 x 10 kg, 4-wire full bridge, 2 mV/V, 350 ohm to 1 kohm, sealed (IP65 or better), one at each end of the platform |
| Battery | **1 x LG HG2 18650 (LGDBHG21865), 3000 mAh, bare cell**, in an on-board holder. The other cells are charged spares: swapping takes seconds |
| Why not 2 cells in parallel | Two bare cells inserted at different charge, or one reversed, drive tens of amps into each other. In a dusty barn that is a fire risk. It would also exceed the charger's 10 h timer |
| Environment | Ammonia, H2S, dust, humidity, about -10 to 45 C. See section 6 |

## 2. Architecture

```
USB-C 5V -> TVS -> BQ24090 charger (NTC at the cell) -> VBAT -+-> RT9080-33 (3V3) -> ESP32-C6, ADS122C04
                                                              |     ^ EN from TPS3839G33 (off below 3.08 V)
                                                              +-> LP5907-3.0 (EXC, gated) -> both bridges + ADC REFP
18650 holder -> fuse -> reverse-polarity switch (Q1/Q2) ------+-> MAX17048 fuel gauge
Cell A -> ESD -> RC -> AIN0/AIN1 \
Cell B -> ESD -> RC -> AIN2/AIN3 -> ADS122C04 -> LP I2C (IO6/IO7) -> ESP32-C6 LP core -> wakes HP core -> Wi-Fi/MQTT
```

### 2.1 Load-cell front end: two independent channels

| Option | Verdict |
|:--|:--|
| **Two differential channels on one ADC (chosen)** | Each cell is calibrated separately, so the weight is right wherever the bird stands. A dead cell is detectable |
| Bridges paralleled into one channel | Position error when cells differ, needs trim resistors, one failure corrupts everything |

ADC: **ADS122C04**, 24-bit, PGA to 128, 2 differential inputs, REFP/REFN, I2C [DS].
- Single-cycle settling, so a wake sample needs one conversion (0.52 ms at 2 kSPS turbo).
- Power-down 0.4 uA typ, 8 uA max. Registers are retained.
- Works with the ESP32-C6 LP I2C controller in deep sleep. The C6 LP domain has no SPI.
- Ratiometric: EXC feeds both bridges and the ADC reference, so supply drift cancels.
- Weighing mode 20 SPS, gain 128: 0.46 uVpp noise on a 6 mV span, about 0.8 g on a 10 kg cell before averaging.

### 2.2 Wake and weighing without Wi-Fi

The ESP32-C6 **LP core** does all the weighing while the main core and radio are off.

1. **Poll, once per second.** EXC on, wait 0.5 ms, one conversion with AINP = AIN0 (A S+), AINN = AIN3 (B S-), gain 64, 2 kSPS turbo, EXC off. V(AIN0-AIN3) = (Va + Vb)/2 + constant, so one conversion senses total weight. Bridges are on about 1.2 ms. The constant is absorbed by a slow-tracking baseline. Range is +/-46.9 mV; the PGA rail limit is 162 mV (DS eq. 7). If a cell pair exceeds the range, firmware uses two conversions.
2. **Threshold** about 7 uV (6 sigma), roughly 24 g with 2 x 10 kg cells. Four repeats reject glitches.
3. **Weigh for 5 s** at 20 SPS, alternating both cells. Take the median, reject unstable readings (bird moving, two birds).
4. **Store** timestamp + weight A + weight B in LP memory. Return to polling. A bird that stays on the platform is weighed once.
5. **Publish by MQTT** in a batch: at most every 10 min while there are new weights, hourly heartbeat otherwise. The first weight after a quiet 10 min is sent at once.
6. **Auto-zero** when the platform is empty and stable, to remove droppings, litter and drift.
7. **Live mode** (raw stream over MQTT) on command, limited to 60 s per request on battery.
8. **Energy governor**: above 900 visits/day, or if the gauge falls behind plan, only a sample of visits is weighed.

Rejected: always-on bridge + comparator (17 mA), accelerometer wake (triggers on every bird walking past).

### 2.3 MCU: ESP32-C6-WROOM-1-N8

| Module pin | GPIO | Net | Notes |
|:--|:--|:--|:--|
| 6 | IO6 | SDA | LP_I2C_SDA, 4.7k to 3V3 |
| 7 | IO7 | SCL | LP_I2C_SCL, 4.7k to 3V3 |
| 27 | IO2 | EXC_EN | LP GPIO. LP5907 has an internal 1M pulldown, so it defaults off |
| 26 | IO3 | ADC_DRDY_N | LP GPIO, 100k to 3V3 |
| 9 | IO1 | BTN_TARE_N | LP GPIO wake, 100k to 3V3 + 100 nF. Tare also by MQTT |
| 8 | IO0 | USB_PG_N | LP GPIO wake on USB plug-in, 100k to 3V3 |
| 4 | IO4 | FG_ALRT_N | LP GPIO, 100k to 3V3 (strap pin, only affects SDIO timing) |
| 13 / 14 | IO12 / IO13 | USB_DN / USB_DP | 33 ohm series, D3 on the connector side of them |
| 16 | IO18 | LED_STAT | Active only while awake |
| 15 | IO9 | BOOT_N | Button, 10k to 3V3 |
| 10 | IO8 | strap | 10k to 3V3, needed for download mode |
| 24 / 25 | RXD0 / TXD0 | UART0 | Debug header |
| 3 | EN | EN | 10k + 1 uF, reset button |

Unused: IO5, IO10, IO11, IO15, IO19 to IO23. IO15 is a JTAG strap that the chip ignores with default eFuses [DS table 3-7], so it stays open. ADC RESET tied to 3V3, A0/A1 to GND (address 0x40).

### 2.4 Power

| Block | Part | Why |
|:--|:--|:--|
| Cell holder | Keystone 1042, SMT, gold-flash contacts | Fits 65.0 x 18.3 mm HG2. Gold resists the barn air. Two cable-tie slots hold the cell when birds land |
| Charger | BQ24090DGQR, 4.2 V, 491 mA (RISET 1k + 100R in series), termination 49 mA (PRETERM 2k) | About 7.6 h, inside the 10 h timer. <= 1 uA battery drain unplugged [DS] |
| Charge temperature | NCP18XH103F03RB 10k NTC beside the holder, on TS | HG2 may only be charged at 0 to 50 C [DS]. BQ24090 stops outside its 0 to 45 C window [DS]; calculated trip points with this NTC are 3 C and 41 C. Its TS current fold-back keeps a frozen NTC (up to 258k) from disabling the check [DS] |
| 3V3 LDO | RT9080-33GJ5, 600 mA | Iq 2 uA typ / 4 max [DS]. No switching noise beside a 6 mV signal |
| Hard battery cut-off | TPS3839G33DBZR, 3.08 V (3.00 to 3.13 V), drives RT9080 EN | 150 nA typ [DS]. Restarts by itself with a fresh cell. After cut-off about 6 uA remains, so a forgotten cell takes well over a year to reach 2.5 V [EST] |
| Excitation | LP5907MFX-3.0, gated | 0.2 uA typ off [DS]. Current-limits a shorted or pecked load-cell cable |
| Gauge | MAX17048G+T10 | 3 to 4 uA hibernate [DS] |

**No battery protection IC.** The TI BQ297xx, ABLIC S-8261 and Diodes AP9101C datasheets all warn that discharge may not start after a new cell is inserted until a charger is connected, so a swapped scale could look dead. The Diodes auto-wake versions avoid this but are "not recommended for new design". The fuse, the 3.08 V cut-off, the charger limits and the NTC cover the same faults, except a shorted charger IC (see section 6).

**Low-battery steps (resting VBAT).** Path resistance about 0.24 ohm worst case (cold aged cell 120 mohm [EST], contacts 30, fuse 45, Q1 16, copper 30), RT9080 maximum dropout scaled from 0.53 V at 600 mA, module minimum 3.0 V:

| Resting VBAT | Mode | Voltage needed | Spare |
|:--|:--|--:|--:|
| >= 3.50 V | TX power **must** be capped at 18 dBm and 802.11b rates disabled (module peak 295 mA [DS]) | 3.33 V | 0.17 V |
| 3.50 to 3.35 V | TX limited to 15 dBm (230 mA [EST]), low-battery alert sent | 3.26 V | 0.09 V |
| < 3.35 V | Final MQTT message, then sleep with polling stopped | | |
| < 3.08 V | TPS3839 turns 3V3 off (loaded VBAT at 3.35 V rest is 3.30 V, so it cannot trip early) | | |

3V3 bulk is 3x 22 uF 25 V 0805. VBAT has 1x 22 uF 25 V + 10 uF. Firmware keeps the normal sleep duty cycle on USB, so the charger can reach its 49 mA termination.

### 2.5 Protection

- **Reversed cell, including with USB plugged in.** An 18650 is easy to insert backwards.
  - Q1 PFET CSD25402Q3A: drain = cell side, source = VBAT, gate 100k to GND. **Its pinout is unusual [DS]: pins 1 to 3 are drain, pin 4 gate, pins 5 to 8 and the thermal pad are source (VBAT).**
  - Q2 MMDT3946 (NPN = pins 1 E, 2 B, 6 C; PNP = pins 4 E, 5 B, 3 C [DS]). NPN: emitter = cell side, base through 10k to GND, collector through 10k to the PNP base. PNP: emitter = VBAT, collector = Q1 gate, 100k base-emitter.
  - The NPN conducts only below about -0.6 V, so a low cell cannot latch Q1 off. No static current in normal use.
  - Insertion surge with USB on: 96 A ceiling from resistance alone, against 148 A pulsed rating [DS]. It takes 7 to 12 uC from VBAT (calculated, 50 to 100 nH loop, 0.45 us), about 0.5 V with the 22 uF + 10 uF fitted, so VBAT stays positive. No Schottky clamp: its leakage would add to sleep current.
- Fuse Littelfuse 0466002.NRHF, 2 A very fast, next to the holder: 30 mohm cold, breaks 50 A [DS] against about 37 A into a dead short. It opens fully, where a PTC would sit hot at over 100 C in a dusty box.
- ESD: TPD4E1U06 on E+, S+, S- of each load cell; USBLC6-2SC6 on USB data; SMF5.0A on VBUS.
- USB-C: separate 5.1k on CC1 and CC2.

## 3. Abs-max check

| Pin | Worst applied | Abs-max [DS] | OK |
|:--|:--|:--|:--|
| BQ24090 IN | 9.2 V (TVS clamp) | 12 V | yes |
| RT9080 VIN / EN | 4.24 V | 6.5 V | yes |
| TPS3839 VDD | 4.24 V | 7 V | yes |
| LP5907 VIN / EN | 4.24 V / 3.3 V | 6 V | yes |
| MAX17048 VDD, SDA/SCL | 4.24 V / 3.3 V | 6 V | yes |
| ADS122C04 AINx / REFP | 1.5 V / 3.0 V | AVDD + 0.3 V | yes |
| ESP32-C6 VDD33 / GPIO | 3.37 V | 3.6 V | yes, all pull-ups go to 3V3 |
| Q1 Vds / Vgs | 8.4 V / 4.24 V | 20 V / 12 V | yes |
| Q2 NPN Vceo / Vebo | 8.4 V / 4.24 V | 40 V / 6 V | yes |

The charge LED runs from VBUS through CHG# and is not wired to the MCU. No level shifters are needed.

## 4. Power budget (battery side)

### 4.1 Sleep

| Contributor | Typ uA | Worst uA |
|:--|--:|--:|
| ESP32-C6 deep sleep, LP timer + LP memory | 7 [DS] | 20 [EST] |
| RT9080 | 2 | 4 |
| MAX17048 hibernate | 4 | 5 |
| BQ24090 battery leakage | 1 | 1 |
| LP5907 off | 0.2 | 1 |
| ADS122C04 power-down | 0.4 | 8 |
| TPS3839 | 0.15 | 0.5 |
| **Static total** | **14.8** | **39.5** |
| Weight poll at 1 Hz, 350 ohm cells, 29.7 uC each | 29.7 | 29.7 |
| **Sleep average** | **45 uA** | **69 uA** |

### 4.2 Activity [EST]

| Item | Profile | Charge |
|:--|:--|--:|
| Weigh one bird | 5 s x 19.4 mA (bridges 17.1, ADC 0.7, LP core 1.6), radio off | 97 mC = 0.027 mAh |
| Connect + publish batch | 0.35 s x 40 mA + 3.0 s x 110 mA (weak barn signal) | 344 mC = 0.096 mAh |
| Failed connect | 10 s x 100 mA on 10 % of publishes | 1000 mC = 0.278 mAh |

### 4.3 Result

Winter: with another 25 % capacity lost to cold, the design case is 51 days and the 20 % margin holds up to about 570 visits/day. The governor lowers its limit from the gauge reading.

Usable: 3000 mAh x 0.80 (3.35 V cut-off [EST]) x 0.85 (ageing, cold) - 120 mAh self-discharge = **1920 mAh**.

| Scenario | mAh/day | Used in 40 d | Runtime | Margin |
|:--|--:|--:|--:|--:|
| Quiet: 100 visits/day, publish every 30 min, typ sleep | 9.7 | 387 | 198 d | +396 % |
| **Design: 500 visits/day, publish every 10 min (16 h) + hourly at night, worst sleep** | **28.0** | **1119** | **69 d** | **+72 %** |
| Busy: 1000 visits/day, same | 41.4 | 1658 | 46 d | +16 % |

About 940 visits/day still gives 40 days + 20 %, so the governor is set to **900/day**. For comparison, streaming 10 s over Wi-Fi for each of 500 visits would last about 9 days.

## 5. PCB

- 4 layers, 1.6 mm FR-4 Tg >= 150, 1 oz outer / 0.5 oz inner, **ENIG**, JLC04161H-7628 or equivalent. L1 signal + parts, L2 solid GND, L3 3V3 plane with a VBAT area under the power section, L4 signal + GND.
- Rules: 6/6 mil track/space, via 0.3/0.6 mm, copper to edge 0.3 mm. No blind or buried vias. As built: 0.2 mm smallest track, 0.18 mm smallest gap, 0.5 mm copper to edge, 270 vias.
- 100 x 70 mm, 4x M3 holes, all parts on top. Holder along one long edge. Antenna at the opposite edge with all-layer keepout, >= 15 mm from the steel cell. Load-cell terminals away from the antenna and charger.
- Sheets: 1 Power, 2 MCU + USB, 3 Load-cell front end.

## 6. Barn environment

- **Enclosure:** sealed IP65 or better **plastic** box (metal blocks Wi-Fi), at least 110 x 80 x 40 mm inside, cable glands, pressure-equalising vent. USB, buttons and cell stay inside.
- **Conformal coating** after test. Mask the cell holder contacts, USB, J3/J4, J5 and buttons. Vents let gas through, so the coating is what protects the copper.
- Dielectric grease on the cell contacts and J3/J4, and a desiccant bag in the box.
- **Sulphur-resistant resistors** (YAGEO AF0603), because H2S attacks ordinary silver terminations. ENIG, not silver or OSP finish.
- Load-cell cables in metal conduit or braid: birds peck at them.
- **Do not charge the cell in the barn.** Charge spares in an external charger or bring the box out. If the charger IC itself failed short, nothing else on the board would stop an overcharge.

## 7. BOM (key parts)

LCSC stock via jlcsearch, 2026-12-23. DigiKey not checked (no API credentials).

| Ref | MPN | Package | LCSC | Stock | ~USD |
|:--|:--|:--|:--|--:|--:|
| U1 | ESP32-C6-WROOM-1-N8 | module | C5366877 | 1 968 | 4.22 |
| U2 | ADS122C04IPWR | TSSOP-16 | C2872338 | 2 643 | 8.99 |
| U3 | LP5907MFX-3.0/NOPB | SOT-23-5 | C475492 | 40 036 | 0.30 |
| U4 | RT9080-33GJ5 | TSOT-23-5 | C841192 | 6 154 | 0.12 |
| U5 | BQ24090DGQR | MSOP-10-EP | C43306 | 1 321 | 0.78 |
| U6 | MAX17048G+T10 | TDFN-8 2x2 | C2682616 | 35 264 | 1.95 |
| U7 | TPS3839G33DBZR | SOT-23-3 | C485802 | 436 | 0.44 |
| Q1 | CSD25402Q3A | SON-8 3.3x3.3 | C111356 | 9 788 | 0.59 |
| Q2 | MMDT3946-7-F | SOT-363 | C151354 | 5 650 | 0.08 |
| D1, D2 | TPD4E1U06DBVR | SOT-23-6 | C124691 | 11 407 | 0.37 |
| D3 | USBLC6-2SC6 | SOT-23-6 | C7519 | 44 103 | 0.18 |
| D4 | SMF5.0A | SOD-123FL | C193402 | 348 409 | 0.03 |
| F1 | 0466002.NRHF, 2 A | 1206 | C3105 | 25 147 | 0.07 |
| RT1 | NCP18XH103F03RB | 0603 | C13564 | 641 861 | 0.05 |
| BT1 | Keystone 1042 (also DigiKey/Mouser) | SMT | C5249310 | 95 | 4.86 |
| J1 | USB4105-GF-A-120 | SMD + stakes | C5184243 | 5 366 | 0.92 |
| J3, J4 | DB125-3.5-4P-GN-S | THT 3.5 mm | C2757925 | 43 043 | 0.40 |
| J5 | PZ2.54-1X6P-H25 | THT 2.54 mm | C42431790 | 4 222 | 0.03 |
| SW1-3 | PTS645SM43SMTR92LFS | 6x6 SMD | C221880 | 7 094 | 0.29 |
| LED1, LED2 | 150060GS75000 green (LED1 status, LED2 charging) | 0603 | C5252984 | 5 936 | 0.27 |
| C bulk x4 | CL21A226MAQNNNE 22 uF 25 V | 0805 | C45783 | 4 143 356 | 0.24 |
| C 10u / 1u / 100n | CL10A106KP8NNNC / CL10A105KB8NNNC / CC0603KRX7R9BB104 | 0603 | C19702 / C15849 / C14663 | > 10 M | 0.02 |
| C filter 1n | C0603C102J5GAC7411 1 nF C0G | 0603 | C1864316 | 12 066 | 0.03 |
| C filter 10n | GRM1885C1H103JA01D 10 nF C0G | 0603 | C85973 | 718 234 | 0.04 |
| R | YAGEO AF0603FR-07 (anti-sulphur), all values | 0603 | various | > 300 | 0.01 |

ADC input filter per channel: 2x 1k, 10 nF C0G differential, 2x 1 nF C0G to GND. Parts about 27 USD per board. The HG2 cells are already owned.

## 8. Open items

1. Measure the Wi-Fi publish charge at the real barn location. It is an estimate.
2. HG2 capacity above 3.35 V is an estimate. Test each cell's real capacity: used or counterfeit cells may hold far less than 3000 mAh.
3. Scope Q1 during a reversed-cell insertion with USB on.
4. Done in Phase 2: every footprint checked against its drawing. Still check the + marking on the first real BT1 holder.

## 9. Review log

| Rev | Reviewer verdict | Outcome |
|:--|:--|:--|
| 1 | agy: FAIL | Accepted: reverse-protection latch-off, brownout margin, stock. Rejected with evidence: gate pulldown current, PGA clipping at 40.6 mV (eq. 7 gives 162 mV), NAU7802 (260 uA average), power-path charger |
| 2 | agy: PASS | 802.11b off made mandatory, X7R filter part removed. Q2 resistors cut to 10k to limit surge |
| 4 | agy: FAIL | Redesign for the farm: bare HG2 cell, NTC, 2.63 V cut-off, larger Q1, radio-off weighing, batching, coating |
| | rev 4 findings | Accepted: module TX current, slow PTC, low cut-off hysteresis, VBAT capacitance, AF resistors throughout, grease, IO15 note. Rejected with evidence: charger NTC trap and 55 C hot limit (BQ24090 section 9.3.15 and fold-back spec), phosphor-bronze holder (Keystone lists stainless steel), protection IC (see 2.4), Schottky clamp |
| 5 | agy: PASS, 0 blocking issues (sections 2.4, 2.5, 9) | Fuse, 3.08 V cut-off, 18 dBm cap |
