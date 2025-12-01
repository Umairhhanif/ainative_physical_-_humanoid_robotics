# Part 7: Locomotion Deep Dive

<div class="hero-container hero-locomotion"></div>

Moving through the world with agility and stability.

## 7.1 Model Predictive Control (MPC)
Planning a sequence of footsteps into the future.
- **Convex MPC**: Approximating the robot as a single rigid body.
- **Whole-Body Impulse Control (WBIC)**: Generating torques to track the MPC trajectory.

## 7.2 RL for Locomotion
Learning to walk from scratch.
- **Reward Shaping**: Encouraging natural gaits.
- **Terrain Curriculum**: Gradually introducing stairs, slopes, and gravel.
- **Recovery Policies**: Learning to stand up after a fall.

## 7.3 Gait Analysis
- **Walk, Trot, Gallop**: Understanding phase offsets and duty cycles.
- **Energy Efficiency**: Minimizing Cost of Transport (CoT).
