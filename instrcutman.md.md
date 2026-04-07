# 3D printer — Instructor Manual

**Revision:** 1
**Date:** April 2026

---

## 1. Purpose of This Manual

This manual is for the lab instructor or club supervisor responsible for:

- Onboarding new student operators
- Supervising lab sessions
- Authorizing students to use the printer independently
- Performing or overseeing first-time setup and configuration
- Managing Klipper firmware and Mainsail configuration
- Enforcing lab safety

Students should NOT have access to this manual until they have completed
basic operator training.

---

## 2. Printer Overview (Instructor-Level)

| Parameter              | Value                                      |
|------------------------|--------------------------------------------|
| Architecture           | Cartesian, cantilever gantry               |
| Build volume           | 160 × 160 × 160 mm                         |
| Motion — X/Y          | GT2 belt, MGN12H linear rail               |
| Motion — Z            | GT2 belt, MGN12H linear rail               |
| Extruder               | Bowden configuration, NEMA 17              |
| Hotend                 | E3D V6-style, PTFE lined, max 240°C        |
| Heated bed             | None                                       |
| Materials              | PLA, PETG (1.75 mm filament only)          |
| Control board          | RAMPS 1.4 (Arduino Mega 2560)              |
| Drivers                | 1/16 microstepping                |
| Firmware               | Klipper                                    |
| Host                   | Raspberry Pi Zero 2W                       |
| Web UI                 | Mainsail                                   |
| Power supply           | ATX desktop PSU, 12V rail to RAMPS         |
| Input voltage          | 230V AC, 50 Hz                             |
| Display                | None — web UI only                         |

---

## 3. First-Time Setup & Configuration

### 3.1 Network Setup

1. Flash Raspberry Pi OS Lite or MainsailOS onto a microSD card.
2. Configure Wi-Fi credentials in `wpa_supplicant.conf` before first boot,
   or use the MainsailOS imager to set SSID and password directly.
3. Boot the RPi Zero 2W. Locate its IP address via your router's device list
   or use `ping mainsailos.local` from a laptop on the same network.
4. Open a browser and navigate to `http://<RPi-IP-address>` to access
   the Mainsail interface.

> **Note:** RPi Zero 2W has 2.4 GHz Wi-Fi only. Ensure the lab router
> broadcasts on 2.4 GHz.

### 3.2 Klipper printer.cfg — Key Parameters to Verify

Before first use, the instructor must verify the following in `printer.cfg`:

```ini
[stepper_x]
step_pin: ...
dir_pin: ...
microsteps: 16
rotation_distance: 40      # GT2 20T pulley: 2mm pitch × 20T = 40mm

[stepper_y]
microsteps: 16
rotation_distance: 40

[stepper_z]
microsteps: 16
rotation_distance: 40      # Confirm for Z belt drive

[extruder]
microsteps: 16
rotation_distance: ...     # Calibrate via e-steps procedure
nozzle_diameter: 0.400
filament_diameter: 1.750
max_temp: 240              # Hard limit — PTFE throat

[heater_bed]
# No heated bed — this section must be absent or disabled

[mcu]
serial: /dev/ttyUSB0       # Or ttyACM0 — confirm on your RPi
```

> **Critical:** `max_temp` on the extruder must never exceed **240°C**.
> The PTFE-lined V6 throat begins off-gassing above this temperature.
> Klipper will enforce this limit if set correctly.

### 3.3 Extruder Calibration (E-Steps / Rotation Distance)

This must be done before the printer is handed to students.

1. Mark filament 100 mm from the extruder inlet.
2. Command `G1 E100 F100` via the Mainsail console.
3. Measure how much filament was actually moved.
4. Calculate:
   ```
   new_rotation_distance = (current_rotation_distance × actual_mm) / 100
   ```
5. Update `rotation_distance` in `printer.cfg` and save.

### 3.4 First Layer / Z-Offset Calibration

1. Home all axes: `G28`
2. Use the Mainsail Z-offset calibration tool or run `PROBE_CALIBRATE`
   if a probe is fitted.
3. If no probe: use paper method — move nozzle to bed, lower Z until paper
   has slight drag. Set this as Z offset in `printer.cfg`:
   ```ini
   [stepper_z]
   position_endstop: 0.0   # Adjust to your measured offset
   ```
4. Print a single-layer calibration square and verify adhesion before
   authorizing student use.

---

## 4. Student Authorization Protocol

Before a student is permitted to operate the printer independently, they
must demonstrate competency in the following:

| Checkpoint | Task                                              | Signed off by |
|------------|---------------------------------------------------|---------------|
| S-01       | Can access Mainsail UI and upload a file          | Instructor    |
| S-02       | Can correctly load filament into Bowden tube      | Instructor    |
| S-03       | Can perform manual bed leveling (4-corner method) | Instructor    |
| S-04       | Knows max temperature limit (240°C) and why       | Instructor    |
| S-05       | Can pause and cancel a print safely               | Instructor    |
| S-06       | Knows never to leave printer unattended           | Instructor    |
| S-07       | Can identify a failed print and stop the job      | Instructor    |

> **Policy:** No student operates the printer without completing all
> checkpoints above. This checklist must be physically signed and filed.

---

## 5. Firmware Management (Instructor Only)

### 5.1 Updating Klipper

```bash
# SSH into the RPi
cd ~/klipper
git pull
make menuconfig    # Select: AVR atmega2560
make
make flash FLASH_DEVICE=/dev/ttyUSB0
```

> Students do not have SSH access. Only the instructor modifies firmware.

### 5.2 Backing Up printer.cfg

Before any firmware update, back up the config:
```bash
cp ~/printer_data/config/printer.cfg ~/printer_data/config/printer.cfg.bak
```

Store a copy off-device (USB or shared drive).

### 5.3 Restoring After a Crash

If Klipper fails to start:
1. SSH into RPi.
2. Check logs: `journalctl -u klipper -n 50`
3. Common cause: `printer.cfg` syntax error after a student-accessible
   config change. Restore from backup.

---

## 6. Instructor Safety Responsibilities

| Responsibility                                | Frequency         |
|-----------------------------------------------|-------------------|
| Verify thermal runaway protection is enabled  | Before each lab session |
| Check PTFE tube condition inside hotend       | Monthly           |
| Inspect belt tension on X, Y, Z              | Monthly           |
| Confirm no student exceeds 240°C setpoint     | Each session      |
| Ensure room is ventilated during PETG printing| Each PETG session |
| Review Mainsail print logs for anomalies      | Weekly            |

---

## 7. Lab Rules — To Be Posted in the Lab

1. Never exceed 240°C hotend temperature.
2. Never leave the printer running unattended.
3. 1.75 mm filament only. No 3 mm filament.
4. PLA and PETG only. No ABS, no Nylon, no unknown filament.
5. Do not modify `printer.cfg` without instructor approval.
6. Report any unusual noise, smell, or print failure immediately.
7. Power down fully after the last session of the day.

---

## 8. Escalation — When to Stop the Printer Immediately

Stop the printer and notify the instructor if any of the following occur:

- Burning smell from the hotend or electronics
- Hotend temperature reading as 0°C or 999°C (thermistor fault)
- Any smoke
- Stepper motor becomes very hot to touch
- Print has completely detached and nozzle is dragging through plastic
- Klipper reports a thermal runaway error