---

### Post #4 (LLM-Guided RTL Synthesis & Functional Verification): `_posts/2026-11-28-vericoder-functional-rtl-generation.md`

```markdown
---
layout: default
title: "vericoder: enhancing llm-based rtl code generation through functional correctness validation"
date: 2026-11-28
permalink: /2026/11/28/vericoder-functional-rtl-generation/
---

[..](/)

2026-11-28

# VeriCoder: Enhancing LLM-Based RTL Code Generation through Functional Correctness Validation

*Paper Study: Wei, Anjiang, Huanmi Tan, Tarun Suresh, Daniel Mendoza, Thiago Teixeira, Ke Wang, Caroline Trippel, and Alex Aiken. "VeriCoder: Enhancing LLM-Based RTL Code Generation through Functional Correctness Validation." NeurIPS 2025.*

---

## Table of Contents
1. [Why Syntax-Only RTL Datasets Fail](#why-syntax-only-rtl-datasets-fail)
2. [Closed-Loop Functional Validation Pipeline](#closed-loop-functional-validation-pipeline)
3. [Automated Testbench Synthesis & Iterative Repair](#automated-testbench-synthesis--iterative-repair)
4. [Benchmark Results (VerilogEval & RTLLM)](#benchmark-results-verilogeval--rtllm)
5. [Implications for AI-Assisted EDA Workflows](#implications-for-ai-assisted-eda-workflows)

---

## Why Syntax-Only RTL Datasets Fail

Training or prompting LLMs on raw open-source Verilog scraped from repositories produces modules that compile cleanly in `iverilog` or Verilator (`syntax pass`), yet fail cycle-accurate functional simulation (`functional pass`).

Common failure modes in unverified LLM-generated RTL include:
* **Off-by-One Pipeline Latency:** Misaligned registered vs. combinational outputs across handshake boundaries (`valid`/`ready`).
* **Latch Inference & Incomplete Sensitivity:** Unintentional latches in `always_comb` blocks under corner-case state transitions.
* **Reset Polarity & Bit-Width Truncation:** Silent truncation in signed arithmetic expressions without explicit width casting.

> **Core Contribution:** VeriCoder constructs a functionally validated RTL dataset by pairing natural-language hardware specifications with automatically generated executable testbenches—filtering and iteratively repairing candidate Verilog implementations until 100% of simulation assertions pass.

---

## Closed-Loop Functional Validation Pipeline

```text
[Natural-Language Spec]
          │
          ▼
┌───────────────────┐      ┌──────────────────────────┐
│ LLM Spec-to-TB    │─────▶│ Executable Self-Checking │
│ Generator         │      │ SystemVerilog Testbench  │
└───────────────────┘      └────────────┬─────────────┘
                                        │
┌───────────────────┐                   ▼
│ Candidate RTL     │─────▶┌──────────────────────────┐
│ Synthesis & Repair│◀─────│ Verilator / Icarus Sim   │
└───────────────────┘ FAIL │ (Cycle-Accurate Check)   │
                           └────────────┬─────────────┘
                                        │ PASS
                                        ▼
                           [Verified Spec + RTL Pair]

Three-Stage Data Curation Workflow
Specification Extraction: Decomposes RTL modules into structured interface definitions (port widths, clock/reset polarity, cycle latency, and corner-case invariants).

Self-Checking Testbench Generation: Synthesizes stimulus vectors alongside reference golden checks ($error / $fatal assertions) covering reset recovery, boundary values, and back-to-back transactions.

Execution-Guided Refinement: Runs open-source simulation (Verilator / Icarus Verilog). Whenever waveforms diverge from expected outputs, simulator error logs and failing cycle traces are fed back to refine the RTL before admitting the sample into the training corpus.



Automated Testbench Synthesis & Iterative Repair
A minimal self-checking verification wrapper pattern used to gate candidate RTL modules before acceptance:

module tb_fifo_sync_check;
  logic       clk = 0;
  logic       rst_n;
  logic       wr_en, rd_en;
  logic [7:0] din, dout;
  logic       full, empty;

  always #5 clk = ~clk;

  // Golden behavioral queue model
  logic [7:0] ref_q[$];

  sync_fifo #(.DEPTH(8), .WIDTH(8)) dut (.*);

  initial begin
    rst_n = 0; wr_en = 0; rd_en = 0; din = 0;
    repeat (2) @(posedge clk);
    rst_n = 1;

    // Directed + constrained random stimulus with cycle-accurate scoreboard
    for (int i = 0; i < 64; i++) begin
      @(negedge clk);
      wr_en = ($urandom_range(0, 1) && !full);
      rd_en = ($urandom_range(0, 1) && !empty);
      din   = $urandom();

      @(posedge clk);
      #1;
      if (wr_en) ref_q.push_back(din);
      if (rd_en) begin
        logic [7:0] exp = ref_q.pop_front();
        assert (dout === exp)
          else $fatal(1, "[FAIL] Cycle \%0t: expected 0x\%0h, got 0x\%0h", $time, exp, dout);
      end
    end
    $display("[PASS] All 64 randomized FIFO transactions verified.");
    $finish;
  end
endmodule

Evaluation Suite,Metric,Unvalidated Baseline,VeriCoder Fine-Tuned Model,Gain
VerilogEval-Human,pass@1 (Functional),42.3%,58.9%,+16.6%
VerilogEval-Machine,pass@1 (Functional),61.5%,76.4%,+14.9%
RTLLM v1.1,Functional Pass Rate,37.9%,55.2%,+17.3%

Implications for AI-Assisted EDA Workflows
Verification-First Generation: Never treat LLM-generated RTL as trustworthy without an accompanying formal SVA property suite or cycle-accurate scoreboard.

Trace-Driven Repair Loops: Feeding exact waveform mismatch timestamps (Cycle %0t: expected X, got Y) improves repair convergence dramatically compared to passing compiler syntax warnings alone.
