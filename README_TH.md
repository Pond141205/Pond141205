<div align="center">

[English](README.md) | **ไทย**

<img src="assets/photo.jpg" width="140" alt="Theeranon Thummachotvarasiri">

# Theeranon Thummachotvarasiri (Pond)

### นักศึกษาวิศวกรรมหุ่นยนต์ สนใจ Physical AI และ humanoid

FIBO, KMUTT · วิศวกรรมหุ่นยนต์และระบบอัตโนมัติ ปี 3 · กรุงเทพฯ

[![Email](https://img.shields.io/badge/Email-masterpond11%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:masterpond11@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-theeranon--t-0A66C2?style=flat)](https://www.linkedin.com/in/theeranon-t)

</div>

---

## เกี่ยวกับผม

ผมทำหุ่นยนต์ตั้งแต่ระดับล่างคือการคุมมอเตอร์ ไปจนถึง software ชั้นบน ทั้ง firmware บน microcontroller, sensor, simulation และ web dashboard รวมถึงเป็นหัวหน้าทีมและ mentor

**ความสนใจ:** humanoids, reinforcement learning, autonomous systems

## Tech stack

| ด้าน | เครื่องมือ | ใช้ในงาน |
|---|---|---|
| ภาษา | C | [1-DOF robot](https://github.com/Pond141205/FRA262-263_1-DOF-robot) |
|  | C++ | [SISMO](https://github.com/Pond141205/FRA261-262_SISMO), CanSat, เกมใน terminal |
|  | Python | [G1 load analysis](https://github.com/Pond141205/g1-motor-load-analysis), [SISMO](https://github.com/Pond141205/FRA261-262_SISMO), [1-DOF robot](https://github.com/Pond141205/FRA262-263_1-DOF-robot) |
|  | MATLAB, Simulink | [1-DOF robot](https://github.com/Pond141205/FRA262-263_1-DOF-robot), lab ระบบควบคุม |
| Embedded | STM32 | [1-DOF robot](https://github.com/Pond141205/FRA262-263_1-DOF-robot), lab เซนเซอร์ |
|  | ESP32 (Arduino) | [SISMO](https://github.com/Pond141205/FRA261-262_SISMO), CanSat |
|  | ESP8266 (Arduino) | ระบบดูแลรังชันโรง |
| การสื่อสาร | UART | [SISMO](https://github.com/Pond141205/FRA261-262_SISMO), [1-DOF robot](https://github.com/Pond141205/FRA262-263_1-DOF-robot) |
|  | SPI, I2C | [SISMO](https://github.com/Pond141205/FRA261-262_SISMO), ระบบดูแลรังชันโรง |
|  | CAN, Modbus RTU | [1-DOF robot](https://github.com/Pond141205/FRA262-263_1-DOF-robot) |
|  | LoRa / LoRaWAN | CanSat, ระบบดูแลรังชันโรง |
| Control | Cascade PID, Kalman filter, system identification, trajectory planning | [1-DOF robot](https://github.com/Pond141205/FRA262-263_1-DOF-robot) |
| Robotics และ simulation | MuJoCo | [G1 load analysis](https://github.com/Pond141205/g1-motor-load-analysis) |
| ฮาร์ดแวร์ | PCB design | [งาน freelance](https://fastwork.co/user/techforge_p) |
| Perception และข้อมูล 3D | Open3D, point clouds | [SISMO](https://github.com/Pond141205/FRA261-262_SISMO) |
|  | NumPy, SciPy | [SISMO](https://github.com/Pond141205/FRA261-262_SISMO), [G1 load analysis](https://github.com/Pond141205/g1-motor-load-analysis) (NumPy), [1-DOF robot](https://github.com/Pond141205/FRA262-263_1-DOF-robot) (NumPy) |
| Web และข้อมูล | Flask, SQLite, SQLAlchemy | [SISMO](https://github.com/Pond141205/FRA261-262_SISMO) |
|  | Plotly Dash | [1-DOF robot](https://github.com/Pond141205/FRA262-263_1-DOF-robot) |

<sub>งานที่ไม่มีลิงก์อยู่ใน repo แบบ private</sub>

---

## ผลงานเด่น

### [Unitree G1 joint load analysis](https://github.com/Pond141205/g1-motor-load-analysis)

humanoid ต้องใช้มอเตอร์และระบบไฟขนาดไหน? ผมจำลอง G1 แบบ 29 DoF ให้เดิน วิ่ง และกระโดดใน MuJoCo แล้วแปลงข้อมูลของแต่ละข้อต่อเป็นตัวเลขภาระ

**ผลลัพธ์:** แค่เดิน 0.5 m/s ข้อ ankle pitch ก็ใช้ torque ถึง 90% ของขีดจำกัด 50 N·m แล้ว (26 run ใน simulation)

<img src="https://raw.githubusercontent.com/Pond141205/g1-motor-load-analysis/main/docs/images/motions.gif" width="600" alt="G1 walking, running and jumping in simulation">

### [1-DOF pick-and-place robot](https://github.com/Pond141205/FRA262-263_1-DOF-robot) (งานกลุ่ม)

STM32 firmware ที่ใช้ cascade control 1 kHz และใช้ Kalman filter แทนการหาอนุพันธ์ของ encoder แบบกรองสัญญาณ ซึ่ง phase lag ทำให้เพิ่ม gain ได้จำกัด

**ผลลัพธ์:** tracking RMSE 0.33° ในการหมุน 90° (run ที่ดีที่สุดใน log)

<img src="https://raw.githubusercontent.com/Pond141205/FRA262-263_1-DOF-robot/main/docs/images/robot.jpg" width="600" alt="The robot arm and its CAD model">

### [SISMO: silo stock monitoring](https://github.com/Pond141205/FRA261-262_SISMO) (งานกลุ่ม: team manager และ software)

scanner แบบ pan-tilt ในไซโลปูน, Flask server ที่แปลง point cloud เป็นปริมาณคงเหลือ และ web dashboard วิธีคำนวณปริมาตรด้วย convex hull ทำได้ง่าย แต่ประเมินต่ำไปเมื่อกองวัสดุนูนตรงกลาง

**ผลลัพธ์:** ความแม่นยำ 96.65% ถึง 98.45% จากการทดสอบในแล็บกับไซโลจำลองขนาดเล็ก (ตามที่รายงานในสไลด์ของโปรเจกต์)

<img src="https://raw.githubusercontent.com/Pond141205/FRA261-262_SISMO/main/docs/images/point-clouds.jpg" width="600" alt="Point clouds of three surface shapes">

---

## งาน freelance

**[TechForge Prototype บน Fastwork](https://fastwork.co/user/techforge_p)** ร้าน freelance ของผมเอง ทำคนเดียวทั้งหมด รับออกแบบวงจรและผลิตแผ่น PCB, IoT / embedded และ 3D print สำหรับนักศึกษา มีงาน PCB 8 ออเดอร์ คะแนน 4.9 จาก 5 รีวิว (ข้อมูล ณ มกราคม 2027)

## ภาวะผู้นำและการแข่งขัน

- **CanSat-Rocket Thailand (UNISEC Thailand):** หัวหน้าทีมและนักพัฒนาหลัก ปี 2023–2024 (firmware ESP32/LoRa และ ground station) ได้รางวัล National Aerodynamic Award 2023 และ Honorable Mention 2024
- **Technical mentor** ให้ทีมรอบชิงระดับประเทศของ CanSat-Rocket Thailand ปี 2025–2026

## ผลงานอื่น

- **ระบบดูแลรังชันโรง:** ทำความเย็นด้วย Peltier ควบคุมด้วย ESP8266 ส่งข้อมูลผ่าน LoRaWAN ขึ้น web dashboard
- **เครื่องยิงลูกสควอช:** ควบคุมมอเตอร์ด้วยวงจร logic ล้วน (NOR, AND, SR latch, 555) ไม่ใช้ microcontroller
