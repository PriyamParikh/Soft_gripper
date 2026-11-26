# Soft_gripper
Hybrid rigid–soft feeding robotic arm for elderly Indian people using pneumatic soft actuation, PID control, conventional and ML-based inverse kinematics, quintic trajectory planning, workspace analysis and interactive 3D simulation. Funded by KCG (RFS011).

# Soft_gripper
## Intelligent Soft Actuator Based Feeding Robotic Arm

![Status](https://img.shields.io/badge/Status-Under_Development-orange)
![Progress](https://img.shields.io/badge/Progress-30%25-blue)
![KCG](https://img.shields.io/badge/KCG-RFS011-green)
![Python](https://img.shields.io/badge/Python-Simulation-blue)
![Arduino](https://img.shields.io/badge/Arduino-Nano-teal)
![ESP32](https://img.shields.io/badge/ESP32-IoT-red)

## 1. Project Overview

This research focuses on the development of an intelligent 
soft actuator based feeding robotic arm for elderly Indian 
people.

The proposed system combines a conventional servo-driven 
robotic arm with a pneumatic soft actuator. The rigid arm 
controls the position of the end-effector using inverse 
kinematics. The soft actuator provides additional flexibility 
and adaptability to the utensil.

The system is designed to investigate the handling of different 
Indian food textures, including:

- Soup and dal
- Rice and curry
- Fruits
- Vegetables
- Semi-solid food

The project aims to develop an economical, adaptable and 
user-friendly assistive feeding system using open-source 
electronics and intelligent control algorithms.

## 2. Research Project Details

| Particular | Details |
|---|---|
| Project ID | RFS011 |
| Funding Agency | Knowledge Consortium of Gujarat (KCG) |
| Project Category | Major Research Project |
| Discipline | Electronics (Group A) |
| Sub-discipline | Mechatronics |
| Principal Investigator | Dr. Priyam A. Parikh |
| Department | Product Design, School of Design |
| Institution | Anant National University, Ahmedabad, India |
| Current Progress | 30% |
| Expected Completion | December 2027 |

## 3. Technical Objectives

1. Design and develop a hybrid rigid–soft robotic mechanism 
   with an interchangeable utensil and pneumatic wrist.

2. Develop conventional and machine learning-based inverse 
   kinematics, trajectory planning, workspace analysis and 
   real-time singularity detection.

3. Develop closed-loop pneumatic pressure and deformation 
   control using PID and sensor feedback.

4. Integrate and technically validate the vision-guided 
   electromechanical system using embedded controllers, 
   calibrated sensors and fault-detection mechanisms.

## 4. Scientific Novelty

Unlike a conventional feeding robot with a rigid utensil 
support, the proposed system uses a flexible pneumatic 
continuum wrist.

The proposed research combines two independent methodologies:

- Inverse kinematics for rigid robotic arm movement.
- Closed-loop pressure control for soft actuator deformation.

The three-chamber pneumatic actuator supports distributed 
continuum deformation and two differential bending modes.

The research investigates food-dependent pressure control, 
utensil orientation and adaptive feeding motion.

## 5. System Architecture

```mermaid
flowchart TD
    A[User or Caregiver] --> B[Local Control Panel]
    C[RGB-D Camera] --> D[Machine Vision]
    D --> E[3D Target Coordinates]
    E --> F[ESP32 Supervisor]
    B --> F
    F --> G[Inverse Kinematics]
    G --> H[Trajectory Planning]
    H --> I[Servo Motor Controller]
    I --> J[Four-axis Robotic Arm]
    F --> K[Arduino Nano]
    K --> L[PID Controller]
    L --> M[Pump and Valve Driver]
    M --> N[Three-chamber Soft Actuator]
    N --> O[Interchangeable Spoon or Fork]
    N --> P[Pressure Sensors]
    P --> L
    J --> O
    Q[Independent Emergency Stop] --> F
    Q --> K
```

## 6. Robotic Arm Kinematics

The simulator supports the following algorithms:

| Category | Method |
|---|---|
| Forward Kinematics | Geometric serial-link method |
| Conventional IK | Analytical inverse kinematics |
| Numerical IK | Damped Least Squares |
| Machine Learning IK | Weighted KNN regression |
| Hybrid IK | KNN with Damped Least Squares |
| Trajectory Planning | Linear, Cubic and Quintic |
| Workspace Analysis | Monte Carlo sampling |
| Singularity Analysis | Jacobian and SVD |
| Pneumatic Control | PID, gain-scheduled PID and ON/OFF |

Joint-space quintic polynomial interpolation and conventional 
PID control are used in the reported simulation experiments.

## 7. Default Robot Parameters

| Parameter | Dimension |
|---|---:|
| Rigid arm degrees of freedom | 4 |
| Shoulder height | 104 mm |
| Upper arm length | 58 mm |
| Forearm length | 62 mm |
| Rigid wrist offset | 25 mm |
| Soft actuator length | 75 mm |
| Soft actuator diameter | 24 mm |
| Pneumatic chambers | 3 |
| Chamber diameter | 6 mm |
| Chamber depth | 72 mm |
| Virtual spoon length | 90 mm |

These are preliminary CAD and simulation parameters. 
Physical dimensions will be verified after procurement.

## 8. Simulator Features

- Interactive 3D robotic arm visualisation.
- Global and individual motor coordinate systems.
- RGB representation of X, Y and Z axes.
- Forward and inverse kinematics.
- Conventional and machine learning-based IK.
- Multiple intermediate points and waypoints.
- Robot home position.
- Linear, cubic and quintic trajectories.
- Real-time singularity monitoring.
- Monte Carlo workspace generation.
- Three-channel pneumatic pressure simulation.
- PID-based soft actuator animation.
- Food-specific simulation profiles.
- Live scientific graphs.
- CSV data export.
- PNG graph export.
- Animation recording and replay.
- Offline localhost operation.

## 9. Simulation Results

### Workspace and Trajectory Analysis

| Parameter | Numerical Result |
|---|---:|
| Workspace samples | 10,000 |
| Regular configurations | 8,572 |
| Near-singular or singular configurations | 1,428 |
| Near-singular or singular samples | 14.28% |
| Feeding waypoints | 8 |
| Trajectory duration | 17.5 s |
| Trajectory samples | 442 |
| Minimum normalised singular value | 0.1417 |
| Maximum normalised singular value | 0.2367 |
| Singularity warning threshold | 0.04 |

### Inverse Kinematics Evaluation

The algorithms were independently evaluated using 100 
synthetic target poses.

| Algorithm | Mean Position Error | Accepted Solutions |
|---|---:|---:|
| Analytical IK | <0.001 mm | 100% |
| Damped Least Squares | 13.807 mm | 68% |
| KNN Regression | 16.564 mm | 0% |
| Hybrid KNN + DLS | 2.320 mm | 89% |

Acceptance tolerance: 0.6 mm positional error and 
0.6 degrees pitch error.

### Pneumatic Soft Actuator Simulation

| Food Profile | Peak P1 Pressure | Peak Bending | Estimated Force |
|---|---:|---:|---:|
| Soup | 13.15 kPa | 0.00 deg | 0.80 N |
| Rice and Curry | 29.64 kPa | 9.13 deg | 1.61 N |
| Fruit | 26.49 kPa | 16.82 deg | 1.22 N |
| Vegetables | 34.02 kPa | 13.06 deg | 1.82 N |

These results are obtained from independent numerical 
simulation using the default model. They are not physical 
sensor measurements.

## 10. Default PID Parameters

| Parameter | Value |
|---|---:|
| Proportional Gain (Kp) | 0.10 |
| Integral Gain (Ki) | 0.06 |
| Derivative Gain (Kd) | 0.004 |
| Virtual Maximum Pressure | 40 kPa |
| Pump Model Coefficient | 28 kPa/s |
| Leakage Coefficient | 0.045 per second |
| Bending Response Time | 0.18 s |
| Bending Compliance | 1.6 deg/kPa |
| Nominal Sampling Interval | 0.04 s |

The pressure limit and plant coefficients are simulation 
assumptions. Safe physical operating limits must be 
established experimentally.

## 11. Proposed Hardware

- MiniArm open-source robotic arm
- Bionic flexible servo gripper
- Custom three-chamber silicone soft actuator
- ESP32 development board
- Arduino Nano
- RGB-D camera
- Servo motor controller
- DC pneumatic pump
- MOSFET driver
- Pneumatic fill and vent valves
- Three pressure sensors
- IMU or bending sensor
- Load cell and HX711 module
- Pressure relief valve
- Interchangeable spoon and rounded fork
- Emergency stop switch
- Isolated SMPS power supply

The proposed system will operate using a mains-fed SMPS 
with regulated DC supplies. No battery is planned.

## 12. Software and Communication Protocols

| Technology | Application |
|---|---|
| HTML, CSS and JavaScript | Interactive simulator |
| Python | Localhost server and data analysis |
| Arduino IDE | Embedded controller programming |
| OpenCV | Machine vision |
| CadQuery / CAD Software | Mechanical modelling |
| MATLAB / Python | Numerical analysis |
| I2C | Sensors and servo controller |
| UART | ESP32–Arduino communication |
| Wi-Fi | Local web control panel |
| PWM | Servo motors and pump control |
| USB | Camera communication |

Hardware communication and camera integration are planned 
for the next development phase.

## 13. Proposed Repository Structure

```text
Soft_gripper/
├── README.md
├── Simulator/
├── CAD_Models/
│   ├── STEP/
│   └── STL/
├── Arduino_Nano/
├── ESP32/
├── Machine_Learning/
├── Inverse_Kinematics/
├── Trajectory_Planning/
├── PID_Control/
├── Workspace_Analysis/
├── Simulation_Results/
│   ├── Graphs/
│   ├── CSV/
│   └── Animations/
├── Circuit_Diagrams/
├── Research_Documents/
└── References/
```

## 14. Running the Simulator

Requirements:

- Python 3.8 or later
- Google Chrome or Microsoft Edge
- Windows, Linux or macOS

After downloading the simulator source files, navigate 
to the simulator directory.

```bash
cd Simulator
python launch.py
```

Open the following address in your browser:

http://127.0.0.1:8765/index.html

Alternatively, open the standalone HTML version directly 
in a compatible browser.

No external API or internet connection is required for 
the standalone simulator.

## 15. Current Research Status

- [x] Literature review and research gap identification
- [x] Initial ideation and conceptual sketching
- [x] Mechanical CAD modelling
- [x] Forward kinematics simulation
- [x] Conventional inverse kinematics
- [x] Machine learning-based inverse kinematics
- [x] Quintic polynomial trajectory planning
- [x] Workspace analysis
- [x] Real-time singularity analysis
- [x] PID-based pneumatic simulation
- [x] Localhost simulator development
- [x] Technical progress report
- [ ] Hardware procurement
- [ ] Silicone actuator fabrication
- [ ] Pressure and force sensor calibration
- [ ] Physical PID controller implementation
- [ ] Machine vision integration
- [ ] Prototype assembly
- [ ] Food-handling experiments
- [ ] Safety and reliability evaluation
- [ ] Ethics-approved supervised user testing
- [ ] Conference manuscript submission
- [ ] Journal manuscript submission
- [ ] Final research report

## 16. Research Team

### Principal Investigator

**Dr. Priyam A. Parikh**  
Assistant Professor  
Product Design, School of Design  
Anant National University  
Ahmedabad, Gujarat, India

### Junior Research Fellows

- Sanatan Singh
- Shivaraj Malsane

## 17. Related Research Publications

1. Parikh et al., "Design and Development of a Low-Cost
   Vision-Based 6 DoF Assistive Feeding Robot for the Aged
   and Specially-Abled People," IETE Journal of Research,
   2024.
   https://doi.org/10.1080/03772063.2023.2173665

2. Parikh et al., "Optimising Inverse Kinematics Algorithm
   for an Indigenous Vision-Based Feeding Serial Robot
   Using Particle Swarm Optimisation and Hybrid Genetic
   Algorithm: A Comparison," International Journal of
   Advanced Mechatronic Systems, 2023.

3. Parikh et al., "Performance Evaluation of an
   Indigenously-Designed High Performance Dynamic Feeding
   Robotic Structure Using Advanced Additive Manufacturing
   Technology, Machine Learning and Robot Kinematics."
   https://doi.org/10.1007/s12008-023-01513-3

4. Chandak et al., "Electromyography Operated Soft
   Finger-Like Actuator for Prosthesis," 2024.
   https://doi.org/10.1007/s12008-024-01911-1

5. Sanadhya et al., "Advancements in Finger Prosthesis:
   A Design Using Shape Memory Alloy Actuation Mechanism,"
   Results in Engineering, 2025.
   https://doi.org/10.1016/j.rineng.2025.105050

## 18. Acknowledgement

The research team acknowledges the financial support
provided by the Knowledge Consortium of Gujarat (KCG),
Department of Education, Government of Gujarat, India,
under Research Project RFS011.

The team also acknowledges the institutional support
provided by Anant National University, Ahmedabad.

## 19. Research Disclaimer

This repository represents an ongoing academic research
project.

The current results demonstrate CAD development and numerical
simulation feasibility. Physical performance, food retention,
clinical safety and usability have not yet been validated.

The prototype must not be used for unsupervised human feeding.
Human participant testing requires appropriate safety
validation, informed consent and institutional ethics approval.

## 20. Licence and Intellectual Property

Licence and intellectual property arrangements are subject
to institutional and funding agency approval.

No open-source licence is currently asserted.

---

**Knowledge Consortium of Gujarat | RFS011**

**Product Design | School of Design | Anant National University**
