# 🔌 Custom PCB Designs

> Collection of 5+ production-ready custom 2-layer PCBs designed in KiCAD for robotics, embedded systems, and power electronics — from concept to manufactured board.

![Tool](https://img.shields.io/badge/CAD-KiCAD%206%2F7-blue)
![Boards](https://img.shields.io/badge/Boards-5%2B%20Designs-orange)
![Layer](https://img.shields.io/badge/Layer%20Count-2--Layer-green)
![Status](https://img.shields.io/badge/Status-Production--Tested-brightgreen)

---

## 📌 Overview

All PCBs in this collection are fully designed (schematic → layout → DRC-clean → Gerber exported), manufactured via JLCPCB/PCBWay, assembled, and tested in real hardware projects. Every design prioritises noise immunity, compact layout, and ease of rework.

---

## 🗂️ PCB Catalogue

### 1. LQR Robot Main Board
**Project**: Self-Balancing Robot
**Purpose**: Arduino Nano + DRV8833 dual motor driver + MPU6050 breakout + power regulation
**Size**: 80×55mm
**Power**: 3S LiPo (11.1V) → 5V (LM2596) → 3.3V (AMS1117)
**Key features**:
- Reverse polarity protection (P-MOSFET)
- TVS diode on motor lines
- Separate analog/digital ground planes
- Testpoints on all key nets

---

### 2. DRV8825 5-Axis Stepper Driver Board
**Project**: 5-DOF Industrial Robotic Arm
**Purpose**: 5× DRV8825 stepper drivers + microstepping config jumpers + thermal management
**Size**: 120×80mm
**Power**: 24V motor bus, 5V logic (separate supply input)
**Key features**:
- Individual FAULT and SLEEP lines per driver
- Heatsink mounting holes on all DRV8825 pads
- Enable/disable all axes via single GPIO
- Screw terminals for motor outputs (1.5mm² wire rating)

---

### 3. EMG Analog Front-End Board
**Project**: Bionic Prosthetic Arm
**Purpose**: 2-channel EMG signal conditioning (INA128 instrumentation amp + Sallen-Key bandpass)
**Size**: 45×35mm
**Supply**: ±5V dual-rail (from charge pump or dual LiPo)
**Key features**:
- Very high input impedance at electrode pads (10MΩ input resistors)
- Right-leg drive (RLD) circuit to suppress common-mode noise
- Snap connector footprints for disposable Ag/AgCl electrodes
- Output DC-blocked at 1Hz for safe ADC input

---

### 4. Quadcopter Power Distribution Board (PDB)
**Project**: Autonomous Medical Quadcopter
**Purpose**: 4S LiPo → 4× ESC power distribution + 5V BEC + current sensing
**Size**: 65×65mm (fits F450 frame centre plate)
**Power**: 4S LiPo (16.8V max), 60A continuous, 120A burst
**Key features**:
- 2oz copper pour on power planes (current rating)
- ACS712 hall-effect current sensor
- XT60 input, 4× XT30 ESC outputs
- LED power indicator with 1kΩ current limit

---

### 5. AI Surveillance Node Power + GPIO Board
**Project**: AI Surveillance Node
**Purpose**: RPi 4 expansion — 5V power filtering + GPIO level shifter + buzzer driver
**Size**: 50×40mm (RPi HAT footprint)
**Power**: 5V 3A input (USB-C) → clean 5V for RPi + 3.3V GPIO
**Key features**:
- TVS diodes on all GPIO lines
- MOSFET buzzer driver (GPIO-controlled, 12V buzzer compatible)
- 3.3V↔5V level shifting for external sensors
- Stacking header footprint (Pi HAT compliant)

---

## 🛠️ Design Standards Used

| Practice | Detail |
|----------|--------|
| ERC/DRC | All boards pass 0 errors before Gerber export |
| Trace widths | Power: ≥0.8mm, signal: 0.25mm minimum |
| Clearance | 0.2mm minimum (0.3mm for high-voltage nodes) |
| Silkscreen | Component value + reference on every part |
| Copper fills | Ground flood on both layers, stitched with vias |
| Bypass caps | 100nF ceramic + 10μF electrolytic on every IC supply pin |

---

## 📁 Repository Structure

```
custom-pcb-designs/
├── lqr-robot-mainboard/
│   ├── schematic_notes.md
│   └── bom.csv
├── drv8825-stepper-board/
│   ├── schematic_notes.md
│   └── bom.csv
├── emg-frontend/
│   ├── schematic_notes.md
│   └── bom.csv
├── quadcopter-pdb/
│   ├── schematic_notes.md
│   └── bom.csv
├── surveillance-hat/
│   ├── schematic_notes.md
│   └── bom.csv
└── README.md
```

> **Note**: Full KiCAD project files (.kicad_sch, .kicad_pcb, Gerbers) available on request.

---

## 🏭 Manufacturing Notes

All boards fabricated at **JLCPCB** with the following standard specs:
- 2-layer FR4, 1.6mm thickness
- HASL (lead-free) surface finish
- Green soldermask, white silkscreen
- Minimum trace/space: 0.1mm/0.1mm

---

## 📜 License
MIT License — Schematics and design notes free to use and adapt.

---

*Designed by [AEROMADDY](https://aeromaddy123.github.io) — Kishan Chhari*
