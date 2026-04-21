This guide outlines the end-to-end workflow for translating a 3D design into a physical part 

### Stage 1: STL Preparation
Before moving to the slicer, ensure your 3D model is exported correctly from your CAD software (e.g., Fusion 360, Blender).
* **Format:** Export as a high-resolution `.stl` (Binary is preferred for smaller file sizes).
* **Scale:** Ensure your model fits within the printer’s build volume of **160 x 170 x 200 mm**.
* **Orientation:** Position the model so the largest flat surface is facing down to ensure maximum adhesion on the unheated bed.

### Stage 2: PrusaSlicer Configuration
The 3d printer requires specific parameters to handle its cantilever architecture and Bowden extrusion system.

#### 1. Printer Settings
* **Nozzle Diameter:** 0.4 mm.
* **Retraction Distance:** 2 mm.
* **Retraction Speed:** 40 mm/s.
* **G-code Flavor:** Klipper.

#### 2. Filament Settings
* **Material:** 1.75 mm PLA.
* **Nozzle Temperature:** 220°C for all layers.
* **Bed Temperature:** 0°C (The printer has no heated bed; setting this higher in the slicer may cause Klipper errors).
* **Cooling:** Always on (35% to 100%).

#### 3. Print Settings
* **Layer Height:** 0.2 mm standard.
* **First Layer Height:** 0.35 mm (This extra thickness compensates for the unheated surface).
* **Print Speed:** 100–300 mm/s depending on the quality requirement.

### Stage 3: Slicing and Export
1.  Review the **Preview** tab in PrusaSlicer to inspect the toolpath.
2.  Check for "islands" or areas that might require supports.
3.  Click **Slice now** and then **Export G-code** to save the file to your local machine.

### Stage 4: Mainsail Interaction and Upload
The printer is managed through the Mainsail Web UI, which communicates with the Klipper firmware.

1.  **Access the UI:** Connect to the lab Wi-Fi and navigate to `http://prmitr.local` in your browser.
2.  **Upload:** In the "Jobs" or "Files" section, drag and drop your `.gcode` file. Wait for the progress bar to finish.
3.  **Pre-Heat:** Go to the Temperature section and set the hotend to **220°C**.
4.  **Homing:** Once the printer is at temperature, click **Home All** (`G28`) to synchronize the X, Y, and Z axes.

### Stage 5: Executing the Print
1.  **Bed Preparation:** Verify the bed is clean of debris. If necessary, apply a thin layer of glue stick or painter's tape to assist with PLA adhesion on the cold bed.
2.  **Start Job:** Select your file from the list and click **Print**.
3.  **First Layer Inspection:** Stay at the machine for at least the **first 10 minutes**. Observe the first layer:
    * Lines should be slightly squished and uniform.
    * If the nozzle is dragging or the filament isn't sticking, cancel the print immediately to adjust the Z-offset.
4.  **Completion:** Once finished, allow the hotend to cool to **50°C** before removing the part with a plastic scraper.

### Stage 6: Shutdown
1.  Send `M84` via the console to disable the stepper motors.
2.  Use the **Host Shutdown** option in the Mainsail power menu to safely turn off the Raspberry Pi.
3.  Turn off the physical **ATX PSU** switch only after the web interface indicates it has disconnected.