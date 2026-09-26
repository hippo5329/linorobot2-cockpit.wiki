# Linorobot2 Cockpit

> **From a bare microcontroller to SLAM, Nav2 and a saved map — in one click, from a browser.**

Linorobot2 Cockpit is a complete robotics software suite combining a web supervisor, prebuilt micro-ROS firmware, and a full ROS 2 navigation stack for [linorobot2](https://github.com/linorobot/linorobot2)-style mobile robots. It runs on your **robot computer** (Raspberry Pi 5, Jetson, or any Linux PC) and is controlled from any browser on your local network.

```mermaid
flowchart LR
    Plug["Plug board in<br/>(or none for Sim MCU)"]
    Up["docker compose up -d<br/>open ?token= link"]
    OneClick["Click Start 1-Click<br/>(auto-detects board)"]
    Result["Live ROS 2 topics<br/>→ SLAM → Nav2 → saved map"]
    Plug ==> Up ==> OneClick ==> Result
    classDef s fill:#0b3b8c,stroke:#7db8ff,stroke-width:3px,color:#ffffff,font-weight:bold;
    class Plug,Up,OneClick,Result s;
```

---

## Why Linorobot2 Cockpit?

- **First 1-Click End-to-End Workflow.** Takes a mobile robot from bare hardware to a saved SLAM map in one click. It automatically detects MCU silicon, flashes prebuilt micro-ROS firmware, writes configuration into a 4 KB flash runtime `env` partition, boots `micro_ros_agent`, validates topic rates, executes an 8-manoeuvre drive qualification suite, brings up SLAM Toolbox and Nav2, and saves the resulting map—completely from a browser without terminal commands or RViz setup.
- **First Realistic Built-In Firmware Physics Simulator.** Traditional robotics requires heavy 3D simulators (Gazebo, Isaac Sim) on dedicated desktop workstations. Cockpit embeds true electro-mechanical DC motor physics (torque-speed curves, gearbox efficiency, gear drag, battery voltage sag with lag, driver resistance, stall current limits, robot mass) and sensor models (calibrated noise, magnetometer hard-iron offset, ultrasonic safety cone, virtual room LiDAR raycasting) directly into the microcontroller firmware (and built-in Sim MCU). A bare $5 development board runs real micro-ROS and qualifies the entire navigation stack before you solder a single wire.
- **Zero-wiring first run.** A bare microcontroller with nothing soldered to it publishes simulated odometry, IMU, and a virtual room's LiDAR scan so the whole navigation pipeline runs before you build physical hardware. See [[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module]].
- **No compiler needed.** Releases provide flashable firmware for every supported board and prebuilt Docker images for the ROS 2 stack (Jazzy and Lyrical).
- **One config file per robot.** All parameters (pins, kinematics, sensor options, Nav2 limits) live in a single YAML file in `~/linorobot2-config/`, kept in your own git repository.
- **Hardware-safe.** The cockpit checks board identity before flashing and refuses to flash mismatched silicon. Hardware emergency stops are enforced natively by firmware below ROS.
- **No RViz required.** View live scans, 2D SLAM maps, robot pose, and send navigation goals directly in the web browser.

---

## User Guides & Documentation

| If you want to… | Guide |
|---|---|
| Install the cockpit and open the web UI | [[Installation & Docker\|Installation-and-Docker]] |
| Understand how the 1-Click pipeline works | [[The One-Click Pipeline\|The-One-Click-Pipeline]] |
| Follow the beginner 5-minute Web UI walkthrough | [[Web UI Guide (Quick Start Walkthrough)\|Web-UI-Guide#quick-start-web-ui-walkthrough-beginners]] |
| Learn the Web UI tab by tab (Dashboard, Config Studio, Map Viewer, Teleop) | [[Web UI Guide\|Web-UI-Guide]] |
| Test the full stack without any physical wiring | [[Simulation Mode & the Bare Module\|Simulation-Mode-and-the-Bare-Module]] |
| Wire your real motors, encoders, and sensors safely | [[Pin Matrix & Wiring\|Pin-Matrix-and-Wiring]] |
| Calibrate an on-board magnetometer to stop heading drift | [[Heading & Magnetometer Calibration\|Heading-and-Magnetometer-Calibration]] |
| Calibrate an ESP32 battery voltage ADC | [[ADC Calibration (ESP32)\|ADC-Calibration-ESP32]] |
| Run multiple robots on the same Wi-Fi / DDS network | [[Multi-Robot Namespacing\|Multi-Robot-Namespacing]] |
| Understand how configuration reaches the board without compiling | [[The Env Partition & Prebuilt Images\|The-Env-Partition-and-Prebuilt-Images]] |
| Troubleshoot common errors, connection drops, or port issues | [[Troubleshooting\|Troubleshooting]] |

---

## Supported Boards

| Board | MCU Chip | Recommended For | Notes |
|---|---|---|---|
| **Raspberry Pi Pico 2 / Pico 2 W** | RP2350 | New robot builds | High performance dual-core, hardware floating point |
| **Raspberry Pi Pico / Pico W** | RP2040 | Budget builds | Solid dual-core micro-ROS controller |
| **ESP32 DevKit** | ESP32 | Wi-Fi / Serial robots | Built-in Wi-Fi micro-ROS transport; battery ADC linearizable |
| **ESP32-S3** | ESP32-S3 | High speed USB CDC | Native USB-JTAG CDC |
| **Waveshare General Driver** | ESP32 | Commercial chassis | Integrated motor drivers, 1.5 Mbaud serial bridge |
| **Yahboom ESP32-S3 (YB-EET01)** | ESP32-S3 | Integrated chassis | Dual-core S3 controller with motor drivers & Wi-Fi |
| **Sim MCU** | Host Computer | Testing without boards | Native host firmware micro-ROS UDP client |

Both **ROS 2 Jazzy** and **ROS 2 Lyrical** distributions are supported.

---

## Security & Access Tokens

Because the cockpit has full access to flash hardware and drive physical motors, it requires an **access token** upon first launch.
When starting the container, check the log output (`docker compose logs | grep token`) for your unique URL:

```text
http://<robot-computer>:8000/?token=YOUR_TOKEN_HERE
```

Opening that URL once saves the authentication token in your browser's local storage; subsequent visits can simply open `http://<robot-computer>:8000`.

---

## Advanced CLI & Developer Resources

> [!TIP]
> Are you developing robot configurations, automating pipelines via bash scripts, compiling custom firmware, or looking into ROS 2 navigation lifecycle details?
>
> Please visit the comprehensive [[Technical Details & Developer Guide|Technical-Details]].
