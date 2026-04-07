# Product Requirements Document (PRD)
**Product Name:** 3D Printer
**Revision:** A
**Date:** April 2026


---

## 1. Product Overview & Use Case

The Protoplast X PBR3D is a compact, open-architecture FDM (Fused Deposition
Modeling) 3D printer developed for educational use within the PCB Design Club
Lab of the Electrical Engineering Department. The printer enables students to
fabricate custom mechanical parts, enclosures, mounting brackets, and
prototypes that support their PCB design and electronics projects.

The product promotes hands-on learning in additive manufacturing, mechanical
design, and embedded systems, serving as a practical fabrication resource for
club members.

---

## 2. Target Customer / Application

- **Primary placement:** PCB Design Club Lab, Electrical Engineering Department
- **Target users:** Undergraduate and postgraduate students (club members)
- **Key use cases:**
  - Printing custom PCB enclosures and mounting brackets
  - Creating mechanical adapters and fixtures for electronics projects
  - Rapid prototyping of student-designed components
  - Supporting interdisciplinary club projects and competitions

---

## 3. Functional Requirements

| ID    | Requirement                          | Value / Description                    |
|-------|--------------------------------------|----------------------------------------|
| FR-01 | Print technology                     | FDM (Fused Deposition Modeling)        |
| FR-02 | Build volume                         | 160 × 160 × 160 mm (6.3" × 6.3" × 6.3") |
| FR-03 | Supported materials                  | PLA, PETG                              |
| FR-04 | Nozzle diameter                      | 0.4 mm                                 |
| FR-05 | Motion architecture                  | Cartesian, cantilever style            |
| FR-06 | Drive system                         | GT2 timing belts and pulleys           |
| FR-07 | Stepper motors                       | Standard NEMA 17                       |
| FR-08 | Stepper drivers                      | 1/16 microstepping                     |
| FR-09 | Control electronics                  | RAMPS 1.4 board                        |
| FR-10 | Firmware                             | Klipper (open-source)                  |
| FR-11 | User interface                       | Web UI via Raspberry Pi Zero 2W        |
| FR-12 | File transfer                        | Network (via web interface)            |
| FR-13 | Power supply                         | ATX desktop PSU, 12V rail to RAMPS     |
| FR-14 | Input voltage                        | 230V AC (Indian standard)              |
| FR-15 | Heated bed                           | Not included (this revision)           |
| FR-16 | Enclosure                            | None — fully open configuration        |

---

## 4. Performance Requirements

| ID    | Parameter             | Target Value                                       |
|-------|-----------------------|----------------------------------------------------|
| PR-01 | Print speed           | Up to 100 mm/s                                     |
| PR-02 | Dimensional accuracy  | ±0.2 mm (estimated, based on 1/16 microstepping with NEMA 17 and GT2 drive) |
| PR-03 | Layer resolution      | 0.1 mm – 0.3 mm (typical range for 0.4 mm nozzle) |
| PR-04 | Max hotend temperature| 240°C (limited by PTFE-lined (Teflon) throat on V6 hotend) |
| PR-05 | Heated bed temperature| N/A — no heated bed in this revision               |

> **Note on accuracy:** Dimensional accuracy of ±0.2 mm is an engineering
> estimate based on the drive system used. Actual measured accuracy to be
> confirmed after calibration testing and updated in a future revision.

---

## 5. Environmental Requirements

| Parameter         | Condition                                |
|-------------------|------------------------------------------|
| Operating location| Indoor laboratory environment            |
| Ambient temperature| 15°C – 35°C (typical Indian lab conditions)|
| Humidity           | Non-condensing                           |
| Power input        | 230V AC, 50 Hz (Indian standard)         |
| Ventilation        | Open-frame printer — adequate room ventilation recommended when printing PETG |

---

## 6. Regulatory & Compliance

This is a student-built, educational prototype. No formal regulatory
certification (CE, UL, BIS) has been pursued for this revision.

The following are design intentions for future compliance consideration:

- RoHS-aware component selection preferred
- Open-source firmware (Klipper) — no proprietary software dependencies
- Thermal runaway protection to be enabled in firmware (Klipper default)

> **Formal compliance documentation is deferred to a future commercial revision.**

---

## 7. Success Metrics

| ID    | Metric                                                       |
|-------|--------------------------------------------------------------|
| SM-01 | Printer successfully completes a full 160 mm tall print      |
| SM-02 | Dimensional error on calibration cube within ±0.2 mm on X/Y/Z |
| SM-03 | Printer reliably used by club members for at least one project cycle |
| SM-04 | Web UI accessible and functional for job management          |

---

## 8. Assumptions & Constraints

- All components are sourced locally within India; part availability affects
  design decisions on an ongoing basis.
- This revision does not include a heated bed; PETG printing may require
  adhesion aids (glue stick, painter's tape).
- No enclosure is provided; printing of high-warp materials (ABS, Nylon) is
  out of scope for this revision.
- The printer is operated exclusively by students in a supervised lab
  environment.
- Cost documentation is maintained separately (refer to Costed BOM document).