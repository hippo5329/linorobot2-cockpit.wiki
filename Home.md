# Linorobot2 Cockpit

> **From a bare microcontroller to SLAM, Nav2 and a saved map — in one click, from a browser.**

Linorobot2 Cockpit is a ROS 2 package, a web supervisor and the unified micro-ROS firmware
for [linorobot2](https://github.com/linorobot/linorobot2)-style mobile robots. It runs on the
**robot computer** — the Raspberry Pi 5, Jetson or Linux PC your microcontroller is plugged
into — and you drive it from any browser on the network.

It sits on top of two upstream projects and ties them together:

- **[linorobot2_hardware](https://github.com/hippo5329/linorobot2_hardware)** — the micro-ROS
  motor-controller and sensor firmware (Pico 2 / Pico, ESP32 / ESP32-S3, Waveshare General
  Driver). The cockpit ships one prebuilt image per board.
- **[linorobot2](https://github.com/linorobot/linorobot2)** — the host-side ROS 2 stack
  (EKF, SLAM Toolbox, Nav2). The cockpit ships it as a Docker image.

### Forks we maintain

Three dependencies are our own forks, and none of them is cosmetic. If you install without
Docker, take these rather than upstream — the prebuilt images and the Docker image already do.

- **[hippo5329/micro_ros_platformio](https://github.com/hippo5329/micro_ros_platformio)** —
  builds the micro-ROS library the firmware links against. Its per-distro recipe clones the
  micro-ROS repositories **by branch** at build time, so an unpinned branch silently changes
  what you build; ours pins each repository to its own distro's branch. Upstream is not
  developing this package, so it is on us.
- **[hippo5329/ldlidar_stl_ros2](https://github.com/hippo5329/ldlidar_stl_ros2)** —
  the LD19/LD06 driver. ldrobot's node knows only the serial parameters; the fork adds
  `comm_mode`, `server_ip`/`server_port` and `raw_scan_topic`/`bins`, which every non-serial
  LiDAR path here needs. With upstream's driver a networked or board-streamed LiDAR publishes
  **no `/scan` at all**, and the error it prints is about a serial port.
- **[hippo5329/arduino-pico](https://github.com/hippo5329/arduino-pico)** — the RP2 core,
  fixing an RP2350 hang on the 1200-baud BOOTSEL touch the cockpit uses to reach the
  bootloader without anyone pressing the button.

```mermaid
flowchart LR
    Plug["Plug board in<br/>USB"]
    Up["docker compose up -d<br/>open the ?token= link"]
    Robot["Pick your Robot<br/>(top-left selector)"]
    OneClick["Start 1-Click"]
    Result["Live ROS 2 topics<br/>→ SLAM → Nav2 → saved map"]
    Plug ==> Up ==> Robot ==> OneClick ==> Result
    classDef s fill:#0b3b8c,stroke:#7db8ff,stroke-width:3px,color:#ffffff,font-weight:bold;
    class Plug,Up,Robot,OneClick,Result s;
```

---

## What makes the cockpit different

- **Zero-wiring first run.** A bare Pico 2 or ESP32 with nothing soldered to it publishes
  simulated odometry, IMU and a virtual room's LiDAR scan, so the whole pipeline runs before
  you build anything. See [[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module]].
- **Prebuilt everything.** Releases ship flashable firmware for every board and Docker images
  for the ROS 2 stack. Nothing is compiled on your side unless you ask for it. See
  [[The Env Partition & Prebuilt Images|The-Env-Partition-and-Prebuilt-Images]].
- **Nothing about a robot is compiled in.** Pins, sensors, transport, baud, the simulated-sensor
  flags, the LiDAR sink, the sonar, the motor brake mode — all of it lives in a 4 KB `env`
  flash partition and can be changed on a flashed board without a compiler.
- **The board says what it runs.** Every boot prints its application, distro, build date and
  git revision; the cockpit only reflashes a board that actually differs.
- **One config file per robot**, kept in *your* git repository (`~/linorobot2-config/`),
  outside this one.

---

## Start here

| If you want to… | Go to |
|---|---|
| Install it and open the UI | [[Installation & Docker\|Installation-and-Docker]] |
| Understand the one-click flow | [[The One-Click Pipeline\|The-One-Click-Pipeline]] |
| Learn the Web UI, tab by tab | [[Web UI Guide\|Web-UI-Guide]] |
| Try it with no robot wired | [[Simulation Mode & the Bare Module\|Simulation-Mode-and-the-Bare-Module]] |
| Wire a real board safely | [[Pin Matrix & Wiring\|Pin-Matrix-and-Wiring]] |
| Know how config reaches the board | [[The Env Partition & Prebuilt Images\|The-Env-Partition-and-Prebuilt-Images]] |
| Stop the heading drifting, and calibrate the magnetometer | [[Heading & Magnetometer Calibration\|Heading-and-Magnetometer-Calibration]] |
| Calibrate an ESP32's battery ADC | [[ADC Calibration (ESP32)\|ADC-Calibration-ESP32]] |
| Run two robots on one network | [[Multi-Robot Namespacing\|Multi-Robot-Namespacing]] |
| Fix something that went wrong | [[Troubleshooting\|Troubleshooting]] |

---

## Supported boards

| Board | MCU | `pio_env` | Notes |
|---|---|---|---|
| Raspberry Pi Pico 2 / Pico 2 W | RP2350 | `pico2` / `pico2w` | Recommended for new builds |
| Raspberry Pi Pico / Pico W | RP2040 | `pico` / `picow` | |
| ESP32 DevKit | ESP32 | `esp32` | Battery ADC is linearisable — see [[ADC Calibration (ESP32)\|ADC-Calibration-ESP32]] |
| ESP32-S3 | ESP32-S3 | `esp32s3` | Images shipped; on-hardware run tracked upstream |
| Waveshare General Driver | ESP32 | `gendrv` | ESP32 over Wi-Fi; on-board motor driver |

Both **Jazzy** and **Lyrical** ROS 2 distributions are built for every profile.

---

## A note on safety and the access token

The cockpit can flash firmware and start motors, so from the first start it requires a
per-install **access token**: the URL it prints (`http://<robot-computer>:8000/?token=…`)
carries it once, the browser remembers it, and every later visit is plain
`http://<robot-computer>:8000`. This is what stops another machine — or another web page open
on your network — from telling the cockpit to run things. It lives in
`~/linorobot2-config/.cockpit_token`; `COCKPIT_AUTH=off` disables the check on a network you
trust. See [[Installation & Docker|Installation-and-Docker]].
