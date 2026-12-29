# BOM, Part Selection Rationale, & Schematic / 4-Layer PCB Review Checklist

All primary ICs and specialty parts below use verified JLCPCB / LCSC catalog part numbers (C-codes). **Before clicking order in Week 2**, always re-verify live stock and package rotation in JLCPCB's SMT Parts Library, because stock levels fluctuate weekly.

## Core Bill of Materials (JLCPCB / LCSC Friendly)

| Ref | Function | MPN / Spec | Package | LCSC Code | Qty | Unit (CAD)* | Why This Exact Part Was Chosen |
| :- | :- | :- | :- | :- | :- | :- | :- |
| U4 | Main MCU | `STM32G431CBT6` (170 MHz Cortex-M4F, 128 KB Flash, FDCAN) | LQFP-48 | `C529355` | 1 | \$5.50 | Same silicon as the QFN variant, but exposed gull-wing leads make oscilloscope probing, microscope inspection, and rework far easier. *(Tape & reel option: `STM32G431CBT6TR` `C37706925`.)* |
| U1 | 5V Buck Converter | `LMR36520ADDAR` (4.2V-65V in, 70V transient, 2A sync buck, 400 kHz) | HSOIC-8 (PowerPAD) | `C2879422` | 1 | \$3.20 | Rated to 65V operating (70V abs max) so it comfortably survives the `SMBJ28A` ~45.4V surge clamping voltage on a 24V rail without damage. *(Backups: `TPS54360DDAR` `C44377` 60V non-sync needing external Schottky; `LMR33630ADDAR` `C841384` 36V sync if paired with `SMBJ24A`.)* |
| U2 | 3.3V LDO | `AP2112K-3.3TRG1` (600 mA, 65 dB PSRR) | SOT-23-5 | `C51118` | 1 | \$0.35 | High power-supply rejection ratio cleans up 5V buck ripple before feeding the MCU, analog domain, and INA226. Very common JLCPCB part. |
| U3 | Current/Voltage Monitor | `INA226AIDGSR` (0-36V bus, 16-bit I2C, `ALERT` pin) | VSSOP-10 | `C49851` | 1 | \$2.80 | Handles 24V+ high-side sensing directly with a 16-bit ADC and includes a hardware open-drain `ALERT` pin that triggers an MCU EXTI interrupt in microseconds. |
| R_SHUNT | Current Shunt | `LR2512DS-3W-10mR-1%` (10 mOhm, 3W, 1%) | 2512 | `C500740` | 1 | \$0.55 | Low resistance dissipates only 0.25W at 5A continuous (well under its 3W rating) while giving 0.25 mA LSB resolution up to 8.19A full scale. |
| Q1, Q2 | Reverse-Polarity & High-Side Switch | `AOD4185` (P-Ch, -40V, -40A, ~15 mOhm) | TO-252 (DPAK) | `C400894` | 2 | \$0.45 | Using the same P-FET for both reverse-polarity protection and high-side load switching saves BOM unique-part fees and keeps conduction loss at ~0.38W per FET at 5A. |
| Q3 | High-Side Gate Driver | `2N7002` (N-Ch, 60V, 115 mA) | SOT-23 | `C8545` | 1 | \$0.05 | Cheap, universal JLCPCB Basic Part that safely level-shifts the 3.3V STM32 GPIO up to the 24V P-FET gate without risking MCU pin damage. |
| D1 | Input TVS Diode | `SMBJ28A` (28V standoff, ~45.4V clamp, 600W unidirectional) | SMB (DO-214AA) | `C28132` | 1 | \$0.20 | Clamps hot-plug inductance spikes and load transients on the 12V-24V input bus below ~45.4V, safely inside `LMR36520`'s 65V/70V limit. *(Note: for harsh automotive load dumps, step `AOD4185` and `INA226` up to 60V parts in Rev 2.0.)* |
| U6 | CAN Transceiver | `SN65HVD230DR` (3.3V, up to 1 Mbps) | SOIC-8 | `C12084` | 1 | \$1.40 | Native 3.3V supply means direct connection to STM32 `FDCAN1` pins with zero level shifting. *(Automotive 5V+VIO alternative: `TJA1051T/3`.)* |
| D_CAN | CAN ESD Array | `PESD2CAN` (dual bidirectional ESD diode) | SOT-23 | `C284078` | 1 | \$0.25 | Protects `CAN_H` and `CAN_L` against ±23 kV human-body ESD events from bare hands or harnesses plugged in on the lab bench. |
| U7 | USB-UART Bridge | `CH340N` (crystal-less USB to UART) | SOP-8 | `C2977777` | 1 | \$0.55 | Built-in oscillator eliminates a second crystal and drops straight onto `USART2` for DMA debug logging and Python telemetry backup. |
| L1 | Buck Inductor | Shielded power inductor, `15 uH`, Isat >= 3.5A, DCR < 60 mOhm | SMD 7x7 mm / 10x10 mm | Search JLCPCB | 1 | \$0.90 | Sized for `LMR36520` at 400 kHz (24V to 5V, 2A max, ~35% ripple). Shielded core keeps switching flux away from CAN and Kelvin traces. |
| D_FLY | Flyback Diode | `SS34` (40V, 3A Schottky) | SMA / SMB | Basic/Ext (verify) | 1 | \$0.15 | Gives inductive loads (relays, solenoids, motors) a low-voltage clamp path during high-side turn-off so negative voltage spikes do not destroy `Q2`. |
| D_Z1, D_Z2 | Gate Clamp Zeners | `BZT52C12` (12V, 500 mW Zener) | SOD-123 | Basic/Ext (verify) | 2 | \$0.08 | Clamps `|V_GS|` of both `AOD4185` P-FETs to 12V so a 24V (or 28V) supply never exceeds the MOSFET's ±20V absolute maximum gate rating. |
| U5 | SPI NOR Flash | `W25Q32JVSSIQ` (32 Mbit / 4 MB) + 6-pin expansion header | SOIC-8 | Verify in JLCPCB | 1 | \$0.85 | Stores Diagnostic Trouble Codes (DTCs), peak fault current, and voltage snapshots across complete power loss for black-box forensics. |
| Y1 | HSE Crystal | `24 MHz`, 10-20 ppm, 12 pF load cap | SMD 3225 (4-pin) | Basic/Ext (verify) | 1 | \$0.20 | Gives accurate clock stability required for 500 kbps CAN bit timing (internal HSI oscillator drifts too much over temperature for reliable CAN). |
| J_USB | USB-C Receptacle | 16-pin USB-C SMD (USB 2.0) | SMD | Verify in JLCPCB | 1 | \$0.35 | Modern debug port. Must use two separate `5.1 kOhm` resistors on `CC1` and `CC2` to advertise as a USB-C sink device. |
| J_IN, J_OUT, J_CAN | Screw Terminals | 5.08 mm 2-pin (>=15A) x2, 3.81/5.08 mm 3-pin x1 | Through-hole | Hand-solder locally / LCSC | 3 | \$0.80 | Rated cleanly for 10A-15A bench leads without melting. Hand-soldering them saves JLCPCB wave/manual assembly fees. |
| F1 | Input Fuse | 10A blade or 5x20 mm clip fuse holder (or Littelfuse PCB holder) | Through-hole / Holder | Local / LCSC | 1 | \$0.75 | Hard last-resort fire/trace protection in case of a catastrophic MOSFET short-to-ground failure. |
| Passives | Caps, Resistors, LEDs, Buttons, Headers, Test Points | 0603/0402 X7R caps (10uF 50V 1206, 22uF 16V, 1uF 16V, 100nF), 1% resistors (`49.9k`, `12.4k`, `10k`, `60.4`, `5.1k`, `4.7k`, `100k`), 2x tactile switches, 3x LEDs, SWD 5-pin, `J_TERM` jumper, 10x TP loops | Mixed SMD + THT | JLCPCB Basic Parts | Lot | ~\$3.50 | Prefer JLCPCB **Basic Parts** (no \$3 USD extended feeder fee each!). Use 1% thin-film resistors for `LMR36520` feedback and `60.4 Ohm` CAN split termination. |
| Tool | SWD Debugger | `ST-LINK V2` clone or `ST-LINK/V3MINIE` | External USB pod | Borrow / Local | 1 | \$0 to \$20 | Required to flash and single-step debug `STM32G431CBT6` over SWD. Borrow from UWindsor CEI lab or LARC for \$0, or buy one for ~\$12 to \$20 CAD. |

*\*Approximate per-board unit prices in CAD (assuming ~1.38 to 1.40 CAD/USD).*

## Realistic Total CAD Budget (Target: \$60 to \$120 CAD)

| Line Item | Qty | Est. Cost (CAD) | Notes |
| :- | :- | :- | :- |
| 4-Layer PCB Fab (100x80 mm, 1.6 mm, `JLC04161H-7628`) | 5 boards | \$10 to \$15 | JLCPCB 4-layer promo pricing (keep board <= 100x100 mm!) |
| JLCPCB Economy PCBA (Setup, stencil, assembly + feeder fees) | 2 assembled boards | \$28 to \$42 | Group passives as Basic Parts; extended fees are ~\$4 CAD per unique Extended IC |
| Electronic Components (for 2 assembled boards) | 2 kits | \$34 to \$40 | Covers the active ICs (including `LMR36520`) and passives table above |
| Local / DigiKey THT Hardware (Screw terminals, fuses, headers) | 2 sets | \$8 to \$12 | Or source from LCSC/AliExpress to trim shipping |
| Shipping + Taxes to Windsor, ON | 1 order | \$18 to \$25 | Economy/Global Direct Line takes ~10 to 14 days |
| **Core Project Total** | **2 working boards (+3 bare)** | **~\$98 to \$134 CAD** | Easily lands around **\$90 to \$120 CAD** if you keep unique Extended parts low (8 to 9 max) |
| *Debugger (Required to Flash):* `ST-LINK V2` or `ST-LINK/V3MINIE` | 1 unit | **\$0** (borrow) or **\$12 to \$20** | Borrow from UWindsor CEI lab or LARC for \$0 CAD, or buy your own USB pod |
| *Optional Lab Add-On:* USB-to-CAN Adapter (`CANable` / `CANtact`) | 1 unit | \$25 to \$35 | Lets your Python dashboard send real CAN frames on `CAN_H/L` (otherwise use `CH340N` USB-UART + loopback/second board!) |

**Budget Tip:** Because you get **2 assembled boards**, you can actually wire **Board 1 and Board 2 together over `CAN_H`/`CAN_L`** to prove real 2-node CAN bus communication without even buying a USB-to-CAN adapter if budget is tight!

## Key Circuit Sizing Math (Know These Numbers Cold)

1. **`LMR36520` Output Voltage Divider & Inductor Sizing:**
   - Internal reference `V_REF = 1.0 V` (verify from TI datasheet).
   - Pick 1% values `R_FBT = 49.9 kOhm`, `R_FBB = 12.4 kOhm`:
     `V_OUT = 1.0 * (1 + 49.9 / 12.4) = 5.024 V`.
   - Parallel resistance: `(49.9 * 12.4) / (49.9 + 12.4) = 9.93 kOhm` (right inside TI's 5k to 10k target window for noise immunity vs. idle draw).
   - Inductor sizing at `24V -> 5V`, `400 kHz`, `2A max`, `K = 0.35` ripple ratio:
     `L = ((24 - 5) / (400e3 * 0.35 * 2)) * (5 / 24) = 14.1 uH` -> select standard **`15 uH`** shielded inductor (`Isat >= 3.5A`, `DCR < 60 mOhm`).
2. **`INA226` 10 mOhm Shunt Calculations:**
   - Max differential shunt voltage range: `±81.92 mV`.
   - Full-scale measurable current: `81.92 mV / 0.010 Ohm = 8.192 A`.
   - Chosen `Current_LSB`: `8.192 A / 32768 = 0.00025 A` (`0.25 mA/bit`).
   - Calibration Register: `CAL = trunc(0.00512 / (Current_LSB * R_SHUNT)) = trunc(0.00512 / (0.00025 * 0.010)) = 2048` (`0x0800`).
   - Shunt power dissipation at 5A continuous: `P = I^2 * R = 25 * 0.010 = 0.25 W` (8% of 3W rating!).
3. **High-Side P-FET (`AOD4185`) Gate Clamp at 24V Input:**
   - Without a Zener clamp, pulling the gate to `GND` applies `V_GS = -24V`, which **exceeds** the `-20V` absolute max rating and punches through the gate oxide!
   - With `10 kOhm` series resistor + `12V` Zener from Source to Gate:
     - Gate sits at `24V - 12V = 12V` (`V_GS = -12V`, fully enhanced!).
     - Zener current: `(24V - 12V) / 10 kOhm = 1.2 mA` (`14.4 mW` dissipation).
4. **CAN Split Termination:**
   - `60.4 Ohm + 60.4 Ohm = 120.8 Ohm` (matches `120 Ohm` twisted-pair cable characteristic impedance).
   - Midpoint `4.7 nF` cap to `GND` shunts common-mode RF noise to ground (`f_c = 1 / (2 * pi * 30.2 * 4.7e-9) = 1.12 MHz`).

## Strict Schematic Review Checklist

Check every single item before switching to the PCB Layout Editor:

- [ ] **ERC Zero Errors:** Every electrical rule error resolved; every intentionally unused pin marked with a no-connect (`X`) flag.
- [ ] **Dual P-FET Orientations Verified:** Reverse-polarity FET (`Q1`) has **Drain** facing input (`+24V_FUSED`) and **Source** facing protected bus (`+24V_PROT`). High-side load switch (`Q2`) has **Source** facing `+24V_PROT` (after shunt) and **Drain** facing `LOAD_OUT`.
- [ ] **Gate Oxide Protection:** Both `Q1` and `Q2` have a `12V` Zener diode from Source to Gate (cathode to Source, anode to Gate) plus a pull-up resistor keeping them safely OFF until commanded.
- [ ] **Default-Safe Load State:** `LOAD_EN` has a `100 kOhm` pull-down to `GND` so the load stays OFF during STM32 reset, SWD flashing, or brown-out.
- [ ] **Buck Converter Ratings:** `LMR36520` (65V operating / 70V transient abs max) clears `SMBJ28A` ~45.4V surge clamp with >20V margin; input caps (`10 uF 1206 X7R`) rated **50V** minimum (63V optional if in stock) for DC bias headroom; `VCC` pin has `1 uF 16V` X7R cap; inductor `15 uH`, `Isat >= 3.5A`.
- [ ] **LDO Stability & Decoupling:** `AP2112K-3.3` has input and output ceramic caps (`1 uF` to `2.2 uF`) directly wired.
- [ ] **MCU Power & Reset:** Every `VDD` pin has its own `100 nF` cap; `VDDA` filtered with ferrite bead + `1 uF` / `10 nF`; `BOOT0` pulled down with `10 kOhm`; `NRST` has `100 nF` + reset button.
- [ ] **I2C Pull-Ups & Open-Drain `ALERT`:** `I2C1_SDA` and `I2C1_SCL` each have `4.7 kOhm` pull-ups to `+3V3`; `INA_ALERT` has a `10 kOhm` pull-up to `+3V3`.
- [ ] **True 4-Wire Kelvin Sense:** `ISENSE_P` and `ISENSE_N` tap inside the 2512 shunt pads and do NOT carry load current.
- [ ] **USB-C `CC` Resistors:** Two **separate** `5.1 kOhm 1%` resistors from `CC1 -> GND` and `CC2 -> GND`. No `VBUS` back-feed into `+5V`.
- [ ] **UART Crossover & CAN Logic:** `CH340N` powered at 3.3V (`V3` tied to `VCC`); `TX -> RX` and `RX -> TX` crossed properly; `SN65HVD230` `D -> FDCAN1_TX`, `R -> FDCAN1_RX`.
- [ ] **CAN Protection & Termination:** `PESD2CAN` sits right at the CAN terminal block; `120 Ohm` split termination (`2x 60.4 Ohm + 4.7 nF`) goes through a removable 2-pin jumper `J_TERM`.
- [ ] **Clocking:** `24 MHz` HSE crystal present (for accurate CAN bit timing) with properly calculated load caps.
- [ ] **Test Points & Probing:** At least 10 labelled test points (`TP1` to `TP10`) covering `+24V_PROT`, `BUCK_SW`, `+5V`, `+3V3`, `GND`, `LOAD_EN`, `LOAD_OUT`, `INA_ALERT`, `CAN_H`, `CAN_L`.

## Strict 4-Layer PCB Layout Review Checklist

Check every single item before generating Gerbers:

- [ ] **4-Layer Stackup Defined:** Configured in KiCad as `L1 (F.Cu): Signal`, `L2 (In1.Cu): Solid GND Plane`, `L3 (In2.Cu): Power Planes (+24V_PROT / +5V / +3V3)`, `L4 (B.Cu): Signal + Secondary GND`. Select JLCPCB `JLC04161H-7628` thickness profile.
- [ ] **Unbroken `L2` Ground Plane:** Zero high-speed traces or splits cutting directly beneath `STM32`, `CAN`, `I2C`, `SPI`, or the `LMR36520` buck converter (every signal needs a low-inductance return path straight below it!).
- [ ] **Buck Converter Hot Loop Minimized:** `LMR36520` input caps (`C_IN`) sit `< 2 mm` from `VIN` and `GND` pins with fat short copper pours and multiple `GND` vias directly to `L2`. Keep the `SW` copper island **small** (reduces radiated EMI antenna effect).
- [ ] **Quiet Analog Separation:** `INA226`, `24 MHz` crystal, and `VDDA` stay physically away from the `LMR36520` `SW` node and inductor `L1`. No traces routed underneath the crystal!
- [ ] **Decoupling Capacitor Placement:** Every `100 nF` decoupling cap sits **right beside** its IC power pin, with the trace passing *through the cap pad first* before entering the IC pin, and a short via directly to `L2 GND`.
- [ ] **Kelvin Sense Routing:** `ISENSE_P` and `ISENSE_N` start at the **inner edge** of the 2512 shunt pads (not the high-current copper pour!), routed side by side as a narrow matched pair straight to `INA226` `IN+` / `IN-`.
- [ ] **IPC-2152 High-Current Path Widths (1 oz external copper, ~10-20 C rise):**
  - 5A continuous: minimum **`>= 2.8 mm` (110 mil)** trace, or better yet use wide copper **polygon pours (`>= 4 mm`)** on `L1` (and mirror on `L4` stitched with vias if space allows) for `24V_IN`, `24V_FUSED`, `24V_PROT`, and `LOAD_OUT`.
  - 10A fault capacity: wide stitched pours (`>= 5 mm` total effective width or 2 oz copper upgrade if budget allows).
- [ ] **Thermal Via Grids:** Placed inside/around `AOD4185` DPAK (`TO-252`) drain tabs and the `LMR36520` `HSOIC-8` exposed ground PowerPAD (`0.3 mm` drill / `0.6 mm` pad, tented or plugged per JLCPCB rules; watch paste stencil coverage so solder stays under the PowerPAD!). *Note:* `STM32G431CBT6` (`LQFP-48`) has **no bottom exposed thermal pad**, so do not place thermal vias under the MCU body.
- [ ] **CAN Bus Differential Routing & Termination:** `CAN_H` and `CAN_L` routed as a tight coupled differential pair with minimal stubs (`< 5 mm`), `PESD2CAN` placed **first** next to the connector pins, then split `60.4 Ohm + 4.7 nF` termination jumper, then `SN65HVD230`.
- [ ] **TVS & ESD Placement Rule:** `SMBJ28A` sits immediately beside the input screw terminal pads before any branch splits to the rest of the board.
- [ ] **USB-C Differential Pair:** `D+` and `D-` routed closely matched, straight from USB-C receptacle to `CH340N`, with no right angles or stubs.
- [ ] **Silkscreen & Assembly Hygiene:** Pin-1 dots visible **outside** component courtyards, connector labels clear (`+24V`, `GND`, `LOAD`, `CAN_H`, `CAN_L`), jumper label (`TERM 120R`), button labels (`RST`, `FAULT/TOG`), polarity markings (`+` / `-`), and board revision text (`STM32 Smart Power CAN Rev 1.0`).
- [ ] **DRC Zero Errors & Visual Gerber Check:** KiCad DRC shows 0 errors and 0 unconnected nets; Gerbers + Drill + BOM + CPL inspected visually in JLCPCB's placement viewer (verify diode polarity bands, LQFP-48 Pin 1 dot, and FET orientation match the datasheet!).
