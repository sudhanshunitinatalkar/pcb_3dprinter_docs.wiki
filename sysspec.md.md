# System Specification (SYS-SPEC)

**Product Name:** 3D Printer
**Revision:** A  
**Date:** April 2026  

---

## 1. Document Control

| Item             | Description                              |
|------------------|------------------------------------------|
| Revision         | A                                        |
| Units            | mm                                       |
| Input Voltage    | 230V AC, 50 Hz (Indian standard)         |
| System Voltage   | 12V DC (from ATX PSU)                    |

---

## 2. System Architecture Overview

The Protoplast X PBR3D is a Cartesian FDM 3D printer built on a cantilever gantry architecture. It uses a single printhead on a cantilevered X-axis supported by a single MGN12H linear rail per axis (X, Y, Z). Motion is driven by GT2 belts with input shaping enabled. System control is handled by a RAMPS 1.4 board running Klipper firmware, managed remotely via a Raspberry Pi Zero 2W over a local Wi-Fi web interface. There is no physical display on the printer.

---

## 3. System Block Diagram

```text
                    ┌──────────────────────┐
                    │    230V AC mains     │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │    ATX desktop PSU   │
                    │    12V DC output     │
                    └──────────┬───────────┘
                               │
          ┌────────────────────▼──────────────────────┐
          │               RAMPS 1.4 board             │
          │         Arduino Mega 2560 — central hub   │
          └──┬─────────┬─────────┬──────┬────┬────┬───┘
             │         │         │      │    │    │
          [X motor] [Y motor] [Z motor] │  [V6 hotend]──►(thermistor
          NEMA 17   NEMA 17   NEMA 17   │  heater+         feedback)
                                        │  thermistor
                               [Extruder│  [Part cooling fan]
                                motor]  │  [Endstops X/Y/Z]
                               NEMA 17  │  mechanical
                               Bowden   │
                                        │ USB serial
                    ┌───────────────────▼──────────────┐
                    │       Raspberry Pi Zero 2W       │
                    │    Klipper host — USB to RAMPS   │
                    └──────────────┬───────────────────┘
                                   │ Wi-Fi 2.4 GHz
                    ┌──────────────▼────────────────────┐
                    │         Mainsail web UI           │
                    │       browser on any device       │
                    └───────────────────────────────────┘
```

---

## 4. Subsystem Specification:

### 4.1 Mechanical Structure

| Parameter              | Value                                     |
|------------------------|-------------------------------------------|
| Frame material         | Aluminum extrusion — 2020 and 2040 profile mix |
| Frame architecture     | Cartesian, cantilever gantry              |
| Build Volume (X×Y×Z)   | **160 × 170 × 200 mm** |
| Axis Min Position      | X: -2 mm, Y: -2 mm, Z: 0.5 mm             |
| Frame squareness target| ±0.2 mm over full travel                  |

---

### 4.2 Motion & Kinematic System

| Axis | Rail/Guide       | Drive Configuration | Motor       | Endstop     | Homing Speed |
|------|------------------|---------------------|-------------|-------------|--------------|
| X    | MGN12H (single)  | GT2 belt (32mm rot. dist) | NEMA 17 | Mechanical  | 60 mm/s      |
| Y    | MGN12H (single)  | GT2 belt (32mm rot. dist) | NEMA 17 | Mechanical  | 60 mm/s      |
| Z    | MGN12H (single)  | GT2 belt (60:16 gear ratio, 40mm rot. dist) | NEMA 17 | Mechanical | 10 mm/s      |

* **Belt type:** GT2, 6 mm wide
* **Microstepping:** 1/16 across all axes
* **Calculated X/Y Resolution:** 0.01 mm per microstep
* **Calculated Z Resolution:** ~0.0033 mm per microstep
* **Global Max Velocity:** 300 mm/s (Z-axis limited to 30 mm/s)
* **Global Max Acceleration:** 600 mm/s² (Z-axis limited to 300 mm/s²)
* **Resonance Compensation (Input Shaping):**
    * **X-Axis:** MZV at 95.0 Hz
    * **Y-Axis:** MZV at 46.4 Hz

---

### 4.3 Extrusion & Thermal System

| Parameter              | Value                                     |
|------------------------|-------------------------------------------|
| Hotend                 | E3D V6-style, PTFE (Teflon) lined throat  |
| Max hotend temperature | 250°C (Firmware limit)                    |
| Nozzle diameter        | 0.400 mm                                  |
| Filament diameter      | 1.750 mm                                  |
| Extruder type          | Bowden (Rotation distance: 33.500)        |
| Extruder motor         | NEMA 17                                   |
| Heated bed             | None (this revision)                      |
| Part cooling           | 1× radial/blower fan (Pin: PH6)           |
| Temperature sensing    | EPCOS 100K B57560G104F (NTC Thermistor)   |
| PID Tuning             | $K_p = 22.2$, $K_i = 1.08$, $K_d = 114$   |
| Pressure Advance       | Enabled ($0.40$)                          |

---

### 4.4 Control Electronics

| Component        | Specification                                    |
|------------------|--------------------------------------------------|
| Main controller  | RAMPS 1.4 (Arduino Mega 2560 base)               |
| Stepper drivers  | TMC2209 (implied standalone/STEP+DIR mode)       |
| Firmware         | Klipper (open-source)                            |
| Host computer    | Raspberry Pi Zero 2W                             |
| Serial Connection| `/dev/serial/by-id/usb-Arduino...-if00`          |
| User interface   | Web UI (Mainsail or Fluidd) over Wi-Fi           |

---

### 4.5 Power & Safety System

| Parameter              | Value                                     |
|------------------------|-------------------------------------------|
| AC input               | 230V AC, 50 Hz (Indian standard)          |
| Power supply type      | ATX desktop PSU                           |
| System operating voltage | 12V DC (from ATX 12V rail)             |
| PSU rating             | 180 watts at 12V                         |
| Fusing                 | ATX PSU internal protection              |
| Grounding              | Via ATX PSU chassis ground               |
| Thermal runaway        | Implemented via Klipper firmware         |

---

### 4.6 User Interface & Software

| Element              | Description                                    |
|----------------------|------------------------------------------------|
| Web interface        | Mainsail or Fluidd (hosted on RPi Zero 2W)     |
| File Management      | Virtual SD Card (`~/printer_data/gcodes`)      |
| Print Macros         | Custom `CANCEL_PRINT`, `PAUSE`, `RESUME` enabled|
| Slicer software      | PrusaSlicer or Cura (user-installed, off-board) |
| Configuration files  | `printer.cfg` (Klipper — version controlled)   |

---

## 5. System Interfaces Summary

| Interface         | Description                                      |
|-------------------|--------------------------------------------------|
| Power             | 230V AC → ATX PSU → 12V DC → RAMPS 1.4          |
| Motion control    | RAMPS 1.4 → stepper drivers → NEMA 17 motors       |
| Thermal           | RAMPS 1.4 → heater cartridge ↔ EPCOS thermistor  |
| Endstops          | Mechanical switches → RAMPS signal inputs         |
| Host ↔ Controller | USB serial (Raspberry Pi Zero 2W ↔ RAMPS)         |
| User ↔ System     | Wi-Fi web browser → RPi web UI → Klipper          |

---

## 6. Reliability Targets

The following informal targets are stated for lab use:

* Continuous print duration: up to 8 hours without intervention
* Expected maintenance interval: nozzle check every 20–30 print hours
* Belt and motion inspection: monthly