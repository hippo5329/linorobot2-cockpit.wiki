# Sensors and Maps

What makes `/scan`, what keeps the robot's own body out of it, and how to navigate on a map
you already have. All of it is set in the robot's config file, under `base_controller`.

> **In This Guide:** [Supported LiDAR Models & Drivers](#which-lidar) · [Scan Masking (Robot Body & Masts)](#masking-the-robot-out-of-its-own-scan) · [Depth Cameras (RealSense & OAK-D)](#depth-camera) · [Navigating on a Saved Map](#navigating-on-a-saved-map) · [Autonomous Frontier Exploration](#exploring-a-space-you-have-never-mapped)

## Which LiDAR

`lidar.model` picks the driver. Each vendor's own ROS 2 package reads its own LiDAR, with the
vendor's settings for that model. Every driver below is in the robot image, so nothing is
installed on the robot.

| `lidar.model` | driver | settings from |
|---|---|---|
| `ld19`, `ld06`, `stl27l` | `ldlidar_stl_ros2` | the driver (this project's fork adds UDP and raw-topic input) |
| `a1`, `a2` (= A2M8), `a2m7`, `a2m12`, `a3`, `c1`, `s1`, `s2`, `s3` | `sllidar_ros2` | the vendor launch file for that model: baud rate, scan mode |
| `ydlidar`, `ydlidar_x4`, `ydlidar_x4_pro`, `ydlidar_g4`, `ydlidar_tmini`, … | `ydlidar_ros2_driver` | the vendor's `params/<Model>.yaml` |
| `xv11` | `xv_11_driver` | the driver's defaults |
| `none` | — | a depth camera makes `/scan`, or the robot runs without one |

- `lidar.serial_port` is the device (default `/dev/ttyUSB1`).
- `lidar.baudrate` overrides the model's rate.
- A model not in the table **stops bringup** and names the valid ones. Before 2026-09, any
  unknown name was quietly read as an LD19, at the wrong baud rate.
- The LD14 and LD14P need `ldlidar_sl_ros2`, which the image does not carry, so they are
  refused by name.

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
      boxes:                  # metres in base_link: any beam ending inside is removed
        - {min_x: -0.10, max_x: 0.10, min_y: -0.05, max_y: 0.05, min_z: -1.0, max_z: 1.0}
```

It is `laser_filters` between the driver, which then publishes `scan_raw`, and `/scan`. Two
details matter, and both are handled for you:

- A masked beam becomes **NaN**. The filter's default, "range max + 1", is a *valid* long
  reading, and the costmap would clear straight through the mast every scan.
- Sectors are matched against the scan's own angles. Drivers disagree on the range (0..2π or
  −π..π), so a sector is written to cover both, and the LiDAR's mounting yaw is taken off.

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
    model: realsense   # none | realsense | zed | zedm | zed2 | zed2i | oakd | oakdlite | oakdpro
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
- **Simulated camera** (`use_sim_depth: true`): a RealSense D435 in its 424×240 mode, raycasting
  the same simulated room as the simulated LiDAR, with a stereo camera's distance-squared
  noise. On the Sim MCU the LiDAR is on by default. The Hardware tab can switch to the camera
  alone, or run both.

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
several rooms included, use frontier exploration:

```bash
python3 scripts/one_click_pipeline.py --controller pico2 --explore
```

`explore_lite` (m-explore-ros2, in the robot image) repeatedly sends Nav2 to the nearest edge
between mapped and unmapped space, a *frontier*, until none is left, then returns to the start.
The run prints the mapped area as it grows and saves the map when done.

**A limited field of view** is the usual case, not the exception: a depth camera sees about 87°,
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
