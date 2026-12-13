# Open Drive

Dual-motor BLDC / FOC controller compatible with ODrive v3.5 / v3.6 and SimpleFOC. Designed for single-sided SMD assembly to keep fabrication and PCBA costs down. $60US a piece at a 20piece order, fully fabricated (~$100pc each for just five ordered)

[KiCanvas preview (`v9_25`)](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FAgroecology-Lab%2FOpen_drive%2Ftree%2Fmain%2Fbldc_motor_cntroller_v9_25)

![Top](https://raw.githubusercontent.com/Agroecology-Lab/Open_drive/refs/heads/main/bldc_motor_cntroller_v9_23/9_21_3D.png)

![Bottom](https://raw.githubusercontent.com/Agroecology-Lab/Open_drive/refs/heads/main/bldc_motor_cntroller_v9_25/Screenshot%20From%202026-12-08%2020-36-18.png)

Use the canonical [`bldc_motor_cntroller`](https://github.com/Agroecology-Lab/Open_drive/tree/main/bldc_motor_cntroller) folder or the latest versioned snapshot [`bldc_motor_cntroller_v9_25`](https://github.com/Agroecology-Lab/Open_drive/tree/main/bldc_motor_cntroller_v9_25) (both are synced to `v9_25`).

## Specification (`v9_25`)

| Parameter | Value |
|---|---|
| Motor channels | 2 (`M0`, `M1`), 3-phase each |
| Safe DC bus voltage | 12 V – 48 V nominal (6S–12S Li-ion, 50.4 V max). Hard 60 V absolute maximum (`DRV8301`); `Q1`–`Q14` rated 80 V (`BSC030N08NS5`); do not run 13S / 56 V. Use an **Amass `XT90-S` anti-spark** female battery plug on `J1`. |
| Per-motor phase current | ~25 A RMS cont (bare PCB, still air); 30 A cont / 60 A peak with top heatsink bar across `H1`/`H4` and/or bottom thermal pad (105× POFV thermal vias directly inside `Q3`–`Q14` Drain pad 5; limited by `MR60`) |
| Combined DC bus current | ~45–60 A cont / 90 A peak (limited by `J1` `XT90PB-M`) |
| MCU | `STM32F405RGTx` (`U9`), LQFP-64, 8 MHz ceramic resonator (`Y1`, `CSTCE8M00G55-R0`) |
| Gate drivers | 2 × `DRV8301DCAR` (`U7` = M0 on `GVDD`, `U8` = M1 on isolated `GVDD_M1`), SPI-configured; `R75`/`R76` 33 Ω 1206 anti-surge (`ERJ-P08F33R0V`, `C3934661`) on `PVDD1` |
| Power stage | 14 × `BSC030N08NS5` 80 V 3.0 mΩ TDSON-8 N-MOSFET (`C501507`): `Q3`–`Q14` (motor phases, 6 per motor) + `Q1`–`Q2` (brake chopper, ~20–22 A RMS bare-PCB continuous) |
| [Heatsink](https://www.aliexpress.com/item/1005006865555310.html) keepout | 3 mm North/South bar-heatsink keepout around `Q3`–`Q14` (`y = 89.42..102.58 mm`, `H1` to `H4`, marked on `Eco1.User`); only components `<= 1.0 mm` tall (`0603`/`0402`) are permitted inside the corridor |
| Current sense | 4 × 0.5 mΩ 6 W 1% 2512 shunts (`R31`, `R35`, `R52`, `R56`), `DRV8301` internal CSAs |
| DC bus & motor connectors | `XT90` (`J1`), 2 × `MR60PB-M` (`J3` = M0, `J4` = M1), `DB910-7.62-2P` (`J2`) brake resistor |
| Bulk capacitance | 61 × 4.7 µF 100 V 1210 MLCCs (+ 2 × `PVDD1` filter caps `C63`, `C108`; 63 total `C385986`) + 4 × 100 µF 100 V SMD electrolytics (`C49`–`C52`) + 13 × 100 nF 100 V 0603 HF caps + 6 × 1 µF 100 V 0805 caps (`C90`, `C91`, `C95`, `C129`, `C130`, `C134`) |
| Hardware OVP & brake chopper | `Q1`, `Q2` (`BSC030N08NS5`, `C501507`), `UCC27211ADRMR` (`U2`, `C1848363`, 120 V 4 A VSON-8), `SN74LVC1G97DBVR` shoot-through interlock (`U12`, `C128411`), `LM393BIDR` (`U1`) + `LM4040` 2.5 V ref (`D2`); trips at 52.2 V / releases at 51.3 V (`R1` = 196 kΩ, `R10` = 680 kΩ); `5.0SMDJ51A` TVS (`D1`) |
| Logic supply | +5 V from `U7` buck (`L1` 33 µH, `D6` `MBR2H100SFT3G`); +3.3 V from `U3` (`SPX3819M5-L-3-3`); +3.3 VA analog from `U4` (`LP5907MFX-3.3`) |
| USB | USB-C (`J5`), `USBLC6-2SC6` ESD (`U11`), `SMF5.0A` TVS (`D8`); VBUS via `F1` (500 mA) and `D7` (`MBR2H100SFT3G`) into +5 V |
| CAN | `SN65HVD232` transceiver (`U10`), two parallel connectors (`J8`, `J9`) |
| Temperature sensing | 10 kΩ 0402 NTC (`NCP15XH103F03RC`): `TH1` (`AUX_TEMP`), `TH3` (`M0_TEMP`), `TH5` (`M1_TEMP`) routed to MCU (`TH2`, `TH4` populated, unrouted) |
| PCB | 6 layers (1 oz outer / 1 oz inner), 1.6 mm, ENIG, 220 × 115 mm; 4 × M4 corner holes (`H2`, `H3`, `H5`, `H6`), 2 × M3 heatsink holes (`H1`, `H4`) |
| Assembly | JLCPCB single-sided (top side only, 297 populated components across 70 BOM lines, 0 blank LCSC codes) |

Firmware is not included in this repository.

## Connectors (`v9_25`)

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
- **Test points (`TP1`–`TP12`):** `TP1` `+3.3V`, `TP2` `+3.3VA`, `TP3` `GVDD` (`U7`), `TP4` `GND`, `TP5` `+5V`, `TP6` `nFAULT`, `TP7` `M0_SO1`, `TP8` `M0_SO2`, `TP9` `M1_SO1`, `TP10` `M1_SO2`, `TP11` `USB_DN`, `TP12` `USB_DP`.

## Schematic

KiCad 10 hierarchical sheets in `bldc_motor_cntroller_v9_25/` (also synced under `bldc_motor_cntroller/` with the `bldc_motor_cntroller.*` stem):

| Sheet | Contents |
|---|---|
| `bldc_motor_cntroller_v9_25.kicad_sch` | Top level (mounting holes, fiducials, hierarchy) |
| `microcontroller_interface.kicad_sch` | `STM32F405RGTx`, clock, decoupling, status LED |
| `motor_driver.kicad_sch` | M0 `DRV8301` (`U7`) and 3-phase power stage (`Q3`–`Q8`) |
| `motor_driver2.kicad_sch` | M1 `DRV8301` (`U8`, isolated `GVDD_M1`) and 3-phase power stage (`Q9`–`Q14`) |
| `power_management.kicad_sch` | Buck, LDOs, hardware OVP (`LM393`), shoot-through interlock (`U12`), brake chopper (`UCC27211ADRMR`, `Q1`/`Q2`) |
| `io_interface.kicad_sch` | USB-C, CAN, encoders, GPIO, SWD debug |

## Repository Layout

Both `bldc_motor_cntroller/` (canonical stem) and `bldc_motor_cntroller_v9_25/` contain the identical verified `v9_25` design:

```
bldc_motor_cntroller_v9_25/              (synced to bldc_motor_cntroller/)
  bldc_motor_cntroller_v9_25.kicad_pro   KiCad 10 project & JLCPCB 6L 1 oz rules
  bldc_motor_cntroller_v9_25.kicad_sch   Top-level schematic (+ 5 subsheets)
  bldc_motor_cntroller_v9_25.kicad_pcb   6-layer PCB layout
  bldc_motor_cntroller_v9_25.kicad_dru   Custom NPTH clearance rule
  production/
    Open_Drive_v9_25.zip                 Gerbers (6L) + separate PTH/NPTH drills
    BOM-JLCPCB-v9_25.csv                 JLCPCB PCBA BOM (297 components, 70 lines, 0 blank LCSC)
    positions.csv                        JLCPCB CPL placement file
```

## Ordering (JLCPCB)

1. Upload `bldc_motor_cntroller_v9_25/production/Open_Drive_v9_25.zip` (identical copy in `bldc_motor_cntroller/production/`) to JLCPCB:
   - **Layers:** 6 layers, **1.6 mm**, **1 oz outer / 1 oz inner**, **ENIG** surface finish.
   - **Via covering:** **Epoxy Filled & Capped (POFV)** — free on 6-layer boards and required for the thermal vias inside `U7`/`U8` (`DRV8301`) pad 57 and `Q3`–`Q14` (`BSC030N08NS5`) Drain pad 5.
   - **Edge rails:** Add **5 mm SMT process rails** (needed for `SW1` top-edge clearance).
2. Enable **Top-side PCBA** and upload `production/BOM-JLCPCB-v9_25.csv` and `production/positions.csv`.
   - `Q1`–`Q14` are unified onto Infineon `BSC030N08NS5` (`C501507`, TDSON-8-1) and `U2` uses in-stock TI `UCC27211ADRMR` (`C1848363`, 120 V 4 A VSON-8).
   - Verify `12.5 mm` vertical clearance for `C49`–`C52` (`C22387799`).
3. **Check every IC (including `U2` `VSON-8` and `U12` `SOT-23-6`), diode, MOSFET (`Q1`–`Q14` `TDSON-8-1`), and connector orientation in JLCPCB's 3D PCBA preview** before checkout.

## Bring-Up & Operating Notes

- **Anti-spark battery plug:** Use an **Amass `XT90-S` anti-spark** female battery plug on `J1` to protect `U7` `PVDD2` during battery hot-plugs.
- **PWM frequency:** `BSC030N08NS5` (`Qg = 61 nC`, 3.28× lower than `IRF7769L1`) safely supports **20–24 kHz** PWM within `DRV8301` `GVDD` current margin.
- **Brake resistor:** Connect a **1.5–2 Ω (≥ 100–200 W)** external brake resistor to `J2` whenever operating from a bench supply or braking aggressively (`Q1`/`Q2` `BSC030N08NS5` supports ~20–22 A RMS bare-PCB continuous, 35–40 A pulsed at `< 30%` duty).
- **Heatsinking:** Clamp a top bar heatsink with a compliant thermal pad across `H1`/`H4` within the `y = 89.42..102.58 mm` keepout (`Eco1.User`); `BSC030N08NS5` is primarily bottom-cooled through its Drain pad and 105× pad-5 POFV thermal vias into `In3.Cu`/`B.Cu`, with the top bar providing supplementary cooling.

## Attribution

Based on [X_driver](https://github.com/dj140/X_driver) by Dj140, which is based on the ODrive 3.5 schematic.

## License

Obscure non military, otherwise similar to CERN. See [LICENSE](LICENSE).
