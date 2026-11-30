---
layout: default
title: "reconfigurable spatial tensor dataflow engine"
date: 2026-11-30
permalink: /2026/11/30/spatial-tensor-dataflow/
---

[..](/)

2026-11-30

# Reconfigurable Spatial Tensor Dataflow Engine

---

## Table of Contents
1. [Architectural Motivation](#architectural-motivation)
2. [Processing Element (PE) Array & Dataflow Modes](#processing-element-pe-array--dataflow-modes)
3. [RTL Microarchitecture (SystemVerilog)](#rtl-microarchitecture-systemverilog)
4. [Verification & Protocol Assertions](#verification--protocol-assertions)
5. [Key Design Trade-offs](#key-design-trade-offs)

---

## Architectural Motivation

Conventional general-purpose matrix engines suffer from severe off-chip DRAM energy overhead when switching between compute-bound GEMM layers (prefill) and memory-bandwidth-bound GEMV layers (autoregressive token generation).

A **reconfigurable spatial tensor dataflow engine** addresses this bottleneck by decoupling operand routing from compute scheduling—allowing the same 2D Processing Element (PE) fabric to dynamically switch between **Weight-Stationary (WS)** and **Output-Stationary (OS)** dataflows via lightweight configuration registers without flushing local scratchpads.

> **Core Principle:** Maximize temporal reuse of whichever tensor exhibits the highest stationary footprint per layer while streaming the remaining operands across nearest-neighbor systolic links.

---

## Processing Element (PE) Array & Dataflow Modes

| Dataflow Mode | Stationary Operand | Streamed Operands | Best Workload Fit |
|:--------------|:-------------------|:------------------|:------------------|
| **Weight-Stationary (WS)** | Filter / Projection Weights (`W`) | Activations (`A`) & Partial Sums (`Psum`) | High batch-size prefill, dense convolutions |
| **Output-Stationary (OS)** | Partial Sums (`Psum`) | Activations (`A`) & Weights (`W`) | Low-batch decode, deep accumulation chains |
| **Row-Stationary (RS)** | 1D Activation / Weight Rows | Vertical Partial Sums | Strided spatial kernels, depthwise separable layers |

### Microarchitectural Highlights
* **Zero-Bubble Mode Switching:** Configuration bits (`cfg_dataflow[1:0]`) are shadow-latched on tile boundaries so pipeline drain is deterministic.
* **AXI4-Stream Tile Ingress:** Double-buffered SRAM banks feed North/West edge FIFOs with backpressure (`tready`/`tvalid`) propagation across the mesh.
* **Deterministic Latency Hooks:** Cycle-accurate performance counters track stall cycles per PE row for RTL-to-simulator correlation.

---

## RTL Microarchitecture (SystemVerilog)

Below is a parameterized, synthesizable PE slice supporting runtime switching between Weight-Stationary (`2'b00`) and Output-Stationary (`2'b01`) accumulation:

```systemverilog
module reconfig_mac_pe #(
  parameter int DATA_W = 16,
  parameter int ACC_W  = 32
)(
  input  logic                     clk,
  input  logic                     rst_n,
  input  logic [1:0]               cfg_mode,      // 2'b00: Weight-Stationary, 2'b01: Output-Stationary
  input  logic                     load_weight,   // Preload stationary weight in WS mode
  input  logic                     clear_acc,     // Clear local accumulator between tiles
  input  logic                     valid_in,
  input  logic signed [DATA_W-1:0] act_in,        // West -> East activation stream
  input  logic signed [DATA_W-1:0] wgt_in,        // North -> South weight stream
  input  logic signed [ACC_W-1:0]  psum_in,       // North -> South partial sum stream
  output logic                     valid_out,
  output logic signed [DATA_W-1:0] act_out,
  output logic signed [DATA_W-1:0] wgt_out,
  output logic signed [ACC_W-1:0]  psum_out
);

  logic signed [DATA_W-1:0] wgt_reg;
  logic signed [ACC_W-1:0]  acc_reg;
  logic signed [DATA_W-1:0] active_wgt;
  logic signed [ACC_W-1:0]  mac_product;

  assign active_wgt  = (cfg_mode == 2'b00) ? wgt_reg : wgt_in;
  assign mac_product = ACC_W'(act_in) * ACC_W'(active_wgt);

  always_ff @(posedge clk or negedge rst_n) begin
    if (!rst_n) begin
      wgt_reg   <= '0;
      acc_reg   <= '0;
      act_out   <= '0;
      wgt_out   <= '0;
      psum_out  <= '0;
      valid_out <= 1'b0;
    end else begin
      valid_out <= valid_in;

      // Preload stationary weight during setup phase
      if (load_weight) begin
        wgt_reg <= wgt_in;
      end

      if (clear_acc) begin
        acc_reg <= '0;
      end else if (valid_in) begin
        act_out <= act_in;
        wgt_out <= wgt_in;

        unique case (cfg_mode)
          2'b00: begin
            // Weight-Stationary: accumulate incoming psum with local weight
            psum_out <= psum_in + mac_product;
          end
          2'b01: begin
            // Output-Stationary: accumulate locally, forward registered partial sum
            acc_reg  <= acc_reg + mac_product;
            psum_out <= acc_reg + mac_product;
          end
          default: begin
            psum_out <= psum_in;
          end
        endcase
      end
    end
  end

endmodule
