# MQB G7 WEC High Beams — Automotive Lighting & Power Control Module

Altium Designer hardware project (`wec.PrjPcb`) for an **MQB Golf 7 (G7) WEC-style high-beam & lighting controller**. This board is an STM32-based automotive lighting power distribution and control module designed to manage four high-current lighting channels (**High Beam Left/Right** and **Low Beam Left/Right**) with smart high-side switching, relay control, current sensing, input eFuse protection, isolated CAN bus communication, and USB-C connectivity.

---

## Project Structure

| File | Role | Description |
| :--- | :--- | :--- |
| `wec.PrjPcb` | Project File | Main Altium Designer PCB project configuration |
| `PCB1.PcbDoc` | PCB Layout | Physical board layout and routing |
| `Sheet1.SchDoc` | Top-Level Schematic | MCU (`STM32G474RBT3`), 3.3 V LDO, isolated CAN, I²C EEPROM, USB-C, main automotive connector, and sheet hierarchy |
| `Sheet4.SchDoc` | Power Supply (5 V Buck) | Wide-input (7.2 V–24 V) adjustable 3 A buck regulator stepping down to 5.05 V with 24 V TVS protection |
| `Sheet5.SchDoc` | Input Protection (eFuse) | 60 V eFuse (`TPS26600PWPR`) with current monitoring and fault (`FLT`) reporting |
| `Sheet3.SchDoc` | Power Channel 1 | Switched high-current output channel (40 A SPDT relay + smart high-side power switch + current sense) |
| `Sheet6.SchDoc` | Power Channel 2 | Switched high-current output channel (identical modular channel block) |
| `Sheet7.SchDoc` | Power Channel 3 | Switched high-current output channel (identical modular channel block) |
| `Sheet8.SchDoc` | Power Channel 4 | Switched high-current output channel (identical modular channel block) |
| `Sheet2.SchDoc` | Power Channel (Standalone) | Additional power channel schematic sheet (not instantiated on the main top-level path) |

---

## Hardware Architecture

### Block Diagram

```
  12V Battery Input
         │
         ▼
  ┌──────────────────┐       ┌─────────────────────┐       ┌────────────────────┐
  │  Sheet5: eFuse   │──────▶│ Sheet4: 5V Buck Reg │──────▶│  Sheet1: 3.3V LDO  │
  │  (TPS26600PWPR)  │       │ (7.2–24V → 5.05V)   │       │ (TLV1117LV33DCY4)  │
  └────────┬─────────┘       └─────────────────────┘       └─────────┬──────────┘
           │ FLT / Current Monitor                                   │ 3.3V Rail
           ▼                                                         ▼
  ┌──────────────────────────────────────────────────────────────────────────────┐
  │                      Sheet1: Control & Communication                         │
  │  • MCU: STM32G474RBT3 (ARM Cortex-M4, 16 MHz crystal)                        │
  │  • Isolated CAN: TI ISO1050 (CANH2 / CANL2)                                  │
  │  • Non-Volatile Storage: ST M24256-BFDW6TP (256 Kbit I²C EEPROM)             │
  │  • USB-C: 24-pin Type-C Receptacle + USBLC6-2SC6 ESD Protection              │
  │  • Main Connector: Aptiv HCCPHPE24BKA90F (24-pin automotive header)          │
  └────────┬────────────────────┬────────────────────┬────────────────────┬──────┘
           │ in1 / isense1 /    │ in2 / isense2 /    │ in3 / isense3 /    │ in4 / isense4 /
           │ relay / den        │ relay / den        │ relay / den        │ relay / den
           ▼                    ▼                    ▼                    ▼
  ┌────────────────┐   ┌────────────────┐   ┌────────────────┐   ┌────────────────┐
  │    Sheet3      │   │    Sheet6      │   │    Sheet7      │   │    Sheet8      │
  │  Channel 1     │   │  Channel 2     │   │  Channel 3     │   │  Channel 4     │
  │ (High/Low Beam)│   │ (High/Low Beam)│   │ (High/Low Beam)│   │ (High/Low Beam)│
  └────────────────┘   └────────────────┘   └────────────────┘   └────────────────┘
```

### Key Subsystems & Components

| Subsystem | Key Components | Manufacturer | Notes |
| :--- | :--- | :--- | :--- |
| **Microcontroller** | `STM32G474RBT3` | STMicroelectronics | Mixed-signal ARM Cortex-M4 with 16 MHz, 10 ppm external crystal |
| **Input Protection** | `TPS26600PWPR` | Texas Instruments | 60 V industrial eFuse (`16-HTSSOP`) with `FLT` and current monitor outputs |
| **5 V Buck Converter** | Adjustable 3 A Buck (`TSOT23-6`), 10 µH IHLP inductor, 24 V TVS diode | Vishay / Various | Converts 7.2 V–24 V input to 5.05 V rail |
| **3.3 V Regulator** | `TLV1117LV33DCY4` | Texas Instruments | 1 A fixed 3.3 V LDO (`SOT-223`) |
| **Power Switching Channels (×4)** | `1393280-6` (12 VDC 40 A SPDT relay), TSDSO-14 smart high-side switch, `XP263N1001TR-G` N-MOSFET, `1N4007` flyback diode | TE Connectivity / Torex / Diotec | Drives `highbL`, `highbR`, `LowbL`, `LowbR` with per-channel `isense` and diagnostic enable (`den`) |
| **CAN Bus** | `ISO1050` (`SOP-8`) | Texas Instruments | Galvanically isolated CAN transceiver (`CANH2`, `CANL2`) |
| **EEPROM** | `M24256-BFDW6TP` (`8-TSSOP`) | STMicroelectronics | 256 Kbit I²C EEPROM (`scl`, `sda`, up to 1 MHz) |
| **USB Interface** | USB 3.1 Type-C 24-pin RA + `USBLC6-2SC6` | STMicroelectronics / Various | Firmware flashing, debugging, and diagnostics (`USB_DP`, `USB_DM`) |
| **Main Harness Connector** | `HCCPHPE24BKA90F` | Aptiv | 24-pin automotive right-angle PCB connector |

---

## Key Signal Interfaces

- **Lighting Outputs:** `highbL`, `highbR`, `LowbL`, `LowbR` (controlled via `HighBon`, `LowBon`, `in1`–`in4`, `den`, `mode`)
- **Lighting Inputs / Feedback:** `in highbL`, `in highbR`, `in LowbL`, `in LowbR`, `wake`, `12v in mon`
- **Current Sensing & Diagnostics:** `isense1`–`isense4`, eFuse `current monitor`, eFuse `FLT`
- **Communications:** Isolated CAN (`CANH2`/`CANL2`, `cTX1`/`cRX1`, `cTX2`/`cRX2`), I²C (`scl`/`sda`), USB (`USB_DP`/`USB_DM`)

---

## Working with This Repository

### Prerequisites

- **Altium Designer** (with access to the Febracing / Altium 365 component library if updating managed components)
- **Git** for version control

### Opening the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/brunobohrer/MQB-G7-WEC-high-beams.git
   cd MQB-G7-WEC-high-beams
   ```
2. Open `wec.PrjPcb` in **Altium Designer**.

### Version Control Guidelines

The included `.gitignore` automatically excludes generated and temporary Altium Designer files so the repository stays clean:

- `__Previews/` — Altium document preview caches
- `History/` — Local Altium backup history
- `Project Logs*/` — Compilation and ECO log files
- `Project Outputs*/` — Generated fabrication/assembly outputs (Gerbers, BOMs, etc.)
- `*.PrjPcbStructure`, `*.metadata`, `*.PcbDoc.htm`, `CompareHistory/`

> **Note for Altium 365 users:** If this workspace is also synced with Altium 365, keep the Altium 365 remote as `origin` and push to GitHub via a dedicated `github` remote (`git push github master`) so Altium 365 cloud sync continues to work without conflict.
