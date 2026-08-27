# PickUP

**Unity-Based Robot Manipulation Data Project**

> PickUP is a robotics data project focused on generating, validating, and publishing reproducible pick-and-place simulation datasets for robot learning research.

**Current Release: PickUP V1.1**  
**⚠️ Simulation Data — Not Physical Robot Data**

---

## 📦 Hugging Face Dataset

The official dataset is published and maintained on Hugging Face:

👉 **[Download & Explore the Dataset on Hugging Face (devorah-ai-2016/PickUP-PickPlace-V1)](https://huggingface.co/datasets/devorah-ai-2016/PickUP-PickPlace-V1)**

---

## 🎬 Demo

Watch the PickUP V1.1 manipulation demonstration:

🎥 **[Watch Demo Video on Hugging Face](https://huggingface.co/datasets/devorah-ai-2016/PickUP-PickPlace-V1/blob/main/demo/pickup_v1_1_top_demo.mp4)**

> The robot approaches a red cube, grasps it, lifts and transfers it to the green tray, releases it, and returns home.

```
       [ Ready ] ──> [ Approach ] ──> [ Precision Grasp ]
                                             │
                                             ▼
[ Home Return ] <── [ Release & Settle ] <── [ Spatial Transfer ] <── [ Vertical Lift (+50mm) ]
```

---

## What PickUP Does

PickUP implements an end-to-end data pipeline from physical simulation to standard dataset distribution:

```text
Unity Simulation
      ↓
Robot Task Execution
      ↓
State / Action Recording
      ↓
Visual Observation
      ↓
LeRobotDataset v3.0
      ↓
Validation
      ↓
Hugging Face Public Release
```

---

## Current Task

- **Task Instruction**: `"Pick up the red cube and place it in the green tray."`
- **Target Object**: Red cubic block ($35\text{ mm} \times 35\text{ mm} \times 35\text{ mm}$, mass $100\text{ g}$).
- **Target Receptacle**: Green receptacle tray at $[0.180, 0.370, 0.220]\text{ m}$.
- **Manipulation Sequence**: `Approach → Grasp → Lift → Transfer → Place → Home Return`
- **Workspace Spawn Zones**: 6 distinct spatial quadrants (`left_front`, `left_back`, `center_front`, `center_back`, `right_front`, `right_back`).

---

## Dataset Summary

| Item | PickUP V1.1 Specification |
|---|---|
| **Domain** | Unity Physics Simulation (`PickUP Simulator V1.0`) |
| **Task** | Single-Arm Cube Pick & Place |
| **Dataset Format** | Official `LeRobotDataset v3.0` |
| **Public Episodes** | 6 Demonstration Episodes |
| **Public Frames** | 1,266 Frames |
| **Frames / Episode** | 211 Frames / Episode |
| **Frame Rate** | 30.0 FPS |
| **Episode Duration** | 7.03 seconds |
| **Camera Observation** | Single Top Overview Camera (`observation.images.top`, $240 \times 180$, H.264) |
| **Robot State** | 6-DoF Joint Angles Tensor (`observation.state`) |
| **Robot Action** | 6-DoF Target Joint Positions Tensor (`action`) |
| **License** | Creative Commons Attribution 4.0 International (**CC BY 4.0**) |

---

## Validation Highlights

### Public Release Validation
- **6 / 6 Public Episodes PASS** (100% task success rate)
- **1,266 / 1,266 Frames accessible** with zero decode errors
- **LeRobotDataset v3.0 Loader PASS**
- **Cube below-table frames**: `0`
- **Transport disappearances**: `0`
- **Teleport events**: `0`
- **Place failures**: `0`
- **Tray containment failures**: `0`

### Development Validation
The V1.1 public sample was selected from a separately validated 60-episode simulation candidate set (12,660 frames total) to ensure consistent physical stability across all workspace quadrants.

---

## Engineering Validation History

PickUP adheres to transparent validation and failure analysis:

1. **Initial V1 Findings**:
   - Post-release inspection identified camera perspective limitations on the wrist eye-in-hand mount.
   - Forward kinematics (FK) and cube attachment rendering discrepancies were diagnosed in the initial overview rendering.
2. **V1.1 Corrections**:
   - Removed experimental wrist stream to focus on validated single Top Camera observation.
   - Applied mathematically verified FK and rigid relative transform ($T_{ee}^{cube} = [0, 0, 11\text{mm}]$).
   - Re-rendered all 60 candidate episodes (12,660 frames) with zero below-table artifacts.
   - Reconstructed the clean 6-episode public benchmark dataset.

> **Key Takeaway**: *Errors were detected through rigorous validation, corrected mathematically, and re-verified before the V1.1 public release.*

---

## Documentation

- 🏛️ **[System Architecture](./docs/ARCHITECTURE.md)** — Simulation pipeline, kinematics, and dataset serialization.
- 📋 **[Validation Summary](./docs/VALIDATION_SUMMARY.md)** — Overview of candidate pool and public release validation gates.
- 📐 **[Known Limitations](./docs/KNOWN_LIMITATIONS.md)** — Simulation domain, payload boundaries, and task scope.

---

## License

The documentation and portfolio materials in this repository, as well as the PickUP V1.1 dataset, are shared under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

---

## Links

- 📦 **[Hugging Face Dataset](https://huggingface.co/datasets/devorah-ai-2016/PickUP-PickPlace-V1)**
- 🎬 **[Demo Video](https://huggingface.co/datasets/devorah-ai-2016/PickUP-PickPlace-V1/blob/main/demo/pickup_v1_1_top_demo.mp4)**
- 📋 **[Dataset Validation Report](https://huggingface.co/datasets/devorah-ai-2016/PickUP-PickPlace-V1/blob/main/docs/DATASET_VALIDATION.md)**

---

## Project Status & Roadmap

**Current Status: PickUP V1.1 — Public Release**

Future versions may explore:
- Expanded task diversity (sorting, multi-object handling, stacking)
- Multi-camera configurations with verified non-occluded mounts
- Domain randomization for sim-to-real transfer research
- Alternative robot manipulator models and gripper types
