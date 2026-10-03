# Linorobot2 Cockpit

<p align="center">
  <img src="images/cockpit_logo.png" width="128" alt="Linorobot2 Cockpit Logo" />
</p>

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

---

## 📚 Topic Directory & Documentation Map

> [!TIP]
> **Finding What You Need Quickly:**
> - **Hit an error?** Open [[Troubleshooting & Error Index|Troubleshooting]] and press <kbd>Ctrl</kbd> + <kbd>F</kbd> to search your exact error message.
> - **Wiring hardware?** See [[Pin Matrix & Wiring Tables|Pin-Matrix-and-Wiring]] for board-specific pinouts and validation rules.
> - **Developer CLI or physics math?** Visit the comprehensive [[Technical Details & Developer Guide|Technical-Details]].
> - The **Sidebar** on the right is accessible across every wiki page for one-click navigation.

### 🚀 1. Getting Started & Web UI
| What you want to do | Guide |
|---|---|
| Install the cockpit and launch the Docker container | [[Installation & Docker\|Installation-and-Docker]] |
| 5-minute beginner walkthrough (first run to saved map) | [[Quick Start Web UI Walkthrough\|Web-UI-Guide#quick-start-web-ui-walkthrough-beginners]] |
| Complete Web UI guide: Dashboard, Teleop, Map Viewer, Config Studio | [[Web UI Complete Guide\|Web-UI-Guide]] |
| Full interface breakdown, 11 workflow tabs, and header/dock controls | [[Web UI Layout & Architecture\|Web-UI-Layout]] |
| Run the entire navigation pipeline with zero wiring (bare board or Sim MCU) | [[Built-In Simulator & Simulation Mode\|Built-in-Simulator]] |

### ⚙️ 2. Operations & Navigation Stack
| What you want to do | Guide |
|---|---|
| Learn the 6-stage automated bringup pipeline & CLI options | [[The One-Click Pipeline\|The-One-Click-Pipeline]] |
| Configure LiDARs, scan filters, masking robot bodies, and depth cameras | [[Sensors, LiDAR & Maps\|Sensors-and-Maps]] |
| Navigate on an existing map or run autonomous frontier exploration | [[Autonomous Exploration & Saved Maps\|Sensors-and-Maps#navigating-on-a-saved-map]] |

### 🔌 3. Hardware, Wiring & Motor Schemes
| What you want to do | Guide |
|---|---|
| Assign GPIOs, validate against MCU restrictions, and view wiring tables | [[Pin Matrix & Wiring Tables\|Pin-Matrix-and-Wiring]] |
| Reference builds: Yahboom ESP32-S3, Waveshare GenDrv, and Pico 2 Mecanum | [[Reference Designs\|Reference-Designs]] |
| Motor driver schemes (AT8236/BTS7960 2-PWM vs L298N/TB6612 3-pin) | [[Motor Driver Schemes\|Pin-Matrix-and-Wiring#motor-driver-schemes]] |

### 🎯 4. Calibration & Sensor Fusion
| What you want to do | Guide |
|---|---|
| Calibrate magnetometer hard-iron offsets to stop heading drift | [[Heading & Magnetometer Calibration\|Heading-and-Magnetometer-Calibration]] |
| Linearize ESP32 battery ADC voltage readings via hardware DAC sweep | [[ADC Calibration (ESP32)\|ADC-Calibration-ESP32]] |

### 🌐 5. Architecture, Fleets & Diagnostics
| What you want to do | Guide |
|---|---|
| Understand zero-compile 4 KB flash env partitions and prebuilt images | [[The Env Partition & Prebuilt Firmware\|The-Env-Partition-and-Prebuilt-Images]] |
| Run multiple robots on a single Wi-Fi / DDS network without collisions | [[Multi-Robot Namespacing\|Multi-Robot-Namespacing]] |
| Instant error lookup & diagnosis (searchable catalog of symptoms) | [[Troubleshooting & Error Index\|Troubleshooting]] |
| Full system architecture, container UID/GID, physics math & CLI guide | [[Technical Details & Developer Guide\|Technical-Details]] |

---

## Supported Microcontrollers

| Microcontroller | Architecture | Recommended For | Notes |
|---|---|---|---|
| **Raspberry Pi Pico 2 / Pico 2 W** | RP2350 (ARM Cortex-M33) | New robot builds | High performance dual-core, hardware floating point |
| **Raspberry Pi Pico / Pico W** | RP2040 (ARM Cortex-M0+) | Budget builds | Solid dual-core micro-ROS controller |
| **SparkFun XRP Controller** | RP2350B (ARM Cortex-M33) | The SparkFun XRP robot kit | 48 GPIOs, on-board DRV8411A drivers and LSM6DSOX IMU |
| **ESP32 DevKit** | ESP32 (Xtensa Dual-Core) | Wi-Fi / Serial robots | Built-in Wi-Fi micro-ROS transport; battery ADC linearizable |
| **ESP32-S3** | ESP32-S3 (Xtensa Dual-Core) | High speed USB CDC | Native USB-JTAG CDC |

---

## Reference Designs

Shipped pre-tuned configurations for integrated motor driver boards and reference platforms:
- **Yahboom ESP32-S3 (YB-EET01 V2.0)**: Onboard ICM-42670-P IMU, AT8236 dual-PWM motor drivers, battery divider.
- **Waveshare General Driver Board**: ESP32 base, 1.5 Mbaud CP2102N serial bridge, dual TB6612 drivers, and LD19 header.
- **Raspberry Pi Pico 2 Mecanum**: RP2350 4WD omnidirectional base with AT8236 dual H-bridges, ICM-20948 9-DOF IMU, and sonar safety stop.
- **SparkFun XRP Robot Kit**: XRP Controller (RP2350B) on the kit's 2WD chassis, DRV8411A drivers, LSM6DSOX IMU, sonar, and the kit's own wheel and motor numbers.
- **Maker's Pet Mini Robot Kit**: ESP32 on the BDC-30P motor board, 120 mm 2WD base with N20 encoder gearmotors, LDROBOT LD14P LiDAR, and the kit's own wheel and motor numbers.

*Full details, bill of materials, and wiring pinouts: see [[Reference Designs|Reference-Designs]].*

---

## Virtual Simulation (Built-In Simulator)

- **Sim MCU (Zero-Hardware Simulation)**: Pure-software virtual microcontroller running on the host computer for testing the full estimation, SLAM, and Nav2 pipeline with zero hardware.
- **Embedded Sim Mode**: Runs on real hardware modules (e.g. bare Pico 2 W) with synthetic wheel ticks (`USE_SIM_WHEEL`), simulated 6-DOF IMU quaternion telemetry (`USE_SIM_IMU`), and simulated planar LiDAR scans (`USE_SIM_LD19`).

*Full architecture and configuration: see [[Built-In Simulator & Simulation Mode|Built-in-Simulator]].*

Both **ROS 2 Jazzy** and **ROS 2 Lyrical** distributions are fully supported.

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
