# Sensors and Maps

Which sensors the cockpit supports, what makes `/scan`, what keeps the robot's own body out of
it, and how to navigate on a map you already have. All of it is set in the robot's config file,
under `base_controller`.

> **In This Guide:** [Supported Sensors](#supported-sensors) · [Supported LiDAR Models & Drivers](#which-lidar) · [Scan Masking (Robot Body & Masts)](#masking-the-robot-out-of-its-own-scan) · [Depth Cameras (RealSense & OAK-D)](#depth-camera) · [Navigating on a Saved Map](#navigating-on-a-saved-map) · [Autonomous Frontier Exploration](#exploring-a-space-you-have-never-mapped)

## Supported sensors

Every driver below is in every release firmware. At boot the firmware scans the I2C bus, names
what it finds over serial (`[i2c] IMU: the bus says MPU6050 at 0x68 …`) and starts that
driver, so `sensors.imu` and `sensors.mag` are a fallback: **the bus wins**. A part with no
I2C address (sonar, battery divider) is enabled by giving it pins.

With `AUTO`, the bus is the whole answer, and **nothing found means no IMU and no
magnetometer**, not an error: the board publishes neither `/imu/data` nor `/imu/mag`, the
topic check reports the robot as having none, and the EKF runs on the wheels. A real robot
never gets a simulated IMU in their place. A 9-axis IMU's magnetometer (ICM-20948, MPU-9250)
sits behind the IMU and is used with it. A chip named explicitly that does not answer is
still a fault: see [[Building a Real Robot|Building-a-Real-Robot#step-4-i2c-sensors-imu-and-magnetometer]].

`NONE` is the one name the bus does not override: the board does not look for that sensor, and
a chip on the bus is ignored. The reference designs name only the chips soldered on their
boards; every add-on IMU, magnetometer, current sensor and barometer is `AUTO`, so a part
plugged onto the bus is found at the next boot and an empty bus means none.

### IMUs: `sensors.imu`

| `sensors.imu` | axes | I2C address | orientation in `imu/data` | notes |
|---|---|---|---|---|
| `MPU6050` | 6 (accel + gyro) | 0x68 / 0x69 | on-board AHRS | the MPU6500 is detected and runs on this driver |
| `MPU9150` | 9 | 0x68 / 0x69 | on-board AHRS | MPU6050 silicon; its magnetometer is `AK8975`; on the module, bridge EDA→SDA and ECL→SCL to reach it |
| `MPU9250` | 9 | 0x68 / 0x69 | on-board AHRS | its magnetometer is `AK8963`; on the module, bridge EDA→SDA and ECL→SCL to reach it |
| `GY85` | 9 | 0x68 + 0x53 + 0x1E | on-board AHRS | ITG3200 gyro, ADXL345 accel, HMC5883L compass |
| `QMI8658` | 6 | 0x6A / 0x6B | on-board AHRS | the Waveshare General Driver Board's IMU |
| `LSM6DSOX` | 6 | 0x6A / 0x6B | on-board AHRS | |
| `ICM20948` | 9 | 0x68 / 0x69 | on-board AHRS | its AK09916 magnetometer is reached through the IMU's aux bus |
| `ICM42670` | 6 | 0x68 / 0x69 | on-board AHRS | ICM-42670-P; the Yahboom YB-EET01 V2.0's IMU |
| `BNO085` | 9 | 0x4A / 0x4B | **on-chip fusion** (game rotation vector); on-board AHRS with `mag: BNO085` | `BNO080` and `BNO086` too: one driver for the BNO08x family |
| `BNO055` | 9 | 0x28 / 0x29 | on-board AHRS | read in AMG mode (raw accel, gyro, field); its magnetometer is `BNO055` |
| `SIM` | 6 | — | on-board AHRS | simulated, a typical real part's noise; see [Simulation Mode](Simulation-Mode-and-the-Bare-Module) |
| `NONE` | — | — | — | no `imu/data` |

The on-board AHRS fuses gyro and accelerometer (and the magnetometer, when there is one) on the
microcontroller at 50 Hz, so `imu/data` arrives with an orientation. A BNO08x fuses on the chip
only while its own field is unused; with `mag: BNO085` the board's AHRS fuses its gyro,
acceleration and field, so the robot's magnetometer calibration (`mag_bias`, `mag_soft`) applies.

### Which IMU: prefer one with a magnetometer

For a robot that maps, prefer a **9-axis IMU with a magnetometer**, such as the **ICM-20948**
(its AK09916 is read through the IMU), over a 6-axis part such as the MPU-6050. A 6-axis IMU plus
a separate magnetometer from the table below does the same job.

| | 9-axis, or 6-axis + magnetometer | 6-axis alone (MPU6050, QMI8658, LSM6DSOX, ICM42670) | No IMU (`imu: NONE`) |
|---|---|---|---|
| Yaw in `imu/data` | anchored to the Earth's field (ENU) | the gyro's own integral: drifts with its bias, without bound | no `imu/data` at all |
| What the EKF fuses from the IMU | absolute yaw (`imu0_config[5]`) and yaw rate | yaw rate only: bringup clears `imu0_config[5]` so the drift is not taken as a heading | nothing: bringup removes the IMU input (`imu0`) and the EKF fuses the wheels alone |
| A long SLAM run | the heading holds | the heading error grows in `map -> odom`, seen as the live scan at an angle to the walls | the heading is the wheels' own; SLAM's scan matching corrects it against the walls |

No shipped config fuses the IMU's linear acceleration (`ax`, `ay`): if the wheel odometry stops,
the EKF would integrate the last acceleration and the pose would run off. Bringup warns when a
config still fuses it.

A robot without one still drives and maps; nothing reports the drift. Calibrate a magnetometer
before trusting it: [[Heading and Magnetometer Calibration|Heading-and-Magnetometer-Calibration]].

### No IMU

An IMU is optional. Many ROS 2 robots map and navigate with wheel odometry and a LiDAR alone,
and so can this one: leave `sensors.imu` at `AUTO` with nothing on the bus, or set it to `NONE`
(Sensors tab, tab 4), with the simulated IMU off.
The board then creates, reads and publishes nothing for an IMU, bringup leaves the IMU out of the
EKF, and the 1-Click topic gate and the Bringup health card stop expecting `/imu/data`. The
heading comes from the wheels, and SLAM corrects it against the scan. Wheel slip and an
uncalibrated track width show up as heading error, so measure the wheels well
([[Building a Real Robot|Building-a-Real-Robot#step-7-assemble-the-chassis-and-measure-it]]).
The tool's `sensors` says `No IMU` on such a robot. A robot without an
IMU has no magnetometer either (`mag: NONE`): with no orientation, a field has nothing to anchor.

No IMU suits a **2WD** base. Skid-steer and mecanum wheels slip as they turn, so a heading taken
from the wheels alone grows its error with every turn; give those drivetrains an IMU.

In simulation the IMU and magnetometer are simulated by default. A config with `imu: NONE` and
the simulated IMU off keeps no IMU and no magnetometer in Sim mode too, so a robot without them
can be tested in simulation as it will run.

### Magnetometers: `sensors.mag`

| `sensors.mag` | I2C address | notes |
|---|---|---|
| `HMC5883L` | 0x1E | also the compass on a GY-85 |
| `QMC5883L` | 0x0D | the common "HMC5883L" clone |
| `AK8963` | 0x0C | inside an MPU9250 |
| `AK8975` | 0x0C | inside an MPU9150 |
| `AK09918` | 0x0C | |
| `ICM20948` | through the IMU | the AK09916 inside an ICM-20948: name it `ICM20948`, not `AK09916` |
| `BNO085` | 0x4A / 0x4B | the field of a BNO080/085/086 (`BNO080` and `BNO086` too), the same chip as the IMU; the board's AHRS fuses it |
| `BNO055` | 0x28 / 0x29 | the field of a BNO055, the same chip as the IMU; the board's AHRS fuses it |
| `SIM` | — | simulated field |
| `NONE` | — | no `imu/mag`, and no absolute heading |

A magnetometer is what anchors the heading: see [Which IMU](#which-imu-prefer-one-with-a-magnetometer).

### Other sensors

| sensor | how it connects | topic | enabled by |
|---|---|---|---|
| HC-SR04 ultrasonic sonar | trigger + echo GPIO | `sonar` (`sensor_msgs/Range`, 2 cm – 5 m, 15° cone) | `pins.sonar.trigger` and `pins.sonar.echo` (an I2C ultrasonic: `sonar.i2c_address`); also feeds Nav2's collision monitor, which slows forward motion to 30 % for an echo within 0.23 m past the footprint and stops it within 0.08 m. Backing up, turning in place and side steps are never held by the sonar |
| Battery voltage divider | ADC pin | `battery` (`sensor_msgs/BatteryState`) | `pins.battery.pin` with the divider's `r1` / `r2` |
| INA219 current/power monitor | I2C 0x42 | `battery` | detected at boot, no pins needed |
| BMP280 / BME280 barometer | I2C 0x76 / 0x77 | `temperature`, `pressure` (+ `humidity` on a BME280) | detected at boot |
| LiDAR | serial or UDP, to the robot computer | `scan` | `lidar.model`: see [Which LiDAR](#which-lidar) |
| Depth camera | USB, to the robot computer | `scan` or `camera/scan` | `depth_camera.model`: see [Depth camera](#depth-camera) |

An 8 × 8 time-of-flight matrix, [[DFRobot SEN0628|Sensor-DFRobot-8x8-ToF]], over USB or on the MCU's I2C: a point cloud for Nav2 below the LiDAR's plane, and the robot's `/scan` when it has neither a LiDAR nor a depth camera. Never beside a LiDAR (both are infrared time-of-flight).

## Which LiDAR

`lidar.model` picks the driver. Each vendor's own ROS 2 package reads its own LiDAR, with the
vendor's settings for that model. Every driver below is in the robot image, so nothing is
installed on the robot.

| `lidar.model` | driver | settings from |
|---|---|---|
| `ld19`, `ld06`, `stl27l`, `ld14p`, `ms200` | `ldlidar_stl_ros2` | the driver (this project's fork adds UDP and raw-topic input; the LD14P gets its range-dependent angle correction and start command; the Oradar MS200, which sends the LD19's packet, gets its point-count byte and reserved intensity codes handled) |
| `a1`, `a2` (= `a2m8`), `a2m7`, `a2m12`, `a3`, `c1`, `s1`, `s2`, `s3` | `sllidar_ros2` | the vendor launch file for that model: baud rate, scan mode |
| `ydlidar`, `ydlidar_x4`, `ydlidar_x4_pro`, `ydlidar_g4`, `ydlidar_tmini`, … | `ydlidar_ros2_driver` | the vendor's `params/<Model>.yaml` |
| `xv11` | `xv_11_driver` | the driver's defaults |
| `none` | — | a depth camera makes `/scan`, or the robot runs without one |

- `lidar.serial_port` is the device (default `/dev/ttyUSB1`).
- `lidar.baudrate` overrides the model's rate.
- A model not in the table **stops bringup** and names the valid ones.
- The LD14 (without the P) is the SL family and needs `ldlidar_sl_ros2`, which the image does
  not carry, so it is refused by name. The LD14P is supported (above).
- The Oradar MS200 (the Yahboom YB-EET01's LiDAR) sends the LD19's packet; `ms200` reads it with
  its own product type. See [[the MS200 on the Yahboom|Reference-Design-Yahboom-YB-EET01#the-oradar-ms200-lidar]].

**Choosing the LiDAR hardware.** An LD19-class ToF LiDAR (LD19, LD06, STL27L, MS200) is the easy
choice: cheap, reliable, run from a 5 V USB rail, and sampling at 4.5 kHz. An RPLiDAR A1/A2 is
popular but asks more of the supply: its motor wants 4.9 V or more, and its 8 kHz sampling loads
the host more. On a thin 5 V rail (a robot computer's USB port, a long cable) an A1/A2 can brown
out and reset — and a LiDAR short of power slows or drops its scan before the
[[motion guard|Troubleshooting#motion-guard-stopped-the-goals]] notices. Power any LiDAR from a
rail that holds 5 V under the whole robot's load.

### How the scan reaches the robot computer: `lidar.comm_mode`

The **LiDAR Link** selector on the Hardware tab offers only the links your robot can carry, and
says why the others are greyed out:

| link | the LiDAR is wired to | when |
|---|---|---|
| `serial` | the robot computer's own port (`lidar.serial_port`; a second port, not the MCU's) | a robot computer on board |
| `topic` | the MCU, which sends it as `/raw_scan` over the Micro-XRCE-DDS link | a fast cable: native USB or 1.5 Mbaud and up |
| `udp` | the MCU, which forwards it straight to the robot computer, outside Micro-XRCE-DDS | a Wi-Fi robot with no robot computer on board |

`topic` over Wi-Fi is refused, by the selector, by the save and by bringup: measured with a real
LD19, it brought `/scan` down to 0.8 Hz and starved the IMU. `udp` over the same Wi-Fi lost no
packet.

## Masking the robot out of its own scan

A LiDAR under a deck or beside a mast sees those parts in every scan. Unmasked, SLAM draws a
wall that travels with the robot, and the costmap marks the robot as its own obstacle. The mask
removes those beams before anything reads `/scan`:

```yaml
base_controller:
  lidar:
    model: ld19
    mask:
      sectors: [[150, 210]]   # degrees in the robot frame: 0 ahead, counter-clockwise
      margin_deg: 1.0         # each sector widened by this on both sides (default 1.0)
      boxes:                  # metres in base_link: any beam ending inside is removed
        - {min_x: -0.10, max_x: 0.10, min_y: -0.05, max_y: 0.05, min_z: -1.0, max_z: 1.0}
```

It is `laser_filters` between the driver, which then publishes `scan_raw`, and `/scan`. Three
details matter, and all are handled for you:

- A masked beam becomes **NaN**. The filter's default, "range max + 1", is a *valid* long
  reading, and the costmap would clear straight through the mast every scan.
- Sectors are matched against the scan's own angles. Drivers disagree on the range (0..2π or
  −π..π), so a sector is written to cover both, and the LiDAR's mounting yaw is taken off.
- Each sector is widened by `margin_deg` (default 1°, just over one LD19 beam) on both sides. A
  driver publishes a beam up to a beam's width from where it was measured, and a structure's edge
  smears across a beam, so a mask cut at the exact edge lets one beam of the robot through on
  every scan. SLAM then draws the robot's own trail as a wall, which can close a doorway. `0`
  gives the bare sector.

A masked sector is blind, so on a real robot whose LiDAR has one, the 1-Click looks around before
the room is judged clear: it turns in place until every bearing has been seen
([[The six stages|The-One-Click-Pipeline#the-six-stages]], stage 4.8).

**Trying it without a robot:** give the simulated LD19 something to see.

```yaml
base_controller:
  simulation:
    lidar_occlusion: [[150, 210]]   # the same frame and units as mask.sectors
    lidar_occlusion_range: 0.12     # metres: where the "post" is
```

Run once without the mask and the posts appear in the map at 12 cm. Add the mask and they are
gone.

## Depth camera

A depth camera can replace the LiDAR, or add a second obstacle source beside it. Its depth
image becomes a scan (`depthimage_to_laserscan`, the rows at the optical centre, 0.45–10 m), so
SLAM and Nav2 run unchanged.

```yaml
base_controller:
  depth_camera:
    model: realsense   # none | realsense | zed | zedm | zed2 | zed2i | oakd | oakdlite | oakdpro | astra_pro | astra_pro_openni2
  sensors:
    use_sim_depth: false
geometry:
  depth_camera: {x: 0.10, z: 0.15}   # where it is mounted, like geometry.laser
```

| LiDAR fitted? | the camera's scan | used by |
|---|---|---|
| no (`lidar.model: none`) | `/scan` | SLAM, Nav2 |
| yes | `camera/scan` | both costmaps' obstacle layers, beside the LiDAR |

- **RealSense and OAK-D:** the drivers are in the image.
- **ZED:** needs the ZED SDK and CUDA, built on the robot. Bringup tells you what is missing.
- **Orbbec Astra Pro** (`astra_pro`, the one to choose): Orbbec's `ros2_astra_camera` is built
  into the robot image, with Orbbec's own OpenNI2 beside it. Nothing to install. It gives depth on
  `/camera/depth/image_raw` and colour on `/camera/color/image_raw`, both 640×480 at 30 Hz, with
  camera intrinsics. Depth registration stays off: turned on, this driver's depth `camera_info`
  is all NaN. Plugged in, `lsusb` shows `2bc5:0403` (depth) and `2bc5:0501` (colour). If bringup
  says the driver is missing, the cockpit image is older than the driver: pull the latest image.
- **Orbbec Astra Pro, depth only** (`astra_pro_openni2`, the fallback): depth alone, on
  `/camera/depth_raw/image`, through `openni2_camera`. It needs Orbbec's OpenNI2, which is not
  ours to ship: run `python3 scripts/install_orbbec_openni2.py` once in the cockpit container on
  the robot. That script fetches Orbbec's SDK release (pinned by checksum) and keeps the SDK's OpenNI2 library and
  the Astra driver in your config directory, under `drivers/openni2/sdk/`. No restart is needed.
- **The Astra Pro sees nothing nearer than 0.6 m.** Its 58.4° view and that near limit set the
  scan's minimum range, the costmaps and SLAM's view. On a robot with no LiDAR, an obstacle
  closer than 0.6 m, or below the camera's view, is not in the costmap, so the robot can drive
  into it. Fit a LiDAR beside the camera on a robot that drives near low objects.
- **Powering it from a Raspberry Pi 5:** a Pi fed through its GPIO pins limits its USB ports to
  600 mA unless `usb_max_current_enable=1` is set, and the camera starting can drop every USB
  device. See [[Carrying a Raspberry Pi 5|Reference-Design-Yahboom-YB-EET01#carrying-a-raspberry-pi-5]].
- **Checking it works:** start bringup and watch the depth topic's rate (30 Hz on the Astra Pro).
- **Following a target** (a marker, a person) is not part of the cockpit. The Astra Pro's colour
  image and the robot's map pose are there for a node of your own, and Nav2's FollowPoint behaviour
  tree (`follow_point.xml` in `nav2_bt_navigator`) can drive the robot after the point that node publishes.
- **Simulated camera** (`use_sim_depth: true`): it raycasts the same simulated room as the
  simulated LiDAR, with the optics of the camera the config names. With `model: astra_pro` it is
  the Astra Pro: 640×480 at 30 Hz, 58.4° × 45.5°, nothing inside 0.6 m or past 8 m, and a
  structured-light camera's noise. Any other model, or none, is a RealSense D435 in its 424×240
  mode (87°, 0.45 m near limit) with a stereo camera's distance-squared noise. On the Sim MCU the
  LiDAR is on by default. The **Simulated Depth Camera** box on the Sensors tab (tab 4) adds it;
  with the simulated LiDAR off, it alone makes `/scan`.

**A depth camera as the only scan** is the weakest setup for SLAM. A narrow view against a wall
gives the scan matcher little to work with, and SLAM can snap to a wrong match and lose the map.
So when `/scan` comes from a depth camera, SLAM gets stricter matching, from the robot config's
`slam.narrow_fov_overrides` block:

- each scan is searched within ±0.15 m and ±10° of where the odometry puts it, so the match
  cannot jump to the edge of a wider window;
- a scan that matches nothing is not retried at wider angles (`use_response_expansion: false`),
  so the map cannot turn 30–70° in one step onto the wrong wall;
- a loop is closed only on a strong match within 2 m.

A LiDAR, masked or not, keeps SLAM Toolbox's own scan-matcher and loop-closure values, as the
Nav2 reference robots do (TurtleBot 4, Clearpath, Husarion ROSbot XL, Neobotix MPO-500). Held
that hard to the odometry, a masked LiDAR lets the map follow the odometry's heading creep: on a
real mecanum robot with 215° of view, home sat within 0.01 m in the map and 0.8 m away on the
floor. With SLAM Toolbox's values the scan matcher corrects that drift.

Any scan that sees less than 270° (a depth camera, or a LiDAR masked by the robot's own body)
also caps the turn rate while SLAM maps: Nav2's velocity smoother, the controller's rotate-to-heading
and the spin behaviour turn no faster than 0.6 rad/s. A 10 Hz scan taken during a fast turn is
skewed by several degrees, and matching skewed scans steps the map's heading. A 360° LiDAR, and
any run on a saved map, keeps its limits.

Even with these settings, the narrower the view, the more often SLAM loses the map: the D435
holds it better than the Astra Pro. Fitted beside a LiDAR, the camera does not feed SLAM at all
(`camera/scan` above), so a LiDAR plus a camera is the setup to choose for a robot that must
keep its map.

## Navigating on a saved map

A normal run maps with SLAM as it drives. Save the map from the Map Viewer, and later navigate
on it:

```bash
python3 scripts/one_click_pipeline.py --controller pico2 --map ~/maps/room.yaml
```

No SLAM runs. `map_server` serves the map and AMCL localises the robot on it, started the way
Nav2's own `localization_launch.py` starts them. AMCL's parameters are Nav2's, as installed, with
three changes: this robot's base frame, the omni motion model on a mecanum base, and a start
pose at the map's origin. If the robot did not start there, set its pose with the Map Viewer's
**2D Pose Estimate**.

## Exploring a space you have never mapped

Nav2 itself has no exploration: its SLAM tutorial maps by sending goals by hand. For a new space,
several rooms included, the 1-Click run uses frontier exploration **by default**:

```bash
python3 scripts/one_click_pipeline.py --controller pico2   # explores; --no-explore drives the fixed goal instead
```

`explore_lite` (m-explore-ros2, in the robot image) repeatedly sends Nav2 to the nearest edge
between mapped and unmapped space, a *frontier*, until none is left, then returns to the start.
The run prints the mapped area as it grows and saves the map when done.

**When to stop.** On a real robot, exploring stops and the robot drives home when it has moved less than
5 cm and 15° on the map for 120 s (`--explore-stall-s`; a stall still fails the run), and, if you set it,
when the battery's median of 10 readings under load falls below `--explore-stop-volts`. Set that floor with
the walk home in mind: a pack stopped at its floor sags further on the way back.

**A limited field of view** is the usual case, not the exception: a depth camera sees 58–87°,
and a mower or a vacuum often has part of its LiDAR's circle blocked by its own body. SLAM's first
map then covers only what the robot faces, and may not contain the robot, so Nav2 cannot plan
from where it stands. The 1-Click run checks the map before Nav2 starts. If the map doesn't reach
past the robot on every side, it first drives a short out-and-back with a turn at each end, then
starts Nav2.

**Rooms in the simulation.** Interior walls go in the robot config:

```yaml
base_controller:
  simulation:
    wall_obstacle: false          # the rooms replace the single test wall
    walls:                        # [x1, y1, x2, y2] in metres, up to 12
      - [-1.5, -3.0, -1.5, -0.6]
      - [-1.5,  0.6, -1.5,  3.0]  # a 1.2 m door at y = 0
      - [ 1.5, -3.0,  1.5,  1.8]  # a door at the north end
      - [ 1.5,  0.0,  3.8,  0.0]  # splits the east room
```

The simulated LiDAR, sonar and depth camera all see these walls, and the simulated robot can't
drive through them.

---

## 360° LiDAR docking

Wheel odometry drifts on smooth charging plates and mecanum rollers, and a single lateral LiDAR ray
fails when it sweeps past an open hallway or doorway jamb. `scripts/lidar_dock.py` uses the full
360° `/scan_raw` ring against a saved median docked reference scan:

1. **Record the docked pose once** (robot seated squarely on the charger):

```bash
python3 scripts/lidar_dock.py --ref /config/<robot>_dock_scan.json --mode record
```

2. **Undock and redock** (or `--mode redock` from in front of the dock):

```bash
python3 scripts/lidar_dock.py --ref /config/<robot>_dock_scan.json --mode undock-redock
```

The controller aligns laterally and rotationally (`±8 mm`, `±1.2°`) on the grippy floor before
reversing, then runs 10 Hz closed-loop 2D ICP lateral and heading tracking all the way into the
dock, followed by a slow (`-0.045 m/s`) spring-seating push guarded by a relative IMU pitch limit
so the charging contacts engage firmly without climbing the backplate. When `--mode redock` starts
further down the hallway or at an arbitrary heading, it automatically falls back to a full-360°
hallway search (aborting safely if the scan-match inlier fraction is below `--min-inliers`, default
`0.65`), rotates to face away from the dock, and stages at `(0.50 m, 0.00 m)` before docking.

---

Next: [[Multi-Robot Namespacing|Multi-Robot-Namespacing]].
