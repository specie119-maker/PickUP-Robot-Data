# PickUP Validation Summary

## 1. Multi-Stage Quality Assurance Protocol

Every demonstration episode in PickUP undergoes rigorous automated physics and data validation before inclusion in the public benchmark.

```text
+-------------------------------------------------------------+
|                  60-Episode Candidate Pool                  |
|                   (12,660 Frames Total)                     |
|  - 6 Spawn Zones (10 Episodes / Zone)                       |
|  - 100% Task Success Rate                                   |
|  - 0 Below-Table Frames | 0 Teleports | 0 Disappearances    |
+------------------------------+------------------------------+
                               |
                               v (Uniform Zone Selection)
+-------------------------------------------------------------+
|                 6-Episode Public Release Set                |
|                    (1,266 Frames Total)                     |
|  - 1 Representative Episode per Spawn Zone                  |
|  - LeRobotDataset v3.0 Loader Integration PASS              |
|  - 1,266 / 1,266 Sequential Frame Access PASS               |
+------------------------------+------------------------------+
                               |
                               v (Remote Hub Verification)
+-------------------------------------------------------------+
|               Hugging Face Remote Hub Deployment            |
|  - 13/13 SHA256 Bit-Exact Manifest Verification             |
|  - Verified Remote Video Streams & Demo                     |
+-------------------------------------------------------------+
```

---

## 2. Key Validation Metrics

| Metric | Target | Public Release Result | Status |
|---|:---:|:---:|:---:|
| **Episode Success Rate** | 100% | 6 / 6 Episodes (100%) | **PASS ✅** |
| **Frame Access / Decode** | 100% | 1,266 / 1,266 Frames (100%) | **PASS ✅** |
| **LeRobot Loader Integration** | Zero Errors | Validated | **PASS ✅** |
| **Tabletop Clearance ($Y \ge 0.360\text{m}$)** | 0 Violations | 0 Violations | **PASS ✅** |
| **Cube Transport Continuity** | 0 Disappearances | 0 Disappearances | **PASS ✅** |
| **Trajectory Teleports ($> 50\text{mm}$)** | 0 Events | 0 Events | **PASS ✅** |
| **Receptacle Placement Accuracy** | $< 5.0\text{mm}$ | $< 2.0\text{mm}$ Error | **PASS ✅** |
| **SHA256 Bit-Exact Match** | 13/13 Files | 13 / 13 Files (100%) | **PASS ✅** |
