# Heterogeneous Edge Compute Platform

**High-Speed Vision & Compute Carrier Board Architecture**

A highly complex, custom-designed PCB architecture integrating a **Xilinx Zynq UltraScale+ FPGA** with an **Nvidia Jetson Orin Nano**. Engineered from the ground up for advanced AI-vision edge computing, this project highlights rigorous high-speed signal routing, advanced stackup design, and automated PCB design workflows.

## 🚀 Key Features

*   **Dual-Compute Architecture:** Bridges the parallel processing power of the Jetson Orin Nano with the customizable fabric of a Zynq UltraScale+ (based on ZCU104 reference).
*   **High-Speed Interfaces:** Fully routed MIPI CSI-2 differential pairs for high-bandwidth camera and vision sensor integration.
*   **Signal Integrity (SI):** Rigorous length-matching, impedance control, and advanced via structures for high-speed signals.
*   **Power Delivery Network (PDN):** Robust power architecture catering to the transient and high-current demands of both the GPU and FPGA domains.
*   **Automated Workflows:** Custom Cadence Allegro SKILL scripts and macros for optimizing Design for Manufacturing (DFM) and automated routing constraints.

## 📁 Repository Structure

```text
├── docs/                 # Datasheets, block diagrams, and reference manuals
├── hardware/
│   ├── schematic/        # Cadence Capture/OrCAD schematic files (.dsn, .opj)
│   ├── layout/           # Cadence Allegro board files (.brd)
│   └── manufacturing/    # Fabrication outputs: Gerbers, ODB++, BOM, Pick & Place
├── scripts/              # Custom Cadence Allegro SKILL (.il) and macro (.scr) files
└── .gitignore            # Hardware-specific gitignore for Cadence tools
```

## 🛠️ Toolchain

*   **Schematic Capture:** Cadence OrCAD Capture
*   **PCB Layout:** Cadence Allegro PCB Designer
*   **Scripting:** Cadence SKILL (Lisp-based), Allegro Scripting

## 📈 Current Development Status

*   [x] Initial component placement and stackup definition based on ZCU104 reference.
*   [ ] Integration of Jetson Nano Orin MIPI interfaces.
*   [ ] High-speed routing and length matching for DDR and MIPI pairs.
*   [ ] Final DFM checks and manufacturing file generation.

---
*Designed & Architected by Kerem.*
