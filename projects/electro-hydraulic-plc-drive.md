---
layout: default
title: "electro-hydraulic plc & drive control system"
permalink: /projects/electro-hydraulic-plc-drive/
---

[..](/)

2026-04-15

# Electro-Hydraulic PLC & Drive Control System

**Domain:** Industrial Automation · Real-Time Closed-Loop Servo/Valve Control · Functional Safety  
**Core Stack:** `IEC 61131-3 PLC (ST / LD / FBD)` · `Anti-Windup PID Control` · `MATLAB / Simulink` · `Modbus TCP/IP` · `RS-485 Fieldbus` · `Hardware Safety Interlocks` · `Electro-Hydraulic Servo Valves`

---

## Executive Engineering Summary

Architected, simulated, and commissioned a deterministic **electro-hydraulic proportional valve and servo-drive control system** built around **IEC 61131-3** programmable logic standards (`Structured Text`, `Ladder Diagram`, and `Function Block Diagram`). By modeling nonlinear hydraulic pressure-flow dynamics in **MATLAB/Simulink** and deploying an **anti-windup PID controller** within a sub-millisecond deterministic PLC scan task, the system reduced step-response overshoot by **`31%`** and achieved a **`<45 ms` settling time** backed by hardware-enforced fail-safe interlocks.

---

## Key Quantitative Benchmarks

| Metric | Achieved Specification | Control / Automation Mechanism |
| :--- | :--- | :--- |
| **Step Overshoot Reduction** | **`-31%` vs. Uncompensated PID** | Back-calculation anti-windup clamping + derivative low-pass filtering |
| **Closed-Loop Settling Time** | **`<45 ms` (`±2%` Band)** | Sub-millisecond deterministic cyclic interrupt task (`500 µs` scan) |
| **PLC Scan Determinism** | **`<1 ms` Hard Cycle Time** | Partitioned high-priority `ST` control task vs. low-priority HMI/fieldbus task |
| **Fieldbus Diagnostics** | **Dual `Modbus TCP/IP` + `RS-485`** | Real-time register mapping for pressure, spool position, and drive fault codes |
| **Safety Architecture** | **Fail-Safe Hardware Interlocks** | Hardwired `E-Stop` / over-pressure cutoff relays independent of CPU scan state |

---

## Control Modeling & Anti-Windup PID Design (`MATLAB / Simulink`)

1. **Nonlinear Hydraulic Plant Identification:**
   * Modeled spool-valve orifice flow equations ($Q_L = C_d \cdot w \cdot x_v \sqrt{\frac{2}{\rho}(P_s - \text{sgn}(x_v)P_L)}$), cylinder fluid compressibility, and deadband nonlinearity in **MATLAB/Simulink** prior to hardware deployment.
2. **Anti-Windup & Derivative Filtering:**
   * Proportional hydraulic valves saturate rapidly under large step commands, causing severe integrator windup and pressure spikes. Implemented a **discrete-time anti-windup PID algorithm** in `Structured Text (ST)` with velocity-form updates and deadband compensation, cutting peak overshoot by **31%**.
3. **Deterministic Cyclic Execution:**
   * Isolated the closed-loop PID and analog scaling blocks inside a **`500 µs` deterministic cyclic task**, eliminating jitter from asynchronous network traffic.

---

## Industrial Fieldbus & Fail-Safe Interlock Architecture

* **IEC 61131-3 Multi-Language Partitioning:**
  * **Structured Text (`ST`):** Real-time anti-windup PID math, ramp generators, and analog sensor linearization (`4–20 mA` pressure transducers & LVDT spool feedback).
  * **Ladder Diagram (`LD`) & Function Block Diagram (`FBD`):** Safety permissive chains, drive enable sequencing, and fault-latching logic.
* **Modbus TCP/IP & RS-485 Telemetry:**
  * Exposed live process variables (line pressure, actuator displacement, valve command current, and cycle execution time) over **Modbus TCP/IP** and **RS-485** registers for supervisory SCADA/HMI diagnostics.
* **Hardware-Enforced Safety Cutoffs:**
  * Integrated dual-channel hardware interlock relays (`E-Stop`, hydraulic over-pressure switch, and fluid over-temperature trip) that de-energize proportional valve solenoids and servo-drive `STO` (Safe Torque Off) inputs within `<5 ms` regardless of PLC software state.

---

## Deterministic PLC Scan & Hardware Interlock Timing

<div class="wavedrom-wrap">
<script type="WaveDrom">
{ "signal": [
  { "name": "SCAN_500us", "wave": "p........" },
  { "name": "INTERLOCK",  "wave": "1.....0.." },
  { "name": "ADC_FBK",    "wave": "=.....=x.", "data": ["4-20mA OK", "OVER_P"] },
  { "name": "ST_PID_OUT", "wave": "=.=...0..", "data": ["RAMP", "TRACK (<45ms)"] },
  { "name": "DRV_STO",    "wave": "1.....0.." },
  { "name": "MODBUS_ALM", "wave": "0......1." }
],
  "head": { "text": "Sub-Millisecond PLC Control Cycle & Fail-Safe Interlock Trip" },
  "foot": { "text": "Closed-Loop Tracking (<45 ms Settling) -> Hardware Interlock Cutoff -> Safe Torque Off" }
}
</script>
</div>
