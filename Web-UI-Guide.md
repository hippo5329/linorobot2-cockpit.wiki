# Web UI Guide

The cockpit is one page in your browser at `http://<robot-computer>:8000`. The header stays
put; the numbered tabs below it are the build workflow, in order, and the un-numbered tabs on
the right are tools you reach when you need them.

> **In This Guide:** [5-Minute Quick Start Walkthrough](#quick-start-web-ui-walkthrough-beginners) · [Header & Status Chips](#the-header) · [Workflow Tabs (1–11)](#the-workflow-tabs) · [Tool Tabs (Map Viewer, RViz, Config Studio)](#the-tool-tabs) · [[Detailed Layout & Component Map|Web-UI-Layout]] · [Workflow Habits](#the-one-habit-worth-keeping)

## 🚀 Quick Start Web UI Walkthrough (Beginners)

Follow this 5-minute walkthrough to get your robot running from zero to a mapped space:

```mermaid
flowchart LR
    A["1. Connect<br/>Open Web UI"] --> B["2. One-Click<br/>Click Start 1-Click"]
    B --> C["3. Monitor<br/>Watch Green Chips"]
    C --> D["4. Map Viewer<br/>Watch Live SLAM"]
    D --> E["5. Teleop & Nav<br/>Drive & Send Goals"]
    E --> F["6. Save Map<br/>Store YAML / PGM"]
    classDef s fill:#0b3b8c,stroke:#7db8ff,stroke-width:2px,color:#fff,font-weight:bold;
    class A,B,C,D,E,F s;
```

### Step 1: Open the Cockpit
Open your browser to:
```text
http://<robot-computer>:8000/?token=YOUR_TOKEN_HERE
```
*(The token link is printed when you run `docker compose logs | grep token`. Opening it once saves the token in your browser.)*

### Step 2: Automatic Board Detection
Look at the top header:
- The **Detected MCU** chip displays your plugged-in board (e.g., `RP2350`, `RP2040`, `ESP32`, `ESP32-S3`).
- If no microcontroller is plugged in, the cockpit automatically activates **Sim MCU** (simulated odometry and sensors on the host CPU). No manual board selection is required for your first run!

### Step 3: Launch with "Start 1-Click"
Click the **Start 1-Click** button (indigo-to-cyan gradient) in the top bar.
The cockpit executes the entire bringup sequence automatically:
1. Validates your robot configuration.
2. Flashes matching release firmware (if needed) and writes the 4 KB runtime `env` partition.
3. Starts `micro_ros_agent` and verifies topic rates (`/odom`, `/imu/data`, `/scan`).
4. Executes the automated drive qualification suite (8 manoeuvres verifying motor responses).
5. Boots SLAM Toolbox and Nav2.

### Step 4: Watch Live Telemetry & Status
- The status chips in the header turn green: **MCU: connected**, **Agent: up**, **Bringup: up**, **WS: active**.
- The **Output dock** at the bottom of the screen expands to stream real-time logs and test progress.

### Step 5: View the Live Map
Switch to the **Map Viewer** tab:
- You will see the 2D occupancy grid map being generated live as the LiDAR scans the environment.
- The robot's position and orientation update in real time in the global `map` frame.

### Step 6: Drive with Teleoperation
Switch to the **Teleop** tab:
- Use the virtual on-screen joystick or keyboard keys (**W/A/S/D** or arrow keys) to drive the robot around.
- As you navigate through the room, SLAM Toolbox expands the map boundaries and fills in obstacles.

### Step 7: Send Autonomous Navigation Goals
In the **Map Viewer** or **SLAM & Nav** tab:
- Click anywhere on the map to set a 2D navigation goal.
- Nav2 computes an obstacle-free trajectory (shown as a colored path line) and autonomously drives the robot to the target pose.

### Step 8: Save Your Map
Once you have mapped your room:
- In the **SLAM & Nav** tab (or Map Viewer), click **Save Map**.
- The map files (`<name>.yaml` and `<name>.pgm`) are saved directly into `~/linorobot2-config/maps/` on your robot computer for future autonomous navigation.

---

## The header

- **Robot** (top-left) — the active robot configuration. The cockpit automatically detects your connected MCU (or selects **Sim MCU** if none is connected).
- **Build & Git Badges** (`v...` and `⎇ ...`) — displays the active deployment build version badge and live git revision popover.
- **Git Branch Selector** — switch or create git branches directly from the header, with the `= name` shortcut button.
- **Start 1-Click** (indigo-to-cyan gradient button) — runs [[the full autonomous pipeline|The-One-Click-Pipeline]] directly from any tab.
- **Status chips** — Detected MCU, Agent, Bringup, WS (workspace). At rest Agent and Bringup read *down*; that is normal before a run.
- **Settings ▾** — ROS distro, build and registry options you set once.
- **Output** dock (bottom) — the live console. It stays collapsed to one line and expands on activity; open it to watch a run or read a flash error.

*(Note: Turnkey **Reference Build** presets are located on **Tab 1: MCU & Sim**, providing unified hardware and simulation setup).*

## The workflow tabs

| # | Tab | What you do here |
|---|---|---|
| 1 | **MCU & Sim** | **Software Configuration**: Pick or auto-detect the base microcontroller (RP2350 Pico 2, RP2040 Pico, ESP32, ESP32-S3) or run in pure software via **Sim MCU**. Load pre-tuned **Reference Builds** (Yahboom, Waveshare, Pico 2 Mecanum), configure serial or Wi-Fi (UDP) transport, baud rates, and serial console debug output. Toggle firmware simulation mode flags and select the simulated world environment map. |
| 2 | **Base** | **Mechanical Settings**: Select base kinematics (differential drive 2WD, 4WD skid steer, or omnidirectional 4WD mecanum). View live Kinematics Physics HUD, configure robot physical dimensions, wheel diameters, track width, wheelbase, and URDF mounting offsets. Set motor rated RPM, encoder CPR, battery operating voltage limits, drivetrain friction losses, and Nav2 auto-tuning velocity limits. |
| 3 | **Drive & Motors** | Motor driver type (AT8236, BTS7960, L298N/TB6612…), PID, motor invert |
| 4 | **Sensors** | IMU, magnetometer and barometer are detected at boot: every driver is in every image. The barometer defaults to **Auto** (publish a BMP280/BME280 if one answers); **Off** saves bandwidth. Battery and sonar are wiring you describe. Simulated IMU, magnetometer, wheels, LD19, barometer, sonar and battery are toggles. The battery's **Sag Dip Threshold** (default 2 %) sets how far below the average a reading counts as a dip, to rule out a noisy divider |
| 5 | **Pin Matrix** | Assign GPIOs; validation and the [[wiring chart\|Pin-Matrix-and-Wiring]] |
| 6 | **Hardware Tests** | Switch to a diagnostic application (an env write, not a reflash), watch the board's serial console with **📡 Monitor** (read on the robot computer), [[ADC calibration\|ADC-Calibration-ESP32]] with the curve drawn as a chart. The Serial Debug Monitor card below it opens a port on *your* computer instead, which browsers allow only on `https://` or `http://localhost` |
| 7 | **LiDAR / Scan** | LiDAR model and how the scan reaches ROS (serial, UDP, on-board topic) |
| 8 | **Bringup** | Start/stop the ROS 2 stack; watch the topic rates |
| 9 | **Teleop** | Drive the robot from the browser |
| 10 | **SLAM & Nav** | SLAM and Nav2 controls, goal sending, and **RViz in the browser**: RViz runs on the robot computer against a virtual display and is served over noVNC (port 6080) with the SLAM or navigation layout preloaded. It is a full Qt/OpenGL app, so it costs real CPU on a small board; the Map Viewer is the cheap view |
| 11 | **Operations** | 1-Click, autostart-on-boot, whole-stack start/stop. Its base-controller selector follows the **Robot** selector in the header, so the board it runs is the one the active robot names |

## The tool tabs

- **Map Viewer** — the live map and robot pose over rosbridge; no RViz needed. It draws in the
  **`map`** frame: the pose comes from `/odom` composed with the `map -> odom` correction SLAM
  publishes on `/tf`, not from `/odom` alone. That distinction is visible — a viewer that skips
  it draws the live scan rotated off the walls it has just mapped (see
  [[Troubleshooting|Troubleshooting]]). The counter line shows how many `map -> odom` updates
  have arrived; if it stays at 0 the map is there but nothing is localising on it.
- **RViz on another computer** — not a tab: on a machine with a screen on the robot's network,
  `docker compose --profile rviz run --rm rviz` (add `--config slam` for the SLAM layout) runs
  RViz from the same image and joins the robot's graph with the same domain and Fast DDS profile.
- **Secrets** — Wi-Fi credentials for Wi-Fi boards, written to `secrets.yaml` (never committed).
- **Config Studio** — the raw config, the generated header and URDF, and the reference builds.
- **Install** — one-time setup helpers (boot autostart, Docker).

## The one habit worth keeping

The workflow is designed for **one subsystem at a time**. A bare board already runs the whole
pipeline in simulation mode, so wire and configure one part — IMU, then battery, then a motor driver,
then encoders, then motors, then the LiDAR — set only that part's fields, press **Save &
Regenerate Header**, and re-deploy. A half-built robot still flashes and runs.

---

Next: [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]].
