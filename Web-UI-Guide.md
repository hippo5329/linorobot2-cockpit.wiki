# Web UI Guide

The cockpit is one page in your browser at `http://<robot-computer>:8000`. The header stays
put; the numbered tabs below it are the build workflow, in order, and the un-numbered tabs on
the right are tools you reach when you need them.

## The header

- **Robot** (top-left) — the config that 1-Click runs. **This is the selector that matters:**
  it names the base controller, so it must match the board you plugged in.
- **Reference Build** — loads a shipped example config's fields into the form. It changes
  nothing on the board until you press **Save & Regenerate Header**.
- **Start 1-Click** — runs [[the pipeline|The-One-Click-Pipeline]].
- **Status chips** — Detected MCU, Agent, Bringup, WS (workspace). At rest Agent and Bringup
  read *down*; that is normal before a run.
- **Settings ▾** — ROS distro, build and registry options you set once.
- **Output** dock (bottom) — the live console. It stays collapsed to one line and expands on
  activity; open it to watch a run or read a flash error.

## The workflow tabs

| # | Tab | What you do here |
|---|---|---|
| 1 | **Base & MCU** | Pick kinematics (2WD / 4WD / mecanum), wheel size, gearing, rated RPM; see the [[Simulation Mode\|Simulation-Mode-and-the-Bare-Module]] preview card |
| 2 | **Drive & Motors** | Motor driver type (BTS7960, L298N/TB6612…), PID, motor invert |
| 3 | **Sensors** | IMU, magnetometer, barometer, battery, sonar — real, `SIM`, or absent |
| 4 | **Pin Matrix** | Assign GPIOs; validation and the [[wiring chart\|Pin-Matrix-and-Wiring]] |
| 5 | **Hardware Tests** | Switch to a diagnostic application (an env write, not a reflash), monitor the serial console, [[ADC calibration\|ADC-Calibration-ESP32]] with the curve drawn as a chart |
| 6 | **LiDAR / Scan** | LiDAR model and how the scan reaches ROS (serial, UDP, on-board topic) |
| 7 | **Bringup** | Start/stop the ROS 2 stack; watch the topic rates |
| 8 | **Teleop** | Drive the robot from the browser |
| 9 | **SLAM & Nav** | SLAM and Nav2 controls, goal sending |
| 10 | **Operations** | 1-Click, autostart-on-boot, whole-stack start/stop. Its base-controller selector follows the **Robot** selector in the header, so the board it runs is the one the active robot names |

## The tool tabs

- **Map Viewer** — the live map and robot pose over rosbridge; no RViz needed. It draws in the
  **`map`** frame: the pose comes from `/odom` composed with the `map -> odom` correction SLAM
  publishes on `/tf`, not from `/odom` alone. That distinction is visible — a viewer that skips
  it draws the live scan rotated off the walls it has just mapped (see
  [[Troubleshooting|Troubleshooting]]). The counter line shows how many `map -> odom` updates
  have arrived; if it stays at 0 the map is there but nothing is localising on it.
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
