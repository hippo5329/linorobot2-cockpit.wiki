# Fake Mode & the Bare Module

> **A bare Pico 2 or ESP32 with nothing soldered to it runs the whole pipeline —
> odometry, IMU, a LiDAR scan, SLAM, Nav2 and a saved map — before you wire anything.**

![Base & MCU tab with the Fake Mode preview](images/base_mcu_fake_mode.jpg)

This is the cockpit's first-run promise. Flash a board with no wiring, and the firmware
publishes:

- **simulated odometry** — software kinematics with motor inertia, driven by `/cmd_vel`
  (`use_fake_wheel`),
- **a simulated 6-DOF IMU and magnetometer** — acceleration and angular rate from the simulated
  heading, with no I2C traffic at all (`use_fake_imu`, `use_fake_mag`),
- **a virtual room's LiDAR scan** — a 10×6 m room with an interior wall, raycast from the
  robot's simulated pose (`use_fake_ld19`),
- optionally **a barometer** (`use_fake_env`) and **an ultrasonic range** (`use_fake_sonar`,
  which also drives the firmware's forward safety stop).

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

That offset matters because the magnetometer is what **anchors the heading**: it feeds
`imu_filter_madgwick`, whose absolute yaw the EKF fuses. Left uncorrected it is worth about 7.4°
of heading error at rest, and nothing prints it — the error is absorbed into the `map -> odom`
transform and shows up only as a map view whose live scan sits at an angle to the walls it has
just built. [[Heading & Magnetometer Calibration|Heading-and-Magnetometer-Calibration]] is the
whole chain, and what `magnetometer_calibration` recovers from this simulated offset.

### Fake mode covers all three drivetrains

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

## Why it matters

You can prove the entire host stack (micro-ROS agent, EKF, SLAM, Nav2, rosbridge, the map
viewer) works before you own a single motor. When something fails later, you already know the
software side is sound — the fault is in the wiring you just added.

## The bare module is the default test subject

Fake Mode is **on by default**. The `Robot` selector's bare-module configs (`bare_esp32`,
`bare_pico2`, …) have every pin set to `-1` (not connected) and every sensor set to fake. This
is deliberately the safest possible starting point: nothing can be driven, so nothing can be
damaged.

## Building up from a bare board

Turn Fake Mode off one subsystem at a time, in the order you build the robot:

```mermaid
flowchart LR
    Bare["Bare module<br/>(all fake)"]
    IMU["Wire IMU<br/>use_fake_imu: false"]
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

`use_fake_ld19` says the scan is simulated. It does **not** say which side simulates it, and
the cockpit picks by looking at the wiring rather than at the config:

- **A board whose emulated LD19 goes out a real serial bridge** — the Waveshare General Driver
  emits it on `LIDAR_RXD` into a USB-serial adapter — is read by the **real LiDAR driver**.
  That is the point of the bench: routing it to a host node would bypass the driver path under
  test.
- **A bare module** has one USB, for micro-ROS, and no second tty. The room is raycast on the
  **robot computer** instead (`scripts/fake_laser_node.py`), so `/scan` arrives and SLAM and
  Nav2 run on a board with nothing soldered to it.

Both raycast from `geometry.laser.x`, so the scan and the `base_link → laser` transform agree
whichever side produced it. You do not configure this; the launcher falls back to the host
emulator only when the configured LiDAR port is genuinely absent.

> [!NOTE]
> Real-sensor tests do not want Fake Mode at all — configure only what is actually wired.
> Fake and real can't both own the same subsystem: `use_fake_imu: true` means the firmware is
> synthesising IMU data, so a real IMU on the bus is ignored until you turn it off.

---

Next: [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]] when you start wiring real hardware.
