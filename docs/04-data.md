# Part 4: Data Acquisition

<div class="hero-container hero-data"></div>

Data is the fuel for AI models. Quality and diversity matter more than quantity.

## 4.1 Teleoperation
The most reliable way to collect high-quality demonstration data.
- **VR Interfaces**: Using Oculus/Vision Pro to control the robot's hands.
- **Exoskeletons**: Wearing a suit that maps human motion to the robot.
- **Latency**: The critical factor. &lt;50ms is required for intuitive control.

## 4.2 Motion Capture (Mocap)
Recording human motion without a robot.
- **Retargeting**: Mapping human skeleton motion to the robot's kinematics.
- **Whole-Body Control**: Using Mocap data to train balance and locomotion policies.

## 4.3 Synthetic Data
Generating data in simulation.
- **Procedural Generation**: Creating infinite variations of environments (rooms, tables, objects).
- **Automatic Labeling**: Perfect ground truth for segmentation and depth.
