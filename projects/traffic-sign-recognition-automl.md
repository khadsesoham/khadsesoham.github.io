---
layout: default
title: "traffic sign recognition and automl"
permalink: /projects/traffic-sign-recognition-automl/
---

[..](/)

# Traffic Sign Recognition and AutoML

An end-to-end computer vision and Automated Machine Learning (AutoML) pipeline for real-time German Traffic Sign Recognition Benchmark (**GTSRB**) classification across 43 traffic sign classes, combining neural architecture/hyperparameter search with quantization-aware edge deployment.

---

## System Overview

* **Dataset & Augmentation:** Trained and evaluated on the **GTSRB** dataset (`50,000+` images across `43` classes) using class-balanced sampling, CLAHE contrast normalization, affine perspective jitter, and brightness/motion-blur robustness transforms.
* **AutoML Search Pipeline:** Automated hyperparameter and backbone exploration across compact CNNs (`MobileNetV3`, `EfficientNet-B0`, and custom residual blocks) optimizing for a multi-objective **Accuracy vs. MACs/Latency** Pareto frontier.
* **Edge Deployment Optimization:** Post-training `INT8` calibration and ONNX Runtime / TensorRT export for deterministic low-latency inference on embedded vision hardware.

---

## Architecture & Pipeline Flow

```text
[Raw Camera Frame]
       │
       ▼
┌──────────────────────────────┐
│ Preprocessing & ROI Norm     │  (32x32 / 64x64 resize, CLAHE illumination norm)
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ AutoML Search Controller     │  (TPE / Bayesian search over depth, width, LR, weight decay)
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ Pareto-Optimal CNN Backbone  │  (43-class softmax classifier + label smoothing)
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ INT8 Quantized Inference     │  (ONNX / TensorRT runtime export)
└──────────────────────────────┘



Metric,Baseline CNN,AutoML-Selected Model (INT8)
GTSRB Top-1 Test Accuracy,96.4%,99.1%
Model Footprint,14.2 MB (FP32),2.1 MB (INT8)
Inference Latency,6.8 ms,1.4 ms
