# Start Today: 8-Week Build Plan (STM32 Smart Power Distribution & CAN Telemetry Board)

This plan turns your existing UWindsor toolkit (KiCad 10 and LTspice already installed, C from ELEC 2320/3270, Python, and Git) into a flagship 4-layer hardware and embedded systems project ready for Tesla, Rivian, Apple, and NVIDIA hardware and firmware hiring managers.

**Target Pace:** 8 to 12 hours per week over 8 weeks.
**Target Budget:** Roughly \$90 to \$125 CAD for 5 fabricated 4-layer boards (2 assembled by JLCPCB Economy PCBA) shipped to Windsor, ON, plus optional lab accessories (ST-LINK debugger and USB-to-CAN adapter) listed in `BOM_AND_SCHEMATIC_CHECKLIST.md`.

## 8-Week Roadmap Overview

| Week | Milestone | Key Deliverable | Est. Hours |
| :- | :- | :- | :- |
| Week 1 | Tools, LTspice, & Full Schematic | Completed 4-sheet KiCad 10 schematic, ERC = 0 errors, tag `v0.1-schematic` | 10 to 12 hrs |
| Week 2 | 4-Layer PCB Layout & Order | Routed `Signal-GND-Power-Signal` PCB, DRC = 0 errors, JLCPCB order placed | 10 to 12 hrs |
| Week 3 | Core C Drivers (While Boards Ship) | Compiling STM32CubeIDE project (`ina226`, `can`, `fault`, `spi_blackbox`, `uart_dma`) | 8 to 10 hrs |
| Week 4 | FreeRTOS & Python Dashboard | Multi-task firmware architecture + PC live telemetry & fault-injection script plan/UI | 8 to 10 hrs |
| Week 5 | CEI Lab Bring-Up | Safe current-limited power-up, SWD flash verified, 5V/3.3V/CAN alive | 8 to 10 hrs |
| Week 6 | Oscilloscope & Performance Testing | Ripple mVpp, buck efficiency curves, INA226 accuracy, fault-cutoff latency scope captures | 10 hrs |
| Week 7 | Stress Tests & Black-Box Validation | 24V soak, inductive kickback capture, thermal checks, SPI DTC persistence across power loss | 8 hrs |
| Week 8 | Portfolio Polish & Interview Prep | GitHub README, 3D renders, annotated waveforms, 90-second demo video, resume bullets | 8 hrs |

## Week 1: Day-by-Day Action Plan (Zero Blank-Screen Moments)

### Day 1: Install Free Tools, Create Repo, & Build Folder Structure (90 minutes)

1. **Verify your installed tools and add what is missing (all free):**
   - **KiCad 10** (already installed on your machine; recommended over Altium Student here because it handles 4-layer boards smoothly with no licence expiration, and JLCPCB tooling is one-click). *Optional:* Altium Student is worth learning later if a target co-op explicitly requires it, since the workflow (schematic -> PCB -> Gerbers) transfers directly.
   - Inside KiCad 10: open **Plugin and Content Manager** and install **Fabrication Toolkit** (generates JLCPCB Gerbers, BOM, and CPL pick-and-place files automatically) and optionally **Bouni/kicad-jlcpcb-tools** (lets you search LCSC part numbers and verify stock straight inside KiCad).
   - **LTspice** (already installed on your machine) for simulating the reverse-polarity FET, high-side load switch, and Zener gate clamp before drawing the board.
   - **STM32CubeIDE** (STMicroelectronics, free) plus **STM32CubeProgrammer** (standalone flashing tool for ST-LINK debugging).
   - **Git** and a new public GitHub repository named `stm32-smart-power-can` (add a `.gitignore` with KiCad and C/STM32 rules).

2. **Create this exact folder tree inside your new repo:**

```text
stm32-smart-power-can/
  hardware/
    kicad_project/        # KiCad 10 .kicad_pro, .kicad_sch, .kicad_pcb
    libs/                 # Custom symbols, footprints, 3D STEP models
    manufacturing/        # Exported Gerbers, JLCPCB BOM & CPL CSVs
  simulation/
    ltspice/              # .asc files for load switch & reverse-polarity sims
  firmware/
    Core/                 # STM32CubeIDE generated startup + user drivers
    Drivers/              # ST HAL & CMSIS
    Middlewares/          # FreeRTOS (added in Week 4)
  python_dashboard/       # Build starting Week 4 (do NOT create .py files yet)
  docs/
    images/               # 3D renders, schematic PDFs, block diagram
    measurements/         # Scope CSV/PNG captures and Excel/lab logs
    BOM_AND_SCHEMATIC_CHECKLIST.md
    FIRMWARE_AND_TEST_PLAN.md
    INTERVIEW_PREP_QA.md
  README.md
```

3. **Run your first Git commit:**

```powershell
git init
git add .
git commit -m "chore: initialize 4-layer STM32 Smart Power CAN repo structure"
git branch -M main
```

**What You Do vs. What You Ask Antigravity To Help With:**
- *You do:* Install the software, create the GitHub repo, and run the Git commands yourself so you own the toolchain setup.
- *Ask Antigravity:* Help write a clean `.gitignore` covering KiCad temp files (`*-backups/`, `*.lck`) and STM32CubeIDE build folders (`Debug/`, `Release/`), or troubleshoot any plugin install error.

### Day 2: System Block Diagram & LTspice Load-Switch Simulation (90 minutes)

1. Sketch a 1-page block diagram (draw.io, paper photo, or Excalidraw) showing the exact signal and power flow:
   - `12V-24V Input` -> `10A Fuse` -> `SMBJ28A TVS` -> `AOD4185 Reverse-Polarity P-FET` -> splits to:
     - **Control Power Tree:** `LMR36520` (5V @ 2A, 65V sync buck) -> `AP2112K-3.3` (3.3V @ 600 mA LDO) -> `STM32G431CBT6`, `INA226`, `SN65HVD230`, `W25Q32` SPI Flash.
     - **Switched High-Current Path:** `10 mOhm 2512 Shunt` (with Kelvin taps to `INA226`) -> `AOD4185 High-Side P-FET` (driven by `2N7002` N-FET) -> `SS34 Flyback Diode` -> `Switched Load Terminal`.
   - **Comms & Debug:** `FDCAN1` -> `SN65HVD230` -> `PESD2CAN` + `120-ohm split termination jumper`; `USART2` -> `CH340N` -> `USB-C`; `SWD` 5-pin header.
2. Open **LTspice** and build a quick schematic (`simulation/ltspice/high_side_switch.asc`) with:
   - `V1`: 24V DC voltage source.
   - `M1`: Generic P-MOSFET (pick one with similar `Rds(on)` ~15 mOhm and `Vds` -40V, e.g., `Si7149DP` or a `.model` matching `AOD4185`).
   - `M2`: `2N7002` N-MOSFET driven by a 0V-to-3.3V `PULSE` source (`1 ms` on, `5 ms` off).
   - Gate bias resistor `R_GS = 10 kOhm` (Source to Gate), series limit resistor `R_G = 10 kOhm` (Gate to `2N7002` drain), and a `12V` Zener clamp from Source to Gate.
   - Load: Start with a `4.8 Ohm` resistor (5A at 24V), then add a `100 uH` inductor in series with and without a Schottky flyback diode (`SS34` or `1N5822`).
3. Run a transient simulation (`.tran 10m`) and verify three numbers:
   - When `2N7002` is ON, `|V_GS|` of the P-FET clamps cleanly near `11V to 12V` (safely under the `-20V` absolute max of `AOD4185`).
   - When `2N7002` is OFF, `V_GS` returns to `0V` and load current drops to `< 1 mA`.
   - Without the flyback diode on the inductive load, notice the massive negative voltage spike on turn-off; with the diode, notice it clamps near `-0.5V`. Save screenshots to `docs/measurements/`.

**What You Do vs. What You Ask Antigravity To Help With:**
- *You do:* Build and run the `.asc` simulation in LTspice and read the node voltages yourself.
- *Ask Antigravity:* Check your resistor divider math, verify the Zener power dissipation at 24V (`I = (24 - 12) / 10k = 1.2 mA`, `P = 14.4 mW`), and explain any surprising waveform spikes.

### Day 3: KiCad Project Setup & Draw Schematic Sheet 1 (Power Input, 5V Buck, 3.3V LDO) (2 hours)

1. Open **KiCad 10** -> **File -> New Project** -> save as `hardware/kicad_project/smart_power_can.kicad_pro`.
2. Open the **Schematic Editor** (`E` from project manager). Set page size to A3 (**File -> Page Settings**) so nothing feels cramped.
3. Add 4 hierarchical sheets using **Add -> Hierarchical Sheet** (or press `S`):
   - `01_Power_Supply.kicad_sch`
   - `02_HighSide_Sense.kicad_sch`
   - `03_MCU_And_IO.kicad_sch`
   - `04_CAN_And_USB.kicad_sch`
4. Double-click `01_Power_Supply` and start drawing **Block 1** using these exact hotkeys (`A` add symbol, `W` draw wire, `L` net label, `R` rotate, `E` edit properties, `C` copy):
   - Press `A`, place `Conn_01x02` (5.08 mm screw terminal footprint later) -> label `+24V_RAW` and `GND`.
   - Place fuse holder / `Fuse` (`F1`, 10A) -> label `+24V_FUSED`.
   - Place TVS diode `SMBJ28A` (`D1`, cathode to `+24V_FUSED`, anode to `GND`).
   - Place reverse-polarity P-FET (`Q1`, `AOD4185`) **backwards on purpose**: **Drain** connects to `+24V_FUSED`, **Source** connects to `+24V_PROT`, **Gate** goes through `R_RP = 100 kOhm` to `GND` with a `12V` Zener (`BZT52C12`, cathode to Source, anode to Gate). Why backwards? The body diode conducts first to power Source, turning the FET fully on with ~15 mOhm drop; if someone hooks up polarity backwards, the body diode blocks and `V_GS >= 0` keeps the FET off!
   - Place `LMR36520ADDAR` (`U1`, 65V operating / 70V transient sync buck in HSOIC-8 PowerPAD; chosen so the `SMBJ28A` ~45.4V surge clamp never over-voltages the regulator!):
     - `VIN` to `+24V_PROT` with `2x 10 uF 50V` + `100 nF 50V` X7R ceramic caps (optional 63V rating if in stock for extra transient margin).
     - `EN` tied to `VIN` through resistor divider per datasheet (or pulled high via `100 kOhm` with optional UVLO threshold; check datasheet section on Enable/UVLO).
     - `VCC` internal LDO pin to `GND` via `1 uF 16V` X7R ceramic cap.
     - `BOOT` to `SW` via `100 nF 50V` cap.
     - `SW` to `15 uH` shielded inductor (`L1`, `Isat >= 3.5A`, `DCR < 60 mOhm`) -> `+5V`.
     - `+5V` output caps: `2x 22 uF 16V` X7R + `100 nF`.
     - `FB` divider (`V_REF = 1.0 V`): `R_FBT = 49.9 kOhm 1%` from `+5V` to `FB`, `R_FBB = 12.4 kOhm 1%` from `FB` to `GND` (gives `1.0 * (1 + 49.9/12.4) = 5.024 V`, parallel resistance `9.93 kOhm` inside TI's 5k to 10k target window).
     - `PGOOD`: optional `100 kOhm` pull-up to `+3V3` or `+5V` with test point or leave flagged no-connect if unused.
     - Exposed thermal PowerPAD connected directly to `GND` with thermal vias.
   - Place `AP2112K-3.3` (`U2`):
     - `VIN` and `EN` to `+5V` with `1 uF` cap to `GND`.
     - `VOUT` to `+3V3` with `1 uF` (or `2.2 uF`) cap to `GND` + green power LED (`3.3V` -> `1 kOhm` -> LED -> `GND`).
   - Add `PWR_FLAG` symbols on `+24V_RAW`, `+24V_PROT`, `+5V`, `+3V3`, and `GND` so ERC knows they are driven.
   - Add test points `TP1 (+24V_PROT)`, `TP2 (BUCK_SW)`, `TP3 (+5V)`, `TP4 (+3V3)`, and `TP5 (GND)`.

**What You Do vs. What You Ask Antigravity To Help With:**
- *You do:* Click and wire every symbol yourself in KiCad and double-check the `LMR36520` pin numbers against the official TI datasheet PDF.
- *Ask Antigravity:* Verify your UVLO resistor divider calculation for turning off cleanly if input sags below 9V, or double-check `AP2112K-3.3` pinout and cap requirements.

### Day 4: Draw Schematic Sheet 2 (High-Side Load Switch & INA226 Sensing) (90 minutes)

1. Double-click `02_HighSide_Sense`.
2. Draw the **10 mOhm Shunt & INA226**:
   - Place `R_SHUNT` (`10 mOhm`, 3W, 1%, 2512) inline between `+24V_PROT` and `V_SHUNT_OUT`.
   - Pull **two dedicated net labels** directly from the inner resistor pads: `ISENSE_P` (high side) and `ISENSE_N` (load side). Mark them clearly as Kelvin sense lines!
   - Place `INA226` (`U3`, VSSOP-10):
     - `VS` to `+3V3` with `100 nF` decoupling cap right next to the pin.
     - `GND`, `A0`, `A1` to `GND` (sets 7-bit I2C address to `0x40`).
     - `IN+` to `ISENSE_P`, `IN-` to `ISENSE_N`, `VBUS` to `ISENSE_N` (with optional `10 Ohm` series filter resistors + `100 nF` differential cap across `IN+`/`IN-` if you want extra switching-noise rejection, noting TI datasheet guidance).
     - `SDA` -> `I2C1_SDA` (with `4.7 kOhm` pull-up to `+3V3`).
     - `SCL` -> `I2C1_SCL` (with `4.7 kOhm` pull-up to `+3V3`).
     - `ALERT` (open-drain!) -> `INA_ALERT` (with `10 kOhm` pull-up to `+3V3`).
3. Draw the **High-Side P-FET Load Switch**:
   - Place `AOD4185` (`Q2`): **Source** to `V_SHUNT_OUT`, **Drain** to `LOAD_OUT`.
   - Connect `10 kOhm` pull-up from Source to Gate (keeps switch safely OFF during MCU reset or boot!).
   - Place `12V` Zener (`BZT52C12`, cathode to Source, anode to Gate) to clamp `|V_GS|` to 12V.
   - Connect `10 kOhm` series resistor from Gate to Drain of `2N7002` (`Q3`).
   - Connect `2N7002` Source to `GND`, Gate to `LOAD_EN` (from MCU) with a `100 kOhm` pull-down to `GND` so the load never glitches ON while the STM32 GPIO is floating at reset.
   - Add `SS34` Schottky flyback diode (`D_FLY`) across the switched output connector (`cathode` to `LOAD_OUT`, `anode` to `GND`) so inductive loads clamp safely.
   - Place 2-pin 5.08 mm output screw terminal (`LOAD_OUT` and `GND`) + blue Load-ON indicator LED (with high-value resistor, e.g., `4.7 kOhm` rated for `0.25W` at 24V, or drive LED from `LOAD_EN` on 3.3V!). Driving the blue LED from `LOAD_EN` avoids wasting 24V heat.
   - Add test points `TP6 (LOAD_EN)` and `TP7 (LOAD_OUT)` and `TP8 (INA_ALERT)`.
4. Bring `I2C1_SDA`, `I2C1_SCL`, `INA_ALERT`, and `LOAD_EN` out as hierarchical labels (press `H`).

**What You Do vs. What You Ask Antigravity To Help With:**
- *You do:* Draw the sheet and check `AOD4185` orientation (for the load switch, **Source goes to +24V**, **Drain goes to Load**; opposite of the reverse-polarity FET!).
- *Ask Antigravity:* Sanity-check the two P-FET orientations side by side so you can explain why `Q1` and `Q2` are mirrored during interviews.

### Day 5: Draw Schematic Sheet 3 (STM32G431CBT6 MCU, Clock, SWD, Buttons, SPI Flash) (2 hours)

1. Double-click `03_MCU_And_IO`.
2. Place `STM32G431CBT6` (`U4`, LQFP-48 with exposed gull-wing leads for easy oscilloscope probing and visual solder inspection). Note: LQFP-48 has no bottom exposed thermal pad, unlike the leadless QFN variant.
3. Wire power and decoupling:
   - Every `VDD` pin gets its own `100 nF` 0402/0603 cap to `GND` plus one shared `4.7 uF` bulk cap.
   - `VDDA` connects to `+3V3` through a ferrite bead (or `10 Ohm` resistor) with `1 uF` + `10 nF` to `GND`.
   - `NRST`: `100 nF` cap to `GND` + momentary reset button to `GND` (internal pull-up exists, optional external `10 kOhm`).
   - `BOOT0`: `10 kOhm` pull-down to `GND` (with optional 2-pin jumper or solder bridge to `+3V3` for DFU recovery).
4. Wire the **24 MHz HSE crystal** (`Y1`, 4-pin SMD 3225):
   - `PF0-OSC_IN` and `PF1-OSC_OUT` to the crystal pins, crystal case pins to `GND`, and two load capacitors (`C_L1`, `C_L2`, typically `12 pF` to `18 pF` calculated from crystal datasheet `C_L = (C1*C2)/(C1+C2) + C_stray`).
5. Assign clean STM32 peripherals (double-check pin mux inside **STM32CubeIDE Pinout View** before finishing Day 5 so you do not swap a pin that lacks the right alternate function!):
   - `PA2 / PA3`: `USART2_TX / USART2_RX` -> USB-UART bridge.
   - `PA11 / PA12`: `FDCAN1_RX / FDCAN1_TX` -> CAN transceiver.
   - `PB8 / PB9` (or `PA15 / PB7`): `I2C1_SCL / I2C1_SDA` -> `INA226`.
   - `PB0`: `EXTI0` -> `INA_ALERT`.
   - `PB1`: `GPIO_Output` -> `LOAD_EN`.
   - `PB2`: `EXTI2` -> User Fault-Reset / Load Toggle button (active-low to `GND`, external `10 kOhm` pull-up + optional `100 nF` footprint marked `DNP` for comparing HW vs. FW debounce on the scope!).
   - `PA5 / PA6 / PA7 / PA4`: `SPI1_SCK / MISO / MOSI / CS` -> `W25Q32` SPI NOR flash (`U5`, SOIC-8) + duplicate 6-pin expansion header.
   - `PA13 / PA14`: `SWDIO / SWCLK` -> 5-pin 2.54 mm SWD header (`3V3`, `SWDIO`, `SWCLK`, `NRST`, `GND`).
   - Status LEDs: Red `FAULT_LED` (`PC13` or `PB10`) and Blue `LOAD_LED` (`PB11`).

**What You Do vs. What You Ask Antigravity To Help With:**
- *You do:* Create a throwaway STM32CubeIDE `.ioc` pinout check to guarantee every chosen pin supports the exact peripheral (`FDCAN1`, `I2C1`, `SPI1`, `USART2`, `SWD`).
- *Ask Antigravity:* Help verify your crystal load capacitor formula and double-check `BOOT0`/`NRST` strapping rules from ST's AN5093/AN4488 hardware guide.

### Day 6: Draw Schematic Sheet 4 (CAN Transceiver, ESD, Termination, USB-C UART) (90 minutes)

1. Double-click `04_CAN_And_USB`.
2. Draw the **CAN Node**:
   - Place `SN65HVD230DR` (`U6`, SOIC-8): `VCC` to `+3V3` + `100 nF` cap, `GND` to `GND`, `D` to `FDCAN1_TX`, `R` to `FDCAN1_RX`, `RS` (slope control) to `GND` via `0 Ohm` or `10 kOhm` (0 Ohm = high-speed mode up to 1 Mbps).
   - Place `PESD2CAN` (`D_CAN`, SOT-23) directly between `CAN_H` / `CAN_L` and `GND` near the connector.
   - Draw **split 120-ohm termination**: `CAN_H` -> `60.4 Ohm 1%` -> midpoint node -> `60.4 Ohm 1%` -> `CAN_L`, with a `4.7 nF 50V` cap from midpoint node to `GND`. Put a **2-pin jumper** (`J_TERM`) in series so you can remove termination cleanly if adding this board as a middle node on a multi-node bus!
   - Place 3-pin 3.81 mm or 5.08 mm screw terminal (`CAN_H`, `CAN_L`, `GND`).
   - Add test points `TP9 (CAN_H)` and `TP10 (CAN_L)`.
3. Draw the **USB-C Debug UART**:
   - Place 16-pin USB-C receptacle (`J_USB`).
   - **Critical rule:** Place **two separate `5.1 kOhm 1%` resistors** from `CC1` to `GND` and `CC2` to `GND` (never tie `CC1` and `CC2` together!).
   - Connect `D+` and `D-` to `CH340N` (`U7`, SOP-8, crystal-less!).
   - Power `CH340N` from `+3V3` (tie `V3` to `VCC` when running at 3.3V per WCH datasheet so TX/RX match STM32 logic levels!) with `100 nF` decoupling. Note: leave USB `VBUS` unconnected to `+5V` (or use a Schottky diode if you ever want USB-powered debug, avoiding back-feeding into the buck).
   - Connect `CH340N TX` -> `USART2_RX` and `CH340N RX` -> `USART2_TX` (verify crossover!).
4. Connect all hierarchical sheet pins on the root sheet.

**What You Do vs. What You Ask Antigravity To Help With:**
- *You do:* Wire Sheet 4 and double-check `CH340N` 3.3V mode wiring against the WCH datasheet.
- *Ask Antigravity:* Double-check your `TX/RX` crossover, `FDCAN` pin direction (`D`/`R`), and split-termination jumper placement.

### Day 7: ERC Cleanup, Footprints, LCSC Part Numbers, & Checklist Sign-Off (90 minutes)

1. Run **Tools -> Annotate Schematic** so every refdes (`R1`, `C1`, `U1`) is unique.
2. Run **Inspect -> Electrical Rules Checker (ERC)**. Resolve **every** error (and investigate every warning; only ignore verified intentional warnings).
3. Open **Tools -> Assign Footprints** and confirm every component has the exact package matching its JLCPCB/LCSC part number (use `BOM_AND_SCHEMATIC_CHECKLIST.md`).
4. Add a custom field called `LCSC` to every component symbol property (e.g., `C529355` for `STM32G431CBT6`) so JLCPCB export maps parts automatically.
5. Walk line-by-line through the **Schematic Review Checklist** in `BOM_AND_SCHEMATIC_CHECKLIST.md`.
6. Export a PDF of the schematic to `docs/images/schematic_v0.1.pdf`, commit everything, and tag:

```powershell
git add .
git commit -m "feat(hw): complete 4-sheet schematic v0.1, ERC clean"
git tag v0.1-schematic
```

**What You Do vs. What You Ask Antigravity To Help With:**
- *You do:* Run ERC, inspect every pin-to-pad mapping, and verify mechanical footprints (`USB-C`, screw terminals, `AOD4185` TO-252 tab).
- *Ask Antigravity:* Paste your ERC warning list or BOM CSV for a fast second-pair-of-eyes sanity check before starting layout.

## Weeks 2 to 8: Weekly Execution Plan

### Week 2: 4-Layer PCB Layout, DRC, & JLCPCB Order (10 to 12 hours)

1. Set board stackup in **Board Setup -> Physical Stackup** to **4 layers**:
   - `F.Cu` (L1): High-speed signals, component placement, short power pours.
   - `In1.Cu` (L2): **Solid uninterrupted `GND` plane** (no long traces cutting it!).
   - `In2.Cu` (L3): Split power planes (`+24V_PROT`, `+5V`, `+3V3`) kept away from quiet analog/crystal zones.
   - `B.Cu` (L4): Secondary signals, SPI/debug fanout, optional `GND` pour stitched with vias.
2. Follow the strict **4-Layer PCB Layout Checklist** in `BOM_AND_SCHEMATIC_CHECKLIST.md`:
   - Place high-current path in a straight line (Input -> Fuse -> TVS -> Reverse-FET -> Shunt -> Load-FET -> Output) to minimize copper loss and loop area.
   - Keep the `LMR36520` switching hot loop tight (`VIN` caps -> `VIN`/`SW` -> inductor -> `VOUT` caps -> `GND` vias).
   - Route `ISENSE_P` and `ISENSE_N` as a closely coupled Kelvin differential pair starting from the inner pads of the 2512 shunt.
   - Route `CAN_H` and `CAN_L` as a tight differential pair (`120 Ohm` target differential impedance using JLCPCB's free impedance calculator for the `JLC04161H-7628` or `JLC04161H-3313` stackup).
   - Add stitching vias around `GND` and thermal via grids under the `AOD4185` tabs and `LMR36520` HSOIC-8 PowerPAD (note: `STM32G431CBT6` LQFP-48 has no bottom exposed pad).
   - Put clear silkscreen labels on every connector (`+24V IN`, `LOAD OUT`, `CAN_H/L/GND`), jumper, LED, button, and test point (`TP1` to `TP10`). Put your name, board name, `Rev 1.0`, and date on the front silkscreen.
3. Run **DRC** to 0 errors and 0 unconnected nets. Inspect Gerbers in **KiCad Gerber Viewer** and JLCPCB's online viewer before paying.
4. Order **5 PCBs, 2 assembled (Economy PCBA, Top Side SMD)** with JLCPCB `JLC04161H-7628` stackup and standard shipping to Windsor. Hand-solder through-hole screw terminals and headers at home/CEI when they arrive (saves assembly fees).
5. Export 3D front/back PNG renders into `docs/images/` and tag `v0.2-pcb-ordered`.

**What You Do vs. What You Ask Antigravity To Help With:**
- *You do:* Place components, route traces, inspect DRC and Gerber layers, and double-check part rotation in JLCPCB's DFM preview (especially polarized diodes, FETs, and `STM32` pin 1).
- *Ask Antigravity:* Double-check IPC-2152 trace width calculations, stackup selection, and review screenshots of your buck hot-loop and Kelvin sense routing before you click order.

### Week 3: Bare-Metal / HAL C Drivers While Boards Ship (8 to 10 hours)

1. Generate the base STM32CubeIDE project for `STM32G431CBT6` matching the exact pinout from Day 5 (clock tree set to `170 MHz` from the `24 MHz` HSE crystal; `FDCAN1` clocked accurately for `500 kbps`).
2. Follow `FIRMWARE_AND_TEST_PLAN.md` to write clean, modular C drivers (no giant `main.c`!):
   - `ina226_driver.c/.h` (I2C1 register read/write, calibration math, `ALERT` threshold configuration).
   - `can_telemetry.c/.h` (`FDCAN1` init, filter config, TX helpers for `0x100` / `0x101`, RX parsing for `0x200`).
   - `fault_protection.c/.h` (`EXTI` instant cutoff ISR, `TIM6` 1 kHz state machine & 20 ms switch debouncer).
   - `spi_blackbox.c/.h` (`SPI1` JEDEC ID read, sector erase, page program, CRC-8 fault record struct).
   - `uart_dma_logger.c/.h` (`USART2` circular TX DMA ring buffer + RX idle-line DMA).
3. Verify the project compiles cleanly with `-Wall -Wextra` and zero warnings. Commit and tag `v0.3-drivers-ready`.

**What You Do vs. What You Ask Antigravity To Help With:**
- *You do:* Configure the CubeIDE `.ioc` clock tree and write/understand each register read/write and state-machine transition so you can debug it live on the bench.
- *Ask Antigravity:* Review your C code for ISR safety, integer overflow, DMA race conditions, and `FDCAN` bit-timing calculations (`BRP`, `TSeg1`, `TSeg2`, `SJW`).

### Week 4: FreeRTOS Integration & Python Telemetry Dashboard Spec (8 to 10 hours)

1. Enable **FreeRTOS** (CMSIS-V2) inside STM32CubeIDE and move periodic logic into the 4 tasks specified in `FIRMWARE_AND_TEST_PLAN.md` (`FaultTask`, `SensorTask`, `CanTask`, `LogTask`).
2. Confirm clean task notifications (`xTaskNotifyFromISR`) from the `INA_ALERT` EXTI ISR and proper mutex protection on any shared state or UART/I2C bus.
3. Build your **Python live telemetry & fault-injection dashboard** in `python_dashboard/` (only start writing Python code here in Week 4, using a simple mock serial/CAN stream until the board arrives so the GUI is ready on Day 1 of bring-up).
4. Commit and tag `v0.4-rtos-and-dashboard`.

**What You Do vs. What You Ask Antigravity To Help With:**
- *You do:* Wire up the FreeRTOS task priorities, mutexes, and notifications, and test the dashboard against simulated telemetry frames.
- *Ask Antigravity:* Help design the clean `pyserial` / `python-can` parser structure and catch potential deadlocks or priority inversions in your RTOS config.

### Week 5: UWindsor CEI Lab Bench Bring-Up (8 to 10 hours)

1. Inspect the arriving boards under a microscope (check solder bridges on `STM32` LQFP-48 leads, `INA226`, `LMR36520`, and diode orientation).
2. Hand-solder the screw terminals, SWD header, termination jumper, and any DNP headers.
3. Run **Phase 0 (unpowered continuity/resistance checks)** and **Phase 1 (current-limited 12V, 100 mA power-up)** from `FIRMWARE_AND_TEST_PLAN.md`.
4. Flash your firmware with an ST-LINK V2/V3 over SWD. Verify the green 3.3V LED, `CH340N` USB-C serial output, `INA226` manufacturer ID (`0x5449`), `W25Q32` JEDEC ID, and raw button toggle.
5. Tag `v0.5-bringup-pass` once basic subsystems pass.

**What You Do vs. What You Ask Antigravity To Help With:**
- *You do:* Measure rails with a DMM, watch current draw on the bench PSU, flash via ST-LINK, and verify every solder joint.
- *Ask Antigravity:* Debug any bring-up surprises (e.g., high quiescent draw, I2C NACK, CAN stuck in Error Passive, or USB enumeration issues) step by step from your measurements.

### Week 6: Oscilloscope Measurements & Performance Characterization (10 hours)

1. Use the UWindsor CEI lab oscilloscope, electronic load (or high-power wirewound resistor bank), and DMMs to execute **Measurements 1 to 8** in `FIRMWARE_AND_TEST_PLAN.md`.
2. Save crisp PNG screenshots and CSV traces directly off the scope USB drive into `docs/measurements/`:
   - `buck_sw_node.png`, `ripple_5v_tipbarrel.png`, `ripple_3v3_tipbarrel.png`
   - `efficiency_curve.png` (sweep load from 0.1A to 2.0A at 12V and 24V)
   - `ocp_cutoff_latency.png` (Ch1: shunt/load current, Ch2: `INA_ALERT`, Ch3: `LOAD_OUT` falling edge!)
   - `can_diff_500kbps.png` (plus decoded frame if scope supports CAN)
   - `switch_debounce_compare.png` (raw bounce vs. debounced GPIO flag)
3. Record exact measured numbers (not estimates!) in a Markdown results table.

**What You Do vs. What You Ask Antigravity To Help With:**
- *You do:* Capture every real waveform with proper short-ground probing (tip-and-barrel spring clip for ripple!) and record honest DMM calibration error.
- *Ask Antigravity:* Help interpret ringing frequencies (`f = 1 / (2*pi*sqrt(L*C))`), tune your `INA226` calibration constant if offset appears, and double-check efficiency loss math.

### Week 7: Stress Testing, Inductive Kickback, & Thermal Soak (8 hours)

1. Run **Measurement 9** from `FIRMWARE_AND_TEST_PLAN.md`: continuous 24V, 5A resistive load for 30 minutes. Log IR thermometer / thermal camera temps on `Q1`, `Q2`, `R_SHUNT`, `L1`, and `U1`.
2. Connect an inductive load (12V/24V automotive relay coil or solenoid) and capture turn-off clamping on `LOAD_OUT` with `SS34` installed.
3. Trigger a hardware over-current fault and a CAN-injected fault command (`0x200`), power-cycle the board completely, and confirm the `SPI` flash black box reads back the exact fault code, timestamp, peak current, and bus voltage with valid CRC-8.
4. Log any Rev 1.0 hardware errata honestly in `docs/ERRATA_REV1.md` (hiring managers **love** honest Rev 1 -> Rev 2 design notes!).

**What You Do vs. What You Ask Antigravity To Help With:**
- *You do:* Safely run the thermal soak and inductive turn-off tests (keep current limit set appropriately and avoid touching hot 2512 shunts/FETs).
- *Ask Antigravity:* Turn your real errata observations into concrete, interview-ready "What I would change in Rev 2.0" bullets.

### Week 8: Portfolio Packaging, Demo Video, & Interview Prep (8 hours)

1. Polish `README.md` at the repo root with:
   - Hero photo of the assembled board + KiCad 3D render side by side.
   - Measured Specs table (actual ripple mVpp, efficiency %, cutoff latency in us/ms, CAN error-free frame count, thermal rise).
   - 3 best annotated oscilloscope screenshots (buck ripple, over-current cutoff latency, CAN differential frame).
   - `Rev 2.0 Improvements` section (proves real engineering judgment).
2. Film a **60 to 90 second** unedited bench demo video (phone on tripod): show the Python dashboard displaying live voltage/current, click **Inject Over-Current Fault**, show the load drop out instantly, show the red Fault LED latch, reset with the debounced button, power-cycle, and dump the black-box fault log.
3. Update your resume with 3 quantified bullets matching your exact lab measurements.
4. Run through all 15 questions in `INTERVIEW_PREP_QA.md` out loud without looking at the answers.

**What You Do vs. What You Ask Antigravity To Help With:**
- *You do:* Shoot the bench video, write the honest numbers, and practice speaking through every answer clearly out loud.
- *Ask Antigravity:* Tighten your GitHub README copy, review your 3 resume bullets to fit your 1-page LaTeX resume, and run mock Tesla/Rivian/Apple technical interviews against your actual board.
