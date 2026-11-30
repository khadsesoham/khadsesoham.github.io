---
layout: default
title: "automotive can 2.0b / rs-485 ecu telemetry node"
permalink: /projects/can-rs485-ecu-telemetry/
---

[..](/)

2026-04-15

# Automotive CAN 2.0B / RS-485 ECU Telemetry Node

**Domain:** Automotive & Aerospace Embedded Hardware · Mixed-Signal 4-Layer PCB · Deterministic Real-Time Telemetry  
**Core Stack:** `STM32` · `Bare-Metal C` · `CAN 2.0B` · `RS-485 / RS-422` · `CCSDS Framing` · `12-Bit ADC + DMA` · `KiCad 4-Layer PCB` · `EMI/EMC Grounding` · `RF Link Budgets (915 MHz / 2.4 GHz)`

---

## Executive Engineering Summary

Architected and validated a deterministic, fault-tolerant **Electronic Control Unit (ECU) telemetry node** engineered for harsh automotive and aerospace electromagnetic environments. The system integrates a **4-layer impedance-controlled KiCad PCB**, isolated **CAN 2.0B** and **RS-485/RS-422** industrial/automotive transceivers, and **zero-copy DMA data acquisition** to sustain **`1 Mbps` zero-loss bus throughput** at **`10 kHz` multi-channel sampling** with **CRC-16 packet integrity**.

---

## Key Quantitative Benchmarks

| Metric | Achieved Specification | Engineering Mechanism |
| :--- | :--- | :--- |
| **Bus Throughput** | **`1 Mbps` (Zero Packet Loss)** | Hardware message-object filtering + interrupt-driven ring buffers |
| **Analog Sampling Rate** | **`10 kHz` Multi-Channel** | Hardware timer-triggered `12-bit ADC` with circular `DMA` double-buffering |
| **Packet Integrity** | **`100%` Frame Validation** | Hardware/software `CRC-16-CCITT` checksums + `CCSDS` space-packet framing |
| **PCB Stackup & EMC** | **4-Layer Controlled-Impedance** | Star-point analog/digital ground partitioning + galvanic transceiver isolation |
| **RF Telemetry Validation** | **`915 MHz` & `2.4 GHz` Sub-Bands** | Differential `120 Ω` / `90 Ω` trace matching + spectrum analyzer link-budget verification |

---

## Hardware & PCB Architecture (`KiCad 4-Layer`)

1. **4-Layer Stackup & Power Integrity (PI):**
   * Dedicated internal solid ground plane (`GND`) and split power plane (`+3.3V_DIG`, `+3.3V_ANA`, `+5V_ISO`) minimizing return-path loop inductance and ground bounce during high-current switching.
   * **Automotive Front-End Protection:** Reverse-polarity MOSFET protection, TVS transient voltage suppressors (`ISO 7637-2` load-dump clamping), and common-mode chokes on external harness connectors.
2. **Galvanic Isolation & Differential Signaling:**
   * Isolated **CAN 2.0B** (`120 Ω` split termination) and **RS-485 / RS-422** differential transceivers eliminating ground-potential differences across distributed vehicle/testbed nodes.
   * **Star-Point EMI/EMC Grounding:** Single-point Kelvin tie between chassis/shield ground, isolated fieldbus ground, and MCU analog reference ground (`AGND`).
3. **RF & Signal Integrity Verification:**
   * Validated differential pair skew, bus arbitration timing, and slew-rate-limited EMI profiles using a **Logic Analyzer** and **Spectrum Analyzer** across `915 MHz` and `2.4 GHz` telemetry link budgets.

---

## Deterministic Bare-Metal Firmware Architecture

* **Zero-Jitter Acquisition (`12-bit ADC + DMA`):** Configured hardware timers (`TIM`) to trigger synchronous `10 kHz` multi-channel ADC conversions directly into ping-pong SRAM buffers via **DMA**, freeing the ARM Cortex-M core from polling overhead.
* **CCSDS & UART Telemetry Framing:** Encapsulated sensor payloads into deterministic **CCSDS-compliant telemetry frames** (`Primary Header + Timestamp + Payload + CRC-16`) with byte-stuffing and deterministic state-machine parsing.
* **Deterministic Fault Recovery:** Hardware watchdog (`IWDG`), CAN bus-off auto-recovery state machine, and brown-out reset (`BOR`) handlers ensuring fail-operational behavior under transient bus shorts.

---

## CAN 2.0B Arbitration & Telemetry Frame Timing

<div class="wavedrom-wrap">
<script type="WaveDrom">
{ "signal": [
  { "name": "CAN_CLK",  "wave": "p.........." },
  { "name": "BUS_STATE","wave": "10=.=.==.1.", "data": ["SOF", "11/29b ID", "CTRL", "64b DATA", "CRC16+ACK"] },
  { "name": "DMA_IRQ",  "wave": "0...10....." },
  { "name": "TX_FIFO",  "wave": "x...=.===x.", "data": ["HDR", "ADC_CH0", "ADC_CH1", "CRC16"] },
  { "name": "CRC_OK",   "wave": "0.......10." }
],
  "head": { "text": "CAN 2.0B Deterministic Frame & DMA Pipeline (1 Mbps)" },
  "foot": { "text": "IDLE | Arbitration | Control | Zero-Copy DMA Payload | CRC-16 & ACK" }
}
</script>
</div>

---

## Bench Validation & Bring-Up Tooling

* **Protocol & Timing Analysis:** Decoded multi-node CAN 2.0B arbitration collisions, RS-485 turnaround delays, and DMA ISR latency on a **Logic Analyzer** (`<4.2 µs` worst-case interrupt latency).
* **RF & EMI Characterization:** Verified carrier power, occupied bandwidth, and spurious emissions across `915 MHz` / `2.4 GHz` telemetry links on a **Spectrum Analyzer**.
