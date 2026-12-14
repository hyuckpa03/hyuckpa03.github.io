---
layout: page
title: ROS 2 Autonomous Driving Stack
description: 2026 AI·SW Mobility Contest · 대상 (국토교통부 장관상)
importance: 1
category: autonomous driving
---

**Team Leader, Team FOSCAR** · Jul. 2026 – Oct. 2026

🥇 **대상 (국토교통부 장관상)** · Grand Prize (1st place)

### System architecture

- ROS 2 Humble autonomous driving system run by a **hierarchical mission FSM**
- **Predictive high-speed lane-change** planning
- **Occlusion-aware roundabout merging**
- **Heading-calibrated dead reckoning** for GPS-denied tunnels

### Perception & tracking

- GPU-accelerated **ONNX YOLO** traffic-light detection
- HD-map-masked **LiDAR BEV occupancy grids** with shadow reasoning
- ID-free **occupancy-edge Kalman filtering** for tracking

**Stack:** ROS 2 Humble · C++ · Python · ONNX · YOLO · LiDAR
