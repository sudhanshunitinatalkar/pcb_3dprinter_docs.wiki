# 3D Printer — User (Operator) Manual
**Revision:** 2
**Date:** April 2026

---

## 1. Before You Touch the Printer

Read this entire manual before operating the printer. You must be signed off by the instructor before printing independently.

**Hard limits — memorize these:**

| Rule                                 | Reason                                  |
|--------------------------------------|-----------------------------------------|
| Max hotend temperature: **240°C** | PTFE tube inside hotend melts above this|
| Filament: **1.75 mm PLA only** | System is tuned specifically for 1.75 mm PLA profiles |
| Materials: **PLA only** | No heated bed (0°C); other materials will warp or fail to adhere |
| Never leave printer unattended       | Fire and jam risk                       |

---

## 2. What You Need Before Starting a Print

Before you approach the printer, have the following ready:

* Your 3D model exported as a `.gcode` file from PrusaSlicer
* Correct slicer settings loaded (using the provided `PRMITR` profile)
* PLA filament loaded and ready (1.75 mm)
* Laptop or phone connected to the lab Wi-Fi network

---

## 3. Slicer Settings (Before You Export .gcode)

Ensure your PrusaSlicer is using the configured bundle. If manually verifying, these are the strict parameters required for this machine:

| Parameter             | Value Configuration                  |
|-----------------------|--------------------------------------|
| Nozzle diameter       | 0.4 mm                               |
| Filament diameter     | 1.75 mm                              |
| Nozzle temperature    | 220°C (First layer and subsequent)   |
| Bed temperature       | 0°C (Disabled - Unheated bed)        |
| Print speed           | 100–300 mm/s (Profile dependent)     |
| Layer height          | 0.2 mm (Standard)                    |
| First layer height    | 0.35 mm                              |
| Cooling fan           | 35% to 100% (Always on for PLA)      |
| Retraction distance   | 2 mm                                 |
| Retraction speed      | 40 mm/s                              |

> **Important — Retraction & Bed:** This specific printer configuration uses a highly tuned **2 mm** retraction distance despite the Bowden setup. Do not increase this unless instructed. Never set a bed temperature above 0°C. 

---

## 4. Accessing the Printer (Mainsail / Moonraker Web UI)

1. Connect your device to the **lab Wi-Fi network**.
2. Open a browser and navigate to the printer host:
   ```text
   http://protoplast-studio-llp.local
   ```
   *(If the local hostname fails, ask your instructor for the current IP address)*
3. The Mainsail dashboard will load. You will see:
   * Temperature readouts (hotend, bed)
   * Printer status
   * File upload area
   * Console

> You do not need to install any software. Any browser on any device works.

---

## 5. Step-by-Step Print Procedure

### Step 1 — Upload Your File

1. In Mainsail, click **"Upload File"** (or drag and drop your `.gcode` file into the Jobs panel).
2. Wait for the upload to complete.
3. Your file will appear in the file list.

### Step 2 — Load Filament

**Only do this if filament is not already loaded.**

1. In Mainsail, go to the **Temperature** section.
2. Set hotend temperature for PLA to **220°C**.
3. Wait for the hotend to reach temperature (watch the readout).
4. Once at temperature, manually push filament into the Bowden tube inlet at the extruder end until you feel resistance.
5. In the Mainsail console, type:
   ```text
   G1 E50 F200
   ```
   *(This commands 50 mm of extrusion at a slow feed rate.)*
6. Watch the nozzle — filament should emerge smoothly.
7. If the old filament colour is still coming out, repeat until the new colour runs clean.

### Step 3 — Check the Bed Surface (160x170 mm area)

1. Visually inspect the print surface:
   * Clean? No leftover plastic from a previous print?
   * If dirty: let the surface cool completely, then gently scrape residue off with a plastic scraper. Never use metal tools on the bed.
2. Because this printer prints PLA on an unheated bed, ensure the surface is perfectly clean. Use painters tape or a thin layer of glue stick if adhesion issues occur.

### Step 4 — Home the Printer

In the Mainsail dashboard, click **"Home All"** (or send `G28` in the console).

The printer will move to its zero positions across X, Y, and Z. Wait until homing is complete before touching anything.

### Step 5 — Start the Print

1. In the Mainsail file list, click your uploaded `.gcode` file.
2. Click **"Print"**.
3. Watch the **first layer** carefully:
   * Filament should stick flat to the bed (First layer height is set thick at 0.35 mm to help).
   * Lines should be slightly squished — not round on top, not gaps between.
   * If the first layer looks wrong, cancel and re-check Z offset.

### Step 6 — Monitor the Print

* Stay in the lab for the **first 10 minutes** minimum.
* Check that layers are building evenly.
* Watch for: spaghetti (filament in the air), layer shifts, clicking from the extruder.
* You can safely leave after the first 10 minutes if the print looks good, **but check back regularly.**
* Never leave the lab with the printer running and no one present.

### Step 7 — Removing the Finished Print

1. Wait for the hotend to cool below **50°C** before reaching near the nozzle.
2. Use a plastic scraper to gently lift the print from the corner. 
3. **Never use metal tools** to pry a print — you will damage the bed surface.

### Step 8 — Power Down (End of Session)

If you are the last user of the day:

1. Ensure hotend temperature is at **0°C** (cooled down — confirm in Mainsail).
2. In Mainsail console, send:
   ```text
   M84
   ```
   *(This disables the stepper motors.)*
3. Do not unplug the Raspberry Pi abruptly. In Mainsail, use the **power icon (top right) → "Host Shutdown"** to shut down the Pi cleanly.
4. Once the web interface drops connection, power off the ATX PSU using the hardware switch.

---

## 6. What to Do If Something Goes Wrong

| Problem                          | What you see                        | What to do                                      |
|----------------------------------|-------------------------------------|-------------------------------------------------|
| No extrusion on first layer      | Nozzle moves but nothing comes out  | Pause print, check filament is loaded, check temp |
| Stringing between parts          | Fine threads of plastic in the air  | Do not adjust retraction past 2mm yet; report to instructor |
| Print detaches from bed mid-print| Spaghetti on the bed               | Cancel print immediately. Let cool, clean bed, apply tape/glue |
| Layer shift                      | Print is offset midway through      | Cancel print. Report to instructor             |
| Extruder clicking                | Loud clicking sound from extruder   | Pause print immediately. Report to instructor  |
| Burning smell                    | Any unusual smell                   | Cancel print, power off, report to instructor  |
| Klipper error on screen          | Red error message in Mainsail       | Do not dismiss. Take a photo. Report to instructor |

---

## 7. Unloading Filament

Do this when switching materials or at end of a long lab period.

1. Heat hotend to print temperature (PLA: **220°C**).
2. In Mainsail console, send:
   ```text
   G1 E10 F200
   ```
   *(Push a little filament to relieve pressure in the nozzle.)*
3. Then send:
   ```text
   G1 E-80 F800
   ```
   *(Retract 80 mm quickly to pull filament out of the hot zone.)*
4. Manually pull the filament out from the extruder end.
5. Coil the filament and clip it to the spool to prevent tangling.
6. Store filament in a sealed bag or dry box if not in use.

---

## 8. Quick Reference Card

```text
PRINT TEMP:      PLA 220°C
MAX TEMP:        240°C — never exceed
BED TEMP:        0°C (Unheated)
FILAMENT:        1.75 mm PLA
RETRACTION:      2 mm at 40 mm/s
HOST URL:        http://protoplast-studio-llp.local
HOME BEFORE PRINT: always — G28
FIRST LAYER:     watch for 10 minutes minimum
NEVER LEAVE:     printer running with no one in the lab
COOL DOWN:       before removing print or touching nozzle
SHUT DOWN:       Mainsail → Host Shutdown → then power off PSU
```