<div align="center">

**English** | [ไทย](README_TH.md)

<img src="assets/photo.jpg" width="140" alt="Theeranon Thummachotvarasiri">

# Theeranon Thummachotvarasiri (Pond)

### Robotics student focusing on Physical AI and humanoids

FIBO, KMUTT · Robotics and Automation Engineering, 3rd year · Bangkok

[![Email](https://img.shields.io/badge/Email-masterpond11%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:masterpond11@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-theeranon--t-0A66C2?style=flat)](https://www.linkedin.com/in/theeranon-t)

</div>

---

## About

I build robots from low-level motor control to the software on top: microcontroller firmware, sensors, simulation and web dashboards. I also lead teams and mentor.

**Interests:** humanoids, reinforcement learning, autonomous systems

## Tech stack

| Area | Tools |
|---|---|
| Languages | C, C++, Python, MATLAB |
| Embedded | STM32, ESP32, ESP8266, Arduino |
| Communication | UART, SPI, I2C, CAN, Modbus RTU, LoRa / LoRaWAN, Wi-Fi |
| Control | Cascade PID, Kalman filter, system identification, trajectory planning, Simulink |
| Robotics and simulation | ROS 2, MoveIt 2, Gazebo, MuJoCo |
| Perception and 3D data | OpenCV, Open3D, point clouds, NumPy, SciPy |
| Web and data | Flask, FastAPI, SQLite, SQLAlchemy, Plotly Dash |

---

## Selected work

### [Unitree G1 joint load analysis](https://github.com/Pond141205/g1-motor-load-analysis)

What motors and power system does a humanoid need? I simulated a 29-DoF G1 walking, running and jumping in MuJoCo and turned the joint data into load figures.

**Result:** ankle pitch already reaches 90% of its 50 N·m limit at a 0.5 m/s walk (26 runs, simulation).

<img src="https://raw.githubusercontent.com/Pond141205/g1-motor-load-analysis/main/docs/images/motions.gif" width="600" alt="G1 walking, running and jumping in simulation">

### [1-DOF pick-and-place robot](https://github.com/Pond141205/FRA262-263_1-DOF-robot) (team project)

STM32 firmware with 1 kHz cascade control. A Kalman filter replaces the filtered encoder derivative, whose phase lag limited the gains.

**Result:** 0.33° tracking RMSE on a 90° move in the best logged run.

<img src="https://raw.githubusercontent.com/Pond141205/FRA262-263_1-DOF-robot/main/docs/images/robot.jpg" width="600" alt="The robot arm and its CAD model">

### [SISMO: silo stock monitoring](https://github.com/Pond141205/FRA261-262_SISMO) (team project: team manager, software)

A pan-tilt scanner inside a cement silo, a Flask server that turns the point cloud into a stock estimate, and a web dashboard. The convex-hull volume method is simple, but it underestimates piles that rise in the middle.

**Result:** 96.65% to 98.45% accuracy in lab tests on a small model silo, as reported in our project presentation.

<img src="https://raw.githubusercontent.com/Pond141205/FRA261-262_SISMO/main/docs/images/point-clouds.jpg" width="600" alt="Point clouds of three surface shapes">

---

## Leadership and competitions

- **CanSat-Rocket Thailand (UNISEC Thailand):** team leader and core developer, 2023 to 2024 (ESP32 and LoRa firmware and ground station). National Aerodynamic Award 2023, Honorable Mention 2024.
- **Technical mentor** for CanSat-Rocket Thailand national finalists, 2025 to 2026.

## Also built

- **Stingless bee hive monitor:** Peltier cooling with ESP8266, data over LoRaWAN to a web dashboard.
- **Squash ball hitting machine:** motor control in pure logic circuits (NOR, AND, SR latch, 555), with no microcontroller.
