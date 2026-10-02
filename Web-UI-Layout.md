# Web UI Layout & Interface Architecture

> **Complete structural map of the Linorobot2 Cockpit web supervisor interface.**  
> Access the interface at **`http://<robot-computer>:8000`** in any web browser.

```mermaid
flowchart TD
    subgraph AppLayout["Linorobot2 Cockpit Web Interface Layout"]
        Header["1. Application Header (Brand, Version, Robot Selector, Git Branch, 1-Click Button, Status Chips, Settings)"]
        Banners["2. Global Banners (MCU Silicon Mismatch Warning & No-Board Amber Notification)"]
        NavTabs["3. Workflow & Tool Navigation Bar (Tabs 1–11 + 4 Tool Tabs)"]
        
        subgraph MainContent["4. Main Workspace (Active Tab Pane)"]
            direction LR
            W1["1. MCU & Sim<br/>(Software Config)"]
            W2["2. Base<br/>(Mechanical & HUD)"]
            W3["3. Drive & Motors<br/>(H-Bridge & Inv)"]
            W4["4. Sensors<br/>(I2C Probe & LiDAR)"]
            W5["5. Pin Matrix<br/>(GPIO Validation)"]
            W6["6. HW Tests<br/>(Diag & Console)"]
            W7["7. LiDAR / Scan<br/>(Polar Radar)"]
            W8["8. Bringup<br/>(ROS 2 & Rates)"]
            W9["9. Teleop<br/>(Virtual Joystick)"]
            W10["10. SLAM & Nav<br/>(Map & Nav2)"]
            W11["11. Operations<br/>(1-Click Pipeline)"]
            T1["Map Viewer<br/>(Rosbridge 2D)"]
            T2["Secrets<br/>(Wi-Fi Credentials)"]
            T3["Config Studio<br/>(YAML / URDF)"]
            T4["Install<br/>(Docker / Udev)"]
        end
        
        Dock["5. Output Dock (Slide-Up Live Command Console & Log Streamer)"]
        
        Header --> Banners --> NavTabs --> MainContent --> Dock
    end

    classDef hdr fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc;
    classDef main fill:#0f172a,stroke:#64748b,stroke-width:1px,color:#f8fafc;
    classDef tab fill:#1e1b4b,stroke:#818cf8,stroke-width:1px,color:#ffffff;
    classDef tool fill:#14532d,stroke:#4ade80,stroke-width:1px,color:#ffffff;
    classDef dock fill:#18181b,stroke:#f59e0b,stroke-width:2px,color:#ffffff;
    
    class Header hdr;
    class W1,W2,W3,W4,W5,W6,W7,W8,W9,W10,W11 tab;
    class T1,T2,T3,T4 tool;
    class Dock dock;
```

---

## 1. Application Header

The top header is fixed above all tabs and provides global status and controls:

![Cockpit Overview & Header](images/01_cockpit_overview_header.png)

```text
+---------------------------------------------------------------------------------------------------------------------------------------+
| [LOGO] Linorobot2 Cockpit [v2026.09] [Commit]      |  Robot: [linorobot2  v]  Branch: [main] [= name] [Start 1-Click]                  |
|                                                   |  MCU: [RP2350]  Agent: [online (o)]  Bringup: [ok (o)]  WS: [ready]  [Settings v]  |
+---------------------------------------------------------------------------------------------------------------------------------------+
```

### Brand, Logo & Version Badges
<img src="images/cockpit_logo.png" width="48" align="right" alt="Cockpit Logo" />

* **Cockpit HUD Insignia & Title**: Modern vector logo featuring an avionics telemetry reticle, dual forward LiDAR sweeps, flight attitude horizon wings with pitch ticks, and an autonomous rover heading vector.
* **Build Version Badge** (`#header-build-version`): Dynamically shows the release or developer build version (e.g. `v2026.09 (rc-20260927.3)`).
* **Git Version Badge** (`#git-version-badge`): Positioned immediately adjacent to the build version badge, displaying the short commit hash (`⎇ abc1234`) and dirty status. Clicking opens an interactive popover detailing active git branch, tracking remotes, and recent commits.

### Robot Configuration & Bringup Controls
* **🤖 Robot Selector** (`#hdr-robot-name`): The active robot profile. Editing this switches between configuration YAML files in `~/linorobot2-config/<robot>_config.yaml`. The dropdown caret (`#btn-robot-menu`) lists all existing robot configurations in the workspace.
* **⎇ Branch** (`#hdr-git-branch`): The active git branch of your configuration workspace. Pressing Enter switches branches; the caret menu (`#btn-branch-menu`) lists local git branches.
* **`= name` Button** (`#btn-branch-to-name`): Quick shortcut that creates/checks out a branch matching the active robot name.
* **🚀 Start 1-Click Button** (`#btn-header-start-pipeline`): Prominent primary call-to-action button featuring an indigo-to-cyan gradient (`#4f46e5` to `#06b6d4`) and glowing indigo shadow that triggers the full autonomous 1-click bringup pipeline directly from any tab.

### Live System Status Chips
* **🔌 Detected MCU** (`#hdr-detected-mcu-badge`): Real-time hardware USB scan result (e.g. `Raspberry Pi Pico 2 (RP2350)`, `ESP32`, or `No Board (Sim MCU)`). An adjacent pill displays the exact silicon/flash chip ID.
* **⚡ Agent Chip** (`#hdr-agent-pill`): Status of the `micro_ros_agent` process (`running`, `down`, `error`). The magnifying glass button (`#hdr-btn-agent-check`) verifies serial device port access and locks.
* **🚀 Bringup Chip** (`#hdr-bringup-pill`): Status of the ROS 2 robot stack (`running`, `down`).
* **📁 WS Chip** (`#hdr-workspace-pill`): ROS 2 and configuration workspace build status (`ready`, `building`, `missing`).
* **⚙ Settings ▾** (`#btn-hdr-settings`): Toggles the collapsible workflow settings drawer.

### Collapsible Settings Drawer
When toggled, reveals global environment parameters:
* **🌐 ROS 2 Distro**: Jazzy (24.04), Lyrical (26.04), Rolling, or Humble.
* **🛠️ Build Mode**: Auto, Native (Host), Docker, or Podman.
* **🚀 Sim/Real Mode**: Sim / Zero-Wiring (Default), Real Hardware, or Auto.
* **🤖 Agent Engine**: Auto, Docker Rootless, Podman + systemd, Podman Container, or Native.
* **📦 Container Registry**: Auto, Cluster/Private Cache, Docker Hub, or Custom `host:port`.

---

## 2. Global Banners

Positioned immediately below the header across the full width of the screen:

* **Hardware Mismatch Warning** (`#hdr-mcu-mismatch`, Red): Appears if the active robot configuration targets silicon different from the board plugged into USB (e.g., config expects `pico2` but USB detects `esp32`). Blocks dangerous flashing until resolved.
* **Sim MCU Active Notification** (`#hdr-no-board`, Amber): Appears when no physical microcontroller is plugged into USB. Informs the user that Cockpit is running in zero-wiring mode with the host-based Sim MCU.

---

## 3. Workflow & Tool Navigation Bar

```text
[ 1 MCU & Sim ] [ 2 Base ] [ 3 Drive & Motors ] [ 4 Sensors ] [ 5 Pin Matrix ] [ 6 HW Tests ] [ 7 LiDAR / Scan ] [ 8 Bringup ] [ 9 Teleop ] [ 10 SLAM & Nav ] [ 11 Operations ] | [ Map Viewer ] [ Secrets ] [ Config Studio ] [ Install ]
```

Tabs are ordered in the logical robot creation sequence (1 through 11), followed by standalone diagnostic and visualization tools on the right.

---

## 4. The 11 Workflow Tabs

### Tab 1: MCU & Sim (`#tab-mcu-sim`) — Software Configuration

![Tab 1: MCU & Sim](images/02_tab1_mcu_sim.png)

* **Microcontroller Discovery Card**: Displays auto-detected hardware silicon (`RP2350`, `RP2040`, `ESP32`, `ESP32-S3`), host USB device node (`/dev/ttyACM0`), and a **🔄 Re-scan Hardware** button.
* **Reference Build Presets Selector** (`#preset-select`): 1-click loading of validated hardware presets:
  - *Bare Module* (all pins unassigned, safe Sim Mode).
  - *Yahboom ESP32-S3 (YB-EET01 V2.0)*.
  - *Waveshare General Driver Board*.
  - *Raspberry Pi Pico 2 Mecanum*.
* **Sim Mode Preview Card**: Real-time status cards for simulated odometry (50 Hz), simulated IMU (50 Hz), and simulated LiDAR (10 Hz). Includes buttons to toggle Sim Mode off or jump directly to SLAM/Nav2 preview.
* **Microcontroller Target & Serial Connection**:
  - Target MCU selector (`pico2`, `pico2w`, `pico`, `picow`, `esp32`, `esp32s3`, `sim`).
  - Serial port input (`/dev/ttyACM0`) with USB device node chips.
  - micro-ROS baud rate (921,600, 1,500,000, 115,200).
  - ESP32-S3 console output channel (Native USB CDC vs UART0 bridge).
* **Simulated World Environment**:
  - World selector (`wall`: obstacle wall navigation test; `rooms`: 4-room exploration map; `map`: custom saved map raycasting).
  - Saved map YAML file path input.

---

### Tab 2: Base (`#tab-base`) — Mechanical Chassis & Kinematics

![Tab 2: Base](images/03_tab2_base_kinematics.png)

* **⚡ Live Kinematics Physics HUD**:
  - Dynamic headroom safety badge (e.g. `85% Headroom Safe`).
  - Primary kinematics metrics: Max linear speed, max angular rate ($\omega$), wheel circumference, ticks per meter.
  - **Motor Performance & Nav2 Budget**: True electro-mechanical calculation (torque-speed curve, gearbox efficiency, gear drag, battery voltage sag, bridge resistance) displaying achievable top speed, initial kick acceleration, settled sag acceleration, and stopping distance.
  - **Simulated `test_acc` Run Metrics**: Virtual acceleration run showing maximum velocity, acceleration time ($t_{90}$), and stopping distance.
  - **Nav2 Envelope Validator**: Automated checks ensuring Nav2 velocity smoother and controller parameters do not exceed physical motor limits.
* **Kinematics Base Type**: 2WD Differential Drive, 4WD Skid Steer, or 4WD Mecanum.
* **Robot Physical Geometry**: Wheel diameter, wheel separation (track width), and wheelbase (front-to-rear axle distance).
* **Body & Sensor Placement (URDF)**: Body length, width, height, body mass, tyre width, axle Z-offset, LiDAR position ($X, Y, Z, \text{Yaw}$), IMU position ($X, Y, Z$), and caster wheel toggles.
* **Motor Speed & Closed-Loop PID**: Motor rated RPM, encoder CPR, PID headroom ratio, and $K_P, K_I, K_D$ velocity control gains.
* **Motor Operating Voltages**: Nominal operating voltage (e.g. 24.0 V) and max power voltage (e.g. 12.0 V).
* **Load & Drivetrain Losses**: Total robot mass, gearbox efficiency factor ($0\text{–}1$), Coulomb gear drag, battery sag at stall, sag time constant ($\tau$), driver voltage drop, driver internal resistance, motor stall current, and driver current limits.
* **Nav2 Velocity Limits Auto-Tuning**: Toggle to auto-calculate Nav2 limits directly from the motor physics model upon save.

---

### Tab 3: Drive & Motors (`#tab-drive-motors`) — Motor Driver Architecture

![Tab 3: Drive & Motors](images/04_tab3_drive_motors.png)

* **H-Bridge Architecture Selector**:
  - `AT8236 / BTS7960`: 2 pins per motor (Dual PWM / IN_A + IN_B, recommended).
  - `GENERIC_2_IN`: 3 pins per motor (PWM enable + IN_A + IN_B) — L298N, TB6612FNG.
  - `GENERIC_1_IN`: 2 pins per motor (PWM speed + direction pin) — Cytron MD10C.
  - `ESC`: 1 pin per motor (RC servo PWM).
* **PWM Configuration**: PWM frequency (default 20,000 Hz for silent motors) and resolution (default 10 bits / 0–1023 duty cycle).
* **Motor Spin Inversion Toggles**: Individual checkboxes to reverse Motor 1 through Motor 4.
* **Encoder Counting Inversion Toggles**: Individual checkboxes to reverse Encoder 1 through Encoder 4.

---

### Tab 4: Sensors (`#tab-sensors`) — Perception & Peripheral Sensors

![Tab 4: Sensors](images/05_tab4_sensors_power.png)

* **I2C Bus Probe Card**: Scans the physical I2C bus (`WHO_AM_I` register read) and displays answering hardware (MPU6050, ICM-20948, ICM-42670-P, BMP280, AK09918, etc.).
* **LiDAR & Depth Camera Model Selectors**: Dropdown configuration for RPLiDAR, YDLidar, LD19/LD06, and Intel RealSense / Astra depth cameras.
* **Magnetometer & Heading Calibration**: Hard-iron offset entries ($X, Y, Z$), heading inversion toggle, and live compass orientation view.
* **Battery Monitor**: ADC pin, voltage divider resistor values ($R_1, R_2$), ADC reference voltage, and sag dip detection threshold.
* **Sonar / Ultrasonic Rangefinder**: Trigger and echo pin assignments, sonar count, and emergency obstacle safety distance threshold.

---

### Tab 5: Pin Matrix (`#tab-pin-matrix`) — GPIO Assignment & Validation

![Tab 5: Pin Matrix](images/06_tab5_pin_matrix.png)

* **Interactive Pin Matrix**: Form fields for every MCU pin:
  - Motors: PWM, Direction A, Direction B, Invert.
  - Encoders: Channel A, Channel B, Invert.
  - Communication: I2C (SDA, SCL), SPI (MOSI, MISO, SCK), Serial UART (TX, RX).
  - Peripherals: Battery ADC, Sonar Trigger/Echo, Status LED.
* **Real-Time Pin Conflict Validator**: Dynamic engine that inspects pin numbers against MCU silicon hardware constraints (e.g. ADC-only pins, flash-bound pins, I2C pin mappings) and flags duplicates with clear warnings.
* **Reference Comparison**: Quick comparison against Yahboom, Waveshare, and Pico 2 Mecanum reference tables.

---

### Tab 6: Hardware Tests (`#tab-hw-tests`) — Flash-Free Hardware Diagnostics

![Tab 6: Hardware Tests](images/07_tab6_hardware_tests.png)

* **Diagnostic App Switcher**: Switches firmware application mode via a 4 KB `env` partition write without reflashing:
  - `robot`: Normal micro-ROS robot application.
  - `test_motors`: Sequentially spins each wheel forward and reverse.
  - `test_encoders`: Prints live quadrature tick counts to verify wiring and polarity.
  - `test_sensors`: Streams raw accelerometer and gyroscope data.
  - `test_acc`: Evaluates real physical acceleration and stopping distance.
* **📡 Robot Serial Monitor**: Streams the board's serial console directly on the robot computer.
* **🔌 WebSerial Debug Monitor**: Connects the browser directly to a USB board via the WebSerial API (supported on Chrome/Edge on `localhost` or `https://`).
* **🔋 ESP32 ADC Calibration**: Automated DAC-to-ADC calibration curve generator with an interactive graph.

---

### Tab 7: LiDAR / Scan (`#tab-lidar`) — Laser Radar Visualizer

![Tab 7: LiDAR / Scan](images/08_tab7_lidar_scan.png)

* **Polar Radar Visualizer**: HTML5 Canvas rendering of live 360° laser scan points (`/scan` topic).
* **Transport Mode**: Serial direct driver, UDP network bridge, or simulated scan generator.
* **Scan Filter Configuration**: Angle minimum/maximum clipping, range minimum/maximum boundaries, and robot body footprint exclusion bounding box.

---

### Tab 8: Bringup (`#tab-bringup`) — ROS 2 Lifecycle Supervisor

![Tab 8: Bringup](images/09_tab8_bringup_telemetry.png)

* **ROS 2 Stack Controls**: Buttons to Start/Stop the micro-ROS agent, robot state publisher, EKF robot localization, and LiDAR drivers.
* **Topic Echo & Rate Monitor**: Real-time rate meters (Hz) and message counters for critical ROS 2 topics:
  - `/odom`: Wheel odometry (Target: 50.0 Hz).
  - `/imu/data_raw` or `/imu/data`: IMU telemetry (Target: 50.0 Hz).
  - `/scan`: Laser distance scan (Target: 10.0 Hz).
  - `/battery`: Battery voltage & state (Target: 1.0 Hz).
  - `/cmd_vel`: Velocity command feedback.
* **Health Check Badges**: Visual green/red indicators validating whether the hardware satisfies the autonomy stack's minimum rates.

---

### Tab 9: Teleop (`#tab-teleop`) — Remote Driving Controls

* **Virtual Touch Joystick**: On-screen dual-axis joystick for touchscreens and mouse control.
* **Keyboard Driving Controls**: On-screen keyboard legend supporting Arrow Keys and <kbd>W</kbd> / <kbd>A</kbd> / <kbd>S</kbd> / <kbd>D</kbd> driving.
* **Speed Sliders**: Real-time linear speed cap ($m/s$) and angular rotation speed cap ($rad/s$).
* **Gamepad Support**: Real-time indicator for connected USB or Bluetooth gamepads via HTML5 Gamepad API.
* **🛑 Emergency Stop**: Immediate command zeroing to halt robot motion instantly.

---

### Tab 10: SLAM & Nav (`#tab-slam-nav`) — Mapping & Nav2 Autonomy

![Tab 10: SLAM & Nav](images/10_tab10_slam_nav.png)

* **SLAM Toolbox Controls**: Launch online asynchronous SLAM, pause mapping, or serialize map state.
* **Nav2 Navigation Controls**: Activate Nav2 lifecycle, select global planners and local trajectory controllers.
* **Autonomous Exploration**: Start/stop automated frontier exploration (`--explore`).
* **Map Management**: Save generated SLAM maps directly to disk as `<map_name>.yaml` and `<map_name>.pgm`. Load existing saved maps for localization.
* **🖥️ In-Browser RViz Stream**: Embedded noVNC container view (port 6080) running native RViz with pre-configured SLAM or Navigation display layouts without installing ROS 2 on the client computer.

---

### Tab 11: Operations (`#tab-cockpit`) — 1-Click Autonomous Pipeline

* **Autonomous Pipeline Controls**: Run, pause, or abort the end-to-end mission pipeline (Detect MCU ➔ Flash ➔ Env Write ➔ Agent ➔ Topic Verification ➔ Qualification Drive ➔ SLAM ➔ Map Save ➔ Nav2).
* **Stage Checklist**: Live status indicators for all 6 automated bringup stages.
* **Systemd Autostart Service**: One-click installer to configure the cockpit and robot stack to boot automatically on computer power-up.
* **Whole-Stack Emergency Shutdown**: One-click termination of all ROS 2 nodes, agent containers, and background services.

---

## 5. The 4 Tool Tabs

### Map Viewer (`#tab-rosviz`)

![Map Viewer](images/11_map_viewer_fullscreen.png)

* **High-Performance 2D Canvas**: Connects over WebSocket (`rosbridge`) to render occupancy grid maps (`/map`), laser scan points, and robot pose.
* **True TF Composition**: Renders robot pose strictly in the `map` frame using the combined `/odom` + `map -> odom` TF tree correction, avoiding rotational drift.
* **Interactive Navigation**: Click anywhere on the map to set a 2D Nav2 goal pose with orientation.

### Secrets (`#tab-secrets`)
* **Wireless Credentials**: Configures Wi-Fi SSID and WPA2/WPA3 passphrase for wireless boards (Pico W, Pico 2 W, XRP, ESP32).
* **Privacy Isolation**: Writes directly to `~/linorobot2-config/secrets.yaml`. Kept completely outside the git repository to prevent accidental credential leakage.

### Config Studio (`#tab-settings`)
* **Raw YAML Editor**: Direct syntax-highlighted editor for `<robot>_config.yaml`.
* **C++ Firmware Header Preview**: Live generator showing the resulting `linorobot2_hardware_config.h` header that compiles into or configures firmware.
* **URDF & TF Visualizer**: Inspects the generated XML URDF description and coordinate transform hierarchy.

### Install (`#tab-install`)
* **System Setup Wizard**: Helpers to install rootless Docker Engine, configure user groups, and write host `udev` rules for serial devices and LiDAR bridges.
* **Container Image Management**: Pull, inspect, and update prebuilt Docker images for Jazzy and Lyrical.

---

## 6. Bottom Output Dock (`#dock-output`)

The bottom dock is accessible from all tabs:
* **Collapsible Console**: Collapses to a single-line summary bar showing the last log line; expands into a full terminal upon clicking or activity.
* **Live Streaming Output**: Streams real-time stdout and stderr from background tasks, flash operations, micro-ROS agent, and launch services.
* **Toolbar Controls**: Includes **Clear Console**, **Copy Logs to Clipboard**, and **Auto-Scroll** toggle.

---

## Related Documentation
* [[Web UI Complete Guide|Web-UI-Guide]] — Step-by-step user manual and beginner walkthrough.
* [[The One-Click Pipeline|The-One-Click-Pipeline]] — Deep-dive into the autonomous bringup engine.
* [[Pin Matrix & Wiring Tables|Pin-Matrix-and-Wiring]] — Hardware pinouts and safety rules.
* [[Built-In Simulator & Simulation Mode|Built-in-Simulator]] — Zero-wiring virtual simulation guide.
