# Optimal Power Flow, Energy Management, and Load Scheduling for an Off-Grid PV-Battery Microgrid

## 📌 Project Overview
This project presents the design, control, and simulation of a standalone **10 kW PV-Battery Microgrid** with a backup diesel generator, tailored for a Primary Healthcare Center in Gaza.

## 🛠️ Key Features & Architecture
- **PV Array & MPPT:** 10.07 kWp PV array integrated with an Adaptive Perturb-and-Observe (P&O) MPPT DC-DC Boost Converter.
- **DC Bus Regulation:** Regulated 500V DC Bus using a bidirectional DC-DC converter.
- **Energy Storage System (ESS):** 384V / 103 Ah (39.55 kWh) LiFePO4 Battery Bank.
- **Inverter & Power Quality:** Single-phase 230V RMS / 50 Hz inverter delivering clean AC power (THD = 1.63%).
- **Energy Management System (EMS):** Priority-based load shedding and automated diesel generator dispatching logic.

## 📊 Software & Simulation Tools
- **MATLAB / Simulink (Simscape Electrical):** Dynamic system control and power electronics simulation.
- **PVsyst (v8.1):** Annual yield assessment (95.9% Solar Fraction achieved).
- **HOMER Pro / Excel:** Techno-economic modeling and design calculations.

## 📁 Repository Contents
- `OPF_LS_500V-DC.slx`: Main MATLAB Simulink model.
- `Off-Grid PV-Battery Microgrid Using Matlab.pdf`: Complete graduation project report.
- `PVsyst.pdf`: Detailed PVsyst simulation & generation report.
- `Project Final Univer.homer`: HOMER Pro techno-economic model file.
- `PV-system-design.xlsm`: System sizing and analytical calculations spreadsheet.

## 👥 Project Team
- **Eng. Yousef Al-Hamarnah** "TEAM LEADER"
- **Eng. Ahmed Al-Athamna**
- **Eng. Bilal Al-Batta**
- **Eng. Ahmed Al-Batta**

**Supervisor:** Dr. Hatem Al-Aydi  
**Institution:** Islamic University of Gaza - Electrical Engineering Department
