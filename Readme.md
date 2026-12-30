# Autonomous Robotic Mobile Manipulator (5-DOF)

![Status](https://img.shields.io/badge/Status-In%20Progress%20(Phase%203%3A%20Autonomy)-blue)
![CAD](https://img.shields.io/badge/CAD%20%26%20Analysis-Completed-brightgreen)
![Gesture Control](https://img.shields.io/badge/Gesture%20Control-Completed-brightgreen)
![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red)

<p align="center">
  <a href="hardware/cad/full_assembly.stl">
    <img src="docs/cad_renders/hero_assembly.png" alt="Mobile Manipulator CAD Assembly" width="800"/>
  </a>
  <br>
  <em>Click the image above to open the interactive 3D STL model in GitHub's viewer.</em>
</p>

An iterative, multi-phase **Autonomous Robotic Mobile Manipulator** combining a **differential-drive mobile base** with a **5-DOF robotic arm**, designed from scratch in **Fusion 360**. The platform uses a dual-controller architecture (**ESP32** + **Raspberry Pi**) to bridge real-time actuation with high-level autonomous navigation and manipulation.

---

## Development Roadmap & Current Progress

This project is actively under development in structured engineering phases:

| Phase | Milestone | Status | Key Deliverables |
| :---: | :--- | :---: | :--- |
| **Phase 1** | **3D CAD Design & CAD Analysis** | **Completed** | Full 5-DOF arm & chassis assembly in Fusion 360, static stress/load analysis, joint clearance & center-of-gravity verification, print-ready `.stl` exports. |
| **Phase 2** | **Gesture Control System** | **Completed** | Real-time wireless/wired gesture-based teleoperation for base locomotion and 5-DOF arm joint actuation via ESP32. |
| **Phase 3** | **Autonomous Navigation & Manipulation** | **In Progress (Next)** | Closed-loop heading control (gyroscope), obstacle avoidance (ultrasonic array), and autonomous waypoint + pick-and-place execution on Raspberry Pi & ESP32. |

---

## Phase 1: Interactive 3D CAD & Structural Analysis (Completed)

Click any `.stl` link below to inspect, rotate, and zoom the 3D parts directly in your browser using GitHub's built-in 3D viewer:

| Assembly / Component | Preview | Interactive 3D File |
| :--- | :---: | :--- |
| **Full Mobile Manipulator** | ![Full Assembly](docs/cad_renders/full_assembly_thumb.png) | [View 3D Model (`full_assembly.stl`)](hardware/cad/full_assembly.stl) |
| **Differential-Drive Chassis** | ![Chassis](docs/cad_renders/chassis_thumb.png) | [View 3D Model (`chassis_base.stl`)](hardware/cad/chassis/chassis_base.stl) |
| **5-DOF Robotic Arm** | ![Robotic Arm](docs/cad_renders/arm_thumb.png) | [View 3D Model (`robotic_arm_5dof.stl`)](hardware/cad/robotic_arm/robotic_arm_5dof.stl) |

### CAD Analysis Highlights
* **Static Stress & Load Analysis:** Evaluated shoulder and elbow link deformation under full arm extension and payload torque to validate 3D-printed part thickness and servo mounting points.
* **Center of Gravity (CoG) & Stability:** Positioned the battery, Raspberry Pi, and motor driver within the chassis wheelbase to prevent tipping during forward arm reach.
* **Kinematic Workspace & Clearance:** Verified full range of motion across all 5 degrees of freedom with zero self-collision against the chassis deck.

| Stress / FEA Analysis | Workspace / Exploded View |
| :---: | :---: |
| ![CAD Stress Analysis](docs/cad_analysis/stress_analysis.png) | ![Exploded View](docs/cad_analysis/exploded_view.png) |

---

## Phase 2: Gesture Control (Completed)

* **Human-in-the-Loop Validation:** Implemented gesture control to validate mechanical joints, servo torque limits, and differential-drive responsiveness before moving to full autonomy.
* **Control Flow:** Gesture inputs are mapped to smooth PWM angle commands for the 5-DOF arm (3× MG996R, 2× SG90) and directional speed commands for the L298N motor driver via the ESP32.

---

## Phase 3: Autonomy Roadmap (In Progress)

The next development milestone transitions the platform from gesture teleoperation to autonomous operation:
1. **Sensor Integration:** Fuse gyroscope heading data with ultrasonic distance readings for stable straight-line tracking and dynamic obstacle avoidance.
2. **ESP32 ↔ Raspberry Pi Bridge:** Establish a low-latency serial protocol where the Raspberry Pi handles state-machine logic and path decisions while the ESP32 executes real-time motor and servo loops.
3. **Autonomous Pick-and-Place:** Combine base positioning with pre-computed inverse kinematics routines for repeatable object grasping and placement.

---

## Hardware & Electronics Architecture

| Subsystem | Components | Role |
| :--- | :--- | :--- |
| **High-Level Compute** | Raspberry Pi | Autonomous state machine, path logic & serial bridge |
| **Low-Level Controller** | ESP32 | Real-time PWM servo control, gesture decoding & sensor polling |
| **5-DOF Manipulator Arm** | 3× MG996R + 2× SG90 Servos | High-torque base/shoulder/elbow joints + lightweight wrist/gripper |
| **Mobility & Drive** | DC Gear Motors + L298N Driver | Differential-drive locomotion |
| **Navigation Sensors** | Gyroscope + Ultrasonic Sensors | Heading stabilization & obstacle detection |
| **Mechanical Structure** | Custom Fusion 360 Chassis & Arm | Modular 3D-printed frame validated via CAD analysis |

---

## Repository Structure

```text
autonomous-mobile-manipulator/
├── docs/
│   ├── cad_renders/                # Fusion 360 isometric renders & thumbnails
│   ├── cad_analysis/               # Stress/FEA plots, CoG & clearance screenshots
│   ├── wiring_diagram.png          # ESP32, Raspberry Pi, L298N & sensor wiring
│   └── build_photos/               # Physical fabrication & gesture test demos
├── hardware/
│   ├── cad/
│   │   ├── full_assembly.stl       # Combined 3D preview model
│   │   ├── chassis/                # Differential-drive base (.stl)
│   │   └── robotic_arm/            # 5-DOF arm links & gripper (.stl)
│   └── bom/
│       └── bill_of_materials.csv   # Full mechanical & electronic BOM
├── firmware/
│   ├── gesture_control/            # Phase 2: ESP32 gesture control firmware
│   ├── esp32_autonomy/             # Phase 3: Low-level motor, servo & sensor loop
│   └── raspberry_pi/               # Phase 3: High-level autonomous control scripts
├── .gitignore
├── LICENSE
└── README.md
```

---

## License & Copyright

Copyright © 2026 Hazijul Haque. **All Rights Reserved.**

This repository is published strictly for portfolio, educational review, and demonstration purposes. No permission is granted to copy, modify, distribute, 3D print, fabricate, or use any part of this project—including CAD models, STL files, analysis data, schematics, firmware, or documentation—for personal, academic, or commercial purposes without prior written permission from the author.
