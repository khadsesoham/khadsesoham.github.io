---
layout: default
title: "about me"
permalink: /about/
---

[..](/)

2026-11-30

# About me

*"The best way to understand a system is to architect it from the transistor up, verify every corner case, and ship it."*

---

## Hey there, I’m Soham!

Welcome to my digital space! I’m a **hardware-software systems engineer** focused on custom AI silicon, RTL design verification, embedded control systems, and deterministic low-latency compute. This is my **public lab book** — a mix of silicon deep-dives, verification frameworks, embedded hardware builds, and engineering notes.

---

## What I’m Up To Now

Currently finishing my **B.Tech in Instrumentation & Control Engineering** at **VIT Pune** (`8.6 / 10 CPI`, alongside preparing to join **UC Berkeley EECS** as a Visiting Exchange Student in **Spring 2027**, where I’m focused on:

* **Custom AI Silicon & Spatial Dataflows:** Designing reconfigurable tensor dataflow accelerators and inference architectures with automated SVA formal verification.
* **RTL Design & UVM Verification:** Building synthesizable SystemVerilog microarchitectures, UVM 1.2 testbenches, and SVA protocol checkers for AMBA AXI4/APB interconnects.
* **Embedded Systems & Deterministic Control:** Architecting bare-metal STM32/ESP32 firmware, CAN 2.0B / RS-485 telemetry nodes, and hardware-in-the-loop (HIL) validation pipelines.

---

## Achievements & Patents

* **Granted Indian Patent (`No. 202321019380A`):** *Automatic System to Reduce Water Losses in Solar Water Heating System* — Designed, prototyped, and field-deployed a microcontroller-based electromechanical sensing and relay actuation unit.
* **Filed Indian Patent (`No. IN202621131302`):** Co-invented a spatial dataflow hardware accelerator architecture with automated SystemVerilog Assertion (SVA) formal verification.
* **Samsung–IISc Research Fellow (`ISWDP Cohort 8`):** Selected among top national engineering undergraduates for advanced systems architecture, digital VLSI, and RTL-to-GDSII research certification.
* **Competitions & Recognition:** 5th Place in the **Microsoft Coding Competition** (`1,200+` participants), **IEEE Outstanding Student Volunteer Award**, and **Reliance Foundation Scholar**.

---

## Work & Research Experience

### ISRO (Bharat Space Education Research Center) | Robotics & Autonomous Systems Intern
*Oct '25 – Dec '25*
* Engineered automated C++ / Python hardware-in-the-loop (HIL) validation pipelines and serial telemetry parsers across multi-sensor embedded testbeds, reducing regression cycle latency by **38%**.
* Implemented deterministic state-machine logging and real-time fault diagnostics over **UART / RS-485** interfaces, achieving **99.6%** packet capture reliability under continuous stress testing.
* Built modular diagnostic dashboards to visualize real-time actuator telemetry and flag bus timing anomalies prior to hardware release.

### VIT Pune — Embedded & Control Systems Lab | Undergraduate Researcher
*Aug '25 – Jan '26 · Closed-Loop Control & Power Electronics*
* Designed discrete-time PID and state-space feedback controllers in Bare-Metal C and MATLAB/Simulink for electro-hydraulic valve actuation, cutting steady-state tracking error by **42%**.
* Conducted HIL fault-injection and EMI/EMC ground-bounce stress tests on STM32 control boards using logic analyzers and digital storage oscilloscopes.

---

## Key Projects & Competitions

### Reconfigurable Spatial Tensor Dataflow Engine | Filed Patent (`IN202621131302`)
* Runtime-reconfigurable 2D Processing Element (PE) fabric switching dynamically between Weight-Stationary and Output-Stationary schedules to eliminate off-chip DRAM bottlenecks across prefill and decode workloads.
* Paired with automated SystemVerilog Assertion (SVA) formal verification and cycle-accurate stall counters.

### [AMBA APB / AXI4 UVM 1.2 & SVA Verification Suite](/projects/amba-apb-axi4-uvm-sva/)
* Architected constrained-random SystemVerilog/UVM 1.2 testbenches for AMBA AXI4 and APB4 interconnects, achieving **98.4%** functional and code coverage.
* Built an automated Python register-map parser to generate SVA timing assertions and stimulus sequences, cutting manual RTL debug turnaround by **45%**.

### Automotive CAN 2.0B / RS-485 ECU Telemetry Node
* Designed a 4-layer KiCad PCB integrating an STM32 MCU, isolated CAN 2.0B and RS-485/RS-422 transceivers, reverse-polarity automotive power protection, and star-point EMI/EMC grounding.
* Implemented interrupt-driven CCSDS/UART packet framing, CRC-16 validation, and multi-channel 12-bit ADC/DMA sampling at `10 kHz`, sustaining `1 Mbps` zero-loss throughput.

### Electro-Hydraulic PLC & Drive Control System
* Programmed deterministic proportional valve and servo-drive sequences in IEC 61131-3 Structured Text (ST) and Ladder Diagram (LD) with sub-millisecond scan cycles, Modbus TCP/IP diagnostics, and anti-windup PID loops (`-31%` overshoot, `<45 ms` step settling time).

### Autonomous Sensor-Fusion & HIL Control Platform
* Fused LiDAR, stereo depth, and 9-axis IMU streams via Extended Kalman Filtering (EKF) in C++ / ROS2 for real-time obstacle avoidance at `50 Hz` (`<18 ms` end-to-end sensor-to-actuator delay).

### Edge Telemetry & Industrial Fieldbus Highlights
* **IEEE Signal Processing & Edge Telemetry Challenge 2025:** Built an embedded FFT + MFCC spectral extraction pipeline on ESP32 (`I2S/DMA`) with a quantized TensorFlow Lite Micro classifier (`<180 KB` Flash, **94.2%** accuracy, `<12 ms` per-frame latency).
* **National Smart Automation & Embedded Hackathon 2024:** Architected a dual-bus CAN 2.0B to Modbus TCP/IP protocol bridge with hardware watchdog recovery sustaining `1,000 frames/sec`.

---

## Technical Skills

* **Bus & Communication Protocols:** AMBA AXI4, AMBA APB, CAN 2.0B, RS-485, RS-422, Modbus TCP/IP, SPI, I2C, UART, I2S, DMA
* **Hardware Verification & Silicon:** SystemVerilog, Verilog, UVM 1.2, SVA, RTL Design, STA, CDC
* **Embedded Firmware & Control:** STM32, ESP32, Bare-Metal C, Embedded C, RTOS, IEC 61131-3 PLC (ST/LD/FBD), MATLAB/Simulink, PID & State-Space Control
* **PCB, RF & Systems Tooling:** KiCad, EMI/EMC Grounding, RF Link Budgets (`915 MHz` / `2.4 GHz`), CCSDS Framing, Logic Analyzers, Oscilloscopes, Linux, C++, Python, Git, CMake

---

## Academic Background & Leadership

* **B.Tech in Instrumentation & Control Engineering** | VIT Pune | `2023–2027` (`8.6 / 10 CPI`)
* **BS in Electronic Systems** | IIT Madras
* **Visiting Exchange Student** | UC Berkeley EECS | `Spring 2027`
* **Leadership:** Technical Lead at **Instrumentation & Robotics Club, VIT Pune** (`2023–2024`, mentored `120+` students in STM32/ESP32 embedded C and KiCad PCB layout) and Secretary (Refreshment & Resource Domain) at **Student Council, VIT Pune** (`2024–2025`).

---

## Let’s Connect

* **Email:** sohamm.khadse@gmail.com
* **Website:** [https://khadsesoham.github.io/](https://khadsesoham.github.io/)
* **LinkedIn:** [linkedin.com/in/soham-khadse-](https://www.linkedin.com/in/soham-khadse-)

---

*Thanks for visiting my corner of the internet! I hope you find something useful in my cave on custom silicon, hardware verification, and deterministic embedded systems.*
