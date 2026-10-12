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

- **One click from a bare board to a saved map.** The cockpit detects the MCU, flashes prebuilt micro-ROS
  firmware, writes the robot's settings into the board's 4 KB `env` partition, starts `micro_ros_agent`,
  checks every topic's rate, brings up SLAM Toolbox and Nav2, maps the room, saves the map and finishes
  with an eight-manoeuvre drive test, all from a browser. See [[The One-Click Pipeline|The-One-Click-Pipeline]].
- **Runs before you wire anything.** A bare $5 board, or no board at all (the Sim MCU), runs the real firmware
  with simulated motors, IMU and LiDAR, including DC-motor physics and battery sag, so the whole navigation
  stack is qualified before you solder. See [[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module]].
- **No compiler needed.** Releases ship flashable firmware for every supported board and Docker images for
  ROS 2 **Jazzy** and **Lyrical**, amd64 and arm64.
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
| Install it | [[Installation & Docker\|Installation-and-Docker]] |
| Get from a fresh install to a saved map, step by step | [[Web UI Guide\|Web-UI-Guide#quick-start-web-ui-walkthrough-beginners]] |
| Use a commercial board or kit | [[Reference Designs\|Reference-Designs]] |
| Build my own robot, step by step | [[Building a Real Robot\|Building-a-Real-Robot]] |
| Test my sensors and motors | **Hardware Tests** (tab 6) → **Enter tool**; how it works: [[The tool\|Building-a-Real-Robot#the-tool-test-sensors-and-motors]] |
| Check my robot's speeds against its LiDAR | [[Check the speeds against the LiDAR\|Building-a-Real-Robot#check-the-speeds-against-the-lidar]] |
| Wire my own robot | [[Pin Matrix & Wiring\|Pin-Matrix-and-Wiring]] |
| Fix an error | [[Troubleshooting\|Troubleshooting]] (search for the exact message) |

Every page is also in the sidebar.

## Supported microcontrollers

| Microcontroller | Architecture | Release image | micro-ROS link | Reference designs |
|---|---|---|---|---|
| **Raspberry Pi Pico 2 / Pico 2 W** | RP2350 (Cortex-M33) | `pico2-<distro>` | USB serial (the radio stays off: Wi-Fi is the ESP32's transport) | [Pico 2 Mecanum](Reference-Design-Pico-2-Mecanum) |
| **Raspberry Pi Pico / Pico W** | RP2040 (Cortex-M0+) | `pico-<distro>` | USB serial (the radio stays off: Wi-Fi is the ESP32's transport) | [Pimoroni Motor 2040](Reference-Design-Pimoroni-Motor-2040), [Cytron Maker Pi RP2040](Reference-Design-Cytron-Maker-Pi-RP2040) |
| **ESP32** | ESP32 (Xtensa LX6) | `esp32-<distro>` | USB serial (bridge chip) or Wi-Fi | [Waveshare General Driver](Reference-Design-Waveshare-General-Driver), [Maker's Pet Mini](Reference-Design-Makers-Pet-Mini), [NULLLAB Maker-ESP32](Reference-Design-NULLLAB-Maker-ESP32), [Maker-ESP32 PRO](Reference-Design-NULLLAB-Maker-ESP32-PRO), [ESP32-UNO](Reference-Design-NULLLAB-ESP32-UNO) |
| **ESP32-S3** | ESP32-S3 (Xtensa LX7) | `esp32s3-<distro>` | Native USB (default) or a UART bridge, or Wi-Fi | [Yahboom YB-EET01](Reference-Design-Yahboom-YB-EET01) |
| **Arduino UNO Q** (experimental) | STM32U585 (Cortex-M33), on Zephyr; the board's QRB2210 is the robot computer | `unoq-jazzy` / `unoq-lyrical` (Zephyr), flashed over SWD from the board | The board's internal UART (`/dev/ttyHS1`), 4 Mbaud | [Arduino UNO Q](Reference-Design-Arduino-UNO-Q) |
| **Sim MCU** | none: the firmware runs on the robot computer | built into the image | micro-ROS over UDP | — |

`<distro>` is `jazzy` or `lyrical`. Any of these boards also runs as a
[[bare module|Simulation-Mode-and-the-Bare-Module]] with nothing wired. Per-MCU pin rules are in
[[Pin Matrix & Wiring|Pin-Matrix-and-Wiring#per-mcu-validation]].
