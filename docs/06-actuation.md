# Part 6: Actuator Dynamics

<div class="hero-container hero-pulse"></div>

The muscles of the robot. Software cannot fix bad hardware, but it can optimize it.

## 6.1 Actuator Types
- **Quasi-Direct Drive (QDD)**: High bandwidth, low friction, back-drivable. The standard for modern quadrupeds and humanoids.
- **Series Elastic Actuators (SEA)**: Using springs to store energy and absorb shocks. Good for efficiency but harder to control.
- **Hydraulics**: High power density (Atlas), but messy and loud.

## 6.2 Modeling Dynamics
- **Friction Models**: Stiction, Coulomb, Viscous.
- **Thermal Limits**: Managing heat dissipation during high-torque maneuvers.
- **Gearbox Backlash**: The "play" in the gears that causes control instability.
