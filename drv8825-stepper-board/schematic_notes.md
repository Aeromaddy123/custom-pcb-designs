# DRV8825 5-Axis Stepper Driver Board — Schematic Notes

## Overview
5-channel microstepping motor driver board for the 5-DOF Robotic Arm project.
Each DRV8825 drives one NEMA 17 stepper motor at up to 2.5A/phase.

## Power Architecture
```
24V SMPS input (screw terminal, XT30)
     │
     ├── TVS diode (SMBJ28A) — overvoltage clamp
     ├── 100μF / 35V electrolytic (bulk decoupling per driver)
     └── 5× DRV8825 VMOT pins

Logic supply: separate 5V input (2-pin header)
     └── 10μF + 100nF bypass at each DRV8825 VCC pin
```

## Microstepping Configuration
Jumper headers (3-pin, 2.54mm) on each axis for MS1/MS2/MS3:
| MS1 | MS2 | MS3 | Mode    |
|-----|-----|-----|---------|
|  0  |  0  |  0  | Full    |
|  1  |  0  |  0  | Half    |
|  0  |  1  |  0  | 1/4     |
|  1  |  1  |  0  | 1/8     |
|  0  |  0  |  1  | 1/16    |
|  1  |  0  |  1  | 1/32    |

Default populated: 1/16 microstepping (MS1 + MS3 jumpered)

## Current Sense Resistors
0.1Ω / 1% / 1W on each motor winding.
Vref trim potentiometer accessible on top of board.
Vref = 8 × Imax × Rsense → for 1.5A: Vref = 8 × 1.5 × 0.1 = 1.2V

## Layout Notes
- DRV8825s placed in a row with 5mm spacing
- Motor output screw terminals on opposite edge from power input
- Copper pour (2oz) on VMOT plane on top layer
- Ground pour on bottom layer
- Stitching vias every 5mm around motor current paths
- Heatsink mounting: 2× M2 holes per DRV8825, 3mm pad clearance

## GPIO Connections to Arduino Mega
| Signal | Pin (per axis) |
|--------|---------------|
| STEP   | Digital (PWM capable preferred) |
| DIR    | Digital |
| ENABLE | Single shared pin (all axes) |
| FAULT  | Digital input (with 10kΩ pull-up) |
| SLEEP  | Tied HIGH via 10kΩ (always awake) |

## BOM Highlights
| Part | Value | Package |
|------|-------|---------|
| U1–U5 | DRV8825 | HTSSOP-28 |
| C1–C5 (VMOT bulk) | 100μF 35V | Radial D10 |
| C6–C15 (bypass) | 100nF 50V | 0402 |
| R_SENSE (10×) | 0.1Ω 1W | 2512 |
| TVS | SMBJ28A | SMB |
| J1–J5 (motor out) | 4-pin screw terminal | 3.5mm pitch |
| J6 (24V in) | XT30 right-angle | Through-hole |
