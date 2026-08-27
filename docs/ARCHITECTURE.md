# PickUP System Architecture

## Overview
The PickUP data pipeline integrates physics simulation, kinematic trajectory control, automated dataset recording, and official LeRobotDataset serialization.

```text
+-------------------------------------------------------------------+
|                         PickUP Simulator                          |
|  - Unity Physics Engine (ArticulationBody 6-DoF Arm)              |
|  - Workspace Table, Target Cube (100g), Receptacle Tray           |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                     Robot Controller & Kinematics                 |
|  - 6-DoF SO-100 Inspired Joint Controller                         |
|  - Deterministic Planned Trajectory Generator                     |
|  - Forward & Inverse Kinematics Solvers (Sagittal Chain Matching) |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                        Data Recorder Engine                       |
|  - 30 FPS Synchronized Sampling                                   |
|  - 6-DoF Joint State & Action Buffers                             |
|  - Fixed Top-Down Visual Observation Stream                       |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                     LeRobotDataset v3.0 Serialization             |
|  - Apache Parquet State / Action Tables                           |
|  - H.264 Encoded Video Chunks (240x180 RGB)                       |
|  - Standard JSON / Parquet Metadata & Stats Schemas               |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                   Automated QA & Validation Pipeline              |
|  - 14-Gate Physics, Continuity & Geometric Clearance Checks       |
|  - LeRobot Official Dataset Loader Traversal                      |
|  - SHA256 Integrity Manifest Verification                         |
+-------------------------------------------------------------------+
```

---

## Core Components

### 1. Manipulator Kinematics & Physics
- **Architecture**: 6-DoF single-arm manipulator with a parallel gripper.
- **Physics**: Real-time ArticulationBody dynamics with bilateral friction contact models.
- **Grasp Transform**: Rigid relative coordinate transformation during transport:
  $$\mathbf{T}_{world}^{cube}(t) = \mathbf{T}_{world}^{ee}(t) \times \mathbf{T}_{ee}^{cube}$$

### 2. Multi-Modal Observation
- **Visual Stream**: Fixed overhead RGB camera ($240 \times 180$, $60^\circ$ FOV, 30 FPS).
- **Kinematic State**: 6-axis joint position vector (radians).
- **Action Space**: 6-axis target joint setpoints (radians).

### 3. Serialization Standard
- Compliant with Hugging Face **LeRobotDataset v3.0** standard for seamless integration with modern robot learning frameworks.
