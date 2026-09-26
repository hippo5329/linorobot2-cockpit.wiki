# Built-In Simulator & Simulation Mode

> **Realistic electro-mechanical physics and sensor simulation built directly into microcontroller firmware and the host Sim MCU.**

Traditional robotics requires high-overhead 3D physics engines (Gazebo, Webots, Isaac Sim) on a desktop workstation. Linorobot2 Cockpit takes a fundamentally different approach: **the simulator is built right into the microcontroller firmware** (and the software **Sim MCU** on the host).

A bare $5 microcontroller board with zero wiring plugged into a Raspberry Pi runs real micro-ROS and qualifies the entire estimation, SLAM, and autonomous navigation stack before you solder a single wire.

> **In This Guide:** [Simulated Sensor Suite](#the-simulated-sensor-suite) · [Electro-Mechanical DC Motor Physics](#the-simulated-wheels-real-dc-motor-physics) · [Kinematics Across All Drivetrains](#kinematics-across-all-drivetrains) · [The Sim MCU (Zero-Hardware Host Simulation)](#the-whole-stack-with-no-board-at-all-the-sim-mcu) · [Building Up Hardware Step-by-Step](#building-up-from-a-bare-board) · [Drivetrain Power & Margin Inspection](#ask-what-the-motors-can-do-without-flashing)

![Base & MCU tab with the Simulation Mode preview](images/base_mcu_fake_mode.jpg)

---

## The Simulated Sensor Suite

When Simulation Mode is enabled, the firmware synthesizes realistic ROS 2 topics:

- **Simulated Odometry (`use_sim_wheel`):** Software kinematics with real motor inertia, driven by commands on `/cmd_vel` and published as `/odom/unfiltered`.
- **Simulated 6-DOF IMU & Magnetometer (`use_sim_imu`, `use_sim_mag`):** Acceleration, angular velocity, and magnetic field vectors generated without physical I2C traffic, published as `/imu/data` and `/imu/mag`.
- **Virtual Room LiDAR Scan (`use_sim_ld19`):** A 10×6 m virtual room with an interior wall obstacle, raycast from the robot's simulated pose and published on `/scan`.
- **Ultrasonic Sonar (`use_sim_sonar`):** A 30° field-of-view forward cone that measures virtual room walls and drives the firmware's hardware safety emergency stop.
- **Barometer (`use_sim_env`):** Ambient atmospheric pressure and temperature published on `/env`.
- **Battery Voltage (`use_sim_battery`):** Simulates battery discharge and internal resistance drop. The pack sags under motor acceleration loads and recovers dynamically. Published at 1 Hz on `/battery`.

### Sensor Noise Calibrated to Real Datasheets

A noise-free simulated sensor makes estimation filters look better than they perform on hardware. Cockpit models:
- **Sensor noise sized to median datasheet variances** of real supported parts (LSM6DSOX, MPU6050, etc.). The covariance each topic publishes is derived mathematically from that noise.
- **Magnetometer Hard-Iron Offset:** Synthesizes an intentional hard-iron offset vector ($[6.0, -4.0, 2.5]\,\mu\text{T}$) so that `robot_calibration`'s `magnetometer_calibration` has a real offset to discover. Left uncorrected, this built-in offset introduces ~7.4° of heading drift at rest. See [[Magnetometer Calibration|Heading-and-Magnetometer-Calibration]].

---

## The Simulated Wheels: Real DC Motor Physics

`use_sim_wheel` does not simply ramp toward the commanded speed. It models a true **brushed DC gear motor** with electrical and mechanical losses:

| Parameter | Env Key | Physics Phenomenon |
|---|---|---|
| **Torque–Speed Curve** | — | Motor torque falls linearly from stall to no-load speed ($T = T_{\text{stall}} (1 - \omega / \omega_{\text{no-load}})$). Acceleration peaks from rest and decays as speed approaches maximum. |
| **Gearbox Efficiency** | `gear_efficiency` | Spur gear friction (typically returns 70–80% of input torque). |
| **Gear Drag** | `gear_drag_rpm` | Coulomb friction in gear teeth. Roughly constant, explaining why unpowered gear motors stop quickly rather than coasting. |
| **Battery Voltage Sag** | `battery_sag`, `battery_sag_tau_ms` | Battery internal resistance ($V_{\text{sag}} = I_{\text{load}} R_{\text{int}}$). Voltage sags under multi-motor stall and recovers with lag time constant $\tau$. |
| **H-Bridge Driver Losses** | `driver_drop`, `driver_resistance` | Semiconductor junction drop plus internal MOSFET channel resistance. |
| **Current Limiter** | `motor_stall_amps`, `driver_current_limit` | Hardware motor driver current chopping. Caps torque from rest. |
| **Robot Mass** | `robot_mass` | Inertial load ($F = ma$ and $T = I\alpha$). A 12 kg chassis accelerates differently from a 3.5 kg chassis. |

Because all simulation parameters live under `base_controller.simulation` in the 4 KB runtime flash `env` partition, adjusting motor properties costs a 4 KB serial write rather than a firmware rebuild.

---

## Kinematics Across All Drivetrains

`kinematics.base_type` is an env key read at boot:
- **2WD Differential Drive (`2wd`):** Lateral velocity $v_y$ is clamped to zero with valid covariance.
- **4WD Skid-Steer (`skid_steer`):** Lateral velocity is clamped to zero; turn dynamics model tire slip.
- **Mecanum Drive (`mecanum`):** Full omnidirectional strafing. Answers lateral velocity commands that 2WD and skid-steer reject.

The cockpit test gate verifies all three kinematics models on every release.

---

## Ask What the Motors Can Do (Without Flashing)

Inspect drivetrain limits directly from the CLI:

```bash
python3 scripts/drivetrain_report.py --params config/reference/pico2_mecanum_config.yaml
```

This tool computes:
1. Top velocity and acceleration from rest.
2. Sagged velocity under sustained high load.
3. Minimum turning radius.
4. Validates whether the Nav2 velocity smoother limits in your config exceed what the physical motors can deliver.

---

## The Whole Stack with No Board at All: The Sim MCU

The **Sim MCU** (`bare_sim`) is a pure-software virtual microcontroller running on the robot computer:

```bash
ros2 launch linorobot2_cockpit bringup.launch.py sim_base:=true
python3 scripts/one_click_pipeline.py --controller sim
```

- **Zero Microcontroller Required:** `scripts/sim_base_node.py` executes the identical motor and sensor models on the host CPU and communicates directly over micro-ROS UDP.
- **Automatic Fallback:** Clicking **Start 1-Click** in the web UI automatically activates the Sim MCU if no physical board is plugged into USB.
- **Virtual Room Raycasting:** Generates the LiDAR scan and ultrasonic sonar cone in software.

---

## Building Up from a Bare Board

Transition seamlessly from pure simulation to real hardware one subsystem at a time:

```mermaid
flowchart LR
    Bare["1. Bare Module<br/>(all simulated)"]
    IMU["2. Wire IMU<br/>use_sim_imu: false"]
    Batt["3. Wire Battery<br/>use_sim_battery: false"]
    Drv["4. Motor Drivers<br/>use_sim_wheel: false"]
    Enc["5. Encoders<br/>wheel feedback"]
    Lidar["6. Real LiDAR<br/>use_sim_ld19: false"]
    Bare ==> IMU ==> Batt ==> Drv ==> Enc ==> Lidar
    classDef s fill:#0b3b8c,stroke:#7db8ff,stroke-width:2px,color:#fff;
    class Bare,IMU,Batt,Drv,Enc,Lidar s;
```

1. Start with a bare board (`bare_<board>` robot config).
2. Wire the IMU, toggle `use_sim_imu: false`, click **Save & Regenerate Header**, and verify `/imu/data`.
3. Wire the battery divider, motor drivers, encoders, and LiDAR in sequence.

Because settings are managed in the 4 KB flash `env` partition, switching subsystems requires no compiler!

---

Back to [[Home]] · [[The One-Click Pipeline|The-One-Click-Pipeline]] · [[Reference Designs|Reference-Designs]].
