# Web UI Guide

The Cockpit is a unified robotics supervisor in your web browser at `http://<robot-computer>:8000`. The top header stays pinned with live system status and 1-Click controls; the numbered tabs below guide you through the robot creation sequence from bare silicon to autonomous navigation.

> **In This Guide:** [Visual Beginner Walkthrough](#-visual-beginner-walkthrough-from-zero-to-autonomous-navigation) · [Header & System HUD](#the-header--system-hud) · [Detailed Tab Walkthrough (1–11)](#detailed-tab-walkthrough) · [Stand-Alone Visualization Tools](#standalone-visualization-tools) · [Best Practices](#best-practices--habits) · [[Interface Layout Map|Web-UI-Layout]]

---

## 🚀 Visual Beginner Walkthrough (From Zero to Autonomous Navigation)

Follow this visual step-by-step walkthrough to configure, qualify, and navigate your robot:

```mermaid
flowchart LR
    A["1. Connect<br/>Open Web UI"] --> B["2. 1-Click<br/>Click Start 1-Click"]
    B --> C["3. Map Viewer<br/>Switch Tab & Connect"]
    C --> D["4. Watch Live<br/>Robot Moving & SLAM"]
    D --> E["5. Explore Tabs<br/>Tabs 1–11 Hardware Tuning"]
    classDef s fill:#0b3b8c,stroke:#7db8ff,stroke-width:2px,color:#fff,font-weight:bold;
    class A,B,C,D,E s;
```

---

### Step 1: Open the Cockpit & Try 1-Click First!
Open your browser to:
```text
http://<robot-computer>:8000/?token=YOUR_TOKEN_HERE
```
*(The token is printed when running `docker compose logs | grep token`. Entering it once authenticates your browser).*

![Cockpit Header & Overview](images/01_cockpit_overview_header.png)

> [!TIP]
> **🚀 First thing to do: Click "Start 1-Click", switch to [Map Viewer (Step 11)](#step-11), and press "Connect"!**
> You do not need to configure pins, tune PID gains, or solder any wires before testing:
> 1. Click the prominent blue **🚀 Start 1-Click** button in the header right away. Whether you have a physical board plugged in (RP2350, RP2040, ESP32, ESP32-S3) or are running zero-wiring **Sim MCU** mode, Cockpit automatically identifies the silicon, writes the configuration, boots `micro_ros_agent`, verifies 50 Hz topic rates, executes a 6-manoeuvre drive qualification suite, and starts SLAM Toolbox & Nav2.
> 2. Immediately switch to the **Map Viewer** tool tab (top right) — jump directly to [**Step 11: Live Map Viewer**](#step-11) — and click **Connect**.
> 3. **Watch the robot moving live on the canvas!** You will see the robot footprint drive in real-time, raycast laser scans against obstacle walls, construct the occupancy grid map, and return home autonomously.
> 
> Once you've experienced the automated live autonomy run, explore the numbered workflow tabs (1–11) below to customize your specific hardware configuration.

* **Cockpit HUD Insignia & Version Badge**: Displays the telemetry reticle, radar arcs, and active build version badge (e.g. `v2026.09 (rc-20260927.3)`).
* **Robot & Branch Selector**: Switch between active robot profiles and git branches.
* **🚀 Start 1-Click Button**: Triggers the entire automated bringup and qualification pipeline.
* **Live Status Chips**: Real-time indicators for **Detected MCU**, **Micro-ROS Agent**, **Bringup**, and **Workspace**.

---

### Step 2: Tab 1 — MCU Architecture, Presets & Simulation Mode
Click **1. MCU & Sim** to configure your controller hardware:

![Tab 1: MCU Architecture & Sim Mode](images/02_tab1_mcu_sim.png)

1. **Automatic MCU Discovery**: Cockpit probes your USB ports and highlights the connected microcontroller (e.g., Raspberry Pi Pico 2 W RP2350, Pico W RP2040, SparkFun XRP RP2350B, ESP32, or ESP32-S3).
2. **Zero-Wiring Sim MCU**: If no microcontroller is plugged in, Cockpit activates **Sim MCU** mode automatically. You can explore the complete SLAM and navigation stack without any physical hardware!
3. **Reference Builds Dropdown**: Load turnkey factory presets for popular robot platforms (Yahboom ESP32-S3, Waveshare General Driver Board, or Raspberry Pi Pico 2 Mecanum). The SparkFun XRP kit, whose mirrored encoder a preset cannot express, is a ready robot config, `xrp_config.yaml`: a new config folder starts with it in the Robot selector, and an existing one gets it by copying the file from the repository's `config/reference/` into `~/linorobot2-config/`.
4. **Transport & Serial Console**: Select Micro-ROS serial baud rates (e.g., 921,600 baud) or, on an ESP32, Wi-Fi UDP networking. RP2 boards use serial, with Wi-Fi for syslog and OTA.

---

### Step 3: Tab 2 — Mechanical Chassis, Kinematics & Physics HUD
Click **2. Base** to specify robot geometry and mechanical properties:

![Tab 2: Base Kinematics & Physics HUD](images/03_tab2_base_kinematics.png)

1. **Drive Kinematics**: Choose between **Differential Drive (2WD)**, **4WD Skid Steer**, or **4WD Mecanum**.
2. **⚡ Live Kinematics Physics HUD**: The real-time physics calculator computes achievable top speed, linear acceleration, gear drag, and stopping distance based on motor electrical models, gearbox efficiency, and battery voltage sag.
3. **Dimensions & URDF Offsets**: Enter wheel diameter, track width (wheel separation), wheelbase, and LiDAR mounting offsets ($X, Y, Z$).
4. **Auto-Tune Nav2 Limits**: Checking this automatically optimizes Nav2 controller velocity and acceleration limits to match your hardware's safe operating envelope.

---

### Step 4: Tab 3 — Drive Motors, Inversion Switches & Velocity PID
Click **3. Drive & Motors** to configure motor driver hardware:

![Tab 3: Drive Motors & PID Tuning](images/04_tab3_drive_motors.png)

1. **Driver Architecture**: Select your H-bridge architecture:
   - `AT8236 / BTS7960`: 2 pins per motor (Dual PWM / IN_A + IN_B, recommended).
   - `GENERIC_2_IN`: 3 pins per motor (PWM enable + IN_A + IN_B) — L298N, TB6612FNG.
   - `GENERIC_1_IN`: 2 pins per motor (PWM speed + direction pin) — Cytron MD10C.
2. **Direction Inversion Switches**: Reverse individual motor directions or encoder counting polarities directly from the UI without swapping physical wires.
3. **Closed-Loop Velocity PID**: Adjust $K_P, K_I, K_D$ velocity gains with interactive sliders.

---

### Step 5: Tab 4 — Perception Sensors, I2C Bus & Battery Protection
Click **4. Sensors** to set up environmental sensors and power management:

![Tab 4: Sensors & Power Management](images/05_tab4_sensors_power.png)

1. **⚡ Auto-Detect Sensors**: Scans the physical I2C bus (`WHO_AM_I` register) to identify connected IMUs (MPU6050, ICM-20948, ICM-42670-P) and barometers (BMP280).
2. **LiDAR Model**: Choose your LiDAR model (LD19 / D300 / STL27L, RPLiDAR A1/A2/A3, YDLidar) and transport (Serial direct or UDP network bridge).
3. **Battery Monitor & Sag Guard**: Configure voltage divider resistors ($R_1, R_2$) and the **Sag Dip Threshold** (default 2%) to filter out transient motor startup dips from genuine low-battery warnings.
4. **Sonar Distance Safety**: Assign ultrasonic trigger/echo pins and configure emergency obstacle braking distances.

---

### Step 6: Tab 5 — Interactive Pin Matrix & Conflict Guard
Click **5. Pin Matrix** to assign and validate microcontroller GPIOs:

![Tab 5: Interactive Pin Matrix & Wiring Table](images/06_tab5_pin_matrix.png)

1. **Hardware Conflict Validation**: Dynamically detects pin collisions, invalid ADC pins, or reserved bootloader pins (e.g. flash pins on ESP32 or crystal pins on RP2040/RP2350).
2. **Smart Auto-Assign**: Automatically maps pins to valid hardware PWM and timer channels for your selected board.
3. **🔌 Wiring Table**: Generates a clear, printable connection table mapping MCU pin numbers to motor drivers, encoders, and sensors.

---

### Step 7: Tab 6 — Zero-Flash Diagnostics & Hardware Tests
Click **6. Hardware Tests** to test subsystems before launching ROS:

![Tab 6: Step-by-Step Hardware Validation](images/07_tab6_hardware_tests.png)

1. **Zero-Flash Diagnostic Switcher**: Changes application modes via a 4 KB flash `env` partition write without compiling or reflashing:
   - `test_motors`: Spins each wheel sequentially to confirm wiring and direction.
   - `test_encoders`: Live quadrature tick counter to verify encoder counts.
   - `test_sensors`: I2C bus scan and live accelerometer/gyroscope readings.
   - `test_acc`: Dynamic acceleration profiler measuring physical motor response.
2. **📡 Robot Serial Monitor**: View real-time diagnostic output from the microcontroller's serial port.
3. **🔋 ESP32 ADC Calibration**: Automated DAC-to-ADC calibration curve generator for accurate battery monitoring.

---

### Step 8: Tab 7 — LiDAR Radar Visualizer & Scan Filtering
Click **7. LiDAR / Scan** to verify laser range data:

![Tab 7: LiDAR / Scan Telemetry](images/08_tab7_lidar_scan.png)

1. **Polar Radar Visualizer**: High-refresh HTML5 Canvas showing 360° laser return points.
2. **Filtering & Footprint Exclusion**: Set minimum/maximum range limits and configure body footprint bounding boxes to exclude the robot's own chassis and wheels from laser returns.

---

### Step 9: Tab 8 — ROS 2 Bringup Lifecycle & Live Topic Rates
Click **8. Bringup** to launch the ROS 2 autonomy stack:

![Tab 8: Bringup & Live ROS 2 Rates](images/09_tab8_bringup_telemetry.png)

1. **Stack Lifecycle Controls**: Launch or stop `micro_ros_agent`, `robot_state_publisher`, and EKF sensor fusion with one click.
2. **Real-Time Topic Rate Monitor**: Inspect live message frequencies:
   - `/odom`: Wheel odometry (**Target: 50.0 Hz**).
   - `/imu/data_raw`: Inertial telemetry (**Target: 50.0 Hz**).
   - `/scan`: Laser distance scans (**Target: 10.0 Hz**).
   - `/battery`: Voltage & state (**Target: 1.0 Hz**).
3. **Health Check Indicators**: Green chips confirm your hardware satisfies all minimum rate requirements for SLAM and Nav2.

---

### Step 10: Tab 10 — SLAM, Nav2 Autonomy & AI Tuning
Click **10. SLAM & Nav** to configure mapping and autonomous navigation:

![Tab 10: SLAM, Nav2 & AI Tuning](images/10_tab10_slam_nav.png)

1. **SLAM Toolbox Lifecycle**: Start online asynchronous SLAM mapping with real-time loop closure.
2. **Autonomous Exploration**: Enable automated frontier exploration (`--explore`) to let the robot discover and map unknown rooms independently.
3. **AI Navigation Tuning Presets**: One-click solutions for common robotics challenges (e.g. *80cm Doorway Hesitation*, *Stop Goal Oscillation*, *Mecanum Strafe Tuning*, *Ghost Obstacle Clearing*).
4. **Map Management**: Save generated SLAM maps directly to disk (`.yaml` + `.pgm`) or load existing maps for pure localization.
5. **🖥️ In-Browser RViz**: Embedded noVNC display running full RViz with preloaded SLAM/Nav2 layouts inside the browser.

---

<a id="step-11"></a>
### Step 11: Live Map Viewer & Navigation Goal Sending
Click **Map Viewer** (top right tool tab) for real-time 2D occupancy grid visualization:

![Live Map Viewer with Generated SLAM Map and LaserScan Overlay](images/11_map_viewer_fullscreen.png)

1. **Generated SLAM Map Canvas**: Displays the real-time occupancy grid generated by SLAM Toolbox during the 1-Click bringup and qualification run. The black boundary lines trace room perimeter walls and the central obstacle wall, free space is rendered in crisp white, and live red dots indicate active LiDAR laser scan returns.
2. **True Map-Frame Coordinate Composition**: Renders the robot footprint (blue circle with yellow heading indicator) strictly in the global `map` coordinate frame using `/odom` composed with the `map -> odom` transform, preventing rotational drift.
3. **Interactive Navigation Goals**: Click **Nav Goal** (`/goal_pose`) and click/drag anywhere on the generated map to dispatch a 2D Nav2 goal pose with heading. Nav2 automatically calculates an obstacle-free global path around the obstacle wall and drives the robot safely to the destination.

---

## The Header & System HUD

The header is fixed above all tabs and provides global status and controls:
- **Robot Profile**: Switch active robot YAML configurations in `~/linorobot2-config/`.
- **Branch Selector**: Switch or create git branches for your robot configurations.
- **🚀 Start 1-Click Button**: Runs the complete end-to-end qualification and bringup pipeline.
- **Status Chips**:
  - **Detected MCU**: Green when microcontroller is detected over USB (or amber in Sim MCU mode).
  - **Agent**: Shows `micro_ros_agent` process health.
  - **Bringup**: Shows ROS 2 robot stack lifecycle state.
  - **WS (Workspace)**: Configuration and ROS workspace readiness.
- **Settings ▾ Drawer**: Configures ROS distro (Jazzy / Lyrical), build mode (Docker / Podman / Native), and image registries.
- **Output Dock**: Slides up from the bottom of the screen to stream live command execution and serial logs.

---

## Standalone Visualization Tools

- **Map Viewer**: Lightweight 2D canvas over `rosbridge` for fast, responsive map viewing and goal dispatch without GPU overhead.
- **In-Browser RViz (Tab 10)**: Virtual X11 display streamed via noVNC (port 6080) for 3D costmap and TF tree debugging.
- **Config Studio**: Inspect generated C++ firmware headers (`linorobot2_hardware_config.h`), URDF robot models, and raw YAML configurations.
- **Secrets**: Secure entry for Wi-Fi SSID and passphrases stored in uncommitted `~/linorobot2-config/secrets.yaml`.
- **Install**: System-level utilities for configuring rootless Docker, systemd boot autostart, and USB udev rules.

---

## Best Practices & Habits

1. **Configure One Subsystem at a Time**: Use the numbered workflow order (MCU ➔ Base ➔ Motors ➔ Sensors ➔ Pins ➔ Tests).
2. **Validate in Sim Mode First**: Use Sim MCU or bare module simulation mode to verify that odometry, transforms, and Nav2 work before connecting motors.
3. **Watch the Bringup Topic Rates**: Always ensure `/odom` and `/imu/data_raw` publish at **50.0 Hz** and `/scan` at **10.0 Hz** on Tab 8 before enabling autonomous navigation.
4. **Save Maps When Finished**: Remember to click **Save Map** in Tab 10 once your room boundary is cleanly enclosed.

---

*Related Documentation:*
* [[Web UI Layout & Interface Architecture|Web-UI-Layout]]
* [[The One-Click Pipeline|The-One-Click-Pipeline]]
* [[Built-In Simulator & Simulation Mode|Built-in-Simulator]]
* [[Pin Matrix & Wiring Tables|Pin-Matrix-and-Wiring]]
