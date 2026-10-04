# Simulation Mode & the Bare Module

> **From a bare microcontroller to SLAM, Nav2 and a saved map — in one click, from a browser.**

> [!TIP]
> This guide covers bare-module workflow. For full physics equations and architecture details, see the dedicated [[Built-In Simulator & Simulation Mode|Built-in-Simulator]] guide.

> **In This Guide:** [Simulated Sensor Suite](#the-simulated-sensors-are-a-typical-real-one) · [Drivetrains (2WD / 4WD / Mecanum)](#simulation-mode-covers-all-three-drivetrains) · [DC Motor Physics Model](#the-simulated-wheels-are-a-real-motor-not-a-ramp) · [The Sim MCU (No Hardware Required)](#the-whole-stack-with-no-board-at-all-the-sim-mcu) · [Building Up Step-by-Step](#building-up-from-a-bare-board)

![Base & MCU tab with the Simulation Mode preview](images/base_mcu_fake_mode.jpg)

This is the cockpit's first-run promise. Flash a board with no wiring, and the firmware
publishes:

- **simulated odometry** — software kinematics with motor inertia, driven by `/cmd_vel`
  (`use_sim_wheel`),
- **a simulated 6-DOF IMU and magnetometer** — acceleration and angular rate from the simulated
  heading, with no I2C traffic at all (`use_sim_imu`, `use_sim_mag`),
- **a virtual room's LiDAR scan** — a 10×6 m room with an interior wall, raycast from the
  robot's simulated pose (`use_sim_ld19`),
- **a barometer** (`use_sim_env`) and **an ultrasonic range** (`use_sim_sonar`, a 30° cone
  ahead, which also drives the firmware's forward safety stop),
- **a battery voltage sensor** (`use_sim_battery`): the pack sags when the simulated wheels
  draw current and drains as the robot drives. Its range and capacity come from the Battery
  section, or a 3S 9.9–12.6 V, 5 Ah pack when that section is blank. An empty pack is swapped
  for a full one, so a soak never runs flat. `/battery` is published at 1 Hz and carries the
  **sag**, the lowest voltage of each second; the percentage comes from the running average.

### The simulated sensors are a typical real one

A perfect simulated IMU would make the whole estimation stack look better than it is on hardware,
so these are not perfect. Bias, slow drift, scale-factor error and white noise are all modelled,
and the noise is sized to the **median of the datasheet variances** of the parts this project
supports — in each case an actual shipping chip rather than an average of things nobody makes. The
covariance each topic publishes is *derived* from that noise, so a simulated sensor cannot claim to
be quieter than it is.

The magnetometer carries a **hard-iron offset** on purpose, so that
[`robot_calibration`](https://github.com/mikeferguson/robot_calibration)'s
`magnetometer_calibration` has a real offset to discover instead of converging on zero and proving
nothing. The firmware removes it by default: a simulated robot starts where a real one does *after*
the calibration routine has been run. Write `mag_bias 0,0,0` in the env to put it back to
uncalibrated and exercise the routine.

That offset matters because the magnetometer is what **anchors the heading**: the board's own
AHRS fuses it into the orientation on `/imu/data`, whose absolute yaw the EKF fuses. Left uncorrected it is worth about 7.4°
of heading error at rest, and nothing prints it — the error is absorbed into the `map -> odom`
transform and shows up only as a map view whose live scan sits at an angle to the walls it has
just built. [[Heading & Magnetometer Calibration|Heading-and-Magnetometer-Calibration]] is the
whole chain, and what `magnetometer_calibration` recovers from this simulated offset.

### Simulation mode covers all three drivetrains

`kinematics.base_type` is an **env key**, read at boot, so one flashed board is a differential,
a skid-steer or a mecanum robot depending on a few bytes — no rebuild, no second image. The
simulated kinematics follow: `2wd` and `skid_steer` hard-zero lateral velocity, `mecanum`
publishes it, and a mecanum board answers a strafe command that the other two correctly refuse.
The project's own release gate runs every case on all three.

Every one of those is a key in the [env partition](The-Env-Partition-and-Prebuilt-Images), not
a build switch: the config value is only the default a board falls back to when its env is
blank. The same binary is a bench simulator or a real robot depending on a few bytes.

So SLAM Toolbox maps the virtual room, Nav2 plans a path across it, and the map saver writes
it — all on a board with nothing attached.

### The simulated wheels are a real motor, not a ramp

`use_sim_wheel` does not glide toward the commanded speed. It is a brushed DC gear motor:

| term | key | what it is |
|---|---|---|
| torque–speed | — | torque falls linearly from stall to no-load, so acceleration is greatest from rest and dies as the wheel approaches its target |
| gearbox | `gear_efficiency` | a spur reduction returns 70–80% of the torque put in |
| gear drag | `gear_drag_rpm` | roughly **constant**, not speed-proportional — why an unpowered gear motor stops instead of coasting |
| pack sag | `battery_sag`, `battery_sag_tau_ms` | one battery, four wheels — the only coupling between them — and the sag **lags**, so a held load sags deeper than a brief one |
| driver loss | `driver_drop`, `driver_resistance` | the bridge keeps a fixed share plus a current-proportional one |
| current limiter | `motor_stall_amps`, `driver_current_limit` | many small drivers chop at a fixed current; it caps **torque**, so a limited robot is sluggish, not slow. `0` = none fitted |
| mass | `robot_mass` | a 12 kg robot does not accelerate like a 3.5 kg one |

All of them live under `base_controller.simulation` and are therefore env keys: sweeping one
costs a 4 KB write, not a firmware build. The generated configs write the block out in full at
the firmware's own defaults, so a config you read describes the whole simulated robot rather
than only what somebody overrode.

**This is why simulation mode can fail a robot that a ramp would have passed.** Four driven wheels
load the pack harder than two; a motor rated above its pack never reaches its rated speed; and
a Nav2 limit that a real base could not meet shows up on the bench instead of in October.

### Ask what the motors can do, without flashing anything

```bash
python3 scripts/drivetrain_report.py --params config/reference/gendrv_config.yaml
```

gives the top speed, the acceleration from rest and once the pack has sagged, the rotation
radius **with the rule that produced it**, and whether the Nav2 limits in that same config are
asking for more than the robot has. It also prints what `test_acc` *would* measure, by running
the model on that tool's own 20 ms sampling — so the numbers you would have flashed a board for
are available from the config alone. On a simulated-wheel board `test_acc` now refuses and points
here, because a table of simulator numbers is what people tune a velocity smoother from.

Nav2's velocity limits and `max_rpm_ratio` are **derived** from this on save; set
`kinematics.auto_nav2_limits: false` to tune by hand. A 2.5% rise in one yaw ceiling once took
a drivetrain from ten green legs to seven, twice — the shipped tuning had no margin, and now
the margin is measured rather than assumed.

### The whole stack, with no board at all: the Sim MCU

The Sim MCU is a robot of its own, **`bare_sim`**: every simulated device on, every pin -1,
and no board, port or baud. Pick **Sim MCU** as the base controller (Base & MCU tab, or
Operations) and the cockpit switches to it; pick a real MCU again and it returns to the robot
you had, or to that MCU's bare robot. 1-Click and
Bringup run with nothing plugged in: no build, no probe, no flash. With **no board detected**
the cockpit does this for you: a banner says *No MCU board detected* and the controller
switches to the Sim MCU. It switches back when a board appears, unless you chose the Sim MCU
yourself; your choice always stands. A 1-Click run that finds no board on the bus falls back to
it as well, and says so; `--require-board` makes that an error instead. From a shell:

```bash
ros2 launch linorobot2_cockpit bringup.launch.py sim_base:=true
python3 scripts/one_click_pipeline.py --controller sim
```

With no board there is no sensor either, so the host raycasts the room for the LiDAR, and for
the sonar cone too, even for a reference design that names a real LD19. A design whose
collision monitor watches `sonar` (pico2_mecanum) would otherwise be held stopped by a source
that never publishes.

`scripts/sim_base_node.py` puts the same wheel model on the robot computer and publishes
`odom/unfiltered` and `imu/data`, so EKF, SLAM, Nav2 and the goal test come up unaware — no
agent, no serial port, no microcontroller. It simulates the board's sensor noise and gyro bias
too, because a perfect IMU is a different robot to fuse.

**It is not a substitute for a board.** It removes micro-ROS, both transports, the board's loop
timing, the env partition and the flash — much of what a hardware run exists to test. Use it
for config questions, sweeps and CI; a green boardless run beside a red hardware leg tells you
the fault is in the transport or the board.

## Why it matters

You can prove the entire host stack (micro-ROS agent, EKF, SLAM, Nav2, rosbridge, the map
viewer) works before you own a single motor. When something fails later, you already know the
software side is sound — the fault is in the wiring you just added.

## The bare module is the default test subject

Simulation Mode is **on by default**. The `Robot` selector's bare-module configs (`bare_esp32`,
`bare_pico2`, …) have every pin set to `-1` (not connected) and every sensor set to `SIM`. This
is deliberately the safest possible starting point: nothing can be driven, so nothing can be
damaged.

The 1-Click run defaults to `--mode sim`, which forces **every** `use_sim_*` flag on for that
run whatever the config says, so a half-wired config still runs entirely simulated. Pass
`--mode auto` to let the YAML's own flags stand — that is what the build-up below needs.

> [!NOTE]
> The flags were called `use_fake_*` (and `sensors.imu: FAKE`) before 2026-09-24. The pipeline
> refuses a config that still carries them, or other values that would fail a run silently, and
> says which. Don't edit it key by key: select a `bare_<board>` robot, or copy one from
> `config/reference/` over it and re-apply your own pins and kinematics.

## Building up from a bare board

Turn Simulation Mode off one subsystem at a time, in the order you build the robot:

```mermaid
flowchart LR
    Bare["Bare module<br/>(all simulated)"]
    IMU["Wire IMU<br/>use_sim_imu: false"]
    Batt["Wire battery"]
    Drv["Motor driver + motors"]
    Enc["Encoders"]
    Lidar["LiDAR"]
    Bare ==> IMU ==> Batt ==> Drv ==> Enc ==> Lidar
    classDef s fill:#0b3b8c,stroke:#7db8ff,stroke-width:2px,color:#fff;
    class Bare,IMU,Batt,Drv,Enc,Lidar s;
```

Set only that part's fields on its tab, press **Save robot settings**, and re-deploy. A
half-built robot still flashes and runs — the parts you haven't wired stay simulated. Because
it is [one image with the facts in the env](The-Env-Partition-and-Prebuilt-Images), most of
these changes are a 4 KB env write, not a reflash.

## Where the virtual room is raycast

`use_sim_ld19` says the scan is simulated. It does **not** say which side simulates it, and
the cockpit picks by looking at the wiring rather than at the config:

- **A board whose emulated LD19 goes out a real serial bridge** — the Waveshare General Driver
  emits it on `LIDAR_RXD` into a USB-serial adapter — is read by the **real LiDAR driver**.
  That is the point of the bench: routing it to a host node would bypass the driver path under
  test.
- **A bare module** has one USB, for micro-ROS, and no second tty. The room is raycast on the
  **robot computer** instead (`scripts/sim_laser_node.py`), so `/scan` arrives and SLAM and
  Nav2 run on a board with nothing soldered to it.

Both raycast from `geometry.laser.x`, so the scan and the `base_link → laser` transform agree
whichever side produced it. You do not configure this; the launcher falls back to the host
emulator only when the configured LiDAR port is genuinely absent.

There is a third way, and it needs no second tty either: **`lidar.comm_mode: topic`** sends the
emulated scan over micro-ROS as `raw_scan`, on the same USB link as odometry and the IMU. Whether
that fits depends on the link, not the MCU family:

| Link | Measured in topic mode | Default for a bare board |
|---|---|---|
| RP2040 / RP2350, native USB | `/odom` and `/imu` at 50 Hz, `raw_scan` 85–100 Hz | `topic` |
| ESP32-S3, **native USB** (USB-Serial/JTAG, `/dev/ttyACM0`) | `/odom` and `/imu` at ~50 Hz with `raw_scan` at ~77 Hz; the eight-leg goal test reached every goal on all three drivetrains, Jazzy and Lyrical | host emulator |
| ESP32 / ESP32-S3 through a **UART bridge** at 921600 baud | every topic drops to 40–45 Hz | host emulator |

So an ESP32-S3 on its native USB port can carry the scan itself; set `comm_mode: topic` to try
it. Through a USB-UART bridge it cannot, which is why the bare ESP32 configs leave the scan to
the robot computer.

> [!NOTE]
> **An ESP32-S3 DevKit has two USB ports, and the console follows the env, not the port.** The
> S3 image puts its console and micro-ROS on the **native USB** port (`/dev/ttyACM0`) unless the
> env key `console` says `uart0`. The generated `bare_esp32s3` config names `/dev/ttyUSB0` —
> the UART port. Plugged into the native port, set `base_controller.serial_port: /dev/ttyACM0`;
> on the UART port, set `base_controller.console: uart0`.

> [!NOTE]
> Real-sensor tests do not want Simulation Mode at all — configure only what is actually wired.
> Simulated and real can't both own the same subsystem: `use_sim_imu: true` means the firmware is
> synthesising IMU data, so a real IMU on the bus is ignored until you turn it off.

---

Next: [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]] when you start wiring real hardware.
