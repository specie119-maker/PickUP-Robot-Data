# PickUP Known Limitations & Boundaries

## Overview
This document records confirmed operational boundaries and design scopes for the **PickUP V1.1** release.

---

## 1. Simulation Domain
- **Synthetic Physics**: Data was generated within the Unity physics engine.
- **Sim-to-Real Considerations**: Direct deployment on physical robot hardware requires domain randomization (lighting, textures, camera calibration) or real-world fine-tuning.

---

## 2. Sensor & Camera Scope
- **Top Camera Only**: V1.1 includes a single top-down overview stream.
- **Wrist Camera Status**: The experimental wrist eye-in-hand camera from initial V1 was removed in V1.1 due to mount self-occlusion during close approach.

---

## 3. Workspace & Payload Boundaries
- **Target Geometry**: Calibrated for cubic rigid bodies of side length $30\text{ mm} \sim 42\text{ mm}$ (baseline: $35\text{ mm}$).
- **Payload Mass**: Validated up to $100\text{ g}$.
- **Reachable Radius**: Optimal kinematic reach within radial distance $r \in [0.16\text{ m}, 0.22\text{ m}]$.

---

## 4. Public Benchmark Scope
- **Task Scope**: Single-object cube pick-and-place manipulation.
- **Public Sample Size**: 6 representative demonstration episodes covering 6 workspace spawn quadrants.
