# Emergency Communication & Signal-Booster Hub (4G VoLTE Dialer, Wi-Fi Hub & Crash-SOS)

[![EDA Tool](https://img.shields.io/badge/EDA-KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white)](https://www.kicad.org/)
[![MCU](https://img.shields.io/badge/MCU-ESP32--S3--WROOM--1U-E7352C?style=flat-square&logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Modem](https://img.shields.io/badge/Cellular-SIM7600E--H%204G%20VoLTE-0078D4?style=flat-square)]()
[![Board](https://img.shields.io/badge/PCB-2--Layer%20%7C%20100x80mm-2E7D32?style=flat-square)]()

A standalone, phone-independent emergency communication hub and two-layer PCB ($100\text{ mm} \times 80\text{ mm}$) designed in **KiCad**. Engineered for ambulances, vehicles, classrooms, and remote rural areas, this system maintains voice, SOS, and Wi-Fi connectivity in weak-signal environments ($\approx -110\text{ dBm}$) without relying on a smartphone or illegal wideband RF repeaters.

---

## Table of Contents
- [Overview & Architecture](#overview--architecture)
- [Key Features](#key-features)
- [Hardware Specifications & Design Calculations](#hardware-specifications--design-calculations)
- [ESP32-S3 GPIO Pin Assignment](#esp32-s3-gpio-pin-assignment)
- [PCB Layout & Routing Rules](#pcb-layout--routing-rules)
- [Bill of Materials (BOM)](#bill-of-materials-bom)
- [Repository Structure](#repository-structure)
- [Verification & Bring-Up Plan](#verification--bring-up-plan)
- [Known Limitations & Future Scope](#known-limitations--future-scope)
- [Authors & Institution](#authors--institution)

---

## Overview & Architecture

In road accidents or rural cellular dead zones, smartphones may be destroyed, inaccessible, or unable to sustain a voice link due to indoor wall attenuation ($10\text{–}20\text{ dB}$ loss). Over-the-air wideband RF repeaters risk feedback oscillation and violate DoT/TRAI licensing regulations.

This board implements a **regenerative gateway topology** (`External Antenna → 4G Modem → Local Wi-Fi AP`):
1. **Direct Outdoor RF Coupling:** Roof- or window-mounted external LTE multiband MIMO antennas attach directly to the **SIM7600E-H** module, while a $2.4\text{ GHz}$ printed quasi-Yagi antenna connects to the **ESP32-S3-WROOM-1U** via its U.FL port.
2. **Phone-Independent Dialer & Crash-SOS:** The ESP32-S3 drives the 4G modem over UART, allowing manual dialing via a $4 \times 4$ keypad, one-touch hardware SOS, or autonomous crash detection via an **MPU6050** accelerometer.

```
[12 V Input (LiFePO4 / Vehicle / Solar)]
       │
  [3A Polyfuse + SS34 Reverse Schottky]
       ├──► [Battery Voltage Sense Divider (R6/R7)] ──► ESP32-S3 ADC (IO1)
       ▼
[TPS54302 Synchronous Buck (5.07 V @ 3 A)]
       ├──► SIM7600E-H 4G VoLTE/GNSS Module (UART + NPN PWRKEY/RESET)
       ├──► MAX98357A I2S Class-D Amplifier (3 W Speaker)
       ▼
[AMS1117-3.3 LDO (3.3 V)]
       ├──► ESP32-S3-WROOM-1U (2.4 GHz Wi-Fi AP via U.FL External Yagi)
       ├──► 1.3" I2C OLED Display & 4x4 Matrix Keypad + SOS Tactile Switch
       └──► MPU6050 6-Axis Crash Accelerometer (> 4g Hardware Interrupt)
```

---

## Key Features

* **Standalone 4G VoLTE Dialer:** Dial any number using the $4 \times 4$ membrane keypad and $1.3\text{"}$ OLED UI; audio routes over a dedicated hands-free electret microphone and speaker path.
* **Autonomous Crash Detection (`> 4g`):** Continuous acceleration vector monitoring ($\|a\| = \sqrt{a_x^2 + a_y^2 + a_z^2} > 4g$) via the MPU6050 triggers a hardware interrupt (`IO38`) and starts a 10-second cancellable countdown on the OLED.
* **Automated Emergency Dispatch:** If uncancelled (or when the hardware `SOS` button is pressed), the hub queries GNSS coordinates (`AT+CGPSINFO`), transmits an SMS containing a Google Maps location link, and sequentially dials **112** and **108** on speakerphone.
* **Regenerative $2.4\text{ GHz}$ Wi-Fi Hotspot:** Bridges cellular data to nearby smartphones and laptops for Wi-Fi calling and internet access using an external directional Yagi antenna.
* **Automotive & Solar Power Protection:** Supports $10\text{ V–}14.6\text{ V}$ inputs ($4\text{S}$ LiFePO4, vehicle battery, or external MPPT solar charger) with over-current, reverse-polarity, and under-voltage/battery-level monitoring.

---

## Hardware Specifications & Design Calculations

| Subsystem | Key Component | Design Equation / Parameters | Calculated Result |
| :--- | :--- | :--- | :--- |
| **5 V Buck Converter** | `TPS54302` (`U1`) | $V_{\text{out}} = 0.596 \left(1 + \frac{R_1}{R_2}\right) = 0.596 \left(1 + \frac{75\text{ k}\Omega}{10\text{ k}\Omega}\right)$ | **$5.07\text{ V}$** ($\Delta V_{\text{out}} \approx 18\text{ mV}$) |
| **Buck Inductor** | `6.8 uH / 4 A` (`L1`) | $\Delta I = \frac{(V_{\text{in}} - V_{\text{out}}) \cdot D}{f_{\text{sw}} \cdot L}$ at $V_{\text{in}} = 12.8\text{ V}$, $D \approx 0.39$, $f_{\text{sw}} \approx 400\text{ kHz}$ | $\Delta I \approx 1.1\text{ A}$ ($I_{\text{peak}} \approx 3.6\text{ A}$ at $3\text{ A}$ load) |
| **Buck Enable Divider** | `R3` ($100\text{ k}\Omega$), `R4` ($47\text{ k}\Omega$) | $V_{\text{EN}} = V_{\text{in}} \cdot \frac{47}{100 + 47}$ | **$4.1\text{ V}$** at $12.8\text{ V}$ ($4.7\text{ V}$ at $14.6\text{ V}$) |
| **3.3 V Linear Regulator** | `AMS1117-3.3` (`U2`) | $P_{\text{diss}} = (5.0\text{ V} - 3.3\text{ V}) \cdot I_{\text{load}}$ at $I_{\text{load}} = 0.4\text{ A}$ | **$0.68\text{ W}$** (SOT-223 tab tied to copper pour) |
| **Battery Voltage Sense** | `R6` ($100\text{ k}\Omega$), `R7` ($22\text{ k}\Omega$) | $V_{\text{ADC}} = V_{\text{bat}} \cdot \frac{22}{100 + 22}$ | **$2.63\text{ V}$** at $14.6\text{ V}$ ($1.80\text{ V}$ at $10\text{ V}$) |
| **Modem Power/Reset Key** | `MMBT3904` (`Q1`, `Q2`) | $I_B = \frac{3.3\text{ V} - 0.7\text{ V}}{1\text{ k}\Omega}$ | **$2.6\text{ mA}$** (saturated low-side switch) |
| **RF Link Advantage** | Outdoor Antenna + Cable | $P_{\text{rx}} = P_{\text{inc}} + G_{\text{ant}} - L_{\text{cable}}$ ($+5\text{ dBi}$ ant, $1\text{ dB}$ cable) | **$+4\text{ dB}$** gain + **$10\text{–}20\text{ dB}$** wall-loss elimination |

---

## ESP32-S3 GPIO Pin Assignment

| Peripheral / Function | Signal Name | ESP32-S3 GPIO | Interface / Notes |
| :--- | :--- | :--- | :--- |
| **4G Modem UART** | `ESP_TX` / `ESP_RX` | `IO17` / `IO18` | AT commands, VoLTE call control, GNSS NMEA/SMS |
| **Modem Control** | `PWRKEY_CTL` / `MODEM_RST_CTL` | `IO16` / `IO15` | Drives `Q1` / `Q2` NPN transistors (`1 kΩ` base resistors) |
| **Modem Status** | `MODEM_STATUS` / `MODEM_NETLIGHT` | `IO39` / `IO40` | Network registration and power state feedback |
| **I2C Bus (OLED & IMU)** | `SDA` / `SCL` | `IO8` / `IO9` | Shared bus with $4.7\text{ k}\Omega$ pull-ups (`R10`, `R11`) |
| **I2S Audio Amplifier** | `BCLK` / `LRC` / `DIN` / `SD` | `IO4` / `IO5` / `IO6` / `IO7` | Drives `MAX98357A` Class-D amplifier for voice prompts/alerts |
| **$4 \times 4$ Keypad Rows** | `KEY_R1` – `KEY_R4` | `IO10`, `IO11`, `IO12`, `IO13` | Matrix scan row lines along bottom PCB edge |
| **$4 \times 4$ Keypad Columns** | `KEY_C1` – `KEY_C4` | `IO14`, `IO21`, `IO47`, `IO48` | Matrix scan column lines |
| **Hardware SOS Button** | `SOS` | `IO2` | Active-low tactile switch (`SW3`) with $10\text{ k}\Omega$ pull-up & $100\text{ nF}$ debounce |
| **Crash Interrupt** | `ACC_INT` | `IO38` | Hardware interrupt from `MPU6050` on $>4g$ deceleration |
| **Battery Sense ADC** | `BATT_ADC` | `IO1` | Scaled input voltage ($0\text{–}2.63\text{ V}$) with $100\text{ nF}$ filter (`C9`) |
| **Programming / Boot** | `UART0_TX` / `UART0_RX` / `BOOT` | `TXD0` / `RXD0` / `IO0` | Header `J2` and tactile switches `SW1` (`EN`) & `SW2` (`IO0`) |

---

## PCB Layout & Routing Rules

The layout (`ECH_Emergency_Comm_Hub.kicad_pcb`) is partitioned across a **3-sheet hierarchical schematic** (`Power`, `Controller`, `Peripherals`) and routed on a **2-layer FR-4 stack-up**:

* **Board Dimensions:** $100\text{ mm} \times 80\text{ mm}$ with four M3 corner mounting holes.
* **Routing Metrics:** 45 nets routed, 84 vias ($0.8\text{ mm}$ diameter / $0.4\text{ mm}$ drill).
* **Trace Widths & Clearances:**
  * High-current power tracks (`VIN`, `SW`, `+5V`): **$0.6\text{ mm}$**
  * Regulated logic rail (`+3V3`): **$0.4\text{ mm}$**
  * Signal tracks (UART, I2C, I2S, keypad matrix): **$0.25\text{ mm}$**
  * Minimum electrical clearance: **$0.2\text{ mm}$**
* **EMI & RF Practices:**
  * Continuous `GND` copper pours on both Top (`F.Cu`) and Bottom (`B.Cu`) layers stitched with via ties at every SMD ground pad.
  * Tight switching loop placement around `U1` (`TPS54302`), `L1`, `C4`, and `C5/C6`.
  * Copper keep-out clearance maintained beneath and adjacent to the `ESP32-S3-WROOM-1U` antenna/U.FL edge.

---

## Bill of Materials (BOM)

| Designator | Qty | Value / Part Number | Footprint | Description |
| :--- | :---: | :--- | :--- | :--- |
| `U1` | 1 | `TPS54302` | `SOT-23-6` | $3\text{ A}$, $17\text{ V}$ synchronous step-down converter ($12\text{ V} \to 5.07\text{ V}$) |
| `U2` | 1 | `AMS1117-3.3` | `SOT-223` | $3.3\text{ V}$ LDO voltage regulator for MCU & sensors |
| `U3` | 1 | `ESP32-S3-WROOM-1U` | `ESP32-S3-WROOM-1U` | Dual-core Wi-Fi/BLE MCU with external U.FL antenna connector |
| `L1` | 1 | `6.8 uH / 4 A` | `L_5040` | Shielded power inductor ($I_{\text{sat}} \ge 4.5\text{ A}$ recommended) |
| `D1` | 1 | `SS34` | `D_SMA` | $3\text{ A}$, $40\text{ V}$ Schottky barrier diode (reverse-polarity protection) |
| `D2` | 1 | `GREEN` | `LED_0805` | $+5\text{ V}$ rail power-good indicator LED |
| `F1` | 1 | `3A Polyfuse` | `F_1206` | Resettable PTC over-current fuse |
| `Q1, Q2` | 2 | `MMBT3904` | `SOT-23` | NPN general-purpose transistors for modem `PWRKEY` & `RESET` |
| `C1, C2` | 2 | `10 uF / 25 V` | `C_0805` | Buck input bulk decoupling capacitors |
| `C5, C6` | 2 | `22 uF / 10 V` | `C_0805` | Buck output filter capacitors |
| `C7, C8, C10` | 3 | `10 uF` | `C_0805` | LDO & ESP32 bulk decoupling capacitors |
| `C12` | 1 | `1 uF` | `C_0805` | ESP32 `EN` pin power-on reset delay capacitor |
| `C3, C4, C9, C11, C13` | 5 | `100 nF` | `C_0805` | High-frequency bypass, bootstrap, and debounce capacitors |
| `R1` | 1 | `75 kΩ` | `R_0805` | Buck feedback top resistor |
| `R3, R6` | 2 | `100 kΩ` | `R_0805` | Buck `EN` divider & battery sense top resistors |
| `R4` | 1 | `47 kΩ` | `R_0805` | Buck `EN` divider bottom resistor |
| `R7` | 1 | `22 kΩ` | `R_0805` | Battery sense bottom resistor |
| `R2, R8, R9, R12` | 4 | `10 kΩ` | `R_0805` | Buck feedback bottom, `EN`, `BOOT`, and `SOS` pull-up resistors |
| `R10, R11` | 2 | `4.7 kΩ` | `R_0805` | I2C `SDA` and `SCL` pull-up resistors |
| `R5, R13, R14` | 3 | `1 kΩ` | `R_0805` | LED current-limiting & NPN base drive resistors |
| `SW1, SW2, SW3` | 3 | `Tactile Switch` | `SW_TACT_6` | `RESET`, `BOOT`, and `SOS` pushbuttons |
| `J1` | 1 | `12V_IN` | `TB_2P_5.08` | 2-pin $5.08\text{ mm}$ screw terminal ($12\text{ V}$ battery / vehicle / solar) |
| `J2` | 1 | `UART_PROG` | `HDR1x4_V` | Serial programming header (`GND`, `TXD0`, `RXD0`, `3V3`) |
| `J3` | 1 | `KEYPAD_4x4` | `HDR1x8_H` | $4 \times 4$ matrix keypad header |
| `J4` | 1 | `OLED_1.3` | `HDR1x4_V` | $1.3\text{"}$ `SH1106`/`SSD1306` I2C OLED display header |
| `J5` | 1 | `ACCEL_MPU6050` | `HDR1x5_V` | `MPU6050` accelerometer breakout socket |
| `J6` | 1 | `SIM7600_MODULE` | `HDR1x12_V` | `SIM7600E-H` 4G VoLTE/GNSS module socket |
| `J7` | 1 | `MODEM_AUDIO` | `HDR1x4_V` | Differential electret microphone (`MIC+/-`) & speaker (`SPK+/-`) header |
| `J9` | 1 | `MAX98357A_AMP` | `HDR1x6_V` | `MAX98357A` I2S $3\text{ W}$ Class-D amplifier module socket |

---

## Repository Structure

```text
├── KiCad_Project/
│   ├── ECH_Emergency_Comm_Hub.kicad_pro      # KiCad project configuration file
│   ├── ECH_Emergency_Comm_Hub.kicad_sch      # Hierarchical schematic (3 sheets)
│   ├── ECH_Emergency_Comm_Hub.kicad_pcb      # Routed 2-layer PCB layout (100 x 80 mm)
│   ├── ECH_Emergency_Comm_Hub_BOM.csv        # Exported Bill of Materials
│   └── ECH_Emergency_Comm_Hub_netlist.txt    # Netlist verification file
├── Docs/
│   ├── ECH_Project_Report-1.pdf              # Full engineering report & calculations
│   └── ECH_Presentation-1.pptx               # Project defense presentation slides
└── README.md
```

---

## Verification & Bring-Up Plan

Before ordering bare PCBs or applying power to plug-in modules, follow this staged validation checklist:

1. **Pre-Fabrication EDA Checks:**
   * Open `ECH_Emergency_Comm_Hub.kicad_sch` and run **Electrical Rules Checker (ERC)**; add `PWR_FLAG` symbols if needed to clear power-pin warnings.
   * Replace the simplified `U3` footprint with the official Espressif `ESP32-S3-WROOM-1U` land pattern and update PCB from schematic.
   * Open `ECH_Emergency_Comm_Hub.kicad_pcb`, press **`B`** to refill top/bottom `GND` copper zones, run **Design Rules Checker (DRC)**, and inspect clearances in the 3D Viewer (`Alt+3`).
2. **Power-Rail Bring-Up (Unpopulated Sockets):**
   * Apply $12\text{ V}$ to `J1` with no plug-in modules installed.
   * Verify green LED `D2` illuminates and probe test rails: **$5.07\text{ V} \pm 2\%$** on `+5V` and **$3.30\text{ V} \pm 2\%$** on `+3V3`.
   * Confirm `BATT_ADC` (`IO1`) reads $\approx 2.16\text{ V}$ at $12.0\text{ V}$ input.
3. **Subsystem Functional Testing:**
   * **UART & Modem:** Flash firmware via `J2`, pulse `PWRKEY` (`IO16`), and verify modem response with `AT` and `AT+CPIN?`.
   * **Voice & SOS:** Place a test call via keypad (`ATD<number>;`), verify `SOS` button countdown cancellation, and validate `AT+CGPSINFO` SMS formatting.
   * **Crash Sensor & Wi-Fi:** Perform a controlled $>4g$ mechanical impulse test on `MPU6050` (`J5`) and measure $2.4\text{ GHz}$ AP throughput/range with the external quasi-Yagi antenna.

---

## Known Limitations & Future Scope

* **Current Revision Limitations:**
  * Uses pin-header sockets (`J5`, `J6`, `J9`) for the `SIM7600E-H`, `MAX98357A`, and `MPU6050` breakout boards rather than bare QFN/LCC soldering.
  * Initial routing was script-generated; full KiCad ERC/DRC sign-off and Espressif library footprint substitution must be completed prior to Gerber export.
  * VoLTE emergency calling (`112`/`108`) requires regional carrier provisioning and firmware verification on the `SIM7600E-H` variant.
* **Future Scope (Rev 2.0):**
  * Migrate to a **4-layer RF stack-up** with controlled $50\text{ }\Omega$ microstrip lines, bare `SIM7600E-H` / `MAX98357A` footprints, and an integrated $2.4\text{ GHz}$ front-end module (`SKY85331`).
  * Integrate an on-board `BQ24650` MPPT solar charge controller.
  * Design an IP65 weatherproof enclosure with bulk-head SMA pass-through connectors for field range trials.

---

## Authors & Institution

**Department of Electronics and Communication Engineering**  
**Vasavi College of Engineering (Autonomous)**, Ibrahimbagh, Hyderabad – 500031  
*B.E. III Semester Course-Based Project (2026–2027) — Printed Circuit Board Design and Simulation Lab*

* **T. K. V. K. Indeevar** (`1602-25-735-189`)
* **Sathvik Chikoti** (`1602-25-735-173`)
* **Shivateja Kovuri** (`1602-25-735-176`)