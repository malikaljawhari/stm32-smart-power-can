# Firmware Architecture, Python Dashboard Spec, & UWindsor Lab Test Plan

This document specifies the C firmware architecture, CAN protocol, Python host dashboard, and UWindsor CEI bench bring-up procedure. **Reminder:** Do not write any `.py` scripts yet; build the firmware in Week 3 and the Python dashboard starting Week 4.

## 1. Layered Firmware Architecture

Avoid dumping everything into `main.c`. Organize `firmware/Core/` into clean layers so any Tesla or Rivian firmware reviewer immediately sees production habits:

```text
Application / FreeRTOS Tasks   (FaultTask, SensorTask, CanTask, LogTask)
Safety & Control State Machine (INIT -> IDLE -> LOAD_ON -> FAULT_LATCHED)
Modular Hardware Drivers       (ina226, can_telemetry, fault_protection, spi_blackbox, uart_dma)
STM32 HAL / Low-Level Config   (I2C1, FDCAN1, SPI1, USART2, TIM6, EXTI, DMA)
```

### Core C Driver Modules

#### A. `ina226_driver.c/.h` (I2C1 @ 400 kHz Fast Mode)
- **Address:** `0x40` (7-bit, `A0=GND`, `A1=GND`).
- **Configuration Register (`0x00`):** Shunt + Bus continuous mode; set conversion time to `1.1 ms` (or `588 us` for faster OCP alert reaction) with averaging `= 1` or `4` (document your exact trade-off between noise floor and latency!).
- **Calibration Register (`0x05`):** Write `0x0800` (`2048`) for `R_SHUNT = 10 mOhm` and `Current_LSB = 0.25 mA`.
- **Mask/Enable (`0x06`) & Alert Limit (`0x07`):** Enable `SOL` (Shunt Over-Voltage Limit). Example: for a `5.5 A` hardware trip, `V_SHUNT = 5.5 * 0.010 = 55 mV`; since `INA226` shunt LSB is `2.5 uV`, `ALERT_LIMIT = 55000 uV / 2.5 uV = 22000` (`0x55F0`).
- **Public API:** `ina226_init()`, `ina226_read_bus_mv()`, `ina226_read_shunt_uv()`, `ina226_read_current_ma()`, `ina226_read_power_mw()`, `ina226_set_ocp_limit_ma()`, `ina226_clear_alert()`.
- **Bus Recovery:** Include a timeout on every I2C call plus a 9-clock GPIO bit-bang recovery helper in case `SDA` ever gets held low after a noise spike.

#### B. `can_telemetry.c/.h` (FDCAN1, Classic CAN 500 kbps)
- **Bit Timing:** Configured from `24 MHz` HSE crystal -> PLL (verify `FDCAN` kernel clock, e.g., `80 MHz`, `Prescaler = 10`, `TSeg1 = 13`, `TSeg2 = 2`, `SJW = 1` -> `500 kbps`, sample point `87.5%`, standard automotive target!).
- **Acceptance Filter:** Accept `0x200` command frames into `RX FIFO0`.

| CAN ID (11-bit) | Dir | Rate | Byte Layout (Little-Endian) |
| :- | :- | :- | :- |
| `0x100` (Telemetry) | Board -> Bus | 50 ms (20 Hz) | `[0..1]` Bus Voltage (`uint16`, mV); `[2..3]` Load Current (`int16`, mA); `[4..5]` Power (`uint16`, 10 mW/LSB); `[6]` State enum (`0=INIT`, `1=IDLE`, `2=LOAD_ON`, `3=FAULT`); `[7]` Alive rolling counter (`uint8`) |
| `0x101` (Fault Event) | Board -> Bus | Event-driven (immediate) | `[0]` Fault Code (`0x01=HW_OCP`, `0x02=SW_OCP`, `0x03=UVLO`, `0x04=OVP`, `0x05=INJECTED`); `[1..2]` Peak Current at trip (`int16`, mA); `[3..4]` Bus Voltage at trip (`uint16`, mV); `[5..7]` Uptime timestamp (`uint24`, ms mod 2^24) |
| `0x200` (Command) | Host -> Board | On demand | `[0]` Command ID (`0x01=LOAD_ON`, `0x02=LOAD_OFF`, `0x03=FAULT_RESET`, `0x04=INJECT_OCP_FAULT`, `0x05=SET_OCP_LIMIT`, `0x06=DUMP_BLACKBOX`); `[1..2]` Optional argument (e.g., new OCP limit in mA); `[3..7]` Reserved (`0x00`) |

- **Bus-Off Recovery:** Detect `FDCAN_PSR_BO` flag in `CanTask` and trigger automatic recovery without freezing the rest of the firmware.

#### C. `fault_protection.c/.h` (EXTI, TIM6 1 kHz, State Machine, Debounce)
- **Instant Hardware Cutoff (`EXTI0` on `INA_ALERT`):** Inside the ISR, **immediately** clear `LOAD_EN` (`HAL_GPIO_WritePin` or direct `GPIOB->BSRR` atomic reset!), set `fault_latched = true` and `fault_reason = FAULT_HW_OCP`, record timestamp, and wake `FaultTask` via `xTaskNotifyFromISR()`. Zero blocking, zero `printf`, zero I2C calls inside the ISR!
- **Hardware Timer (`TIM6`, 1 kHz / 1 ms tick):** Drives software backup over-current check (`SW_OCP` if current stays above limit for >10 ms), under-voltage/over-voltage checks (`UVLO < 9.5V`, `OVP > 28.5V`), and the non-blocking button debouncer.
- **Non-Blocking Switch Debouncer (User Button on `PB2`):**
  - On `EXTI` edge or 1 ms poll, shift raw pin level into a `uint8_t history` or require **20 consecutive identical 1 ms reads (20 ms stable window)** before firing one clean `BTN_PRESS_EVENT`.
  - Short press in `IDLE` -> toggle `LOAD_ON`; short press in `FAULT_LATCHED` -> clear fault (only if `INA_ALERT` is no longer active and voltage is in range) and return to `IDLE`.
- **State Machine:** `INIT` (self-tests `INA226` ID `0x5449`, `W25Q32` JEDEC ID, `FDCAN` init) -> `IDLE` -> `LOAD_ON` -> `FAULT_LATCHED`.

#### D. `spi_blackbox.c/.h` (SPI1 -> `W25Q32` 4 MB NOR Flash)
- Stores append-only 16-byte fault records so data survives total 24V power loss:
  - `magic` (`0xA55A`, 2 B), `seq_num` (4 B), `uptime_ms` (4 B), `fault_code` (1 B), `vbus_mv` (2 B), `peak_ma` (2 B), `crc8` (1 B).
- Supports read-back over UART CLI (`DUMP_BLACKBOX`) or CAN command `0x06`, validating `crc8` on every record to skip corrupt/erased slots (`0xFF`).

#### E. `uart_dma_logger.c/.h` (USART2 @ 115200 bps, Circular TX DMA + RX Idle-Line DMA)
- **TX Path:** Lock-free ring buffer feeds `HAL_UART_Transmit_DMA()`. Calling `uart_log()` copies bytes into RAM and returns in `< 5 us` so logging never stalls control loops or fault responses.
- **RX Path:** `HAL_UARTEx_ReceiveToIdle_DMA()` parses compact host commands (`ON`, `OFF`, `RST`, `INJECT`, `LIMIT 4000`, `DUMP`) directly matching the CAN command set so the Python dashboard works even before you attach a USB-to-CAN adapter.

## 2. FreeRTOS Task Architecture (Week 4)

| Task Name | Priority | Trigger / Period | Stack Size | Responsibility |
| :- | :- | :- | :- | :- |
| `FaultTask` | `osPriorityRealtime` | Woken immediately by `xTaskNotifyFromISR()` | 512 words | Logs fault snapshot into `spi_blackbox`, broadcasts `0x101` CAN fault frame immediately, updates red Fault LED |
| `SensorTask` | `osPriorityHigh` | Periodic `vTaskDelayUntil()` every 20 ms (50 Hz) | 512 words | Reads `INA226` voltage/current/power over I2C1 (mutex protected), updates shared atomic telemetry struct |
| `CanTask` | `osPriorityAboveNormal` | 50 ms TX timer / RX queue wake | 512 words | Transmits `0x100` telemetry frames, processes `0x200` commands, monitors CAN Bus-Off |
| `LogTask` | `osPriorityLow` | Periodic 100 ms (10 Hz) / event queue | 512 words | Formats CSV/JSON telemetry lines into `uart_dma` ring buffer and handles host CLI commands |

- **Shared Bus Safety:** Protect `I2C1` and `SPI1` with FreeRTOS mutexes (priority inheritance enabled) so priority inversion cannot stall `FaultTask`.
- **Golden Rule:** Keep all flash sector erases and slow UART formatting out of `EXTI` and `TIM6` ISRs!

## 3. Python Live Telemetry & Fault-Injection Dashboard Spec (Build in Week 4)

Create inside `python_dashboard/` once Week 4 begins:
- **Dual Transport Adapter:** Abstract `serial_link.py` (`pyserial` via `CH340N` USB-C) and `can_link.py` (`python-can` via `CANable` / SocketCAN) behind one uniform packet decoder.
- **Live GUI (`PyQtGraph` or `Tkinter`/`Matplotlib`):**
  - Rolling 30-second plots for Bus Voltage (`V`), Load Current (`A`), and Power (`W`) at 20 Hz.
  - Status badges: State (`IDLE` / `LOAD_ON` / `FAULT_LATCHED`), Active OCP Limit, Last Fault Code, Alive Counter Health, and Dropped Frame Count.
- **Control & Fault-Injection Panel:**
  - Buttons: `Enable Load`, `Disable Load`, `Reset Fault`, `Inject Software OCP Fault`, `Dump Black-Box Flash`.
  - Input box: `Set OCP Limit (mA)` with client-side range validation (`500 mA` to `7500 mA`).
- **Auto-Logger:** One click starts writing timestamped CSV files (`logs/run_YYYYMMDD_HHMMSS.csv`) containing every telemetry frame and fault event for easy plotting in your GitHub README.

## 4. UWindsor CEI Lab Bench Bring-Up Checklist

### Phase 0: Pre-Power Safety Checks (Board UNPOWERED)
- [ ] Visual inspection under microscope: check `STM32` LQFP-48 gull-wing leads, `INA226` VSSOP-10, `LMR36520` HSOIC-8, and `CH340N` for solder bridges or tombstoned passives.
- [ ] Verify polarity bands on `SMBJ28A`, `SS34`, both `BZT52C12` Zeners, and all 3 LEDs.
- [ ] Check resistance to `GND` with DMM (must NOT be `< 100 Ohm` dead short!):
  - `+24V_IN` to `GND`: `________ kOhm`
  - `+24V_PROT` to `GND`: `________ kOhm`
  - `+5V` to `GND`: `________ kOhm`
  - `+3V3` to `GND`: `________ kOhm`
- [ ] Confirm `LOAD_OUT` terminal is disconnected (open circuit) for initial bring-up.

### Phase 1: Staged Current-Limited Power-Up
- [ ] Set bench PSU to **12.0 V**, current limit **100 mA** (strict!). Connect `+` and `-` carefully.
- [ ] Power on and watch current draw immediately (expected idle with blank MCU: **~10 to 35 mA**; if PSU slams into 100 mA CC limit, power OFF immediately and hunt for a short!).
- [ ] Measure DC rails with DMM on test points:
  - `TP1 (+24V_PROT)`: `________ V` (expect ~12.0 V)
  - `TP3 (+5V)`: `________ V` (expect 4.90 V to 5.10 V)
  - `TP4 (+3V3)`: `________ V` (expect 3.25 V to 3.35 V)
- [ ] Brief reverse-polarity sanity check (optional, **after** verifying voltage rails!): lower PSU to 5V, 50 mA limit, swap leads briefly -> confirm current stays `0 mA` and `TP1 = 0 V` (proves `Q1` blocks reverse hookup!).
- [ ] Attach ST-LINK to SWD header, confirm `STM32CubeProgrammer` detects `STM32G431CBT6` chip ID.
- [ ] Flash firmware -> confirm green 3.3V LED, USB-C `CH340N` enumerates on laptop, and UART prints `INA226 ID = 0x5449` and valid `W25Q32` JEDEC ID.

### Phase 2: Oscilloscope Measurements to Capture for Portfolio & Resume

Save PNG screenshots + CSV data to `docs/measurements/`! Record exact numbers below:

| # | Measurement | Probe / Setup Technique | What to Capture | Target / Good Benchmark | My Measured Result |
| :- | :- | :- | :- | :- | :- |
| 1 | `LMR36520` Buck SW Node | 10x probe, short ground spring at `TP2` (`BUCK_SW`), 200 MHz BW | Square wave duty cycle, rise/fall ringing overshoot at 12V and 24V under 1A load | Clean ~400 kHz, overshoot `< 65V` (below 70V abs max; target `< 4V` above `VIN`) | `__________` |
| 2 | 5V & 3.3V Output Ripple | **AC-coupled, 20 MHz BW limit, tip-and-barrel spring ground** right across output cap | `Vpp` ripple at idle and 1.5A to 2.0A 5V load | `< 50 mVpp` on 5V, `< 15 mVpp` on 3.3V | `__________` |
| 3 | Power Tree Efficiency % | Two DMMs measuring `V_in, I_in` and `V_out, I_out` across 0.1A to 2.0A at 12V & 24V | Efficiency curve `% = (P_out / P_in) * 100` | `85% to 92%` peak efficiency on 5V buck | `__________` |
| 4 | `INA226` Current Accuracy | Compare reported CAN/UART `mA` against calibrated lab DMM at 0.5A, 1A, 2A, 4A, 5A | `% error` across full range | `< 1%` error after verifying `CAL` | `__________` |
| 5 | **Over-Current Cutoff Latency** | Electronic load step above 5.5A (or hard resistive step); Ch1=Load Current/`TP7`, Ch2=`INA_ALERT` (`TP8`), Ch3=`LOAD_EN` (`TP6`) | Delta-T from over-current crossing threshold to `LOAD_OUT` falling to 10% | Document real total: `t_INA_conv + t_ISR + t_FET_off` (e.g., `< 1.5 ms`!) | `__________` |
| 6 | Inductive Kickback Clamp | Switch off 12V/24V relay coil or solenoid; probe `TP7` (`LOAD_OUT`) | Negative spike amplitude with `SS34` installed | Clamped cleanly around `-0.4V` to `-0.7V` | `__________` |
| 7 | CAN Differential Waveform | Probe `TP9` (`CAN_H`) and `TP10` (`CAN_L`), use Math `Ch1 - Ch2`, 500 kbps | Dominant ~2.0V differential swing, clean edges with `120 Ohm` jumper ON vs. ringing with jumper OFF | Crisp differential eye, zero reflection overshoot with termination | `__________` |
| 8 | Switch Bounce vs. Debounce | Ch1 = raw button pin `PB2`, Ch2 = toggled debug GPIO fired by 20 ms FW debouncer | Zoom on single press showing ms of mechanical ringing vs. single clean digital edge | Raw bounce `1 to 8 ms`; exactly **1** clean event | `__________` |
| 9 | 30-Min 5A Thermal Soak | 24V input, 5A continuous resistive load (`4.8 Ohm` high-wattage bank), IR thermometer / thermal camera | Steady-state case temps of `Q1`, `Q2`, `R_SHUNT`, `U1`, `L1` | `< 65 C` to `75 C` steady state at room ambient | `__________` |

## 5. Resume-Ready Bullet Template (Fill ONLY With Real Measured Numbers in Week 8)

Once all 9 measurements are complete, plug your actual numbers into brackets like these:

- Designed and brought up a 4-layer KiCad 10 `STM32G431CBT6` Smart Power Distribution & CAN Telemetry Board (12V-24V input, `LMR36520` 65V 5V buck, `AP2112K` 3.3V LDO, `INA226` Kelvin sensing, `AOD4185` high-side cutoff, `SN65HVD230` CAN with `PESD2CAN` ESD) achieving **[X]%** buck efficiency, **[X] mVpp** 3.3V ripple, and **[X] us/ms** over-current cutoff latency.
- Architected bare-metal C and FreeRTOS firmware (`FDCAN` 500 kbps, `I2C`, `SPI` NOR flash DTC black box, `USART` DMA, `TIM6` 20 ms switch debouncing, `EXTI` fault cutoff) verified against a **5A** continuous 24V soak and power-loss fault persistence tests.
- Built a Python live telemetry and fault-injection dashboard to stream 20 Hz bus metrics, inject software over-current faults, and automate CSV validation logging across **[X]** bench test runs.
