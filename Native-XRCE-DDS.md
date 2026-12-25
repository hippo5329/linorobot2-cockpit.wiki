# Native XRCE-DDS (`lino_xrce` + `MicroXRCEAgent`)

Starting with release **20261225.2**, Linorobot2 Cockpit replaces the `micro_ros_platformio` / `rclc` firmware stack and `micro_ros_agent` with a native XRCE-DDS client (**`lino_xrce`**) talking directly to the standard eProsima **`MicroXRCEAgent`**.

## Why We Migrated

1. **Lagging upstream micro-ROS support for new ROS 2 distros:** `micro_ros_platformio` ships prebuilt static `libmicroros.a` archives tied to a single ROS 2 distribution and toolchain. Supporting **Lyrical** and **Rolling** alongside **Jazzy** required maintaining per-distro prebuilt blobs, patching `rosidl` / `rmw_microxrcedds` buffers, and building a separate firmware archive for every `(board × ROS 2 distro)` combination.
2. **Heavy runtime overhead on small MCUs:** The `rclc` + `rcl` + `rmw_microxrcedds` + `rosidl` layers consumed ~30–42 KB of static RAM and ~76–99 KB of Flash, relied on multi-layer serialization and blocking transport paths, and limited sustainable publish rates on RP2040 / RP2350 and ESP32 boards.
3. **Agent build complexity:** Building `micro_ros_agent` from source inside every ROS 2 container added long Docker build times and distro-specific breakage, even though the wire protocol underneath is simply **Micro XRCE-DDS**.

## Key Advantages

- **One distro-independent binary per board:** Seven prebuilt archives (`esp32`, `esp32s3`, `pico`, `picow`, `pico2`, `pico2w`, and `unoq` Zephyr) serve **Jazzy**, **Lyrical**, and **Rolling** without reflashing or touching the `env` partition. Since `20261225.3`, the firmware subscribes only to `geometry_msgs/msg/TwistStamped` on `/cmd_vel` across all three distros, while a lightweight host-side `twist_to_stamped` node bridges legacy unstamped `geometry_msgs/msg/Twist` publishers from `/cmd_vel_unstamped` into `/cmd_vel`. See [[The Env Partition & Prebuilt Firmware|The-Env-Partition-and-Prebuilt-Images]].
- **Smaller memory footprint:** Removing `rcl` / `rclc` / `rmw_microxrcedds` / `rosidl` saves **~30 KB static RAM** and **~76–91 KB Flash** on every PlatformIO board, and **42.2 KB RAM** / **98.6 KB Flash** on Arduino UNO Q (Zephyr), plus lower runtime heap usage.
- **Higher throughput and lower latency:** Single-pass Micro-CDR serialization (`lino_xrce`), fixed-phase control timers, float PID/odometry math on FPU-less RP2040, and bounded sub-millisecond transport polling hold a rock-steady **50 Hz** `/odom/unfiltered` + `/imu/data` loop across all boards with large headroom (**83–199 Hz** uncapped full telemetry, **550–836 Hz** on simple topics).
- **Standalone, lightweight agent:** `/usr/local/bin/MicroXRCEAgent` is built once natively via CMake with no ROS 2 workspace coupling, and recovers automatically after an agent restart (typically **0.1–1.3 s** reconnect) without resetting the MCU.
- **Unified Sim MCU and hardware path:** The built-in Sim MCU (`sim_base_node`) links the exact same `lino_xrce` client library and speaks UDP4 to `MicroXRCEAgent` across all three ROS 2 distros.

## Measured Memory Savings (RAM & Flash)

Measured directly from release CI builds comparing pre-migration micro-ROS (`rc-20261221.2`, Lyrical) against native `lino_xrce` (`20261225.2`, distro-independent):

| Board | Static RAM (before → after) | RAM Saved | Flash (before → after) | Flash Saved |
|---|---|---|---|---|
| **esp32** | 117,440 → 87,016 B (35.8% → 26.6%) | −29.7 KB (−25.9%) | 1,493,774 → 1,400,442 B (73.5% → 68.9%) | −91.1 KB (−6.2%) |
| **esp32s3** | 115,964 → 85,548 B (35.4% → 26.1%) | −29.7 KB (−26.2%) | 1,472,926 → 1,383,978 B (72.5% → 68.1%) | −86.9 KB (−6.0%) |
| **pico** (RP2040) | 67,396 → 36,964 B (25.7% → 14.1%) | −29.7 KB (−45.2%) | 301,284 → 222,884 B (14.4% → 10.6%) | −76.6 KB (−26.0%) |
| **picow** (RP2040) | 132,524 → 102,116 B (50.6% → 39.0%) | −29.7 KB (−22.9%) | 664,244 → 586,052 B (63.6% → 56.1%) | −76.4 KB (−11.8%) |
| **pico2** (RP2350) | 73,656 → 43,104 B (14.0% → 8.2%) | −29.8 KB (−41.5%) | 305,036 → 226,692 B (7.3% → 5.4%) | −76.5 KB (−25.7%) |
| **pico2w** (RP2350) | 139,016 → 108,488 B (26.5% → 20.7%) | −29.8 KB (−22.0%) | 664,060 → 585,908 B (21.1% → 18.6%) | −76.3 KB (−11.8%) |
| **unoq** (Zephyr STM32U585) | 191,492 → 148,244 B (24.4% → 18.9%) | −42.2 KB (−22.6%) | 285,072 → 184,124 B (13.6% → 8.8%) | −98.6 KB (−35.4%) |

These are static `.data`/`.bss` linker figures; runtime heap usage also drops because `rcl` / `rclc` / `rmw_microxrcedds` dynamic allocations are removed.

## Measured Top Topic Rates

Measured on real hardware over 10-second `ros2 topic hz` windows:
- **Production 50 Hz loop (`ctrl_ms=20`):** default cockpit rate publishing `/odom/unfiltered` (`nav_msgs/Odometry`) and `/imu/data` (`sensor_msgs/Imu`) together.
- **Uncapped full telemetry:** highest sustained rate publishing `/odom/unfiltered` + `/imu/data` together when lowering `ctrl_ms`.
- **Uncapped simple topic:** highest sustained rate publishing a single `std_msgs/Bool` (`/safety_stop`) at `ctrl_ms=1`.

| Board | Transport | Production 50 Hz (`odom` + `imu`) | Uncapped Full Telemetry (`odom` + `imu`) | Uncapped Simple Topic (`std_msgs/Bool`) |
|---|---|---|---|---|
| **ESP32** | Serial (921600 baud) | 49.7 Hz | 83.5 Hz (`ctrl_ms=10`) | 551.3 Hz (`ctrl_ms=1`) |
| **ESP32-S3** | Serial (921600 baud) | 49.4–50.0 Hz | 84.4 Hz (`ctrl_ms=10`) | 836.4 Hz (`ctrl_ms=1`) |
| **ESP32-S3** | Wi-Fi (UDP4) | 49.5–50.0 Hz | 84.3 Hz (`ctrl_ms=5`) | — |
| **Raspberry Pi Pico (RP2040)** | USB-CDC | 50.0 Hz | 189.0 Hz (`ctrl_ms=5`, USB drain bound) | — |
| **Raspberry Pi Pico 2 (RP2350)** | USB-CDC | 50.0 Hz | ~192 Hz (`ctrl_ms=5`, USB drain bound) | — |
| **Arduino UNO Q (Zephyr)** | Serial (4 Mbaud `/dev/ttyHS1`) | 49.7–50.0 Hz | 199.3 Hz (`ctrl_ms=5`) | 739.8 Hz (`ctrl_ms=1`) |

## DDS Interoperability

Because `MicroXRCEAgent` bridges the MCU's XRCE-DDS stream directly onto standard RTPS/DDS on the ROS 2 side, any RTPS-compliant ROS 2 RMW implementation interoperates with the firmware without reflashing or changing the agent:

| RMW Implementation | Jazzy | Lyrical | Rolling | Notes |
|---|---|---|---|---|
| **`rmw_fastrtps_cpp`** (Fast DDS, default) | Full | Full | Full | Default cockpit RMW; full discovery, 50 Hz telemetry, closed-loop `/cmd_vel`, EKF, SLAM, and Nav2. |
| **`rmw_cyclonedds_cpp`** (Eclipse Cyclone DDS) | Full | Full | Full | Verified out of the box with `RMW_IMPLEMENTATION=rmw_cyclonedds_cpp` (and `FASTDDS_DEFAULT_PROFILES_FILE` unset): full topic discovery, **50.0 Hz** `/odom/unfiltered` + `/imu/data`, closed-loop `/cmd_vel`, and **30.0 Hz** EKF (`/odom`) across all three distros. |
| **`rmw_zenoh_cpp`** (Eclipse Zenoh) | Bridge required | Bridge required | Bridge required | No direct discovery: `MicroXRCEAgent` speaks RTPS/DDS while Zenoh uses a non-RTPS protocol. Use `zenoh-bridge-ros2dds` to bridge RTPS topics onto a Zenoh session. |

## Related Pages

- [[The Env Partition & Prebuilt Firmware|The-Env-Partition-and-Prebuilt-Images]]
- [[Technical Details|Technical-Details]]
- [[Change Log|Change-Log]]
