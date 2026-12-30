# Autonomous Robotic Mobile Manipulator (4-DOF Arm + Gripper)

![Status](https://img.shields.io/badge/Status-In%20Progress%20(Phase%203%3A%20Autonomy)-blue)
![CAD](https://img.shields.io/badge/CAD%20Design-Completed-brightgreen)
![Gesture Control](https://img.shields.io/badge/Gesture%20Control-Completed-brightgreen)
![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red)

<p align="center">
  <a href="Hardware/CAD%20Design/full_assembly.stl">
    <img src="docs/Photos/mobile_manipulator.png" alt="Autonomous Mobile Manipulator" width="800"/>
  </a>
  <br>
  <em>Click the image above to open the interactive 3D STL model in GitHub's viewer.</em>
</p>

An iterative, multi-phase **Autonomous Robotic Mobile Manipulator (H.Hawk)** combining a **4-wheel differential-drive mobile base** with a **4-DOF robotic arm and 1-DOF geared gripper (5-servo actuation)**, designed from scratch in **Fusion 360**. The platform uses a dual-controller architecture (**ESP32** + **Raspberry Pi**) to bridge real-time actuation with high-level autonomous navigation and manipulation.

---

## Development Roadmap & Current Progress

This project is actively under development in structured engineering phases:

| Phase | Milestone | Status | Key Deliverables |
| :---: | :--- | :---: | :--- |
| **Phase 1** | **3D CAD Design** | **Completed** | Full 4-DOF arm, geared gripper & chassis assembly in Fusion 360, joint clearance verification, and print-ready `.stl` exports. |
| **Phase 2** | **Gesture Control System** | **Completed** | Real-time gesture-based teleoperation for base locomotion and 5-servo arm/gripper actuation via ESP32. |
| **Phase 3** | **Autonomous Navigation & Manipulation** | **In Progress (Next)** | Closed-loop heading control (gyroscope), obstacle avoidance (ultrasonic array), and autonomous waypoint + pick-and-place execution on Raspberry Pi & ESP32. |

---

## Phase 1: Interactive 3D CAD Design (Completed)

Click any `.stl` link below to inspect, rotate, and zoom the 3D parts directly in your browser using GitHub's built-in 3D viewer:

| Assembly / Component | Interactive 3D File |
| :--- | :--- |
| **Full Mobile Manipulator** | [View 3D Model (`full_assembly.stl`)](Hardware/CAD%20Design/full_assembly.stl) |
| **Differential-Drive Chassis** | [View 3D Model (`mobile_chassis.stl`)](Hardware/CAD%20Design/mobile_chassis.stl) |
| **4-DOF Robotic Arm + Gripper** | [View 3D Model (`robotic_arm.stl`)](Hardware/CAD%20Design/robotic_arm.stl) |

---

## Phase 2: Gesture Control & Fabrication (Completed)

* **Human-in-the-Loop Validation:** Implemented gesture control to validate mechanical joints, servo torque limits, and differential-drive responsiveness before moving to full autonomy.
* **Control Flow:** Gesture inputs are mapped to smooth PWM angle commands for the 5-servo manipulator (3× MG996R, 2× SG90) and directional speed commands for the L298N motor driver via the ESP32.

### Build & Fabrication Progress

| Electronics & Testing Bench | 3D Printing in Progress | Printed Arm Link |
| :---: | :---: | :---: |
| <img src="docs/Photos/work_image.jpg" alt="Bench Testing" height="260"/> | <img src="docs/Photos/3d_printing_image.jpg" alt="3D Printing" height="260"/> | <img src="docs/Photos/3d_printed_image.jpg" alt="3D Printed Part" height="260"/> |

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
| **Manipulator Arm (4-DOF + Gripper)** | 3× MG996R + 2× SG90 Servos | Base yaw, shoulder pitch, elbow pitch, wrist pitch & geared claw |
| **Mobility & Drive** | 4× DC Gear Motors + L298N Driver | Differential-drive planar locomotion |
| **Navigation Sensors** | Gyroscope + Ultrasonic Sensors | Heading stabilization & obstacle detection |
| **Mechanical Structure** | Custom Fusion 360 Chassis & Arm | Modular 3D-printed frame |

---

## Repository Structure

```text
autonomous-mobile-manipulator/
├── docs/
│   └── build_photos/               # CAD overview, 3D printing & bench test photos
├── Hardware/
│   ├── CAD Design/
│   │   ├── full_assembly.stl       # Combined 3D preview model
│   │   ├── mobile_chassis.stl      # Differential-drive base (.stl)
│   │   └── robotic_arm.stl         # 4-DOF arm + gripper (.stl)
│   └── bom/
│       └── bill_of_materials.csv   # Full mechanical & electronic BOM
├── firmware/
│   ├── gesture_control/            # Phase 2: ESP32 gesture control firmware
│   ├── esp32_autonomy/             # Phase 3: Low-level motor, servo & sensor loop
│   └── raspberry_pi/               # Phase 3: High-level autonomous control scripts
├── .gitignore
├── LICENSE
└── Readme.md
```

---

## License & Copyright

Copyright © 2026 Hazijul Haque. **All Rights Reserved.**

This repository is published strictly for portfolio, educational review, and demonstration purposes. No permission is granted to copy, modify, distribute, 3D print, fabricate, or use any part of this project—including CAD models, STL files, schematics, firmware, or documentation—for personal, academic, or commercial purposes without prior written permission from the author.

---

## 👤 Author

**Hazijul Haque**  
GitHub: [@Hazijul-rbot](https://github.com/Hazijul-rbot)  
B.Tech Electronics & Communication Engineering (AI & Cybernetics) — VIT Bhopal
