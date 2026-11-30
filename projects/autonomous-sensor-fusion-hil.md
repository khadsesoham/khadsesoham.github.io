---
layout: default
title: "autonomous sensor-fusion & hil control platform"
permalink: /projects/autonomous-sensor-fusion-hil/
---

[..](/)

2026-04-15

# Autonomous Sensor-Fusion & HIL Control Platform

**Domain:** Real-Time Autonomous Robotics · Multi-Sensor State Estimation · Hardware-in-the-Loop (HIL) Validation  
**Core Stack:** `Embedded Linux` · `ROS2` · `C++17` · `Extended Kalman Filter (EKF)` · `2D/3D LiDAR` · `9-Axis IMU` · `Stereo Depth Camera` · `HIL Simulation` · `Deterministic Control Loops`

---

## Executive Engineering Summary

Architected and validated a deterministic **multi-sensor state-estimation and real-time obstacle-avoidance control stack** in **C++17 / ROS2** on **Embedded Linux**. By fusing asynchronous **LiDAR**, **stereo depth camera**, and high-rate **9-axis IMU** measurements through a custom **Extended Kalman Filter (EKF)**, the platform executes closed-loop trajectory tracking and dynamic obstacle avoidance at a **`50 Hz` deterministic control rate** with **`<18 ms` end-to-end sensor-to-actuator latency** across both **Hardware-in-the-Loop (HIL)** testbeds and physical lab trials.

---

## Key Quantitative Benchmarks

| Metric | Achieved Specification | Systems & Estimation Mechanism |
| :--- | :--- | :--- |
| **Control Loop Frequency** | **`50 Hz` Deterministic (`20 ms` Period)** | Lock-free ring buffers + real-time ROS2 executor scheduling |
| **Sensor-to-Actuator Delay** | **`<18 ms` End-to-End Worst-Case** | Zero-copy intra-process IPC + timestamp-aligned EKF prediction |
| **State Estimation Rate** | **`200 Hz` IMU Predict / `50 Hz` Update** | Asynchronous multi-rate Extended Kalman Filter (`EKF`) |
| **HIL Validation Coverage** | **100% Fault-Injection Regression** | Synthetic sensor dropout, IMU bias drift & dynamic obstacle injection |
| **Trajectory Tracking Error** | **`<4.5 cm` Lateral Cross-Track RMSE** | Feedforward velocity profiling + closed-loop curvature controller |

---

## Multi-Sensor Fusion & Estimation Pipeline (`C++17 / ROS2`)

1. **Asynchronous Multi-Rate Extended Kalman Filter (`EKF`):**
   * **Prediction Step (`200 Hz`):** Propagates 6-DOF vehicle pose, velocity, and gyroscope/accelerometer bias states using high-frequency **9-axis IMU** straps with quaternion attitude integration.
   * **Measurement Update (`30–50 Hz`):** Fuses **LiDAR scan-matching odometry** and **stereo depth visual-odometry** updates using Mahalanobis gating to reject dynamic outlier reflections before covariance correction.
2. **Real-Time Obstacle Avoidance & Local Planner:**
   * Projects fused LiDAR point clouds and stereo depth disparity maps into a rolling local occupancy grid, computing collision-free velocity commands (`v, ω`) within a strict **`20 ms` (`50 Hz`)** deadline.
3. **Zero-Copy Embedded Linux Execution:**
   * Configured **ROS2 intra-process shared-memory transport** (`rclcpp` loaned messages) and thread CPU affinity pinning to eliminate serialization overhead and OS scheduling jitter.

---

## Hardware-in-the-Loop (HIL) Validation Architecture

* **Closed-Loop Plant & Sensor Emulation:** Coupled the target Embedded Linux flight/drive controller directly to a real-time **HIL plant simulator** streaming deterministic LiDAR, stereo depth, and IMU frames over hardware interfaces while capturing PWM/CAN actuator commands.
* **Deterministic Fault Injection:** Automated regression scenarios testing sudden LiDAR occlusion, stereo camera frame drops, high-vibration IMU noise spikes, and step obstacle pop-ins—verifying **`<18 ms` end-to-end latency** before physical hardware deployment.

---

## Sensor-to-Actuator Pipeline Timing (`<18 ms` Budget)

<div class="wavedrom-wrap">
<script type="WaveDrom">
{ "signal": [
  { "name": "CTRL_50Hz",  "wave": "p........." },
  { "name": "IMU_200Hz",  "wave": "=.=.=.=.=.", "data": ["P0", "P1", "P2", "P3", "P4"] },
  { "name": "LIDAR_CAM",  "wave": "x=.x..=.x.", "data": ["SCAN_0", "SCAN_1"] },
  { "name": "EKF_FUSE",   "wave": "0.10...10." },
  { "name": "PLANNER",    "wave": "0..10...10" },
  { "name": "ACT_CMD",    "wave": "x...=x...=", "data": ["CMD_0 (<18ms)", "CMD_1 (<18ms)"] }
],
  "head": { "text": "Deterministic 50 Hz Sensor-Fusion & Actuator Pipeline (<18 ms Latency)" },
  "foot": { "text": "200 Hz IMU Predict + LiDAR/Depth Update -> EKF State -> Local Planner -> Actuator Out" }
}
</script>
</div>
