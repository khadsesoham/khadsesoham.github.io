---
layout: default
title: "flashattention: fast and memory-efficient exact attention with io-awareness"
date: 2026-11-29
permalink: /2026/11/29/flashattention-io-aware-exact-attention/
---

[..](/)

2026-11-29

# FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness

*Paper Study: Dao, Tri, Daniel Y. Fu, Stefano Ermon, Atri Rudra, and Christopher Ré. "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness." NeurIPS 2022 / FlashAttention-2 & 3 Architecture Notes.*

---

## Table of Contents
1. [The Memory Wall in Standard Self-Attention](#the-memory-wall-in-standard-self-attention)
2. [GPU Memory Hierarchy & IO Complexity](#gpu-memory-hierarchy--io-complexity)
3. [Tiled Online Softmax Algorithm](#tiled-online-softmax-algorithm)
4. [Kernel Fusion & Recomputation Trade-off](#kernel-fusion--recomputation-trade-off)
5. [Hardware Design Lessons for Custom AI Silicon](#hardware-design-lessons-for-custom-ai-silicon)

---

## The Memory Wall in Standard Self-Attention

Most sequence-modeling optimizations focus on reducing FLOPs, yet standard Transformer attention is overwhelmingly **memory-bandwidth bound**, not compute bound.

For sequence length $N$ and head dimension $d$, standard attention materializes two intermediate $N \times N$ matrices in off-chip High Bandwidth Memory (HBM):

$$S = Q K^T \in \mathbb{R}^{N \times N}, \qquad P = \text{softmax}(S) \in \mathbb{R}^{N \times N}, \qquad O = P V \in \mathbb{R}^{N \times d}$$

Reading and writing $S$ and $P$ between Tensor Cores and HBM incurs $\Theta(N^2)$ HBM memory accesses—stalling execution units while waiting for DRAM transactions.

> **Core Insight:** FlashAttention computes **exact** attention (zero approximation) with $O(N)$ memory footprint by tiling $Q, K, V$ into on-chip SRAM scratchpads and fusing matrix multiplication, masking, softmax normalization, and dropout into a single kernel.

---

## GPU Memory Hierarchy & IO Complexity

| Memory Tier | Capacity (A100 / H100 Class) | Bandwidth | Role in FlashAttention |
|:------------|:-----------------------------|:----------|:-----------------------|
| **On-Chip Registers & SRAM (Shared Memory)** | `~192 KB` per SM (`~20–50 MB` total) | `~19–33 TB/s` | Holds active tiles $Q_i, K_j, V_j$ and running softmax accumulators |
| **Off-Chip HBM (Global DRAM)** | `40–80 GB` | `1.5–3.35 TB/s` | Stores input $Q, K, V$ and final output $O$ only (never $S$ or $P$) |

### HBM Access Comparison
* **Standard PyTorch Attention:** $\Theta(N d + N^2)$ HBM reads/writes.
* **FlashAttention:** $\Theta\left(\frac{N^2 d^2}{M}\right)$ HBM accesses where $M$ is SRAM capacity—typically `9x–20x` fewer HBM transfers for $d = 64\text{--}128$.

---

## Tiled Online Softmax Algorithm

Computing softmax across row blocks without seeing the full row requires tracking two running statistics per row tile:
1. $m(x)$: Running row-wise maximum (for numerical stability).
2. $\ell(x)$: Running sum of exponentials scaled by $e^{m_{\text{old}} - m_{\text{new}}}$.

```python
# Reference Tiled Online Softmax Accumulation (Single Head)
import numpy as np

def flash_attention_tile_sim(Q, K, V, Br=64, Bc=64):
    N, d = Q.shape
    O = np.zeros((N, d), dtype=np.float32)
    l = np.zeros((N, 1), dtype=np.float32)
    m = np.full((N, 1), -np.inf, dtype=np.float32)

    # Outer loop over K, V blocks loaded from HBM -> SRAM
    for j in range(0, N, Bc):
        Kj = K[j:j+Bc]
        Vj = V[j:j+Bc]

        # Inner loop over Q blocks
        for i in range(0, N, Br):
            Qi = Q[i:i+Br]
            Oi = O[i:i+Br]
            li = l[i:i+Br]
            mi = m[i:i+Br]

            # On-chip SRAM matmul & local statistics
            Sij = (Qi @ Kj.T) / np.sqrt(d)
            m_ij = np.max(Sij, axis=1, keepdims=True)
            P_tilde = np.exp(Sij - m_ij)
            l_ij = np.sum(P_tilde, axis=1, keepdims=True)

            # Online softmax state update
            m_new = np.maximum(mi, m_ij)
            alpha = np.exp(mi - m_new)
            beta  = np.exp(m_ij - m_new)
            l_new = alpha * li + beta * l_ij

            # Rescale partial output accumulator in SRAM
            Oi_new = (li * alpha * Oi + beta * (P_tilde @ Vj)) / l_new

            O[i:i+Br] = Oi_new
            l[i:i+Br] = l_new
            m[i:i+Br] = m_new

    return O

Kernel Fusion & Recomputation Trade-offForward Pass: Never writes the $N \times N$ attention matrix to HBM; stores only the output $O$ and the compact $O(N)$ log-sum-exp vector $L = m + \log(\ell)$.Backward Pass Recomputation: Instead of reading an $N \times N$ matrix from HBM during backpropagation, FlashAttention reloads $Q, K, V$ tiles into SRAM and recomputes $S$ and $P$ on the fly. Even though total FLOPs increase slightly due to recomputation, wall-clock runtime drops by 2x–4x because SRAM arithmetic is orders of magnitude faster than HBM bandwidth.Hardware Design Lessons for Custom AI SiliconScratchpad Sizing Dictates Arithmetic Intensity: Doubling on-chip SRAM tile capacity cuts off-chip DRAM energy quadratically on attention-heavy workloads.Hardware Online-Softmax Units: Dedicated vector units supporting fused max + exp + rescale pipelines eliminate software warp-synchronization overhead on custom inference ASICs.Asynchronous DMA Double-Buffering: Overlapping HBM -> SRAM tile prefetching with systolic array MAC execution hides memory latency completely.Last updated: November 29, 2026
