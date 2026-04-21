# Getting Started with the Protoplast X PBR3D

This guide provides a professional, streamlined workflow to get your first print started on the Protoplast X PBR3D.

## 1. Core Operating Rules
Before operating the machine, you must adhere to these hard limits:
* **Material:** Use **1.75 mm PLA only**.
* **Nozzle Temperature:** Never exceed **240°C** (to prevent PTFE damage).
* **Bed Temperature:** Always set to **0°C** (this revision has no heated bed).
* **Supervision:** Never leave the printer unattended; you must remain in the lab while a job is active.

## 2. File Preparation
Use **PrusaSlicer** with the following mandatory parameters:
* **Nozzle Diameter:** 0.4 mm.
* **Layer Height:** 0.2 mm standard (0.35 mm for the first layer).
* **Temperature:** 220°C Nozzle / 0°C Bed.
* **Retraction:** Strictly **2 mm** at **40 mm/s**.
* **Export:** Save your model as a **.gcode** file.

## 3. Connecting to the System
1.  Connect your device to the **lab Wi-Fi**.
2.  Open a web browser and navigate to: `http://protoplast-studio-llp.local`
3.  The **Mainsail** dashboard will load, providing full control of the printer.

## 4. Hardware Setup
1.  **Heat the Nozzle:** In Mainsail, set the hotend to **220°C**.
2.  **Load Filament:** Insert PLA into the extruder until it seats; then, in the console, run `G1 E50 F200` to prime the nozzle.
3.  **Home All Axes:** Click **Home All** or send `G28` to calibrate the printer's position.
4.  **Prepare Bed:** Ensure the 160x170 mm surface is clean; use a plastic scraper to remove any debris.

## 5. Starting the Print
1.  **Upload:** Drag your `.gcode` file into the **Jobs** panel in Mainsail.
2.  **Execute:** Select the file and click **Print**.
3.  **Monitor:** You must watch the **first 10 minutes** of the print to ensure the first layer adheres correctly.

## 6. Completion and Shutdown
1.  **Removal:** Wait for the hotend to cool below **50°C** before removing your part with a plastic scraper.
2.  **Software Shutdown:** In the Mainsail power menu, select **Host Shutdown**.
3.  **Power Down:** Once the web connection drops, flip the physical switch on the **ATX PSU**.

---
**In Case of Emergency:** If you see smoke, smell burning, or hear loud clicking, immediately click **Emergency Stop** in Mainsail and notify the lab instructor.