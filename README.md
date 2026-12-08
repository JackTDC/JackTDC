<div align="center">

# Arpit Pramod Pawar

### Robotics & Embodied AI Researcher · Control, Imitation Learning & Field Autonomy

**Robotics & AI Research Intern @ DRDO R&DE(E)** · **B.Tech. CS (AI & ML) '27 @ FCRIT (CGPA 9.57 / 10.0, 91.16th Percentile)**  
**General Secretary & Former Team Leader, Agnel Robotics Club (DD-Robocon AIR 13 & 14)**

[![Portfolio](https://img.shields.io/badge/Interactive_Robotics_Portfolio-0F172A?style=for-the-badge&logo=githubpages&logoColor=38BDF8)](https://jacktdc.github.io/Robotics-Portfolio/)
[![Resume](https://img.shields.io/badge/Curriculum_Vitae_(PDF)-1E293B?style=for-the-badge&logo=readthedocs&logoColor=F8FAFC)](https://jacktdc.github.io/Robotics-Portfolio/assets/docs/Arpit_Pawar_Resume.pdf)
[![Email](https://img.shields.io/badge/arpit.pawar0930%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:arpit.pawar0930@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arpit-pawar-295384272)

</div>

---

## Research Focus

I build end-to-end physical robotic systems where **sensor calibration, online system identification, and human-to-robot imitation learning** meet real hardware constraints:

- **Egocentric Humanoid Imitation & Kinematic Retargeting** — Synchronized RGB-D demonstration capture, temporal action segmentation (`MS-TCN++`), and quadratic-programming inverse kinematics (`MuJoCo` + `Mink`) on humanoid upper bodies.
- **Zero-Retraining Adaptive Control & System Identification** — Real-time anomaly detection (`e_v = v_actual - v_predicted`), safe bounded probing, and Recursive Least Squares (RLS) parameter estimation under unmodeled surface dynamics.
- **Confined-Space & Multi-Agent Field Robotics** — On-edge perception (`Hailo-8L YOLOv8`), `2 cm` Bayesian occupancy mapping, compliant locomotion, and trust-aware multi-UAV routing simulation.

---

## Current Roles & Research Work

### Robotics & AI Research Intern — DRDO R&DE(E), Pune *(Jul 2026 – Present)*
- **Egocentric Manipulation Dataset & Pipeline Debugging:** Diagnosed and resolved a silent `RGB8`/`BGR` frame encoding mismatch between OpenCV and ROS 2 (`0% -> >94%` tracking recovery), curating **61** synchronized RGB-D demonstrations with **94.1%** hand-tracking validity and **96.3%** depth validity.
- **Temporal Action Segmentation:** Trained `MS-TCN++` phase segmentation models achieving **87.8%** frame-wise accuracy and **83.4** Edit score on fine-grained bimanual object manipulation.
- **Unitree G1 Upper-Body Retargeting (`MuJoCo` + `Mink` QP):** Achieved **6.4 ± 1.8 mm** Cartesian tracking RMSE at **142 Hz**, **99.8%** solver convergence, and **0** self-collision or joint-limit violations across **25** held-out trajectories.
- *Confidentiality Notice: Due to defense security restrictions, physical robot hardware footage and institutional source code at DRDO cannot be shared publicly. Simulation demos and architecture details are presented on my portfolio.*

### General Secretary & Former Team Leader — Agnel Robotics Club *(DD-Robocon)*
- Led multidisciplinary sub-teams to **All India Rank 14** at **DD-Robocon 2026** (IIT Delhi; Stage 1: `88/100`, Stage 2: `75/100`) and **All India Rank 13** at **DD-Robocon 2025**.
- Architected an **Online Dynamics Adaptation** controller enabling autonomous marble-to-wooden-floor competition transfer without manual PID retuning or policy retraining.

### Publications & Manuscripts
- **Co-Author & Simulator Developer** — *"Detector-to-Delivery Evaluation of Trust-Aware Routing..."* (*Journal of Defense Electronics & Technology*, Under Review). Built the Python multi-drone routing simulator and experimental ablation suite.
- **First Author (In Preparation)** — Egocentric human-to-humanoid imitation and real-time differential-IK retargeting research manuscript (*DRDO R&DE(E)*).

---

## Selected Hardware & Simulation Benchmarks

| System | Core Stack | Verified Quantitative Result |
| :--- | :--- | :--- |
| **Unitree G1 Upper-Body Retargeting** | `MuJoCo`, `Mink` QP IK, `MediaPipe`, `ROS 2` | **6.4 ± 1.8 mm** RMSE @ **142 Hz**, **99.8%** convergence (`0` violations / 25 runs) |
| **Egocentric RGB-D & MS-TCN++** | `ROS 2`, `OpenCV CUDA`, RealSense, `PyTorch` | **61** demos (**94.1%** tracking, **96.3%** depth), **87.8%** acc / **83.4** Edit |
| **Robocon 2026 Adaptive Controller** | `RLS` System ID, IMU + Encoders, Adaptive PID | Zero-retraining marble -> wooden floor transfer via bounded probing |
| **Crazyflie 2.1+ Thrust & Power ID** | Optical Tachometer, `INA238`, `SVD` Regression | Bench `R² = 0.9959` (`1238 -> 508 RPM`), flight `R² = 0.8526` (`545` flights) |
| **Autonomous Air-Duct Inspection Bot** | `3.6°` Lead Screw, `RPLIDAR`, `Hailo-8L YOLOv8` | `2 cm` Bayesian grid (`42` scans), **93%** defect accuracy (`195` test samples) |
| **Dual-Arm Pipe Inspection Rover** | Torque-Current Sensing, `ROS`, `Gazebo` | **32%** wall-contact slippage reduction across straight, elbow & T-junctions |

---

## Technical Stack

- **Primary (Daily Research & Production Systems):** `Python (asyncio)` · `C++` · `PyTorch` · `OpenCV (CUDA)` · `ROS 2` · `MuJoCo / Mink QP` · `ESP32` · `SolidWorks` · `Linux (Ubuntu / RPi OS)`
- **Secondary (Deployment & Simulation):** `Scikit-learn` · `TensorFlow / TFLite` · `Gazebo` · `ROS` · `YOLOv8 (Hailo-8L)` · `RPLIDAR SLAM` · `EKF / AMCL / A* / DWA`
- **Prototyping & Hardware:** `STM32` · `Arduino` · `MATLAB` · `Docker` · `Fusion 360` · `RTSP / WebSockets`

---

<div align="center">

### Explore Videos, CAD, Control Architectures & Technical Reports  
**[jacktdc.github.io/Robotics-Portfolio](https://jacktdc.github.io/Robotics-Portfolio/)**

</div>