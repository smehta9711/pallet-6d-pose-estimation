# Pallet 6D Pose Estimation Using RGB-D and Synthetic Data

An end-to-end Sim2Real perception pipeline for estimating the 6D pose of wooden pallets using RGB-D sensing and synthetic data, developed as a capstone project (RBE 594, Spring 2026). The system enables accurate autonomous forklift alignment and pallet pickup in warehouse environments.

## Project Overview

Autonomous forklifts require precise knowledge of a pallet's position and orientation to perform reliable pickups. This project tackles that problem through a hybrid pipeline: a YOLO detector trained entirely on synthetic Blender-rendered data localizes the pallet in RGB images, depth data from an RGB-D camera reconstructs a 3D point cloud of the pallet, and constrained ICP registration against a known CAD model recovers the full 6D pose. The estimated pose is then consumed by a ROS 2 visualization that animates a forklift approach trajectory.

The system was validated in both simulation and a real warehouse environment, achieving a **95% docking success rate** within a defined safe operational envelope (pallet distance 0.5–2.0 m, yaw ±30°).

---

## Repository Structure

```
pallet-6d-pose-estimation/
├── blender_pipeline/          # Simulation pipeline: Blender RGB-D input → pose estimate
├── real_world_code/           # Real-world pipeline: live RGB-D camera → pose estimate
├── trajectory_viz/            # ROS 2 / RViz2 visualization and forklift trajectory animation
├── d400e_cpp/                 # C++ camera capture driver for the FRAMOS D455e
├── run_pipeline.sh            # Top-level entry point for the real-world demo
└── README.md                  # This file
```

---

## Folder Descriptions

### `blender_pipeline/`

Simulation-side pose estimation pipeline. Takes a Blender-rendered RGB image and EXR depth map as input and runs the full detection-to-pose stack:

1. **YOLO detection** — localizes the pallet in the RGB image and crops the depth ROI
2. **Camera-to-world transform** — reprojects depth pixels into 3D world-frame coordinates using the Blender camera matrix
3. **Floor removal** — iterative RANSAC plane segmentation strips the ground from the point cloud
4. **Constrained ICP registration** — aligns a CAD mesh to the observed point cloud, solving for x, y, z translation and yaw only (roll and pitch fixed at 0°)

Used for development, evaluation, and generating ground-truth-comparable pose estimates from synthetic scenes. See [`blender_pipeline/README.md`](blender_pipeline/README.md) for usage and configuration.

---

### `real_world_code/`

Real-world pose estimation pipeline. Mirrors the simulation pipeline but is adapted for live RGB-D sensor data from the FRAMOS D455e camera:

1. **YOLO detection** — same trained model; runs on CPU for compatibility
2. **Camera-to-world transform** — uses a fixed calibrated extrinsic transform (camera mounted at 1.2 m height, 52.5° tilt)
3. **Point cloud cleaning** — voxel downsampling, statistical outlier removal (SOR), and radius outlier removal (ROR)
4. **Floor removal** — RANSAC plane segmentation
5. **DBSCAN clustering** — isolates the largest cluster (the pallet) before registration
6. **Constrained ICP registration** — PCA-initialized yaw search followed by ICP alignment
7. **RViz2 publishing** — estimated pose is published to `/est_pallet_pose_in` for live visualization

Supports both a **live demo mode** (`--live`, press `Space` to capture) and an **offline mode** for replaying previously captured frames. See [`real_world_code/README.md`](real_world_code/README.md) for full usage, configuration, and troubleshooting.

---

### `trajectory_viz/`

ROS 2 package (Jazzy) that drives the RViz2 visualization and forklift trajectory animation. It subscribes to pose topics published by either pipeline and renders:

- The forklift mesh at its starting pose
- The ground truth pallet pose (from a config file or a ROS topic)
- The estimated pallet pose once the perception pipeline publishes it
- A two-phase approach trajectory (arc-blend curve to approach pose, then straight insertion)
- Animated forklift motion along the trajectory, triggerable via keyboard or ROS topic

The package is also the integration point for the end-to-end demo: `run_pipeline.sh` builds and launches this node automatically alongside the camera and pipeline processes. See [`trajectory_viz/README.md`](trajectory_viz/README.md) for ROS topic interfaces, configuration, and keyboard controls.

---

### `d400e_cpp/`

C++ capture driver for the FRAMOS D455e RGB-D camera (Intel RealSense D400e series). Streams synchronized RGB frames and aligned depth maps over the camera's network interface (static IP `192.168.0.200`) and saves them to disk in the format expected by `real_world_code/`:

- `frame_NNNN_rgb.png` — color image
- `frame_NNNN_depth_meters.bin` — raw float32 depth map (row-major)
- `frame_NNNN_intrinsics.json` — camera intrinsics

Build and run instructions are in [`d400e_cpp/README.md`](d400e_cpp/README.md). Full environment setup is covered in `COMPLETE_CPP_SETUP_GUIDE.md`.

---

## Quick Start (Real-World Demo)

### Prerequisites

- ROS 2 Jazzy installed
- FRAMOS D455e connected and reachable at `192.168.0.200`
- Python virtual environment set up per `real_world_code/README.md`
- `trajectory_viz` built at least once

### Three-terminal demo

**Terminal 1 — start the pipeline and RViz:**
```bash
cd ~/repositories/pallet-6d-pose-estimation
./run_pipeline.sh --live
```
Press `Space` in the camera preview window to capture a frame and run the pipeline.

**Terminal 2 — publish the ground truth pose (optional):**
```bash
source /opt/ros/jazzy/setup.bash
source trajectory_viz/install/setup.bash
python3 real_world_code/real_world_code/set_ground_truth.py --x 2.0 --y 0.1 --yaw_deg 5.0
```

**Terminal 3 — animate the forklift:**
```bash
source /opt/ros/jazzy/setup.bash
source trajectory_viz/install/setup.bash
ros2 run trajectory_viz animation_control
# Press 'r' to run, 's' to reset, 'l' to loop
```

---

## System Performance

| Environment | Mean Translation Error | Mean Orientation Error | Docking Success Rate |
|---|---|---|---|
| Simulation | 0.038 m | 0.49° | 100% |
| Real world (all 50 cases) | 0.119 m | 1.04° | 80% |
| Real world (safe envelope) | — | — | **95%** |

The safe operational envelope is defined as pallet distance 0.5–2.0 m and yaw within ±30°, reflecting typical forklift–pallet interaction geometry in structured warehouse environments.

---

## Key Dependencies

| Component | Dependency |
|---|---|
| Detection | YOLOv13 (Ultralytics), PyTorch |
| Point cloud processing | Open3D |
| Depth I/O (simulation) | OpenEXR, Imath |
| Visualization | ROS 2 Jazzy, RViz2 |
| Camera driver | FRAMOS D455e SDK, Intel RealSense |
| Synthetic data | Blender 3D |

End-to-end Sim2Real pipeline for 6D pallet pose estimation using RGB-D sensing, YOLO detection, and ICP registration to enable accurate autonomous forklift alignment in warehouse environments. — [Models & Assets](https://drive.google.com/drive/folders/1rkt1zM1qE63dAR9-ySJMMAGIAy0m3imz?usp=sharing)