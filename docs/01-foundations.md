---
sidebar_position: 2
---

# Part 1: Foundations

## Sensors, Actuators, and Neural Representations

![Humanoid Sensor Head](/img/sensor_head.png)

To build an AI-native robot, we must first understand its body and how it perceives the world. The shift from modular stacks to end-to-end learning requires a rethinking of hardware interfaces.

### 1.1 Beyond Classical State Estimation
Traditional robotics relies on Kalman filters (EKF/UKF) and explicit state estimation to fuse sensor data into a "belief" state. This approach is brittle; a slight mismatch in the URDF or sensor noise model can lead to catastrophic failure.

**AI-Native Approach**:
- **Latent State Representations**: Instead of explicit `[x, y, z, theta]`, we learn a latent vector `z_t` using Recurrent Neural Networks (RNNs) or Transformers.
    - *Example*: A VAE (Variational Autoencoder) compressing visual input into a 64-dimensional latent code that captures "robot configuration" without explicitly defining joint angles.
- **End-to-End Learning**: The policy `pi(a_t | o_t)` maps raw observations directly to actions, bypassing the need for a human-interpretable state.
- **History Encoders**: Stacking temporal observations (e.g., last 50 frames) to infer unobservable dynamics (friction, mass, payload). This effectively allows the robot to "feel" the weight of an object by how its motors respond over time.

### 1.2 High-Bandwidth Sensing
AI policies thrive on high-frequency, low-latency data. The "Sense-Think-Act" loop is being replaced by asynchronous, event-driven architectures.

- **Vision**:
    - **Event Cameras**: Asynchronous sensors that report brightness changes at the pixel level. Unlike standard cameras that capture frames at fixed intervals, event cameras trigger only when motion occurs.
        - *Benefit*: Microsecond latency, high dynamic range (140dB), and no motion blur. Perfect for catching a flying ball.
    - **High-FPS RGB**: Standard cameras running at 60-120Hz are often sufficient if latency is minimized. Global shutter is mandatory to avoid rolling shutter artifacts during fast motion.
- **Proprioception**:
    - **Joint Encoders**: High-resolution position and velocity feedback.
    - **IMU**: 6-DoF acceleration and angular velocity. Placed in the torso and head to estimate body orientation relative to gravity.
- **Tactile**:
    - **GelSight/Digit**: Vision-based tactile sensors providing high-res texture information. They use an internal camera to look at a deformable gel pad.
    - **Skin**: Large-area capacitive or resistive skins. Essential for "whole-body awareness" to avoid unintended collisions in crowded spaces.

### 1.3 Actuation as a Learning Problem
Classical control uses PID loops and Inverse Dynamics. In AI-native robotics, we often output:

- **Joint Positions (PD Targets)**: `tau = Kp * (q_target - q) - Kd * q_dot`. The policy outputs `q_target`. This is the most common action space for Sim2Real as it is stable.
- **Direct Torque**: The policy outputs `tau` directly. Harder to train (sim2real gap is larger due to friction/stiction) but offers higher performance and compliance.
- **Muscle Models**: For biological mimicry, learning activation levels for pneumatic or tendon-driven systems.

> **Key Insight**: The "Actuator Net" is a small MLP trained to model the complex, non-linear dynamics of the physical actuators. It takes `(q, q_dot, command)` as input and predicts the actual torque produced, bridging the gap between ideal simulation and real-world motors.
