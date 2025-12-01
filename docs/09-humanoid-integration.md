---
sidebar_position: 4
---

# Part 3: Humanoid Specifics

## Balance, Manipulation, HRI

![Humanoid Balance](/img/humanoid_balance.png)

Humanoids present unique challenges due to their instability, high degrees of freedom, and the need to operate in human-centric environments.

### 3.1 Bipedal Locomotion
Walking is a controlled fall. The challenge is to maintain the Center of Mass (CoM) within the support polygon.

- **Classical Control**: Zero Moment Point (ZMP) and Linear Inverted Pendulum (LIP) models. Effective but rigid; they assume flat ground and struggle with disturbances.
- **Learning-Based**: Training policies to robustly handle uneven terrain, push recovery, and dynamic gaits (running, jumping).
    - *Blind Locomotion*: Walking using only proprioception (joint angles + IMU). Surprisingly robust for stairs and slopes.
    - *Perceptive Locomotion*: Using depth cameras to build an elevation map of the terrain, allowing the robot to step *over* gaps rather than stumbling into them.
    - *Reward Terms*: Survival reward, velocity tracking, energy minimization, foot clearance, and "action smoothness" to prevent motor overheating.

### 3.2 Whole-Body Manipulation
Coordinating legs and arms to perform tasks (e.g., opening a heavy door, carrying a box). The robot must use its body weight to generate force.

- **Whole-Body Control (WBC)**: Optimization-based controllers (QP solvers) that prioritize tasks.
    - *Hierarchy*: 1. Balance (don't fall) > 2. Manipulation (reach target) > 3. Posture (look natural).
    - *Null-Space Projection*: Executing lower-priority tasks in the "null space" of higher-priority ones, ensuring they don't interfere.
- **Mobile Manipulation**: Integrating base movement with arm trajectory planning. "Floating base" inverse kinematics.
- **Teleoperation**: Using VR setups to collect high-quality demonstration data. The human operator "becomes" the robot, solving the correspondence problem intuitively.

### 3.3 Human-Robot Interaction (HRI)
- **Safety**: Ensuring the robot is safe around humans.
    - *Compliance*: Using torque control to make the robot "soft" to the touch. If a human pushes the arm, it gives way rather than fighting back.
    - *Collision Avoidance*: Real-time perception to detect and avoid humans.
- **Intent Prediction**: Reading human cues (gaze, gestures) to anticipate needs. "The human is looking at the coffee mug, they probably want me to pick it up."
- **Social Navigation**: Moving through crowds without being disruptive. Following "social forces" (e.g., passing on the right, maintaining personal space).
