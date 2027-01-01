# Open Drive

Dual-motor BLDC / FOC controller compatible with ODrive v3.5 / v3.6 and SimpleFOC. Designed for single-sided SMD assembly to keep fabrication and PCBA costs down. $60US a piece at a 20piece order, fully fabricated (~$100pc each for just five ordered)

> **Do not order assembly from the BOM files as committed.** Both contain errors. See [Known issues](#known-issues-v9_32).

[KiCanvas preview (`v9_32`)](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FAgroecology-Lab%2FOpen_drive%2Ftree%2Fmain%2Fbldc_motor_cntroller_v9_32)

![Open Drive v9_32](https://raw.githubusercontent.com/Agroecology-Lab/Open_drive/refs/heads/main/bldc_motor_cntroller_v9_32/Screenshot%20From%202027-01-01%2013-29-50.png)

Latest design: [`bldc_motor_cntroller_v9_32`](https://github.com/Agroecology-Lab/Open_drive/tree/main/bldc_motor_cntroller_v9_32). The PCB title block and production outputs are labelled `v9.37`; the schematic title blocks still read `v9.27`. The unversioned `bldc_motor_cntroller` folder holds older files; do not build from it.

## Specification (`v9_32`)

| Parameter | Value |
|---|---|
| Motor channels | 2 (`M0`, `M1`), 3-phase each |
| Safe DC bus voltage | 12 V – 48 V nominal (6S–12S Li-ion, 50.4 V max). `DRV8301` PVDD recommended maximum 60 V (absolute maximum 65 V); `Q1`–`Q14` rated 80 V (`BSC030N08NS5`); do not run 13S / 56 V. **There is no reverse-polarity protection** (warning on the `J1` silkscreen): fit a battery fuse and use an **Amass `XT90-S` anti-spark** female battery plug on `J1`. |
| Per-motor phase current | ~25 A RMS cont (estimate, bare PCB, still air); 30 A cont / 60 A peak (estimate) with top heatsink bar across `H1`/`H4` and/or bottom thermal pad (9–15 POFV thermal vias at each `Q3`–`Q14` Drain pad 5, 168 total; limited by `MR60`). These are estimates, not measured; validate thermally on first boards. |
| Combined DC bus current | Limited by `J1` `XT90PB-M`; confirm rating from the datasheet (LCSC `C3040688` lists 30 A). `VDC` is poured on five layers (`F.Cu`, `B.Cu`, `In2`–`In4`); layout estimate is roughly 40 A sustained on the bus copper. |
| MCU | `STM32F405RGTx` (`U9`), LQFP-64, 8 MHz 12 pF crystal (`Y1`, 3225 4-pin, `C2682775`) with 15 pF load caps (`C166`, `C167`); `NRST` test point `TP13` |
| Gate drivers | 2 × `DRV8301DCAR` (`U7` = M0 on `GVDD`, `U8` = M1 on isolated `GVDD_M1`), SPI-configured; `R75`/`R76` 33 Ω 1206 anti-surge (`ERJ-P08F33R0V`, `C3934661`) on `PVDD1` |
| Power stage | 14 × `BSC030N08NS5` 80 V 3.0 mΩ TDSON-8 N-MOSFET (`C501507`): `Q3`–`Q14` (motor phases, 6 per motor) + `Q1`–`Q2` (brake chopper, ~20–22 A RMS bare-PCB continuous) |
| [Heatsink](https://www.aliexpress.com/item/1005006865555310.html) keepout | 3 mm North/South bar-heatsink keepout around `Q3`–`Q14` (`y = 89.42..102.58 mm`, `H1` to `H4`, marked on `Eco1.User`); only components `<= 1.0 mm` tall (`0603`/`0402`) are permitted inside the corridor |
| Current sense | 4 × 0.5 mΩ 6 W 1% 2512 shunts (`R31`, `R35`, `R52`, `R56`), `DRV8301` internal CSAs; phase A low-side returns use net ties `NT9` (M0) and `NT10` (M1) |
| DC bus & motor connectors | `XT90` (`J1`), 2 × `MR60PB-M` (`J3` = M0, `J4` = M1), `DB910-7.62-2P` (`J2`) brake resistor |
| Bulk capacitance | 65 × 4.7 µF 100 V 1210 MLCCs (`C7471274`; includes the `PVDD1` filter caps `C63`, `C108`) + 6 × 100 µF 100 V SMD electrolytics (`C49`–`C52`, `C169`, `C170`) + 21 × 100 nF 100 V 0603 HF caps + 6 × 1 µF 100 V 0805 caps (`C90`, `C91`, `C95`, `C129`, `C130`, `C134`) |
| Hardware OVP & brake chopper | `Q1`, `Q2` (`BSC030N08NS5`, `C501507`), `LM5109BSD/NOPB` (`U2`, `C544701`, WSON-8), `SN74LVC1G97DBVR` shoot-through interlock (`U12`, `C128411`), `LM393BIDR` (`U1`) + `LM4040` 2.5 V ref (`D2`); trips at 54.5 V / releases at 53.5 V (`R1` = 205 kΩ 0.1 %, `R2` = 10 kΩ, `R10` = 680 kΩ); ~200 ns symmetric post-interlock dead-time (`U19`/`U21` `SN74LVC1G17`, `R79`/`R80` 470 Ω, `D10`/`D11` `BAT54J`, `C163`/`C164` 470 pF); `5.0SMDJ51A` TVS (`D1`) |
| Logic supply | +5 V from `U7` buck (`L1` 33 µH, `D6` `MBR2H100SFT3G`); +3.3 V from `U3` (`SPX3819M5-L-3-3`); +3.3 VA analog from `U4` (`LP5907MFX-3.3`); always-on +10.8 V for `U2` from `U13` (`TPS7A4001DGNR`, 100 V LDO) |
| USB | USB-C (`J5`), `USBLC6-2SC6` ESD (`U11`), `SMF5.0A` TVS (`D8`); VBUS via `F1` (500 mA) and `D7` (`MBR2H100SFT3G`) into +5 V |
| CAN | `SN65HVD232` transceiver (`U10`), two parallel connectors (`J8`, `J9`), 120 Ω termination (`R65`) selectable with solder jumper `JP1` (`CAN_TERM`) |
| Temperature sensing | 10 kΩ 0402 NTC (`C77131`): `TH1` (`AUX_TEMP`), `TH3` (`M0_TEMP`), `TH5` (`M1_TEMP`) routed to MCU |
| PCB | 6 layers (1 oz outer / 1 oz inner), 1.6 mm, ENIG, 240 × 100 mm; 4 × M4 corner holes (`H2`, `H3`, `H5`, `H6`), 2 × M3 heatsink holes (`H1`, `H4`) |
| Assembly | JLCPCB single-sided (top side only, 324 parts to be fitted; 24 parts must be excluded manually; BOM codes incomplete) |

Firmware is not included in this repository.

## Connectors (`v9_32`)

| Ref | Function | Type | Pins |
|---|---|---|---|
| `J1` | DC Bus (`VDC`) | AMASS XT90-M vertical | 1 `GND`, 2 `VDC` |
| `J2` | Brake resistor | DORABO `DB910-7.62-2P` | 1 `HS`, 2 `GND` |
| `J3` | Motor 0 (`M0`) | AMASS `MR60PB-M` 3-pole | 1 `SH_A`, 2 `SH_B`, 3 `SH_C` |
| `J4` | Motor 1 (`M1`) | AMASS `MR60PB-M` 3-pole | 1 `SH_A`, 2 `SH_B`, 3 `SH_C` |
| `J5` | USB | USB-C (`TYPE-C-31-M-12`) | USB 2.0 DFU / serial via STM32 |
| `J6` | Serial / GPIO | JST SH 3-pin | 1 `GPIO_1`, 2 `GPIO_2`, 3 `GND` |
| `J7` | GPIO | JST SH 6-pin | 1–6 = `GPIO_3` … `GPIO_8` |
| `J8` | CAN | JST SH 2-pin | 1 `CAN_H`, 2 `CAN_L` |
| `J9` | CAN | JST SH 2-pin | 1 `CAN_H`, 2 `CAN_L` |
| `J10` | SWD Debug | JST SH 4-pin | 1 `+5V`, 2 `SWDIO`, 3 `SWCLK`, 4 `GND` |
| `J11` | Encoder 0 (`ENC0`) | JST SH 5-pin | 1 `GND`, 2 `+5V`, 3 `ENC0_A`, 4 `ENC0_B`, 5 `ENC0_Z` |
| `J12` | Encoder 1 (`ENC1`) | JST SH 5-pin | 1 `GND`, 2 `+5V`, 3 `ENC1_A`, 4 `ENC1_B`, 5 `ENC1_Z` |

## Indicators, Controls & Test Points

- **`SW1` (DFU):** Pulls `BOOT0` to `+3.3V`. Hold while powering on to enter the STM32 DFU bootloader.
- **`D5`:** Green power indicator LED (`+3.3V`).
- **Test points (`TP1`–`TP13`):** `TP1` `+3.3V`, `TP2` `+3.3VA`, `TP3` `GVDD` (`U7`), `TP4` `GND`, `TP5` `+5V`, `TP6` `nFAULT`, `TP7` `CSENSE_1`, `TP8` `M0_SO2`, `TP9` `M1_SO1`, `TP10` `CSENSE_2`, `TP11` `USB_DN`, `TP12` `USB_DP`, `TP13` `NRST`.

## Schematic

KiCad 10 hierarchical sheets in `bldc_motor_cntroller_v9_32/`:

| Sheet | Contents |
|---|---|
| `bldc_motor_cntroller_v9_32.kicad_sch` | Top level (mounting holes, fiducials, hierarchy) |
| `microcontroller_interface.kicad_sch` | `STM32F405RGTx`, clock, decoupling, status LED |
| `motor_driver.kicad_sch` | M0 `DRV8301` (`U7`) and 3-phase power stage (`Q3`–`Q8`) |
| `motor_driver2.kicad_sch` | M1 `DRV8301` (`U8`, isolated `GVDD_M1`) and 3-phase power stage (`Q9`–`Q14`) |
| `power_management.kicad_sch` | Buck, LDOs, hardware OVP (`LM393`), shoot-through interlock (`U12`), brake chopper (`LM5109BSD/NOPB`, `Q1`/`Q2`) |
| `io_interface.kicad_sch` | USB-C, CAN, encoders, GPIO, SWD debug |

## Changes since `v9_27`

- **Bus capacitance:** added `C169`, `C170` (100 µF), `C171` (4.7 µF), `C172`, `C_HF7`, `C_HF8` (100 nF 100 V).
- **Logic decoupling:** added `C173` (100 nF, +3.3 V).
- **Current sense:** added net ties `NT9`, `NT10`; `U7`/`U8` pin 44 moves from `GND` to `SL_A`.

## Ordering (JLCPCB)

1. Fix the BOM problems listed under Known issues.
2. Upload `bldc_motor_cntroller_v9_32/production/Open_Drive_v9.37.zip`:
   - 6 layers, 1.6 mm, 1 oz outer / 1 oz inner, ENIG.
   - Via covering: **Epoxy Filled & Capped (POFV)**, required for the thermal vias in `U7`/`U8` pad 57 and `Q3`–`Q14` pad 5.
   - Add 5 mm SMT process rails (`SW1` top-edge clearance).
3. Enable top-side PCBA and upload the corrected BOM and `production/positions.csv`. Remove `D12`–`D23` and `R83`–`R88`, `R91`–`R96` from both.
4. Check 12.5 mm height clearance for `C49`–`C52`, `C169`, `C170`.
5. Check every IC, diode, MOSFET and connector position and orientation in JLCPCB's 3D preview.

## Known issues (`v9_32`)

**Blocking**

- **`production/bom.csv`, `R30`, `R34`, `R51`, `R55`:** code `C25079` is 120 Ω, not 60.4 Ω. Use `C137954`.
- **`BOM-JLCPCB-v9_32.csv`, 10 kΩ line:** resistors including `R2` (OVP divider) share code `C77131` with `TH1`/`TH3`/`TH5`, which is the NTC thermistor. Split the line; `production/bom.csv` uses `C25744` for the resistors.
- **Missing codes:** both BOMs have lines with a blank code or a manufacturer part number in the LCSC column. Resolve each before ordering.
- **`DNP` flags lost:** `D12`–`D23`, `R83`–`R88` and `R91`–`R96` are not marked `DNP` on the PCB and appear in `positions.csv`.

**Check**

- **`R1`:** the code has changed (`v9_27`: `C667180`; `production/bom.csv`: `C2974032`). Confirm it is 205 kΩ 0.1 %, as it sets the OVP trip point.
- **`R10`:** value field reads 665 kΩ, but `C4131` is 680 kΩ. Correct the schematic.
- **`L1`:** `production/bom.csv` now gives `C7427161` (`v9_27` used `C191163`). Not verified: check value, current rating and land pattern.
- **No DRC report** is committed for this version.
- **Revision labels:** folder `v9_32`, PCB `v9.37`, schematics `v9.27`.

## Bring-Up & Operating Notes

- **Anti-spark battery plug and fuse:** There is no reverse-polarity protection and no inrush limiting. Use a battery fuse and an **Amass `XT90-S` anti-spark** female battery plug on `J1` to protect `U7` `PVDD2` during battery hot-plugs.
- **PWM frequency:** 20–24 kHz PWM assumed; verify against the `DRV8301` `GVDD` current limit.
- **Phase-node ringing:** Probe `SH_A`/`SH_B`/`SH_C` with a short ground spring on the first board. The bus is 50 V nominal with 80 V FETs and a 65 V `DRV8301` absolute maximum, so check the overshoot before running at full voltage.
- **Brake resistor:** Connect a **1.5–2 Ω (≥ 100–200 W)** external brake resistor to `J2` whenever operating from a bench supply or braking aggressively (`Q1`/`Q2` `BSC030N08NS5` supports ~20–22 A RMS bare-PCB continuous, 35–40 A pulsed at `< 30%` duty).
- **Heatsinking:** Clamp a top bar heatsink with a compliant thermal pad across `H1`/`H4` within the `y = 89.42..102.58 mm` keepout (`Eco1.User`); `BSC030N08NS5` is primarily bottom-cooled through its Drain pad and pad-5 POFV thermal vias into `In3.Cu`/`B.Cu`, with the top bar providing supplementary cooling.

## Attribution

Inspired by [X_driver](https://github.com/dj140/X_driver) by Dj140, which is based on the ODrive 3.5 schematic.

## License

Obscure non military, otherwise similar to CERN. See [LICENSE](LICENSE).
