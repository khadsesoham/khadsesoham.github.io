---
layout: default
title: "stable audio: fast timing-conditioned latent audio diffusion"
date: 2026-11-30
permalink: /2026/11/30/stable-audio-latent-diffusion/
---

[..](/)

2026-11-30

# Stable Audio: Fast Timing-Conditioned Latent Audio Diffusion

*Paper Study: Evans, Zach, C. J. Carr, Josiah Taylor, Scott H. Hawley, and Jordi Pons. "Fast Timing-Conditioned Latent Audio Diffusion." arXiv:2402.04825 (2024).*

---

## Table of Contents
1. [Core Bottleneck in Raw Audio Diffusion](#core-bottleneck-in-raw-audio-diffusion)
2. [Three-Stage System Architecture](#three-stage-system-architecture)
3. [Timing Conditioning & Variable-Length Control](#timing-conditioning--variable-length-control)
4. [Training Pipeline & Loss Formulation](#training-pipeline--loss-formulation)
5. [Evaluation Metrics & Benchmark Takeaways](#evaluation-metrics--benchmark-takeaways)

---

## Core Bottleneck in Raw Audio Diffusion

Generating high-fidelity stereo audio (`44.1 kHz`, 2 channels) directly in waveform space scales poorly: a single 95-second stereo clip contains `8,379,000` raw samples. Prior generative models suffered from three compounding limitations:

* **Compute & Memory Wall:** Autoregressive token models (WaveNet, Jukebox, MusicGen) serialize generation step-by-step, resulting in high inference latency.
* **Fixed-Length Rigidity:** Standard diffusion models trained on fixed 30-second crops always output 30 seconds—truncating musical intros/outros or padding short sound effects unnaturally.
* **Low Bandwidth / Mono Constraints:** Most spectrogram or waveform baselines operated at `16–24 kHz` mono, losing stereo imaging and high-frequency transient detail.

> **Architectural Breakthrough:** Combine a `32x`-compressing stereo convolutional VAE with Snake activations, a `907M`-parameter U-Net operating in latent space, and learned per-second **timing embeddings** (`seconds_start`, `seconds_total`) to generate up to `95 seconds` of `44.1 kHz` stereo audio in `~8 seconds` on an A100 GPU.

---

## Three-Stage System Architecture

### 1. Convolutional Variational Autoencoder (VAE)
* **Compression Ratio:** Maps raw `44.1 kHz` stereo audio (`2 x L`) into a `64`-channel latent tensor at `1/1024th` temporal resolution (`32x` total compression).
* **Snake Activations:** Replaces standard ReLU/GELU with periodic `Snake(x) = x + (1/|alpha|) * sin^2(alpha * x)`, enabling neurons to learn continuous periodic frequencies without phase distortion.
* **Two-Phase Training:** Trained for `460k` steps end-to-end on `16x A100` GPUs, followed by freezing the encoder and fine-tuning the decoder for `640k` steps to maximize reconstruction fidelity without shifting the latent manifold.

### 2. Dual Conditioning System (CLAP + Timing)
* **Text Encoder (`CLAPours`):** Contrastive Language-Audio Pretraining (`RoBERTa` 110M text encoder + `HTSAT` 31M audio encoder) trained from scratch on `806,284` AudioSparx tracks (`19,500 hours`). Extracts features from the penultimate hidden layer and injects them via cross-attention.
* **FiLM Timestep Modulation:** Channel-wise scale and shift (`gamma(t) * F + beta(t)`) modulates U-Net activations according to the continuous diffusion noise level.

### 3. Latent Diffusion U-Net (`907M` Parameters)

| U-Net Stage | Temporal Downsampling | Channel Width | Core Blocks |
|:------------|:----------------------|:--------------|:------------|
| **Stage 1** | `1x` | `1024` | 2 Conv ResBlocks + Self/Cross-Attention |
| **Stage 2** | `2x` | `1024` | 2 Conv ResBlocks + Self/Cross-Attention |
| **Stage 3** | `2x` | `1024` | 2 Conv ResBlocks + Self/Cross-Attention |
| **Stage 4** | `4x` | `1280` | 2 Conv ResBlocks + FlashAttention Kernels |

---

## Timing Conditioning & Variable-Length Control

During training, every `95.1-second` (`4,194,304`-sample) window cropped from a longer track records two scalars:
* `seconds_start`: Offset where the cropped window begins inside the source track.
* `seconds_total`: Total duration of the original source audio file.

Both integers are mapped to learned per-second embeddings and concatenated with the CLAP text token sequence before entering cross-attention. At inference time, setting `seconds_start = 0` and `seconds_total = 30` instructs the model to compose a complete 30-second musical arc (intro, body, outro) within the first 30 seconds and fill the remaining 65 seconds of the latent canvas with clean silence for deterministic post-hoc trimming.

---

## Training Pipeline & Loss Formulation

* **VAE Multi-Resolution Stereo Loss:** Combines A-weighted sum-and-difference STFT loss (`1.0` weight, enforcing left/right stereo phase coherence), multi-scale STFT patch hinge adversarial loss (`0.1`), feature-matching loss (`5.0`), and KL regularization (`1e-4`).
* **Diffusion Objective:** Trained for `640k` steps on `64x A100` GPUs (batch size `256`, `v-objective`, cosine noise schedule, `10%` conditioning dropout for Classifier-Free Guidance).
* **Fast ODE Sampling:** Uses **DPMSolver++** (`100` steps, CFG scale `6.0`) to achieve `~10x` faster sampling than DDIM/DDPM without perceptual degradation.

---

## Evaluation Metrics & Benchmark Takeaways

To overcome legacy `16 kHz` mono metrics, Stable Audio introduced stereo- and long-form-aware evaluation:

| Metric | Backbone | What It Measures |
|:-------|:---------|:-----------------|
| **`FD_OpenL3`** | OpenL3 (`48 kHz` stereo) | Perceptual realism across concatenated Left/Right channel embeddings |
| **`KL_PaSST`** | PaSST (`32 kHz` overlapping windows) | Semantic tag distribution alignment over variable-length clips |
| **`CLAP_score`** | CLAP-LAION (`48 kHz` feature fusion) | Global + multi-crop cosine similarity between audio and text prompt |

**Key Takeaway:** On MusicCaps and AudioCaps, Stable Audio outperformed AudioLDM2 and MusicGen-Stereo in both perceptual fidelity and structural coherence while running substantially faster than autoregressive baselines.

---

*Last updated: November 30, 2026*
