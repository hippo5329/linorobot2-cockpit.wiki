# Heading & Magnetometer Calibration

A wheeled robot's EKF fuses **velocities**: how fast each wheel turned, how fast the gyro
said the body rotated. Velocities integrate, and integration drifts. Nothing in that chain
knows which way is north, so the heading error only ever grows — unless one measurement
anchors it.

That anchor is the magnetometer, and getting it to the filter takes four links, two of them
settings in your robot config. Miss any one and **nothing looks broken**: the robot drives, the map
builds, the pipeline passes green. The error goes into `map -> odom`, a transform nothing
prints.

> **In This Guide:** [Visible Symptoms & Heading Drift](#how-you-find-out-it-is-wrong) · [The 4-Link Architecture Chain](#the-chain-link-by-link) · [Calibrating Hard Iron (robot_calibration)](#calibrating-the-magnetometer) · [Simulation Mode Magnetometer Offset](#the-simulated-robot-is-already-calibrated) · [Sample Age Jitter vs FIFO Timestamps](#sample-age-belongs-in-this-story-too)

---

## How you find out it is wrong

You open the map view and the live scan sits at a visible angle to the walls the robot has
just finished mapping — and the angle grows the longer the run goes.

That is the entire visible symptom. Any one of these produces it on its own:

1. **No magnetometer.** Without a field nothing anchors the heading, so the gyro's drift
   accumulates for the whole run.
2. **The EKF is not told to use absolute yaw:** `imu0_config` index 5 is false in your robot
   config ([index 5](#absolute-yaw-is-index-5)).
3. **The hard iron is not removed:** the magnetometer is fitted but not
   [calibrated](#calibrating-the-magnetometer). An uncorrected hard iron is several degrees that
   nothing prints.

To tell which, compare `ros2 topic echo /odom/unfiltered` with `/odom` at rest. A steady
several-degree gap is one of the links in the chain below.

---

## The chain, link by link

| Link | Where it is set | What it must be |
|---|---|---|
| The field is measured | firmware | `/imu/mag`, published whether the chip is real or simulated |
| The hard iron is removed | `base_controller.imu_tuning.mag_bias` -> the `mag_bias` env key | see [calibration](#calibrating-the-magnetometer) below |
| Field becomes an orientation | the board's own AHRS (`firmware/common/lib/imu/ahrs.h`) | on whenever a magnetometer is fitted *or* simulated, a BNO085's own field included; ENU, fixed in the firmware |
| The EKF is told to believe it | `ekf.imu0_config` in your robot config | index **5** — absolute yaw — true |

### The board fuses the orientation, in ENU

The board runs the orientation filter itself: it holds gyro, accel and field in one cycle, with
nothing to synchronise, and publishes `/imu/data` with its orientation. There is no `/imu/data_raw` and
no filter node on the robot computer. `/imu/mag` is still published, because the calibration below needs it.
A BNO085 (or BNO080 / BNO086) with `mag: NONE` publishes the chip's own game rotation vector
instead; with `mag: BNO085` its field is read like any other magnetometer, `mag_bias` and
`mag_soft_iron` are applied, and the board's AHRS fuses gyro, accel and that field.

The frame is **ENU**: x east, **y north**, z up. That is the frame the simulated field points
along, and it is fixed in the firmware, not a parameter, so no upstream default can turn every
heading a quarter turn.

Without a magnetometer the board fuses gyro and accel alone (6-DOF, such as MPU-6050 or LSM6DSOX). Its yaw is then the gyro's own
integral, so the launcher clears `imu0_config[5]` and the EKF does not take that drift as
absolute. A real robot may have no magnetometer; that is the path it takes.

Which IMUs carry a magnetometer, and which one to pick, is in
[[Sensors & Maps|Sensors-and-Maps#supported-sensors]].

### Absolute yaw is index 5

`imu0_config` is a 15-element vector, and it is easy to miscount:

```
[ x,  y,  z,  roll, pitch, yaw,  vx, vy, vz,  vroll, vpitch, vyaw,  ax, ay, az ]
  0   1   2    3      4     5     6   7   8     9      10      11    12  13  14
```

Index 5 is absolute yaw. Index 11 is *rate* of yaw — fusing only that is the drifting
configuration described at the top. Every shipped config fuses `yaw, vyaw` from the IMU
and `vx, vy, vyaw` from the wheels. `ax, ay` (12, 13) stay false, as in upstream linorobot2's
`ekf.yaml`: with the wheels' odometry gone, the EKF would integrate the last acceleration
into a runaway pose.

Two sources must not *both* claim absolute yaw — two headings that disagree make the
filter split the difference. The firmware header generator (`gen_firmware_header.py`, which the
cockpit's save and the one-click pipeline run) prints a `[config] warn:` line for both mistakes: an IMU
fitted with index 5 false, and two sources each claiming yaw.

### Why the wheels contribute `vy`

`odom0_config` fuses **vy** as well as `vx`. On a differential or skid-steer base the
firmware publishes `vy` as an exact zero *with a real covariance* — that is the
non-holonomic constraint stated as a measurement, which is information, not missing data.
On a mecanum base it is a velocity in its own right.

### Gravity is removed once

The board removes gravity before publishing, because the EKF fuses `ax` and `ay` and
`two_d_mode` forces the filter level: on any real slope gravity would otherwise leak into the
horizontal axes and be read as acceleration. It is removed once, from whatever quaternion the
message carries (the AHRS's, or a BNO085's own). The launcher keeps `robot_localization`'s
`imu0_remove_gravitational_acceleration` false, so nothing subtracts it twice. A config that
sets it true is refused: the second subtraction invents 9.81 m/s² of acceleration.

---

## Calibrating the magnetometer

Any magnetometer bolted into a robot reads the Earth's field **plus** a constant offset
from the motors, battery and the steel around it. That offset is *hard iron*, it is fixed
in the body frame, and it does not average out — it rotates with the robot, so it becomes
a heading error that changes with heading. A few µT of it is worth several degrees.

The cockpit does not ship its own routine; use the standard one. The robot image does not
include it: install the `robot_calibration` package first.

```bash
ros2 run robot_calibration magnetometer_calibration
```

On Jazzy it turns the robot in place (on Lyrical, see the first trap below), fits an
ellipsoid to the field it sees, and prints the centre of that ellipsoid. Put the three numbers into your robot config:

```yaml
base_controller:
  imu_tuning:
    mag_bias: [6.0e-06, -4.0e-06, 2.5e-06]   # tesla, x y z
```

Three axes or nothing — a partial list is not written at all, rather than silently zeroing
the axes it leaves out.

**On the Sensors tab.** **Magnetometer Hard-Iron Bias (µT)** has three fields, X, Y and Z, saved
as `base_controller.sensors.mag_bias` in **microtesla** (blank = uncalibrated; once any field is
filled, an empty one counts as 0). When the env is written they are converted to tesla and go to
the board as `mag_bias`, unless `imu_tuning.mag_bias` is set: that one, in tesla, wins. The
**⚡ Run Calibration** button below them asks first (the robot spins in place for about a minute),
starts the bringup if it is not running and auto-bringup is on, and runs
`ros2 run robot_calibration magnetometer_calibration` (installing the package first if the image
lacks it), showing the bias lines it prints under the button. It does nothing more: none of the setup the two
[traps](#two-traps-that-make-it-print-nonsense-rather-than-fail) need, and it writes no result into
the config. Copy the numbers it prints yourself, into the fields (×10⁶) or into `imu_tuning.mag_bias`.

**Soft iron.** Motors and a pack can also *squash* the field: turned slowly in place, the
horizontal readings trace an ellipse instead of a circle (a tracked robot measured 1.19:1, ±7° of
heading twice a turn that no bias removes). The fit's 2×2 correction for x and y goes in
`imu_tuning.mag_soft_iron`, as four numbers or `[[a, b], [c, d]]`. It is applied after `mag_bias`,
before the board's own orientation filter; z is left alone, because a turn on the floor cannot see
it. The identity is never written. Enter both in **Config Studio** as `base_controller.imu_tuning`
(`mag_bias` in tesla, as the node prints it), then write the env: **Flash MCU** on Hardware Tests (it writes the env with the image),
`scripts/flash_mcu.py --params <robot>_config.yaml --env-only`, or the one-click pipeline.
No reflash is needed: `mag_bias` lives in the 4 KB env partition like every other robot
setting.

One asymmetry worth knowing: an **all-zero** `mag_bias` is not written to the env at all,
because all-zero is not a calibration — it is the absence of one, and the 4 KB budget is
not spent saying nothing. That is also why the *only* way to force a simulated robot back
to uncalibrated is to write the env key by hand (`mag_bias 0,0,0`); the config file cannot
express it.

### Calibrate once per chassis, not once per project

The offset is a property of *this* body: these motors, this battery position, this frame.
A 2wd, a skid-steer and a mecanum build of the same electronics are three different
magnetic environments. Run it on each.

### Two traps that make it print nonsense rather than fail

Both of these produce output that looks like a result:

- **It publishes an unstamped `geometry_msgs/Twist` on `/cmd_vel`.** A **Lyrical** stack
  subscribes `TwistStamped`, so the robot never turns, and the node cheerfully fits an
  ellipsoid to sixty seconds of a single orientation. Run it with `rotation_manual:=true`
  and turn the robot yourself.
- **It subscribes RELIABLE to `/imu/mag`, which is published BEST_EFFORT** — as a sensor
  stream should be. The two QoS profiles never match, it collects **zero** samples, and it
  reports `Initial estimate for hard iron offsets: [-nan, -nan, -nan]` rather than saying
  it received nothing. Relay the topic to a reliable one and remap:
  `-r /imu/mag:=/imu/mag_reliable`.

### Turn whole circles, and distrust the z column

The node's initial estimate is the **sample mean**, so a part-turn leaves some of the true
field in the answer. Five whole turns (157 s at 0.2 rad/s) is a good target; a 2.23-turn
run left 2–6 µT of real field in x and y.

The **z** value from a flat spin is not trustworthy, and it is worth understanding why: a
rotation about z never changes the z component, so the fit has no leverage on that axis
and wanders. Measured on the simulated robot against a known injected offset of
(6.0, −4.0, 2.5) µT, across all three drivetrains:

| drivetrain | samples | `mag_bias_x` | `mag_bias_y` | `mag_bias_z` |
|---|---|---|---|---|
| 2wd | 7995 | 5.994 µT | −3.999 µT | 2.133 µT |
| skid steer | 7929 | 6.000 µT | −4.002 µT | 2.678 µT |
| mecanum | 7980 | 6.004 µT | −3.997 µT | 3.614 µT |

x and y land within **6 nT** — 0.1 % — every time. z scatters by ±1.1 µT. For a robot
that stays on the floor this does not matter: `two_d_mode` uses the heading, and heading
comes from x and y. Take z from the node's *initial* estimate if you want a number, or
leave it at zero.

---

## The simulated robot is already calibrated

A bare module in [[simulation mode|Simulation-Mode-and-the-Bare-Module]] simulates the magnetometer
**with a hard-iron offset**, so the calibration routine has something real to find. The
firmware then removes that offset by default — the simulated robot starts where a real one
does *after* the routine has been run, rather than in a state no shipped robot should be
in.

Uncorrected, that built-in offset is worth about **7.4°** of heading at rest. If you want
to see the symptom at the top of this page for yourself, write `mag_bias 0,0,0` into the env
and drive a mapping run.

---

## Sample age belongs in this story too

Heading error has two sources and the magnetometer only fixes one of them.

* **Shift** — the slow, one-way growth of heading with no absolute reference. That is what
  the magnetometer removes, and why an uncalibrated one still leaves several degrees.
* **Jitter** — a polled IMU is sampled on the control loop's schedule, not the sensor's, so
  every reading carries an unknown age that varies with loop load. The filter treats each
  as current. This does not bias the heading in one direction; it makes it noisy, and it
  gets worse exactly when the robot is busiest.

**The fix is the chip's own FIFO, not a wire.** Where a sensor timestamps its samples in
hardware — the LSM6DSOX does, with a 25 µs tick — the firmware drains that FIFO and pairs
each reading with the time the *chip* took it. Measured on a bench Pico 2: stamp age median
5.65 ms, spread 9.25 ms, which is one sample period at 104 Hz, and zero negative ages in
1246 samples. `[imu] sample age from chip timestamp: …` in the boot log says it is live.

**Recommended: the magnetometer for the shift, a timestamped FIFO for the jitter** — and on
a chip without one, the age is simply reported as unknown rather than guessed at.

## See also

- [[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module]] — what the simulated sensors are
- [[Troubleshooting|Troubleshooting]]
- [linorobot2_hardware wiki](https://github.com/hippo5329/linorobot2_hardware/wiki) — the upstream EKF settings

---

Next: [[ADC Calibration (ESP32)|ADC-Calibration-ESP32]].
