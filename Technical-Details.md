# Technical Details & Developer Guide

> **Architecture, advanced CLI pipelines, firmware internals, ROS 2 navigation stack, and maintainer reference for Linorobot2 Cockpit.**

This page collects the technical documentation and developer reference for the cockpit. For general end-user guides and web interface documentation, see the [[Wiki Home|Home]].

---

## Table of Contents

1. [System Architecture](#1-system-architecture)
2. [Advanced CLI Reference](#2-advanced-cli-reference)
3. [Robot Configuration & Env Partition Specification](#3-robot-configuration--env-partition-specification)
4. [Microcontroller Firmware & Silicon Details](#4-microcontroller-firmware--silicon-details)
5. [Firmware Flashing & Recovery Internals](#5-firmware-flashing--recovery-internals)
6. [ROS 2 Navigation & Sensor Pipeline](#6-ros-2-navigation--sensor-pipeline)
7. [Drivetrain Simulation Physics Model](#7-drivetrain-simulation-physics-model)
8. [Micro-XRCE-DDS Wire Protocol & Topics](#8-micro-xrce-dds-wire-protocol--topics)
9. [Docker, Platform Engineering & Permissions](#9-docker-platform-engineering--permissions)
10. [Developer Testing & Quality Assurance](#10-developer-testing--quality-assurance)
11. [Maintainer Forks & Upstream Divergences](#11-maintainer-forks--upstream-divergences)

---

## 1. System Architecture

Linorobot2 Cockpit splits responsibilities strictly between the **Robot Computer** and the **Microcontroller Unit (MCU)**:

```
   Browser (Web UI)
        │
   HTTP :8000 / WebSocket :9090 (rosbridge) / noVNC :6080
        ▼
┌────────────────────────────────────────────────────────────────────────┐
│ ROBOT COMPUTER (Linux SBC / PC)                                       │
│                                                                        │
│ ┌───────────────────────────┐   ┌────────────────────────────────────┐ │
│ │ FastAPI Web Supervisor    │   │ ROS 2 Navigation & Sensor Stack    │ │
│ │ (web/backend)             │   │ (launchers/)                       │ │
│ │ • Config Studio & REST    │   │ • robot_localization (EKF)         │ │
│ │ • Flashing & Probe Engine │   │ • SLAM Toolbox (online async)      │ │
│ │ • 1-Click Pipeline Runner │   │ • Nav2 (composed lifecycle)        │ │
│ │ • Syslog UDP Sink (:5140) │   │ • robot_state_publisher (URDF)     │ │
│ └─────────────┬─────────────┘   │ • ldlidar_stl_ros2 (driver)        │ │
│               │                 └─────────────────▲──────────────────┘ │
│               │                                   │ DDS / ROS Topics   │
│               │                 ┌─────────────────▼──────────────────┐ │
│               │                 │ micro_xrce_agent (XRCE-DDS bridge)  │ │
│               │                 └─────────────────▲──────────────────┘ │
└───────────────┼───────────────────────────────────┼────────────────────┘
                │ Native USB / esptool / picotool   │ Micro-XRCE-DDS Wire Protocol
                ▼                                   ▼ (Serial or UDP)
┌────────────────────────────────────────────────────────────────────────┐
│ BASE CONTROLLER (RP2350, RP2040, ESP32, ESP32-S3, STM32U585, Sim MCU)  │
│                                                                        │
│ • 4 KB NUL-delimited `env` flash partition (runtime configuration)    │
│ • 50 Hz closed-loop PID motor control & kinematics (2WD/4WD/Mecanum)   │
│ • Sensor drivers (IMU, Magnetometer, Barometer, INA219 / ADC battery)  │
│ • Optional forward hazard stop (HC-SR04, below ROS)                    │
│ • A test tool in the same image, reached at boot without an env write  │
└────────────────────────────────────────────────────────────────────────┘
```

### The Dual Runtime Separation
- **Microcontroller Firmware (`firmware/`)**: Responsible only for deterministic hardware timing. Subscribes to `/cmd_vel`, computes wheel kinematics with PID, reads encoders, queries IMU/compass over I2C, and publishes `/odom/unfiltered`, `/imu/data`, `/battery`, and optional `/sonar`.
- **Robot Computer**: Runs the ROS 2 computation graph: `robot_localization` fuses odometry and IMU into `/odom`, `robot_state_publisher` broadcasts the TF tree generated from the robot's configuration, `slam_toolbox` generates the 2D occupancy grid, and Nav2 plans paths.
- **Sim MCU (`firmware/host/`)**: Compiles the identical C++ firmware source (`main.cpp`, motor models, sensor factories) natively for the robot computer (`firmware/host/app`, run by `scripts/host_firmware.py`; built into the robot image as the `hostfw` stage). It links directly against Micro-XRCE-DDS-Client + Micro-CDR through `lino_xrce` (no ROS 2 client libraries), is a single distro-independent UDP4 client of `MicroXRCEAgent` (`micro_xrce_agent`) — the path an ESP32 takes over Wi-Fi — and its LD19 emulator streams scan packets to the LiDAR driver. `sim_base:=true` (or a checkout without the host build) runs `scripts/sim_base_node.py` instead: an rclpy stand-in with no Micro-XRCE-DDS, kept as a CI instrument. User-facing description: [[Simulation Mode|Simulation-Mode-and-the-Bare-Module#the-whole-stack-with-no-board-at-all-the-sim-mcu]].

---

## 2. Advanced CLI Reference

The 1-Click pipeline (`scripts/one_click_pipeline.py`) — its stages, every flag and its logs — is documented in [[The One-Click Pipeline|The-One-Click-Pipeline#running-it-from-a-shell]]. The lower-level tools it drives can be run by hand:

### Manual Firmware Flash & Probe

```bash
# Probe board firmware identity, build timestamp, and env partition status
python3 scripts/mcu_probe.py --env pico2 --port /dev/ttyACM0

# Fetch prebuilt release image
python3 scripts/fetch_prebuilt.py pico2

# Flash firmware and apply configuration block
python3 scripts/flash_mcu.py --prebuilt pico2 --port /dev/ttyACM0 \
    --params ~/linorobot2-config/pico2_mecanum_config.yaml

# Rewrite 4 KB configuration block ONLY (no application reflash)
python3 scripts/flash_mcu.py --env pico2 --port /dev/ttyACM0 \
    --params ~/linorobot2-config/pico2_mecanum_config.yaml --env-only

# Open the board's test tool, scan the I2C bus, and go back to the robot firmware
python3 scripts/lino_tool.py --env pico2 --port /dev/ttyACM0 \
    --params ~/linorobot2-config/pico2_mecanum_config.yaml -c i2c --base
```

---

## 3. Robot Configuration & Env Partition Specification

### Configuration Schema (`~/linorobot2-config/<robot>_config.yaml`)

Every robot is defined by a single self-contained YAML file:

```yaml
robot:
  name: rover_pico2
base_controller:
  name: pico2                    # the base controller's name
  mcu: pico2                     # the silicon the firmware is built for
  transport: serial              # serial | udp4
  serial_port: /dev/ttyACM0
  baudrate: 921600
  topic_prefix: ""               # Prefix for multi-robot namespacing
  sensors:
    imu: AUTO                    # AUTO probes MPU6050, MPU9250, BNO085, BNO055, ICM20948, etc.
    use_sim_imu: false
    use_sim_wheel: false
    use_sim_ld19: false
  pins:
    motor1: {pwm: 2, in_a: 3, in_b: 4}
    motor2: {pwm: 5, in_a: 6, in_b: 7}
    encoder1: {pin_a: 8, pin_b: 9}
    encoder2: {pin_a: 10, pin_b: 11}
    battery: {pin: 26, r1: 10000, r2: 1000, min_v: 10.5, max_v: 12.6, capacity_ah: 3.0}
    sonar: {trigger: 14, echo: 15}
  safety_stop: {enabled: false, range_m: 0.25}   # firmware forward hazard stop (default off)
kinematics:
  base_type: 2wd                 # 2wd | 4wd (= skid, skid_steer) | mecanum
  wheel_diameter: 0.065
  lr_wheels_distance: 0.150
  max_rpm: 330
  auto_nav2_limits: true         # default; derive the Nav2 limits from the motor model
geometry:
  body: {length: 0.20, width: 0.15, height: 0.05, mass: 1.5}
  wheel: {width: 0.026, mass: 0.1, z: 0.0}
  casters: {front: true, rear: true}
  laser: {x: 0.08, y: 0.0, z: 0.12, frame: laser}
  imu: {x: 0.0, y: 0.0, z: 0.02, frame: imu_link}
```

### The 4 KB `env` Flash Partition

`scripts/mcu_env.py` serialises the config into a 4 KB U-Boot-style environment block (CRC32, then `key=value\0…\0\0`) in the last sector of flash, so a config change rewrites only that block. Layout, per-board offsets and what it buys: [[The Env Partition & Prebuilt Images|The-Env-Partition-and-Prebuilt-Images#the-env-partition]].

### URDF Auto-Generation

At every bringup, `scripts/gen_robot_description.py` evaluates the `kinematics:` and `geometry:` blocks and compiles a valid URDF XML file to `generated/<robot>.urdf`.
- Wheel placements and axes are derived from `kinematics.base_type` and wheel dimensions.
- Center of mass and inertial tensors (`_inertial()`) are computed from geometry masses and dimensions.
- Sensor joint offsets (`laser`, `imu`, `depth_camera`) produce accurate transforms in the TF tree broadcast by `robot_state_publisher`.

---

## 4. Microcontroller Firmware & Silicon Details

### Board Profiles & Compilation Environments

The supported boards and their release images are listed in [[Home|Home#supported-microcontrollers]]. Three build facts are not:

- The RP2 family is **four variants, four profiles per distro**: `pico` / `pico2` are the plain boards (board `rpipico` / `rpipico2`, no `-D PICO_CYW43_SUPPORTED`, built without `-D HAS_WIFI` — no Wi-Fi, syslog or OTA code compiled in), `picow` / `pico2w` are the W boards. Each profile's `pio_env` matches the board it ships for, so a flash's record lines up with the probe; the one board whose probe name and image env still differ is the SparkFun XRP Controller, which probes as `xrp` but runs the `pico2w` image (its record is `pico2w_<port>`; `stamp_for()`'s fallback to the manifest's `pio_env` stays for it).
- A plain Pico or Pico 2 enumerates as its own silicon, and its image prints no `radio=`; a running W board enumerates under its own USB pid and is adopted as the exact variant. A W image's `radio=` is still checked against the config's `mcu`, and a flash whose config disagrees stops with `[NO RADIO]` (a W config on a plain board) or `[IS A W]` (a plain config on a W). See [[The Env Partition|The-Env-Partition-and-Prebuilt-Images#what-this-buys-you]]. The flasher's `--env` follows the config's `mcu`: `pico2` for the Pico 2 mecanum design.
- The Sim MCU is the `hostfw` stage of the robot image's Dockerfile, so it ships inside the image rather than as a release archive.

### Silicon Quirks & Traps
1. **RP2350 / RP2040 W Variants & LED Pin 64**:
   On Pico W, Pico 2 W and the XRP, the user LED is wired through the Infineon CYW43439 Wi-Fi chip rather than directly to an RP2 GPIO. In the firmware, `PIN_LED` is mapped to virtual pin `64`. When running non-W firmware, pin 64 automatically falls back to GP25.
2. **Wi-Fi Is the ESP32's Transport; an RP2's Radio Stays Off**:
   The CYW43439 is attached over a single-bit SPI link, which cannot carry the 50 Hz Micro-XRCE-DDS stream, so every RP2 board runs Micro-XRCE-DDS over USB serial with the radio off. Wi-Fi Micro-XRCE-DDS (`udp4`) is an ESP32 / ESP32-S3 transport, and the radio's other jobs come with it: syslog to the robot computer, the `lino?` ping (UDP 3233), mDNS (`<robot>.local`) and ArduinoOTA (3232), which writes the env block **first**, then the application, over the air — a board whose running image cannot take an env over the air is refused before anything is written. A serial robot gets the radio off and no Wi-Fi keys on its flash. See [[A Wi-Fi robot leaves the cable|Building-a-Real-Robot#a-wi-fi-robot-leaves-the-cable]].
3. **ESP32 UART Bandwidth Bottleneck**:
   Carrying the scan over Micro-XRCE-DDS (`raw_scan`, the `topic` sink) at 921,600 baud alongside the 50 Hz odometry and IMU drops every topic on an ESP32 to 40–45 Hz (about 33 Hz on a GenDrv that also reads four I2C sensors). An RP2 holds 50 Hz with `/raw_scan` at 85–100 Hz on the same setting. So a bare module's scan defaults to `topic` on an RP2 or an ESP32-S3 (native USB), and to `serial` on any other ESP32 (LIDAR_RXD to a USB bridge; `gen_bare_config._bare_comm_mode`). A real ESP32 robot sends it by the radio (`udp`), or the LiDAR goes on the robot computer's own USB port, as on the Pico 2 mecanum reference.
4. **One RP2350 Image for the A and B Packages**:
   The `pico2w` image also runs an RP2350B board such as the SparkFun XRP; what differs by package is decided at run time. Details: [[Reference Designs|Reference-Design-SparkFun-XRP#firmware-the-pico-2-w-image-with-an-xrp-env-block]].
5. **Firmware Hazard Safety Stop**:
   Off by default. When `base_controller.safety_stop.enabled` is true and real HC-SR04 sonar pins are wired (`sonar.trigger` and `sonar.echo`; a simulated range never brakes), the firmware control loop enforces a forward emergency brake every control cycle. If an obstacle is detected within `safety_stop.range_m` (default 0.25 m), forward linear velocity is zeroed immediately in firmware, preventing collisions even if the robot computer wedged or ROS 2 disconnected. Reverse and rotational commands remain permitted to allow clearing the obstacle.

---

## 5. Firmware Flashing & Recovery Internals

The flashing subsystem in `scripts/flash_mcu.py` wraps `picotool` and `esptool.py` with rigorous safety assertions:

### 1200-Baud BOOTSEL Touch (RP2)
To reflash an RP2040 or RP2350 without requiring physical access to the BOOTSEL button, `flash_mcu.py` opens the serial port at 1200 baud and asserts DTR=0.
- The arduino-pico core's CDC layer detects this condition and calls `reset_usb_boot()`. The RP2 boards build on the stock platform (`maxgerhardt/platform-raspberrypi`, the earlephilhower core). The firmware arms the hardware watchdog (`wdt_timeout`, default 8 s), so a BOOTSEL request that does not happen costs a reboot instead of a hung board.

### Container USB Passthrough & Device Nodes
Inside containers:
- `/dev/ttyACM*` and `/dev/ttyUSB*` are bind-mounted character devices.
- `/sys/class/tty/<name>` is the host's node of that name, which can be a different board.
- `flash_mcu.py` inspects `os.stat(port).st_rdev` (major:minor numbers) and finds the `/sys/class/tty/*/dev` entry with that number to identify the physical USB bus path (`3-2`, `7-1.1`), ensuring flashing commands hit the exact selected board when multiple microcontrollers are attached.

---

## 6. ROS 2 Navigation & Sensor Pipeline

### Composed Nav2 Lifecycle Management
Linorobot2 Cockpit runs Nav2 in a single composed container to minimize inter-process communication overhead on embedded computers (Raspberry Pi 5):
- Composed nodes: `controller_server`, `smoother_server`, `planner_server`, `behavior_server`, `bt_navigator`, `waypoint_follower`, `velocity_smoother`, `collision_monitor`, `docking_server`, `lifecycle_manager_navigation`, and on Lyrical `route_server` and `following_server` too (the launcher reads the list from the installed Nav2).
- **Bond Heartbeat Timeout & Intra-Process Composition**:
  In a single-threaded composed container (`component_container --isolated --executor-type single-threaded`), all Nav2 servers share a single execution thread. During bursty global costmap inflation or route calculation, the shared thread is occupied, starving periodic bond heartbeat callbacks. In upstream Nav2, this caused `lifecycle_manager_navigation` to falsely assume a server was down (`SERVER velocity_smoother IS DOWN`) and trigger a stack reset—under which `route_server` hit a known upstream cleanup crash (SIGSEGV).
  Because all servers run within the exact same process space, process-level lifecycle bonds across threads are redundant. Linorobot2 Cockpit configures `bond_timeout: 0.0` and `bond_heartbeat_period: 0.0` (in launch actions and parameters), which instructs `nav2_lifecycle_manager` to skip bond timers entirely, ensuring stable long-term continuous navigation.

### SLAM & Sensor Fusion Architecture
- **`robot_localization` (EKF)**: Fuses wheel odometry (`/odom/unfiltered`) and IMU orientation/rates (`/imu/data`) on frame `base_link`, publishing continuous `/odom` and the `odom -> base_link` transform.
- **Heading and the magnetometer**: [[Heading & Magnetometer Calibration|Heading-and-Magnetometer-Calibration#the-chain-link-by-link]].
- **Masking the robot out of its own scan** (`base_controller.lidar.mask`, `laser_filters`): [[Sensors and Maps|Sensors-and-Maps#masking-the-robot-out-of-its-own-scan]].
- **Depth camera to scan** (`depthimage_to_laserscan`): [[Sensors and Maps|Sensors-and-Maps#depth-camera]].

---

## 7. Drivetrain Simulation Physics Model

The firmware wheel simulator (`use_sim_wheel`, `firmware/common/lib/encoder/sim_wheel.h`) models each wheel as a brushed DC gear motor driving a share of the robot's mass. `scripts/drivetrain_report.py` uses the same model, parsing its constants from that header rather than copying them. The `base_controller.simulation` keys named below override the model's defaults per robot, through the env.

### Physics Equations

The model works in wheel RPM. `MOTOR_MAX_RPM` is the output speed, so the gear ratio is already folded in.

**1. No-load speed** — the speed the commanded duty would settle at, derated by the supply:
```math
\omega_{\text{nl}} = d \cdot \omega_{\max} \cdot \min\!\left(1, \frac{V_{\text{power}}}{V_{\text{motor}}}\right) \cdot s_{\text{bus}}
```
where $d$ is the PWM duty (treated as zero below the 4 % stall band), $V_{\text{power}}/V_{\text{motor}}$ is the pack's voltage over the motor's rated voltage (a pack above the rating does not make it faster), and $s_{\text{bus}}$ is the bus-voltage scale from battery sag and driver losses (term 3).

**2. Wheel acceleration** (explicit Euler, sub-stepped so a long loop interval cannot outrun the model):
```math
\frac{d\omega}{dt} = k_{I}\,\eta\,\frac{\omega_{\text{nl}} - \omega}{\tau_{\text{eff}}} - k_{v}\,\omega - c\,\mathrm{sgn}(\omega)
```
```math
\tau_{\text{eff}} = \tau_{0}\,\frac{m}{m_{\text{ref}}}
```
- $\eta$ — gearbox efficiency (`gear_efficiency`, default 0.75).
- $k_v$ — viscous friction, a fraction of the present RPM per second (0.06).
- $c$ — the gear train's **constant (Coulomb) drag**, `gear_drag_rpm` (default 12 RPM/s): it does not scale with speed, it only acts while the wheel turns, and it can stop a wheel but never reverse it.
- $\tau_0$ = 150 ms at $m_{\text{ref}}$ = 3.5 kg, scaled by `robot_mass`.
- $k_I \le 1$ — the driver's current limit (`driver_current_limit`), which caps torque, not the target speed.

The result is clamped to ±900 RPM/s (traction/current) and to the no-load ceiling, and the reported RPM carries white noise (`wheel_noise_rpm`).

**3. Battery sag and driver losses** — one pack shared by all four wheels; this is the only coupling between them:
```math
s_{\text{bus}} = \frac{1 - \text{drop}}{1 + \text{sag}\cdot \bar{I}_{\text{lag}} + R_{\text{drv}}\,\bar{I}}
```
$\bar{I}$ is the mean current demand of the four wheels as a fraction of stall current (proportional to $\omega_{\text{nl}} - \omega$, like the torque). The pack term sees it through a first-order lag (`battery_sag_tau_ms`, default 400 ms), so a held load sags deeper than a brief one; the driver's resistance (`driver_resistance`) follows the current instantly, and `driver_drop` is a fixed floor. `battery_sag: 0.25` means a 20 % sag at four-wheel stall.

### Automated Nav2 Limits Tuning
The Nav2 velocity and acceleration limits are derived from this model (on by default; `kinematics.auto_nav2_limits: false` hands them back to you) and re-derived whenever the robot's config is saved from the web UI. The fractions used and how to read the report: [[Simulation Mode|Simulation-Mode-and-the-Bare-Module#ask-what-the-motors-can-do-without-flashing-anything]].

---

## 8. Micro-XRCE-DDS Wire Protocol & Topics

### Published Topics

| Topic | Type | Rate | QoS | Source / Conditions |
|---|---|---|---|---|
| `odom/unfiltered` | `nav_msgs/msg/Odometry` | 50 Hz | Best-Effort | Always published by firmware control loop |
| `imu/data` | `sensor_msgs/msg/Imu` | 50 Hz | Best-Effort | Published when the robot has an IMU (fused orientation + rates) |
| `imu/mag` | `sensor_msgs/msg/MagneticField` | 50 Hz | Best-Effort | Published when magnetometer is active, in the same cycle as `imu/data` |
| `battery` | `sensor_msgs/msg/BatteryState` | 1 Hz | Best-Effort | 10 Hz ADC/INA219 sampling, 1 Hz lowest sag report |
| `sonar` | `sensor_msgs/msg/Range` | 10 Hz | Best-Effort | HC-SR04 ultrasonic distance |
| `safety_stop` | `std_msgs/msg/Bool` | 50 Hz | Best-Effort | When `safety_stop.enabled`: true while the firmware hazard stop holds |
| `pressure` | `sensor_msgs/msg/FluidPressure` | 1 Hz | Best-Effort | When a barometer is published |
| `temperature` | `sensor_msgs/msg/Temperature` | 1 Hz | Best-Effort | With `pressure` |
| `humidity` | `sensor_msgs/msg/RelativeHumidity` | 1 Hz | Best-Effort | With `pressure`, when the sensor measures humidity |
| `raw_scan` | `std_msgs/msg/UInt8MultiArray` | per LiDAR packet batch | Best-Effort | LiDAR bytes for the robot computer's LD driver (`lidar.comm_mode: topic`); the driver publishes `scan` |

### Subscribed Topics
- `cmd_vel`: `geometry_msgs/msg/Twist` on ROS 2 Jazzy; `geometry_msgs/msg/TwistStamped` on ROS 2 Lyrical and Rolling. The native image links both types and picks one at run time from the env partition's `stamped_cmd_vel` key (`0` / `1`, or `auto` resolved from `ROS_DISTRO`) — no reflash per distro.
- `cmd_vel_unstamped`: Auxiliary teleop topic accepted when running under Lyrical or Rolling.

### Multi-Robot Namespacing
`base_controller.topic_prefix` moves a robot's topics under `/<prefix>/` and prefixes its frame names: [[Multi-Robot Namespacing|Multi-Robot-Namespacing#how-it-works]].

---

## 9. Docker, Platform Engineering & Permissions

Engines, `install_docker.sh`, rootless vs rootful and how the entrypoint maps file ownership: [[Installation & Docker|Installation-and-Docker#rootless-vs-rootful]].

---

## 10. Developer Testing & Quality Assurance

### Pytest Unit & Contract Suite
Unit tests run without ROS 2, hardware, or network dependencies:

```bash
python3 -m pytest -q tests
```

Tests cover:
- 4 KB `env` partition serialization and checksumming (`test_mcu_env.py`).
- C++ header generation consistency (`test_gen_firmware_header.py`).
- URDF kinematic description compiler (`test_gen_robot_description.py`).
- Pin safety catalog rules and conflict prevention (`test_pin_catalog.py`).
- Drivetrain motor model formulas (`test_nav2_auto_limits.py`).

### Headless API Integration Suite
To test the FastAPI supervisor backend headlessly:

```bash
pip install fastapi uvicorn pyyaml
COCKPIT_CONFIG_DIR=/tmp/cockpit-test COCKPIT_PORT=18099 python3 web/backend/main.py &
COCKPIT_URL=http://127.0.0.1:18099 COCKPIT_TOKEN=$(cat /tmp/cockpit-test/.cockpit_token) \
    python3 -m pytest tests/api -v
```

---

## 11. Maintainer Forks & Upstream Divergences

Linorobot2 Cockpit maintains two downstream forks to address critical bugs in upstream packages:

1. **[`hippo5329/micro_ros_platformio`](https://github.com/hippo5329/micro_ros_platformio)** — *superseded by native `lino_xrce`*: the firmware now compiles directly against Micro-XRCE-DDS-Client + Micro-CDR with generated CDR serializers (`FW_ROS_DISTRO=native`), so there is no per-distro precompiled `libmicroros.a`, no `board_microros_distro` and no `.meta` cache to clean. The fork's history (per-distro branch drift overflowing ESP32 `dram0_0_seg`) is why the native build exists; the 1024-byte transport MTU is now a `lino_xrce` setting, not a `.meta` file.
2. **[`hippo5329/ldlidar_stl_ros2`](https://github.com/hippo5329/ldlidar_stl_ros2)**:
   - *Problem*: Upstream LD19 driver only supports serial TTY connections. Networked LiDARs or Micro-XRCE-DDS UDP streams fail with serial initialization errors.
   - *Fix*: Adds `comm_mode: udp_server`, `server_ip`, `server_port`, and `raw_scan_topic` subscription modes.

---

Next: [[Troubleshooting|Troubleshooting]].
