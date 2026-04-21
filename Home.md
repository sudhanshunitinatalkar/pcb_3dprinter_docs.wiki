# 3D Printer Documentation

Welcome to the official documentation repository for the **3D Printer**, a custom Cartesian FDM 3D printer. This repository serves as the central knowledge base for the printer's specifications, daily operation, and long-term maintenance.

## Document Directory

Below is the index of all project documentation. Click on any link to navigate to the respective manual:

* **[Getting Started](getting_started.md)**
  *Start Here.*
* **[Product Requirements Document (PRD)](prd.md)**
  *High-level goals, requirements, and scope of the printer project.*
* **[System Specification (SYS-SPEC)](sysspec.md)**
  *Detailed technical specifications, architecture overview, kinematics, and electrical systems.*
* **[User (Operator) Manual](operatorman.md)**
  *Standard operating procedures, slicer settings, print workflows, and basic troubleshooting for lab users.*
* **[Maintenance Manual](maintainanceman.md)**
  *Routine maintenance schedules, component replacement guides (PTFE, nozzles, belts), and calibration procedures for lab technicians/instructors.*
* **[Instruction Manual](instrcutman.md)**
  *Step-by-step assembly, configuration, or specific operational instructions.*

## Quick Specifications Reference

* **Architecture:** Cartesian, cantilever gantry
* **Build Volume:** 160 × 160 × 160 mm
* **Supported Materials:** 1.75mm PLA only (Unheated bed)
* **Firmware:** Klipper (hosted on Raspberry Pi Zero 2W)
* **Controller:** RAMPS 1.4 (Arduino Mega 2560 base)
* **Extrusion System:** MK8 Extruder (Bowden) to V6-style Hotend
* **Network Interface:** Mainsail Web UI 