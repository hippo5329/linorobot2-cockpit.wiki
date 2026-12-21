# Web UI Guide

The Cockpit is a robotics supervisor in your web browser at `http://<robot-computer>:8000`. This page walks a beginner through a first run. Every control is described once, in [[Web UI Layout|Web-UI-Layout]]; the steps below link to the matching section there.

> **In This Guide:** [Quick Start Walkthrough](#quick-start-web-ui-walkthrough-beginners) · [Best Practices](#best-practices--habits) · [[Interface Layout Map|Web-UI-Layout]]

---

## Quick Start Web UI Walkthrough (Beginners)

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
Open `http://<robot-computer>:8000` with the access token once; see [[The access token|Installation-and-Docker#the-access-token]].

![Cockpit Header & Overview](images/01_cockpit_overview_header.png)

> [!TIP]
> **🚀 First thing to do: Click "Start 1-Click", switch to [Map Viewer (Step 11)](#step-11), and press "Connect"!**
> You do not need to configure pins, tune PID gains, or solder any wires before testing:
> 1. Click **🚀 Start 1-Click** in the header. With a board plugged in (RP2350, RP2040, ESP32, ESP32-S3, the UNO Q's STM32U585) or none at all (the **Sim MCU**), the run identifies the board, writes its configuration, starts the agent and bringup, checks the topic rates, then runs SLAM and Nav2: by default the robot maps by frontier exploration and returns to its start. The eight-manoeuvre drive suite runs at the end. The run belongs to the server: closing or refreshing the page does not stop it, and reopening re-attaches to the live progress. Details: [[The One-Click Pipeline|The-One-Click-Pipeline#the-six-stages]].
> 2. Switch to the **Map Viewer** tool tab (top right), [**Step 11**](#step-11), and click **Connect**.
> 3. **Watch the robot move on the canvas**: its footprint drives, the laser scan hits the walls, and the occupancy grid fills in.
>
> Once you've seen the run, go through the numbered tabs (1–11) below to describe your own hardware.

> [!WARNING]
> **On a real robot the 1-Click moves the robot by itself.** A real robot (built from a reference design, or with any pin assigned) is held until steps 1 to 5 of the **Real-robot bring-up** card on Hardware Tests have passed: sensors, battery, motors, wheel speed and LiDAR, for the parts it has ([[The bring-up checklist|Building-a-Real-Robot#the-bring-up-checklist]]). Once they have, the run drives it: SLAM, exploration and the goals. **Measure the drivetrain first (test_acc)** on the Operations tab is ticked by default, and `test_acc` drives every wheel at **full power**, with 1.0 m clear all round (more for a fast robot). Start asks you to confirm before a real robot's run, and **⏹ Abort** shows in the header while it goes. Put the robot on open floor and stay next to it.

The header's controls, status chips and settings drawer: [[Application Header|Web-UI-Layout#1-application-header]].

---

### Step 2: Tab 1 — MCU & Sim
Name your robot in the header first; everything you pick from here on is saved to it. Then pick a reference design (its controller side becomes your robot's, your chassis stays), or leave it at **No design** to run the board as a bare module with every device simulated. With no board plugged in and no robot of yours selected, the cockpit uses the Sim MCU robot (`bare_sim`); a robot of yours, real or a bare module, stays selected. See [[Tab 1: MCU & Sim|Web-UI-Layout#tab-1-mcu--sim-tab-mcu-sim--software-configuration]].

---

### Step 3: Tab 2 — Base
Enter the chassis type, wheel and body dimensions, and motor data; the physics HUD shows what the drivetrain can do. See [[Tab 2: Base|Web-UI-Layout#tab-2-base-tab-base--mechanical-chassis--kinematics]].

---

### Step 4: Tab 3 — Drive & Motors
Choose the motor driver and fix any wheel or encoder that runs backwards. See [[Tab 3: Drive & Motors|Web-UI-Layout#tab-3-drive--motors-tab-drive-motors--motor-driver-architecture]].

---

### Step 5: Tab 4 — Sensors
Probe the I2C bus, pick the LiDAR, and set up the battery monitor and sonar. See [[Tab 4: Sensors|Web-UI-Layout#tab-4-sensors-tab-sensors--perception--peripheral-sensors]].

---

### Step 6: Tab 5 — Pin Matrix
Assign the GPIOs, clear every error the safety inspector reports, and print the wiring table. See [[Tab 5: Pin Matrix|Web-UI-Layout#tab-5-pin-matrix-tab-pin-matrix--gpio-assignment--validation]].

---

### Step 7: Tab 6 — Hardware Tests
Enter the tool to check motors, encoders and sensors before ROS. Drives are refused on simulated wheels. See [[Tab 6: Hardware Tests|Web-UI-Layout#tab-6-hardware-tests-tab-hw-tests--the-tool-driven-from-the-page]].

---

### Step 8: Tab 7 — LiDAR / Scan
Run the LiDAR driver on its own and check the live scan. See [[Tab 7: LiDAR / Scan|Web-UI-Layout#tab-7-lidar--scan-tab-lidar--laser-radar-visualizer]].

---

### Step 9: Tab 8 — Bringup
Start the robot stack and run the health check on `/odom`, `/imu/data`, `/scan` and the TF chain. See [[Tab 8: Bringup|Web-UI-Layout#tab-8-bringup-tab-bringup--ros-2-lifecycle-supervisor]].

---

### Step 10: Tabs 9–11 — Teleop, SLAM & Nav, Operations
Drive the robot with the virtual gamepad ([[Tab 9|Web-UI-Layout#tab-9-teleop-tab-teleop--remote-driving-controls]]), map and navigate with SLAM, Nav2 and RViz in the browser ([[Tab 10|Web-UI-Layout#tab-10-slam--nav-tab-slam-nav--mapping--nav2-autonomy]]), and set up and rerun the 1-Click pipeline ([[Tab 11|Web-UI-Layout#tab-11-operations-tab-cockpit--1-click-autonomous-pipeline]]). On a real robot the 1-Click waits for the bring-up card's steps 1 to 5, and its **Measure the drivetrain first (test_acc)** box is ticked by default: untick it to keep the robot off full power.

---

<a id="step-11"></a>
### Step 11: Live Map Viewer & Navigation Goal Sending
Click **Map Viewer** (top right), then **Connect**. To send the robot somewhere, click **🎯 Nav Goal** and click/drag on the map; Nav2 plans around the obstacles. The viewer follows the goal (distance to go, ETA, recoveries) to its outcome, reached, aborted with Nav2's reason, or canceled, and **⏹ Cancel goal** stops it. See [[Map Viewer|Web-UI-Layout#map-viewer-tab-rosviz]].

![Live Map Viewer with Generated SLAM Map and LaserScan Overlay](images/11_map_viewer_fullscreen.png)

The other tool tabs (Secrets, Config Studio, Install): [[The 4 Tool Tabs|Web-UI-Layout#5-the-4-tool-tabs]].

---

## Best Practices & Habits

1. **Configure one subsystem at a time**, in the tab order (MCU ➔ Base ➔ Motors ➔ Sensors ➔ Pins ➔ Tests).
2. **Validate in simulation first**: use the Sim MCU or a bare module to check odometry, transforms and Nav2 before connecting motors. See [[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module]].
3. **Run the bringup health check** on Tab 8 before autonomous navigation: `/odom` and `/imu/data` should be near **50 Hz** and `/scan` near **10 Hz**.
4. **Save maps when finished**: click **Save map** on Tab 10 once the room is cleanly enclosed.

---

*Related Documentation:*
* [[Web UI Layout & Interface Architecture|Web-UI-Layout]]
* [[The One-Click Pipeline|The-One-Click-Pipeline]]
* [[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module]]
* [[Pin Matrix & Wiring Tables|Pin-Matrix-and-Wiring]]

---

Next: [[Web UI Layout|Web-UI-Layout]] (every tab, field and button).
