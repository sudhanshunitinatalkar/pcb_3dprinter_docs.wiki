# 3D Printer Maintenance Manual
**Revision:** 2
**Date:** April 2026

---

## 1. Maintenance Philosophy

This printer is a student-built, open-architecture machine. Maintenance is the responsibility of the instructor or designated club technician — not general student operators. 

The goals of this maintenance program are:
* Prevent print failures during lab sessions.
* Extend component life (nozzle, PTFE tube, belts).
* Catch electrical issues before they become safety hazards.
* Keep Klipper configuration accurate as components wear.

---

## 2. Maintenance Schedule

| Task | Interval | Who |
| :--- | :--- | :--- |
| Inspect nozzle for partial clog | If any print issues occur | Technician |
| Check Bowden tube connections | If any print issues occur | Technician |
| Check belt tension — X, Y, Z | Monthly | Technician |
| Lubricate MGN12H linear rails | Monthly | Technician |
| Inspect PTFE tube inside hotend | Monthly | Technician |
| Check all wiring connections | Monthly | Instructor |
| Verify MK8 extruder calibration | Every 3 months | Instructor |
| Check ATX PSU fan and vents | Monthly | Instructor |
| Backup printer.cfg | After any change | Instructor |
| Full electrical inspection | Every 6 months | Instructor |

---

## 3. Nozzle & Hotend Maintenance

The system utilizes a normal V6 Bowden hotend. 

### 3.1 Checking for a Partial Clog
Signs of a partial clog:
* Under-extrusion (thin, incomplete layers).
* Extruder clicking during printing.
* Inconsistent line width in first layer.

### 3.2 Cold Pull Procedure (Preferred — Non-Destructive)
1. Heat hotend to 200°C (PLA).
2. Push filament manually until it flows cleanly.
3. Cool hotend to 90°C — do not let it fully cool.
4. While still at 90°C, pull the filament firmly and steadily upward.
5. The tip of the pulled filament will carry debris from the nozzle interior.
6. Inspect the tip — it should be clean and formed to the nozzle shape.
7. Repeat 2–3 times until the pulled tip is clean.

### 3.3 Nozzle Replacement
Replace the nozzle if cold pulls continue to show contamination, or after approximately 200–300 print hours (brass nozzle).

**Procedure:**
1. Heat hotend to 240°C — nozzle must be hot to avoid damaging the heater block threads.
2. Hold the heater block steady with pliers (do not grip the wires).
3. Unscrew the nozzle with a 7 mm spanner or socket.
4. Install new nozzle — thread in hand-tight, then firm with spanner. Do not overtighten.
5. Allow to cool and verify no leaks at the heater block joint.

> **Warning:** Never remove the nozzle cold. The thermal expansion difference between the nozzle and heater block will cause the threads to seize or strip.

---

## 4. PTFE Tube Inspection & Replacement

The PTFE (Teflon) tube runs from the normal MK8 extruder, through the Bowden tube, into the V6 hotend throat. This is the most critical wear component on this printer.

### 4.1 Inspection
Inspect the PTFE tube monthly and replace if any of the following are present:
* Discolouration (yellowing) near the hotend end.
* Deformation at either coupler end (chewed or oval cross-section).
* Filament grinding marks inside the tube.
* Any gap between the PTFE tube end and the nozzle (causes jams and stringing — this is the most common failure mode on Bowden setups).

### 4.2 Replacement Procedure
1. Heat hotend to 200°C and retract filament fully (unload).
2. Cool hotend completely.
3. Press the collet clip on the Bowden coupler at the hotend end and pull the tube out.
4. Do the same at the MK8 extruder end.
5. Cut a new length of PTFE tube (ID: 2 mm, OD: 4 mm, 1.75 mm filament compatible).
6. Cut the hotend end of the tube square and clean — use a sharp blade, not scissors. A diagonal or rough cut causes gaps at the nozzle.
7. Push the new tube fully into the hotend coupler until it seats against the nozzle, then heat to 200°C and push again — the tube seats fully only when warm.
8. Install the extruder end of the tube.
9. Verify there is no gap by attempting a cold pull after installation.

---

## 5. Normal Belt Drive System Tension — X, Y, Z

The system uses a normal belt drive system. 

### 5.1 How to Check Tension
Pluck each belt like a guitar string. The sound should be a consistent mid-range tone — not a loose, dull thud, and not a very high-pitched twang.

A better method: with the printer powered off, push the printhead by hand along X and Y. Motion should feel smooth and firm with no slack or slop. The Z axis carriage should not sag or drop when the motor is disabled.

### 5.2 Signs of a Worn Belt
Replace the belt if you see:
* Cracking or fraying on the teeth.
* Skipping under load (causes layer shifts).
* Permanent deformation or stretch.

Belt spec: **GT2, 6 mm wide, fiberglass-reinforced preferred**.

---

## 6. MGN12H Linear Rail Lubrication

### 6.1 Lubricant
Use NLGI 2 lithium grease or a dedicated linear rail grease. Do not use WD-40 (it is a degreaser, not a lubricant). Do not use 3-in-1 oil (too thin for rail carriages).

### 6.2 Procedure
1. Move the carriage to the center of the rail.
2. Apply a small amount of grease to the rail surface on both sides of the carriage.
3. Move the carriage back and forth manually to distribute the grease into the ball bearings.
4. Wipe off excess grease from the rail surface with a clean cloth.
5. Repeat for all three axes (X, Y, Z).

---

## 7. Electronics & Wiring Inspection

### 7.1 Monthly Visual Check
With the printer **powered off and unplugged**:
* All JST connectors on RAMPS are fully seated (no partial disconnections).
* Thermistor wires are not pinched or kinked near the hotend.
* Heater cartridge wires are not exposed or burnt near the heater block.
* Motor cables are not twisted or strained at the connectors.
* ATX PSU fan is spinning freely (power on briefly and observe).
* No scorch marks or discolouration on the RAMPS board.
* Grounding wire from ATX PSU case is intact.

### 7.2 Thermistor Verification
A faulty thermistor is a safety-critical issue.
In Mainsail, with the printer at room temperature, check the temperature readout. It should read ambient temperature (roughly 25–35°C in an Indian lab).
* If it reads **0°C**: open circuit — thermistor disconnected or broken wire.
* If it reads **999°C or -14°C**: short circuit or Klipper config mismatch.
* Either fault: **do not heat the hotend until resolved**.

---

## 8. MK8 Extruder Calibration Check

Perform this check every 3 months or after any MK8 extruder motor or Bowden tube replacement.

**Procedure:**
1. Mark filament 100 mm above the extruder inlet.
2. Command `G1 E100 F100` in Mainsail console.
3. Measure remaining distance from mark to inlet.
4. If more than ±2 mm error: `new_rotation_distance = (current × actual) / 100`.
5. Update in `printer.cfg`, save, and restart Klipper.

---

## 9. Klipper & Mainsail Software Maintenance

| Task | How |
| :--- | :--- |
| Update Klipper firmware | SSH to RPi → `cd ~/klipper && git pull` → reflash |
| Update Mainsail UI | Mainsail Settings → Software Update |
| Backup printer.cfg | Download via Mainsail → Configuration tab |
| Check Klipper logs for errors | Mainsail → System → Logs |
| Restart Klipper service | Mainsail → top bar → restart button |

> Always back up `printer.cfg` before any update.

---

## 10. Consumable Replacement Reference

| Consumable | Expected Life | Part Spec |
| :--- | :--- | :--- |
| Brass nozzle (0.4 mm) | 200–300 print hours | M6 thread, standard V6 style |
| PTFE Bowden tube | 3–6 months (inspect monthly) | ID 2 mm, OD 4 mm, 1.75 mm compat |
| GT2 belt (per axis) | 1–2 years (inspect monthly) | GT2 6 mm wide |
| Extruder Gears | Inspect at calibration | Normal MK8 Extruder compatible |
| Thermistor | Replace if faulty | NTC 100K, V6-compatible |
| Heater cartridge | Replace if faulty | 12V, 40W, V6-compatible |

---

## 11. Troubleshooting Reference

| Symptom | Most Likely Cause | Action |
| :--- | :--- | :--- |
| Layer shift (X or Y) | Loose belt or pulley grub screw | Re-tension belt, tighten grub screw |
| Under-extrusion | Partial nozzle clog or PTFE gap | Cold pull, inspect PTFE tube |
| Stringing | Retraction distance incorrect | Verify retraction is strictly 2 mm at 40 mm/s |
| First layer not sticking (PLA) | Z offset too high or dirty bed | Re-calibrate Z offset, clean bed, apply tape/glue |
| MK8 Extruder clicking | Clog, PTFE gap, or temp too low | Check temp, cold pull, inspect tube |
| Klipper thermal error | Heater or thermistor fault | Inspect thermistor and heater wiring |
| Temperature reads 0°C | Thermistor disconnected | Check thermistor connector on RAMPS |