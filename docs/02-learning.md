---
sidebar_position: 3
---

# Part 2: Learning

## RL, Imitation Learning, Sim2Real

![Sim2Real Transfer](/img/sim2real.png)

The core engine of AI-native robotics is learning. We are moving from hand-designed controllers to policies learned from data.

### 2.1 Deep Reinforcement Learning (DRL)
DRL allows robots to discover optimal control strategies through trial and error.

- **Algorithms**:
    - **PPO (Proximal Policy Optimization)**: The workhorse of modern robotics. It is an *on-policy* algorithm, meaning it learns from data collected by the current policy. It is stable and easy to tune but sample inefficient.
    - **SAC (Soft Actor-Critic)**: An *off-policy* algorithm that reuses old data. It maximizes both reward and entropy (randomness), encouraging the robot to explore diverse strategies.
    - **DreamerV3**: Model-based RL that learns a world model, enabling imagination-based training. It predicts the future in a latent space, allowing for sample efficiency comparable to human learning.
- **Reward Engineering**: The art of designing reward functions.
    - *Dense Rewards*: "Distance to target", "velocity tracking". Easy to learn but biases the solution.
    - *Sparse Rewards*: "Goal achieved". Harder to learn but less biased.
    - *Regularization*: Penalizing high torques, jerky motions, and foot impact forces to produce smooth, natural motion.

### 2.2 Imitation Learning
Learning from expert demonstrations allows us to bypass reward engineering.

- **Behavior Cloning (BC)**: Supervised learning `pi(a|o)` on expert data. Prone to "covariate shift"—if the robot makes a small mistake, it enters a state it has never seen before and fails.
- **Inverse Reinforcement Learning (IRL)**: Inferring the reward function `R(s,a)` that explains the expert's behavior. This is more robust but computationally expensive.
- **Dagger (Dataset Aggregation)**: Iterative training where the expert corrects the robot's mistakes online. The robot acts, the expert labels the "correct" action for those states, and the dataset grows.
- **Diffusion Policies**: Modeling the action distribution as a denoising process. Instead of outputting a single action, the network iteratively refines random noise into a trajectory. This handles multi-modal behavior (e.g., reaching left *or* right) where simple MSE loss would average them into a failure (reaching middle).

### 2.3 Sim2Real Transfer
The "Holy Grail" of robotics. How do we train in a simulator (Isaac Sim, MuJoCo) and deploy on hardware without fine-tuning?

- **Domain Randomization (DR)**: Varying physical parameters (friction, mass, damping) and visual properties (lighting, textures) during training. The real world becomes just "another random seed".
    - *Automatic Domain Randomization (ADR)*: Slowly increasing the range of randomization as the policy gets better, preventing the task from being too hard too early.
- **System Identification**: Using an online estimator to infer physical parameters and feed them into the policy.
- **Privileged Teacher-Student**:
    1.  Train a **Teacher** policy with access to "privileged info" (ground truth friction, mass, external forces).
    2.  Train a **Student** policy that only sees noisy sensor data (proprioception, history) to mimic the Teacher's actions via supervised learning.
    3.  Deploy the Student.
