# NyxPolymer Production System

**Erebus_Node Sovereign Architecture Release**

## Overview
The **NyxPolymer Production System** is the automated material processing plant required to manufacture NyxPolymer—a compression-cast, phosphate-locked mineral composite designed for multi-century structural durability. This system provides the material foundation for the Nyx Cloister House and other sovereign architectural projects.

The system automates the precise mixing, hydration, and curing of the obsidian/hematite/ceramic matrix. It utilizes a 2.2kW high-torque planetary mixer, a closed-loop moisture and weight feedback system, and an environmental curing chamber to ensure consistent mineral bonding and thermal mass properties.

## Features
- **Automated Batch Processing:** 50kg load cell integration and precise peristaltic pump hydration control.
- **High-Torque Mixing:** 2.2kW planetary gear motor capable of handling high-viscosity mineral aggregates.
- **Environmental Curing:** Closed-loop temperature and humidity control to optimize the phosphate-locking phase.
- **Structural Integrity:** Heavy-duty aluminum extrusion frame with 3D-printed (PETG/ABS) custom sensor and motor mounts.
- **Process Telemetry:** Real-time monitoring of mix moisture, chamber temperature, and batch weight via I2C/SPI sensors.

## Repository Contents
- `nyxpolymer_production_system_GUIDE.md`: Frame assembly, sensor integration, and batch processing workflow.
- `nyxpolymer_production_system_PARTS.csv`: Complete Bill of Materials (33 parts, ~$2,121).
- `nyxpolymer_production_system_CONFIG.json`: Mixing ratios, curing profiles, and PID parameters.
- `nyxpolymer_production_system_ELECTRICAL_CONNECTIONS.json`: Sensor telemetry and motor control wiring.
- `nyxpolymer_production_system_MECHANICAL_CONNECTIONS.json`: Structural assembly and drive train alignment.

## Disclaimer & License
This repository is released into the public domain under **CC0 1.0 Universal**.
