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

Welcome to my digital space! I’m a **software systems engineer** focused on **deterministic compute, Linux kernel networking, lock-free trading infrastructure, and computer architecture** and deterministic low-latency compute. This is my **public lab book** — a mix of silicon deep-dives, verification frameworks, embedded hardware builds, and engineering notes.

---

## What I’m Up To Now

Currently finishing my **B.Tech in Electrical & Computer Engineering** at **VIT Pune** (`8.6 / 10 CPI`, alongside joining **UC Berkeley EECS** as a Visiting Exchange Student in **Spring 2027**, where I’m focused on:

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

### [Lock-Free L3 Limit Order Book & Matching Engine Simulator](/projects/lock-free-l3-order-book/)
Ultra-low-latency C++20 price-time priority matching engine using cache-line-aligned (`alignas(64)`) flat arrays, intrusive doubly-linked lists, and SPSC ring buffers — achieving **54 ns p50 / 145 ns p99** add-order latency (**14.6M orders/sec**) with bit-exact ITCH/OUCH replay.

### [Redundant UDP Multicast A/B Feed Arbitrator & Gap-Recovery Engine](/projects/udp-multicast-ab-feed-arbitrator/)
User-space C++20 dual-line market-data feed handler using batched `recvmmsg()` reads and an $O(1)$ sliding-bitmask deduplicator (**92 ns p50**, **3.8M msgs/sec**), maintaining **0% book corruption** under 2% injected packet loss via async TCP gap recovery.

### [Inline Pre-Trade Risk & Kill-Switch Gateway](/projects/inline-pre-trade-risk-gateway/)
Deterministic, branchless C++20 order-entry risk engine evaluating 5 simultaneous guards (size, notional, price collar, STP, `rdtsc` token-bucket rate limit) in **< 120 ns p99**, paired with a **42 ns** atomic cross-thread kill switch.

### [Linux Kernel Network Telemetry & Packet Anomaly Daemon](/projects/linux-network-telemetry-daemon/)
C++17 Linux daemon leveraging edge-triggered `epoll`, `NETLINK_INET_DIAG`, and `/proc` parsing to monitor live TCP/UDP socket states and detect network microbursts with sub-millisecond overhead..

### [AMBA APB / AXI4 UVM 1.2 & SVA Verification Suite](/projects/amba-apb-axi4-uvm-sva/)
Constrained-random SystemVerilog/UVM 1.2 verification framework for AMBA AXI4/APB4 interconnects achieving **98.4%** coverage, with a Python register-map parser that cut manual RTL debug turnaround by **45%**.

### Edge Telemetry & Industrial Fieldbus Highlights
* **IEEE Signal Processing & Edge Telemetry Challenge 2025:** Built an embedded FFT + MFCC spectral extraction pipeline on ESP32 (`I2S/DMA`) with a quantized TensorFlow Lite Micro classifier (`<180 KB` Flash, **94.2%** accuracy, `<12 ms` per-frame latency).
* **National Smart Automation & Embedded Hackathon 2024:** Architected a dual-bus CAN 2.0B to Modbus TCP/IP protocol bridge with hardware watchdog recovery sustaining `1,000 frames/sec`.

---

## Technical Skills

* **Languages & Low-Latency C++:** Modern C++17/20 (Templates, `std::atomic` Memory Ordering, Cache-Line Alignment, Lock-Free Data Structures), C, Python 3, Bash
* **Linux Systems & Networking:** Edge-Triggered `epoll`, `recvmmsg`, UDP Multicast, `NETLINK_INET_DIAG`, `mmap`, TCP/IP, POSIX Threads, CPU Pinning (`isolcpus` / `SCHED_FIFO`)
* **Performance, Profiling & Tooling:** `perf` (L1/LLC Cache Misses, Branch Mispredictions), `rdtsc` Benchmarking, Valgrind, GDB, CMake, Git, Deterministic Replay Harnesses
* **Architecture & Verification:** SystemVerilog, UVM 1.2, SVA Formal Verification, Computer Architecture, AMBA AXI4 / APB, RTL Design, Static Timing Analysis (STA), CDC

---

## Academic Background & Leadership

* **B.Tech in Electrical & Computer Engineering** | VIT Pune | `2023–2027` (`8.6 / 10 CPI`)
* **Visiting Exchange Student** | UC Berkeley EECS | `Spring 2027`
* **Leadership:** Technical Lead at **Instrumentation & Robotics Club, VIT Pune** (`2023–2024`, mentored `120+` students in STM32/ESP32 embedded C and KiCad PCB layout) and Secretary (Refreshment & Resource Domain) at **Student Council, VIT Pune** (`2024–2025`).

---

## Let’s Connect

* **Email:** sohamm.khadse@gmail.com
* **Website:** [https://khadsesoham.github.io/](https://khadsesoham.github.io/)
* **LinkedIn:** [linkedin.com/in/soham-khadse-](https://www.linkedin.com/in/soham-khadse-)

---

*Thanks for visiting my corner of the internet! I hope you find something useful in my cave on custom silicon, hardware verification, and deterministic embedded systems.*
