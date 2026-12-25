# Linorobot2 Cockpit

<p align="center">
  <img src="images/cockpit_logo.png" width="128" alt="Linorobot2 Cockpit Logo" />
</p>

> **From a bare microcontroller to SLAM, Nav2 and a saved map — in one click, from a browser.**

Linorobot2 Cockpit is a complete robotics software suite combining a web supervisor, prebuilt native Micro-XRCE-DDS firmware (`lino_xrce`), and a full ROS 2 navigation stack for [linorobot2](https://github.com/linorobot/linorobot2)-style mobile robots. It runs on your **robot computer** (Raspberry Pi 5, Jetson, or any Linux PC) and is controlled from any browser on your local network.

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

- **Native Micro-XRCE-DDS (no micro-ROS dependency).** Replaces `micro_ros_platformio` / `rclc` and
  `micro_ros_agent` with a lightweight native XRCE-DDS client (`lino_xrce`) and standalone `MicroXRCEAgent`.
  One distro-independent firmware binary per board serves ROS 2 **Jazzy**, **Lyrical**, and **Rolling**
  without reflashing, saves **22–45% static RAM** (~30–42 KB) and **6–35% Flash** (~76–99 KB), and
  sustains **50 Hz** default / **83–199 Hz** uncapped `odom + imu` telemetry (**550–836 Hz** simple topics).
  See [[Native XRCE-DDS|Native-XRCE-DDS]].
- **One click from a bare board to a saved map.** The cockpit detects the MCU, flashes prebuilt Micro-XRCE-DDS
  firmware, writes the robot's settings into the board's 4 KB [`env` partition](#words-youll-see), starts `micro_xrce_agent` (MicroXRCEAgent),
  checks every topic's rate, brings up SLAM Toolbox and Nav2, maps the room, runs an eight-manoeuvre drive
  test and saves the map, all from a browser. See [[The One-Click Pipeline|The-One-Click-Pipeline]].
- **Runs before you wire anything.** A bare $5 board, or no board at all (the [Sim MCU](#words-youll-see)), runs the real firmware
  with simulated motors, IMU and LiDAR, including DC-motor physics and battery sag, so the whole navigation
  stack is qualified before you solder. See [[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module]].
- **No compiler needed.** Releases ship flashable firmware for every supported board and Docker images for
  ROS 2 **Jazzy**, **Lyrical** and **Rolling**, amd64 and arm64. One distro-independent firmware binary per board serves all three with zero reflashing and zero `env` changes.
- **Wi-Fi robots leave the cable.** An ESP32 or ESP32-S3 on Wi-Fi is flashed over USB once; after that the
  cockpit finds it by name and writes its firmware and settings over the air, and its test tools report
  back over Wi-Fi. See [[A Wi-Fi robot leaves the cable|Building-a-Real-Robot#a-wi-fi-robot-leaves-the-cable]].
- **One config file per robot.** Pins, kinematics, sensors and Nav2 limits live in one YAML file in
  `~/linorobot2-config/`, kept in your own git repository.
- **Hardware-safe.** The cockpit checks the board's identity before flashing and refuses mismatched silicon;
  the diagnostic tools refuse to run against simulated hardware.
- **No RViz required.** Live scan, map, robot pose and navigation goals in the browser.

## Start here

| I want to… | Read |
|---|---|
| Install it | [Installation & Docker](Installation-and-Docker) |
| Get from a fresh install to a saved map, step by step | [Web UI Guide](Web-UI-Guide#quick-start-web-ui-walkthrough-beginners) |
| Use a commercial board or kit | [Reference Designs](Reference-Designs) |
| Build my own robot, step by step | [Building a Real Robot](Building-a-Real-Robot) |
| Test my sensors and motors | **Hardware Tests** (tab 6) → **Enter tool**; how it works: [The tool](Building-a-Real-Robot#the-tool-test-sensors-and-motors) |
| Check my robot's speeds against its LiDAR | [Check the speeds against the LiDAR](Building-a-Real-Robot#check-the-speeds-against-the-lidar) |
| Wire my own robot | [Pin Matrix & Wiring](Pin-Matrix-and-Wiring) |
| Fix an error | [Troubleshooting](Troubleshooting) (search for the exact message) |

Every page is also in the sidebar. New to ROS 2 robots? The words the pages use are explained
[below](#words-youll-see).

## Words you'll see

> | Word | What it is |
> |---|---|
> | **Micro-XRCE-DDS** | ROS 2 for microcontrollers: the firmware on the board (`lino_xrce`, built directly on Micro-XRCE-DDS-Client + Micro-CDR) publishes and subscribes to ROS 2 topics |
> | **agent** | `micro_xrce_agent` (the `MicroXRCEAgent` binary), the program on the robot computer that carries the board's Micro-XRCE-DDS messages onto the ROS 2 network (over USB serial or Wi-Fi) |
> | **env partition** | a 4 KB block of the board's flash holding the robot's settings (pins, kinematics, Wi-Fi), written without reflashing the firmware: [The env partition](The-Env-Partition-and-Prebuilt-Images#the-env-partition) |
> | **SLAM** | building a map while finding the robot on it (SLAM Toolbox) |
> | **Nav2** | the ROS 2 navigation stack: plans a path to a goal and drives the robot along it |
> | **AMCL** | locating the robot on a map saved earlier, instead of SLAM: [Navigating on a saved map](Sensors-and-Maps#navigating-on-a-saved-map) |
> | **EKF** | the filter that fuses wheel odometry and the IMU into the robot's pose (`/odom`) |
> | **TF** | ROS 2's tree of coordinate frames (`map` → `odom` → `base_link` → `laser`) that says where each part is |
> | **the tool** | a command shell inside the firmware for testing sensors and motors: [The tool](Building-a-Real-Robot#the-tool-test-sensors-and-motors) |
> | **`test_acc`** | the tool's drivetrain test: every wheel at up to full power, on the floor, to measure speed and acceleration: [Find the real limits](Building-a-Real-Robot#find-the-real-limits-acc) |
> | **Sim MCU** | the firmware running on the robot computer itself, with nothing plugged in: [The Sim MCU](Simulation-Mode-and-the-Bare-Module#the-whole-stack-with-no-board-at-all-the-sim-mcu) |
> | **bring-up** | the checked, step-by-step test of a real robot's parts before it may drive itself: [The bring-up checklist](Building-a-Real-Robot#the-bring-up-checklist) |

## Supported microcontrollers

| Microcontroller | Architecture | Release firmware | Micro-XRCE-DDS link | Reference designs |
|---|---|---|---|---|
| **Raspberry Pi Pico 2** | RP2350 (Cortex-M33) | `pico2` | USB serial | [Pico 2 Mecanum](Reference-Design-Pico-2-Mecanum) |
| **Raspberry Pi Pico 2 W** | RP2350 (Cortex-M33) + CYW43 | `pico2w` | USB serial; its Wi-Fi carries syslog and OTA, not the transport (`udp4` is ESP32-only) | [SparkFun XRP](Reference-Design-SparkFun-XRP) (runs this firmware), [Pico 2 Mecanum](Reference-Design-Pico-2-Mecanum) with Base Controller `pico2w` |
| **Raspberry Pi Pico** | RP2040 (Cortex-M0+) | `pico` | USB serial | [Pimoroni Motor 2040](Reference-Design-Pimoroni-Motor-2040), [Cytron Maker Pi RP2040](Reference-Design-Cytron-Maker-Pi-RP2040) |
| **Raspberry Pi Pico W** | RP2040 (Cortex-M0+) + CYW43 | `picow` | USB serial; its Wi-Fi carries syslog and OTA, not the transport | — |
| **ESP32** | ESP32 (Xtensa LX6) | `esp32` | USB serial (bridge chip) or Wi-Fi | [Waveshare General Driver](Reference-Design-Waveshare-General-Driver), [Maker's Pet Mini](Reference-Design-Makers-Pet-Mini), [NULLLAB Maker-ESP32 PRO](Reference-Design-NULLLAB-Maker-ESP32-PRO) |
| **ESP32-S3** | ESP32-S3 (Xtensa LX7) | `esp32s3` | Native USB (default) or a UART bridge, or Wi-Fi | [Yahboom YB-EET01](Reference-Design-Yahboom-YB-EET01), [GOOUUU ESP32-S3-CAM](Reference-Design-GOOUUU-ESP32-S3-CAM) |
| **Arduino UNO Q** | STM32U585 (Cortex-M33), on Zephyr; the board's QRB2210 is the robot computer | `unoq` (single Zephyr binary), flashed over SWD from the board | The board's internal UART (`/dev/ttyHS1`), 4 Mbaud | [Arduino UNO Q](Reference-Design-Arduino-UNO-Q) |
| **Sim MCU** | none: the firmware runs on the robot computer | built into the Docker image (single native binary) | Micro-XRCE-DDS over UDP | — |

Each release firmware is distro-independent: the same binary serves `jazzy`, `lyrical` and `rolling`
over `geometry_msgs/msg/TwistStamped` on `/cmd_vel` (with a host-side `twist_to_stamped` bridge on
`/cmd_vel_unstamped` for legacy unstamped publishers), with no reflash and no `env` change when
switching distros. A Rolling stack builds its missing SLAM and Nav2 packages from source:
[[Installation & Docker|Installation-and-Docker#building-a-ros-2-rolling-image-missing-apt-packages-built-from-source]].
Any of these boards also runs as a
[[bare module|Simulation-Mode-and-the-Bare-Module]] with nothing wired. Per-MCU pin rules are in
[[Pin Matrix & Wiring|Pin-Matrix-and-Wiring#per-mcu-validation]].
