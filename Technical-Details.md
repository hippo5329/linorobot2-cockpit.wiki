# Technical Details & Developer Guide

> **Architecture, advanced CLI pipelines, firmware internals, ROS 2 navigation stack, and maintainer reference for Linorobot2 Cockpit.**

This page collects the technical documentation and developer reference previously maintained across the repository `README.md` and design notes (`docs/`). For general end-user guides and web interface documentation, see the [[Wiki Home|Home]].

---

## Table of Contents

1. [System Architecture](#1-system-architecture)
2. [Advanced CLI Reference](#2-advanced-cli-reference)
3. [Robot Configuration & Env Partition Specification](#3-robot-configuration--env-partition-specification)
4. [Microcontroller Firmware & Silicon Details](#4-microcontroller-firmware--silicon-details)
5. [Firmware Flashing & Recovery Internals](#5-firmware-flashing--recovery-internals)
6. [ROS 2 Navigation & Sensor Pipeline](#6-ros-2-navigation--sensor-pipeline)
7. [Drivetrain Simulation Physics Model](#7-drivetrain-simulation-physics-model)
8. [micro-ROS Wire Protocol & Topics](#8-micro-ros-wire-protocol--topics)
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
│               │                 │ micro_ros_agent (XRCE-DDS bridge)  │ │
│               │                 └─────────────────▲──────────────────┘ │
└───────────────┼───────────────────────────────────┼────────────────────┘
                │ Native USB / esptool / picotool   │ micro-ROS Wire Protocol
                ▼                                   ▼ (Serial or UDP)
┌────────────────────────────────────────────────────────────────────────┐
│ BASE CONTROLLER (RP2350, RP2040, ESP32, ESP32-S3, or Host Sim MCU)   │
│                                                                        │
│ • 4 KB NUL-delimited `env` flash partition (runtime configuration)    │
│ • 50 Hz closed-loop PID motor control & kinematics (2WD/4WD/Mecanum)   │
│ • Sensor drivers (IMU, Magnetometer, Barometer, INA219 / ADC battery)  │
│ • Autonomous hardware hazard safety stop (HC-SR04 below ROS)           │
│ • Diagnostic applications selectable via env without recompilation     │
└────────────────────────────────────────────────────────────────────────┘
```

### The Dual Runtime Separation
- **Microcontroller Firmware (`firmware/`)**: Responsible only for deterministic hardware timing. Subscribes to `/cmd_vel`, computes wheel kinematics with PID, reads encoders, queries IMU/compass over I2C, and publishes `/odom/unfiltered`, `/imu/data`, `/battery`, and optional `/sonar`.
- **Robot Computer**: Runs the ROS 2 computation graph: `robot_localization` fuses odometry and IMU into `/odom`, `robot_state_publisher` broadcasts the TF tree generated from the robot's configuration, `slam_toolbox` generates the 2D occupancy grid, and Nav2 plans paths.
- **Sim MCU (`firmware/host/`)**: Compiles the identical C++ firmware source (`main.cpp`, motor models, sensor factories) natively for the robot computer. It links against a hardware abstraction shim, talks micro-ROS over UDP to `micro_ros_agent`, and streams virtual LD19 scan packets to the LiDAR driver.

---

## 2. Advanced CLI Reference

While the browser UI provides a 1-click experience, all operations can be driven directly via command-line tools on the host or inside containers.

### One-Click Headless Pipeline (`scripts/one_click_pipeline.py`)

The pipeline automates: process teardown, firmware probe and auto-flash, configuration block writing, micro-ROS agent startup, ROS 2 bringup, topic validation, drive qualification suite, obstacle navigation verification, and map saving.

```bash
# Standard run with RP2350 Pico 2 on Jazzy
python3 scripts/one_click_pipeline.py --controller pico2 --distro jazzy

# Headless exploration run using explore_lite (autonomous multi-room mapping)
python3 scripts/one_click_pipeline.py --controller pico2 --explore --explore-timeout 600

# Navigate against a previously saved map (disables SLAM, launches map_server + AMCL)
python3 scripts/one_click_pipeline.py --controller pico2 --map ~/maps/warehouse.yaml

# Run on Waveshare General Driver with Wi-Fi micro-ROS transport without Nav2
python3 scripts/one_click_pipeline.py --controller gendrv --firmware prebuilt --no-nav2

# Enforce physical hardware presence (fails immediately if running under Sim MCU)
python3 scripts/one_click_pipeline.py --controller pico2 --require-board
```

### Key CLI Pipeline Arguments

| Argument | Type | Default | Description |
|---|---|---|---|
| `--controller` | string | `pico2` | Base controller target (`pico2`, `pico`, `esp32`, `esp32s3`, `gendrv`, `yb_eet01`, `sim`) |
| `--distro` | string | `jazzy` | ROS 2 distribution (`jazzy` or `lyrical`) |
| `--firmware` | string | `prebuilt` | Firmware strategy: `prebuilt` (fetch GitHub release), `build` (local compile), `skip` |
| `--explore` | flag | `false` | Enable autonomous frontier exploration (`explore_lite`) |
| `--map` | path | `None` | Path to saved map YAML for static localization navigation |
| `--no-nav2` | flag | `false` | Launch bringup and SLAM only, skipping Nav2 |
| `--round-trips` | int | `4` | Number of obstacle-avoidance round-trips for Nav2 qualification |
| `--params` | path | auto | Explicit path to robot configuration YAML |

### Manual Firmware Flash & Probe

```bash
# Probe board firmware identity, build timestamp, and env partition status
python3 scripts/mcu_probe.py --port /dev/ttyACM0

# Fetch prebuilt release candidate image
python3 scripts/fetch_prebuilt.py pico2-jazzy

# Flash firmware and apply configuration block
python3 scripts/flash_mcu.py --prebuilt pico2-jazzy --port /dev/ttyACM0 \
    --params ~/linorobot2-config/pico2_mecanum_config.yaml

# Rewrite 4 KB configuration block ONLY (no application reflash)
python3 scripts/flash_mcu.py --env pico2w --port /dev/ttyACM0 \
    --params ~/linorobot2-config/pico2_mecanum_config.yaml --env-only

# Switch application to I2C bus scanner without rebuilding
python3 scripts/flash_mcu.py --env pico2w --port /dev/ttyACM0 --app i2c_detect --env-only
```

---

## 3. Robot Configuration & Env Partition Specification

### Configuration Schema (`~/linorobot2-config/<robot>_config.yaml`)

Every robot is defined by a single self-contained YAML file:

```yaml
robot:
  name: rover_pico2
base_controller:
  name: pico2                    # Silicon profile
  transport: serial              # serial | udp4
  serial_port: /dev/ttyACM0
  baudrate: 921600
  topic_prefix: ""               # Prefix for multi-robot namespacing
  sensors:
    imu: AUTO                    # AUTO probes MPU6050, MPU9250, BNO085, ICM20948, etc.
    use_sim_imu: false
    use_sim_wheel: false
    use_sim_ld19: false
  pins:
    motor1: {pwm: 2, in_a: 3, in_b: 4}
    motor2: {pwm: 5, in_a: 6, in_b: 7}
    encoder1: {a: 8, b: 9}
    encoder2: {a: 10, b: 11}
    battery: {pin: 26, r1: 10000, r2: 1000, min_v: 10.5, max_v: 12.6, capacity_ah: 3.0}
    sonar: {trigger: 14, echo: 15}
kinematics:
  base_type: 2wd                 # 2wd | 4wd | mecanum | omni
  wheel_diameter: 0.065
  lr_wheels_distance: 0.150
  max_rpm: 330
  auto_nav2_limits: true         # Automatically tunes Nav2 velocity ceilings from physics
geometry:
  body: {length: 0.20, width: 0.15, height: 0.05, mass: 1.5}
  wheel: {width: 0.026, mass: 0.1, z: 0.0}
  casters: {front: true, rear: true}
  laser: {x: 0.08, y: 0.0, z: 0.12, frame: laser}
  imu: {x: 0.0, y: 0.0, z: 0.02, frame: imu_link}
```

### The 4 KB `env` Flash Partition

Parameters are serialized into a binary flash partition located at a fixed offset:
- **RP2040 / RP2350**: Last 4 KB sector of external flash (offset `0x1FF000` on 2 MB flash).
- **ESP32**: Dedicated NVS/custom partition named `env` at `0x3F0000`.

The binary format is NUL-terminated key-value strings (`key=value\0`) terminated by a double NUL (`\0\0`) and verified with a 32-bit CRC.
Any change in the Web UI or YAML rewrites only this 4 KB block. The firmware does not need to be recompiled or reflashed when changing motor pins, PID coefficients, sensor choices, or Wi-Fi credentials.

### URDF Auto-Generation

At every bringup, `scripts/gen_robot_description.py` evaluates the `kinematics:` and `geometry:` blocks and compiles a valid URDF XML file to `generated/<robot>.urdf`.
- Wheel placements and axes are derived from `kinematics.base_type` and wheel dimensions.
- Center of mass and inertial tensors (`box_inertia`, `cylinder_inertia`) are computed from geometry masses and dimensions.
- Sensor joint offsets (`laser`, `imu`, `depth_camera`) produce accurate transforms in the TF tree broadcast by `robot_state_publisher`.

---

## 4. Microcontroller Firmware & Silicon Details

### Board Profiles & Compilation Environments

| Silicon | PlatformIO Env | Released Profiles | Clock | Native Features |
|---|---|---|---|---|
| **RP2350** | `pico2w` | `pico2-jazzy`, `pico2-lyrical` | 150 MHz | Dual Cortex-M33, hardware floating point, hardware unique silicon UID. Runs a Pico 2, a Pico 2 W and the RP2350B SparkFun XRP |
| **RP2040** | `picow` | `pico-jazzy`, `pico-lyrical` | 133 MHz | Dual Cortex-M0+, flash unique ID |
| **ESP32** | `esp32` | `esp32-jazzy`, `esp32-lyrical` | 240 MHz | Dual Xtensa LX6, Wi-Fi 802.11 b/g/n, hardware eFuse MAC UID |
| **ESP32-S3** | `esp32s3` | `esp32s3-jazzy`, `esp32s3-lyrical` | 240 MHz | Dual Xtensa LX7, native USB-JTAG CDC |
| **Host** | `hostfw` | built into robot image | Host CPU | Sim MCU native micro-ROS UDP4 client |

### Silicon Quirks & Traps
1. **RP2350 / RP2040 W Variants & LED Pin 64**:
   On Pico W, Pico 2 W and the XRP, the user LED is wired through the Infineon CYW43439 Wi-Fi chip rather than directly to an RP2 GPIO. In the firmware, `PIN_LED` is mapped to virtual pin `64`. When running non-W firmware, pin 64 automatically falls back to GP25.
2. **Wi-Fi on RP2 Boards Carries Syslog and OTA, Not micro-ROS**:
   The CYW43439 is attached over a single-bit SPI link, which cannot carry the 50 Hz micro-ROS stream. On every RP2 board micro-ROS runs over USB serial; the radio, when `wifi.enabled` is on, sends syslog to the robot computer and accepts OTA updates (port 3232). Wi-Fi micro-ROS (`udp4`) is an ESP32 transport.
3. **ESP32 UART Bandwidth Bottleneck**:
   At 921,600 baud, streaming raw 360° LD19 LiDAR data over UART alongside micro-ROS odometry and IMU saturates the bus, dropping the control loop from 50 Hz to ~33 Hz with high jitter. For real LiDAR data on ESP32, either use 1.5 Mbaud (via CP2102N on GenDrv), stream over Wi-Fi (`udp4`), or connect the LiDAR directly to the robot computer USB.
4. **One RP2350 Image for the A and B Packages**:
   The `pico2w` image is built with the RP2350B's 48-GPIO numbering, so it also runs an RP2350B board such as the SparkFun XRP. What differs by package is decided at run time: the battery ADC channel follows the chip's package bit (GP26–29 on a Pico 2, GP40–47 on the RP2350B), `Wire` runs on whichever I2C controller owns the configured SDA/SCL pair, and the radio's pins come from the env key `cyw43_pins` when a board wires them differently from a Pico 2 W.
5. **Firmware Hazard Safety Stop**:
   When real HC-SR04 sonar pins are defined (`sonar.trigger` and `sonar.echo`), the firmware control loop enforces an autonomous forward emergency brake at 50 Hz. If an obstacle is detected within `safety_stop.range_m` (default 0.25 m), forward linear velocity is zeroed immediately in firmware, preventing collisions even if the robot computer wedged or ROS 2 disconnected. Reverse and rotational commands remain permitted to allow clearing the obstacle.

---

## 5. Firmware Flashing & Recovery Internals

The flashing subsystem in `scripts/flash_mcu.py` wraps `picotool` and `esptool.py` with rigorous safety assertions:

### 1200-Baud BOOTSEL Touch (RP2)
To reflash an RP2040 or RP2350 without requiring physical access to the BOOTSEL button, `flash_mcu.py` opens the serial port at 1200 baud and asserts DTR=0.
- The firmware CDC layer detects this condition and invokes `rom_reset_usb_boot()`.
- **Trap Fixed in Fork**: Upstream `arduino-pico` had a race condition on RP2350 where core1 activity during the 1200-baud touch caused a watchdog hang. This was resolved in our fork [`hippo5329/arduino-pico`](https://github.com/hippo5329/arduino-pico) (branch `fix/rp2350-bootsel-touch-hang`).

### Container USB Passthrough & Device Nodes
Inside Incus/Docker containers:
- `/dev/ttyACM*` and `/dev/ttyUSB*` are bind-mounted character devices.
- `/sys/class/tty/*` sysfs links point to the host root and can mismatch dynamically assigned device nodes.
- `flash_mcu.py` inspects `os.stat(port).st_rdev` (major:minor numbers) and queries `/sys/dev/char/<major>:<minor>` to identify the physical USB bus path (`3-2`, `7-1.1`), ensuring flashing commands hit the exact selected board when multiple microcontrollers are attached.

---

## 6. ROS 2 Navigation & Sensor Pipeline

### Composed Nav2 Lifecycle Management
Linorobot2 Cockpit runs Nav2 in a single composed container to minimize inter-process communication overhead on embedded computers (Raspberry Pi 5):
- Composed nodes: `controller_server`, `smoother_server`, `planner_server`, `behavior_server`, `bt_navigator`, `waypoint_follower`, `lifecycle_manager_navigation`.
- **Bond Heartbeat Timeout & Intra-Process Composition**:
  In a single-threaded composed container (`component_container --isolated --executor-type single-threaded`), all Nav2 servers share a single execution thread. During bursty global costmap inflation or route calculation, the shared thread is occupied, starving periodic bond heartbeat callbacks. In upstream Nav2, this caused `lifecycle_manager_navigation` to falsely assume a server was down (`SERVER velocity_smoother IS DOWN`) and trigger a stack reset—under which `route_server` hit a known upstream cleanup crash (SIGSEGV).
  Because all servers run within the exact same process space, process-level lifecycle bonds across threads are redundant. Linorobot2 Cockpit configures `bond_timeout: 0.0` and `bond_heartbeat_period: 0.0` (in launch actions and parameters), which instructs `nav2_lifecycle_manager` to skip bond timers entirely, ensuring stable long-term continuous navigation.

### SLAM & Sensor Fusion Architecture
- **`robot_localization` (EKF)**: Fuses wheel odometry (`/odom/unfiltered`) and IMU orientation/rates (`/imu/data`) on frame `base_link`, publishing continuous `/odom` and the `odom -> base_link` transform.
- **Why a Magnetometer is Crucial**: Wheel odometry and gyro rates integrate velocity over time; without an absolute global reference, orientation error accumulates monotonically into `map -> odom`. Calibrating an on-board magnetometer anchors yaw and prevents SLAM map skew.
- **LiDAR Spatial Occlusion Masking (`laser_filters`)**:
  When robot chassis pillars or masts obstruct parts of the LiDAR sweep, `base_controller.lidar.mask` filters out those angular sectors or Cartesian bounding boxes, replacing invalid readings with NaN (never `range_max`, which would artificially clear costmap obstacles behind the pillar).
- **Depth Camera Conversion**:
  `depthimage_to_laserscan` projects depth camera center rows into a 2D scan (`camera/scan`), integrated into Nav2 costmaps as an obstacle layer.

---

## 7. Drivetrain Simulation Physics Model

The firmware wheel simulator (`use_sim_wheel`) and host CLI simulator (`scripts/drivetrain_report.py`) implement a high-fidelity electromechanical model of brushed DC gear motors:

### Physics Equations

**1. Motor Torque**:
```math
\tau_{\text{motor}} = \tau_{\text{stall}} \cdot \left(1 - \frac{\omega_{\text{motor}}}{\omega_{\text{no-load}}}\right)
```

**2. Drive Force**:
```math
F_{\text{drive}} = \frac{\tau_{\text{motor}} \cdot G \cdot \eta - \tau_{\text{drag}}}{r_{\text{wheel}}}
```
Where $G$ is gear ratio, $\eta$ is gearbox mechanical efficiency (70–80%), $\tau_{\text{drag}}$ is viscous friction, and $r_{\text{wheel}}$ is wheel radius.

**3. Battery Voltage Sag**:
```math
V_{\text{actual}}(t) = V_{\text{nominal}} - I_{\text{total}}(t) \cdot R_{\text{internal}}
```
Battery sag lags motor current demands, causing realistic acceleration drop under sustained loads.

### Automated Nav2 Limits Tuning
Running `scripts/drivetrain_report.py --params <config.yaml>` computes the achievable linear velocity and rotational ceilings under maximum vehicle mass and voltage sag. When `kinematics.auto_nav2_limits: true`, the configuration editor automatically sizes Nav2 speed limits with safety margins.

---

## 8. micro-ROS Wire Protocol & Topics

### Published Topics

| Topic | Type | Rate | QoS | Source / Conditions |
|---|---|---|---|---|
| `odom/unfiltered` | `nav_msgs/msg/Odometry` | 50 Hz | Best-Effort | Always published by firmware control loop |
| `imu/data` | `sensor_msgs/msg/Imu` | 50 Hz | Best-Effort | Always published (fused orientation + rates) |
| `imu/mag` | `sensor_msgs/msg/MagneticField` | 10 Hz | Best-Effort | Published when magnetometer is active |
| `battery` | `sensor_msgs/msg/BatteryState` | 1 Hz | Best-Effort | 10 Hz ADC/INA219 sampling, 1 Hz lowest sag report |
| `sonar` | `sensor_msgs/msg/Range` | 10 Hz | Best-Effort | HC-SR04 ultrasonic distance |
| `scan` | `sensor_msgs/msg/LaserScan` | 10 Hz | Best-Effort | Real LiDAR driver, host simulator, or UDP |

### Subscribed Topics
- `cmd_vel`: `geometry_msgs/msg/Twist` on ROS 2 Jazzy; `geometry_msgs/msg/TwistStamped` on ROS 2 Lyrical.
- `cmd_vel_unstamped`: Auxiliary teleop topic accepted when running under Lyrical.

### Multi-Robot Namespacing
Setting `base_controller.topic_prefix: robot1` relocates all firmware publishers and subscribers under `/robot1/*` and prefixes TF frame names (`robot1/base_link`, `robot1/odom`), allowing multiple robots to operate on a shared DDS domain without collision.

---

## 9. Docker, Platform Engineering & Permissions

### Container Engine Support
- **Podman**: Runs rootless by default with full user namespace isolation. Recommended for Fedora and RHEL.
- **Docker Engine (CE)**: Recommended for Raspberry Pi OS, Debian, and Ubuntu.
- **Ubuntu `docker.io` Trap**: The standard Ubuntu `docker.io` apt package lacks rootless helper utilities (`dockerd-rootless-setuptool.sh`). `scripts/install_docker.sh` installs official Docker CE packages to ensure non-root operation.

### Volume Ownership & Permissions
To prevent root-owned maps and logs when running under rootful Docker, the container entrypoint inspects the ownership of the mounted checkout and maps internal user IDs via `COCKPIT_UID` and `COCKPIT_GID`.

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

Linorobot2 Cockpit maintains three downstream forks to address critical bugs in upstream packages:

1. **[`hippo5329/micro_ros_platformio`](https://github.com/hippo5329/micro_ros_platformio)**:
   - *Problem*: Upstream clones micro-ROS repositories by branch at build time, mapping newer distros to unpinned `rolling` branches. This introduced unbounded memory growth that overflowed ESP32 `dram0_0_seg`.
   - *Fix*: Strictly pins each micro-ROS dependency to stable distro release tags and applies MTU 1024 optimizations.
2. **[`hippo5329/ldlidar_stl_ros2`](https://github.com/hippo5329/ldlidar_stl_ros2)**:
   - *Problem*: Upstream LD19 driver only supports serial TTY connections. Networked LiDARs or micro-ROS UDP streams fail with serial initialization errors.
   - *Fix*: Adds `comm_mode: udp_server`, `server_ip`, `server_port`, and `raw_scan_topic` subscription modes.
3. **[`hippo5329/arduino-pico`](https://github.com/hippo5329/arduino-pico)**:
   - *Problem*: Core1 watchdog race condition on RP2350 during 1200-baud DTR bootloader invocation.
   - *Fix*: Patches CDC core shutdown sequence to guarantee reliable software BOOTSEL entry without physical buttons.
