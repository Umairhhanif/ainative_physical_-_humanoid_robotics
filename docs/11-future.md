---
sidebar_position: 5
---

# Part 4: The Future

## General Purpose Robots

![Humanoid City Walk](/img/city_walk.png)

Where is this all heading? The ultimate goal is a machine that can operate in any environment, perform any task, and adapt to new situations instantly.

### 4.1 The General Purpose Robot (GPR)
Moving from specialized bots (Roombas, factory arms) to ones that can do "anything" a human can do.

- **Versatility vs. Efficiency**: The trade-off between being good at everything vs. perfect at one thing. A humanoid will never be as fast as a wheel, but it can climb stairs.
- **Form Factor**: Why the humanoid form factor is likely the winning design for a world built for humans. Door handles, chairs, and tools are all designed for the human hand and height.
- **Moravec's Paradox**: "It is comparatively easy to make computers exhibit adult level performance on intelligence tests or playing checkers, and difficult or impossible to give them the skills of a one-year-old when it comes to perception and mobility." AI-Native robotics is finally solving the "hard" part.

### 4.2 Foundation Models for Robotics
Leveraging Large Language Models (LLMs) and Vision-Language Models (VLMs) for high-level reasoning and planning.

- **RT-1 / RT-2 (Robotics Transformer)**: Models that tokenize images and actions.
    - *Input*: Image + Text Instruction ("Pick up the apple").
    - *Output*: Discretized motor tokens (e.g., `x=12, y=55, gripper=closed`).
- **PaLM-E**: Embodied multimodal language models that can reason about the physical world. It can look at a messy room and plan a sequence of cleanup tasks.
- **VLA (Vision-Language-Action)**: The new paradigm where the model outputs low-level control actions directly from high-level prompts, bypassing the need for a separate planner and controller.

### 4.3 The Road Ahead
Challenges that remain before we see robots in every home.

- **Battery Density**: We need 5-10x better energy density for all-day autonomy. Current humanoids last 2-4 hours.
- **Hardware Durability**: Actuators that don't overheat or break after 1000 hours. Gearboxes are the weak link.
- **Data Scarcity**: We have internet-scale text, but we don't have internet-scale robot interaction data.
    - *Solution*: 10,000s of robots collecting data in the real world + massive simulation farms.
- **Ethics & Safety**: Ensuring alignment. A 70kg robot moving at 5m/s is a safety critical system. We need "Constitutional AI" for physical safety.
