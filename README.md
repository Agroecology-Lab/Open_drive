# Open Drive

Dual-motor BLDC / FOC controller compatible with ODrive v3.5 / v3.6 and SimpleFOC. Designed for single-sided SMD assembly to keep fabrication and PCBA costs down. $60US a piece at a 20piece order, fully fabricated (~$100pc each for just five ordered)

[KiCanvas preview (`v9_27`)](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FAgroecology-Lab%2FOpen_drive%2Ftree%2Fmain%2Fbldc_motor_cntroller_v9_27)

![Open Drive v9_27](https://raw.githubusercontent.com/Agroecology-Lab/Open_drive/refs/heads/main/bldc_motor_cntroller_v9_27/Screenshot%20From%202026-12-18%2022-02-51.png)

Use the canonical [`bldc_motor_cntroller`](https://github.com/Agroecology-Lab/Open_drive/tree/main/bldc_motor_cntroller) folder or the latest versioned snapshot [`bldc_motor_cntroller_v9_27`](https://github.com/Agroecology-Lab/Open_drive/tree/main/bldc_motor_cntroller_v9_27) (both are synced to `v9_27`).

## Specification (`v9_27`)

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
| Current sense | 4 × 0.5 mΩ 6 W 1% 2512 shunts (`R31`, `R35`, `R52`, `R56`), `DRV8301` internal CSAs |
| DC bus & motor connectors | `XT90` (`J1`), 2 × `MR60PB-M` (`J3` = M0, `J4` = M1), `DB910-7.62-2P` (`J2`) brake resistor |
| Bulk capacitance | 64 × 4.7 µF 100 V 1210 MLCCs (`C7471274`; includes the `PVDD1` filter caps `C63`, `C108`) + 4 × 100 µF 100 V SMD electrolytics (`C49`–`C52`) + 13 × 100 nF 100 V 0603 HF caps + 6 × 1 µF 100 V 0805 caps (`C90`, `C91`, `C95`, `C129`, `C130`, `C134`) |
| Hardware OVP & brake chopper | `Q1`, `Q2` (`BSC030N08NS5`, `C501507`), `LM5109BSD/NOPB` (`U2`, `C544701`, WSON-8), `SN74LVC1G97DBVR` shoot-through interlock (`U12`, `C128411`), `LM393BIDR` (`U1`) + `LM4040` 2.5 V ref (`D2`); trips at 54.5 V / releases at 53.5 V (`R1` = 205 kΩ 0.1 %, `R2` = 10 kΩ, `R10` = 680 kΩ); ~200 ns symmetric post-interlock dead-time (`U19`/`U21` `SN74LVC1G17`, `R79`/`R80` 470 Ω, `D10`/`D11` `BAT54J`, `C163`/`C164` 470 pF); `5.0SMDJ51A` TVS (`D1`) |
| Logic supply | +5 V from `U7` buck (`L1` 33 µH, `D6` `MBR2H100SFT3G`); +3.3 V from `U3` (`SPX3819M5-L-3-3`); +3.3 VA analog from `U4` (`LP5907MFX-3.3`); always-on +10.8 V for `U2` from `U13` (`TPS7A4001DGNR`, 100 V LDO) |
| USB | USB-C (`J5`), `USBLC6-2SC6` ESD (`U11`), `SMF5.0A` TVS (`D8`); VBUS via `F1` (500 mA) and `D7` (`MBR2H100SFT3G`) into +5 V |
| CAN | `SN65HVD232` transceiver (`U10`), two parallel connectors (`J8`, `J9`), 120 Ω termination (`R65`) selectable with solder jumper `JP1` (`CAN_TERM`) |
| Temperature sensing | 10 kΩ 0402 NTC (`C77131`): `TH1` (`AUX_TEMP`), `TH3` (`M0_TEMP`), `TH5` (`M1_TEMP`) routed to MCU |
| PCB | 6 layers (1 oz outer / 1 oz inner), 1.6 mm, ENIG, 240 × 100 mm; 4 × M4 corner holes (`H2`, `H3`, `H5`, `H6`), 2 × M3 heatsink holes (`H1`, `H4`) |
| Assembly | JLCPCB single-sided (top side only, 317 populated components across 84 BOM lines; 24 `DNP` parts excluded; 0 blank LCSC codes) |

Firmware is not included in this repository.

## Connectors (`v9_27`)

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

KiCad 10 hierarchical sheets in `bldc_motor_cntroller_v9_27/` (also synced under `bldc_motor_cntroller/` with the `bldc_motor_cntroller.*` stem):

| Sheet | Contents |
|---|---|
| `bldc_motor_cntroller_v9_27.kicad_sch` | Top level (mounting holes, fiducials, hierarchy) |
| `microcontroller_interface.kicad_sch` | `STM32F405RGTx`, clock, decoupling, status LED |
| `motor_driver.kicad_sch` | M0 `DRV8301` (`U7`) and 3-phase power stage (`Q3`–`Q8`) |
| `motor_driver2.kicad_sch` | M1 `DRV8301` (`U8`, isolated `GVDD_M1`) and 3-phase power stage (`Q9`–`Q14`) |
| `power_management.kicad_sch` | Buck, LDOs, hardware OVP (`LM393`), shoot-through interlock (`U12`), brake chopper (`LM5109BSD/NOPB`, `Q1`/`Q2`) |
| `io_interface.kicad_sch` | USB-C, CAN, encoders, GPIO, SWD debug |

## Changes since `v9_26`

- **OVP thresholds retuned:** `R1` 196 kΩ → 205 kΩ 0.1 % (`C667180`) with `R10` kept at 680 kΩ (`C4131`); trip/release moves from 52.2 V / 51.3 V to 54.5 V / 53.5 V.
- **OVP dead-time network added:** `U19`–`U21` (`SN74LVC1G17`), `R79`/`R80`, `D10`/`D11`, `C163`/`C164`.
- **Clock:** ceramic resonator replaced by an 8 MHz 3225 crystal (`Y1`) with 15 pF load caps `C166`/`C167`.
- **Gate-path resistors:** `R30`, `R34`, `R51`, `R55`, `R81`, `R82`, `R89`, `R90` are 60.4 Ω (`C137954`). The v9_26 BOM used `C25079`, which is the 120 Ω part; do not reuse it for these.
- **Buck inductor:** `L1` footprint is 10 × 10 mm for a 33 µH shielded inductor (Bourns `SRP1038C`, now end-of-life); the BOM uses cjiang `FXC1040-330M` (`C191163`, 11 × 10 mm).
- **CAN:** `JP1` (`CAN_TERM`) solder jumper added.
- **Debug:** `TP13` (`NRST`) test point added; `D12`–`D23` (`1N4148WT`) and `R83`–`R96` (10 kΩ) are `DNP`.

## Ordering (JLCPCB)

1. Upload `bldc_motor_cntroller_v9_27/production/Open_Drive_v9_27.zip` (identical copy in `bldc_motor_cntroller/production/`) to JLCPCB:
   - **Layers:** 6 layers, **1.6 mm**, **1 oz outer / 1 oz inner**, **ENIG** surface finish.
   - **Via covering:** **Epoxy Filled & Capped (POFV)** — free on 6-layer boards and required for the thermal vias inside `U7`/`U8` (`DRV8301`) pad 57 and `Q3`–`Q14` (`BSC030N08NS5`) Drain pad 5.
   - **Edge rails:** Add **5 mm SMT process rails** (needed for `SW1` top-edge clearance).
2. Enable **Top-side PCBA** and upload `production/BOM-JLCPCB-v9_27.csv` and `production/positions.csv`.
   - `Q1`–`Q14` are unified onto Infineon `BSC030N08NS5` (`C501507`, TDSON-8-1) and `U2` is TI `LM5109BSD/NOPB` (`C544701`, WSON-8).
   - Verify `12.5 mm` vertical clearance for `C49`–`C52` (`C22387799`).
3. **Check every IC (including `U2` `WSON-8` and `U12` `SOT-23-6`), diode, MOSFET (`Q1`–`Q14` `TDSON-8-1`), and connector orientation in JLCPCB's 3D PCBA preview** before checkout.

## Known issues (`v9_27`)

- **`L1` is a substitute.** Bourns `SRP1038C-330M` is end-of-life (replacement `SRP1038CC-330M`) and is not on JLCPCB. The BOM uses cjiang `FXC1040-330M` (`C191163`, 33 µH, 3.5 A / 5 A sat, 112 mΩ, 11 × 10 mm). Fallback: FANGCHENG `FCH1040-330M` (`C20415547`, 11.5 × 10.5 mm). Compare the datasheet land pattern with the `L1` footprint (pads 3.55 × 3.5 mm at ±4.475 mm) before ordering.
- **`R10` value:** set `R10` to 680 kΩ in the schematic (it currently reads 665 kΩ); trip/release becomes 54.50 V / 53.51 V.
- **Check the file revisions before tagging a release:** the schematic title block, the PCB title block and the file names should all read `v9_27`.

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
