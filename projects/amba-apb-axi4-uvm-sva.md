---
layout: default
title: "amba apb / axi4 uvm 1.2 & sva verification suite"
permalink: /projects/amba-apb-axi4-uvm-sva/
---

[..](/)

2026-11-30

# AMBA APB / AXI4 UVM 1.2 & SVA Verification Suite

A modular, constrained-random **UVM 1.2** and **SystemVerilog Assertions (SVA)** verification environment targeting **AMBA APB4** peripheral interfaces and **AMBA AXI4** memory-mapped interconnects—engineered for deterministic protocol compliance, corner-case stress testing, and automated functional coverage closure.

---

## Table of Contents
1. [Verification Goals & Scope](#verification-goals--scope)
2. [Layered UVM 1.2 Testbench Architecture](#layered-uvm-12-testbench-architecture)
3. [Constrained-Random Stimulus & Sequence Library](#constrained-random-stimulus--sequence-library)
4. [SVA Protocol Compliance Checkers](#sva-protocol-compliance-checkers)
5. [Scoreboard & Golden Reference Model](#scoreboard--golden-reference-model)
6. [Functional Coverage & Sign-Off Metrics](#functional-coverage--sign-off-metrics)
7. [Regression Automation & Tooling](#regression-automation--tooling)

---

## Verification Goals & Scope

Modern SoC interconnects fail most often at protocol boundaries—misaligned `WLAST` beats, illegal 4KB boundary crossings, stalled `PREADY` wait states, or silent data corruption during back-to-back read/write hazards. This suite verifies:

* **AMBA APB4 Compliance:** Two-phase setup/access state machine (`PSEL`, `PENABLE`), byte-lane write strobes (`PSTRB`), protection encodings (`PPROT`), variable slave wait states (`PREADY`), and error responses (`PSLVERR`).
* **AMBA AXI4 Compliance:** Independent 5-channel (`AW`, `W`, `B`, `AR`, `R`) decoupled handshakes, `FIXED`/`INCR`/`WRAP` burst addressing, narrow transfers, out-of-order transaction IDs (`AWID`/`BID`, `ARID`/`RID`), and `OKAY`/`SLVERR`/`DECERR` responses.
* **Reset & Backpressure Resilience:** Mid-burst asynchronous reset recovery (`ARESETn`/`PRESETn`) and randomized `READY` stall injection across all channels.

---

## Layered UVM 1.2 Testbench Architecture

```text
                  ┌──────────────────────────────────────────┐
                  │         uvm_test / Virtual Sequencer     │
                  └────────────────────┬─────────────────────┘
                                       │
          ┌────────────────────────────┴────────────────────────────┐
          ▼                                                         ▼
┌──────────────────────────────┐                         ┌──────────────────────────────┐
│      AXI4 Master Agent       │                         │      APB4 Slave Agent        │
│  ┌────────┐    ┌──────────┐  │                         │  ┌────────┐    ┌──────────┐  │
│  │ Driver │    │ Monitor  │  │                         │  │ Driver │    │ Monitor  │  │
│  └───┬────┘    └────┬─────┘  │                         │  └───┬────┘    └────┬─────┘  │
└──────┼──────────────┼────────┘                         └──────┼──────────────┼────────┘
       │              │ (uvm_analysis_port)                     │              │
       ▼              └──────────────┐           ┌──────────────┘              ▼
┌────────────────────────────────────┼───────────┼──────────────────────────────────────┐
│                        DUT (AXI4-to-APB4 Bridge / Interconnect)                       │
└────────────────────────────────────┼───────────┼──────────────────────────────────────┘
                                     ▼           ▼
                        ┌────────────────────────────────────┐
                        │   Golden Scoreboard & Predictor    │
                        │ (Associative Memory + ID Tracking) │
                        └─────────────────┬──────────────────┘
                                          │
                        ┌─────────────────┴──────────────────┐
                        │   SVA Bindings + Covergroup Pool   │
                        └────────────────────────────────────┘

Component Breakdown
Active/Passive Configurable Agents: Controlled via uvm_config_db (UVM_ACTIVE / UVM_PASSIVE), allowing the same AXI4/APB4 VIPs to be reused at both block-level and full-chip SoC integration.

Virtual Sequencer: Coordinates cross-interface scenarios—such as simultaneous AXI4 burst writes, APB4 register reads, and mid-flight reset assertions.

TLM Analysis Ports: Monitors broadcast protocol-agnostic uvm_sequence_item packets to both the scoreboard and functional coverage collectors without coupling timing to checking logic.

Constrained-Random Stimulus & Sequence Library
Constrained-random transactions systematically explore legal and boundary states without violating AXI4 specification rules:

class axi4_tx extends uvm_sequence_item;
  rand bit [31:0] addr;
  rand bit [7:0]  len;       // Burst length = len + 1 (1 to 256 beats)
  rand bit [2:0]  size;      // 2^size bytes per beat
  rand bit [1:0]  burst;     // 2'b00: FIXED, 2'b01: INCR, 2'b10: WRAP
  rand bit [3:0]  id;
  rand bit [31:0] wdata[];
  rand bit [3:0]  wstrb[];

  `uvm_object_utils(axi4_tx)

  // Enforce legal AXI4 4KB boundary rule for INCR bursts
  constraint c_4kb_boundary {
    (burst == 2'b01) -> ((addr[11:0] + ((len + 1) << size)) <= 13'h1000);
  }

  // Enforce WRAP burst length (2, 4, 8, or 16 beats) and aligned start address
  constraint c_wrap_rules {
    (burst == 2'b10) -> (len inside {1, 3, 7, 15});
    (burst == 2'b10) -> ((addr % (1 << size)) == 0);
  }

  // Match payload array size to burst length
  constraint c_payload_size {
    wdata.size() == len + 1;
    wstrb.size() == len + 1;
  }

  function new(string name = "axi4_tx");
    super.new(name);
  endfunction
endclass


SVA Protocol Compliance Checkers
Protocol assertions are bound directly to the DUT interfaces (bind dut_if sva_protocol_checker u_chk (.*);) so every cycle is checked concurrently with simulation:

module amba_sva_checker (
  input logic        ACLK, ARESETn,
  input logic        AWVALID, AWREADY,
  input logic [31:0] AWADDR,
  input logic [7:0]  AWLEN,
  input logic        WVALID, WREADY, WLAST,
  input logic        PCLK, PRESETn,
  input logic        PSEL, PENABLE, PREADY, PWRITE,
  input logic [31:0] PADDR, PWDATA,
  input logic [3:0]  PSTRB
);

  // 1. AXI4: AWVALID must remain asserted until AWREADY handshake completes
  property p_axi_awvalid_hold;
    @(posedge ACLK) disable iff (!ARESETn)
    (AWVALID && !AWREADY) |=> AWVALID;
  endproperty
  assert property (p_axi_awvalid_hold)
    else $error("[SVA AXI4] AWVALID dropped before AWREADY handshake!");

  // 2. AXI4: AWADDR and AWLEN must remain stable while waiting for AWREADY
  property p_axi_aw_payload_stable;
    @(posedge ACLK) disable iff (!ARESETn)
    (AWVALID && !AWREADY) |=> $stable({AWADDR, AWLEN});
  endproperty
  assert property (p_axi_aw_payload_stable)
    else $error("[SVA AXI4] AW control signals mutated prior to handshake!");

  // 3. APB4: PENABLE must follow PSEL assertion on the next clock cycle
  property p_apb_setup_to_access;
    @(posedge PCLK) disable iff (!PRESETn)
    ($rose(PSEL) && !PENABLE) |=> (PSEL && PENABLE);
  endproperty
  assert property (p_apb_setup_to_access)
    else $error("[SVA APB4] Missing ACCESS phase after SETUP phase!");

  // 4. APB4: Control & write data must stay stable during PREADY wait states
  property p_apb_wait_state_stability;
    @(posedge PCLK) disable iff (!PRESETn)
    (PSEL && PENABLE && !PREADY) |=> $stable({PADDR, PWRITE, PWDATA, PSTRB});
  endproperty
  assert property (p_apb_wait_state_stability)
    else $error("[SVA APB4] Bus signals changed while slave stalled PREADY!");

endmodule
