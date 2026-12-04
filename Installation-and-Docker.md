# Installation & Docker

Everything runs on the **robot computer** — the Linux machine your board is plugged into.
Any 64-bit Linux with Docker or Podman works; ROS 2 and every tool run
inside the container, so the machine only has to provide a 64-bit kernel, the USB bus and a
container engine.

> **In This Guide:** [Docker Quick Start](#quick-start-docker) · [Web UI Access Tokens](#the-access-token) · [Rootless vs Rootful Docker](#rootless-vs-rootful) · [Raspberry Pi 5 / arm64](#raspberry-pi-5-and-other-arm64-computers) · [Running Without Docker (Native ROS 2)](#without-docker) · [Updating](#updating) · [Advanced](#advanced-after-the-first-run)

## Quick start (Docker)

> [!TIP]
> **Plug the board in first**, then run these. Plugging in first means the very first page
> already names your MCU.

```bash
sudo apt install -y git
git clone https://github.com/hippo5329/linorobot2-cockpit.git
cd linorobot2-cockpit
bash scripts/install_docker.sh          # only if you have neither docker nor podman
docker compose up -d
docker compose logs | grep token        # prints http://<robot-computer>:8000/?token=... -- open that once
```

The first start pulls the robot image from Docker Hub (several GB, so give it time on a slow
link or an SD card) and creates `~/linorobot2-config/` with the reference robot configs,
turning it into a git repository — **that directory is yours** to edit and commit. Set
`COCKPIT_CONFIG_DIR` in the environment or a `.env` file to put it elsewhere, and `ROS_DISTRO`
to `jazzy` for the Jazzy image (Lyrical, the current LTS, is the default).

`install_docker.sh` installs Docker Engine (rootless) **only** when the machine has neither
Docker nor Podman, and never replaces one you already have. It uses Docker's own apt repository
(`docker-ce` plus `docker-ce-rootless-extras`), not Ubuntu's `docker.io`, which cannot run
rootless. Run it as your normal user, not as root. It automates Debian, Ubuntu and their derivatives
(Raspberry Pi OS) only; on any other distro install Docker by
[its own guide](https://docs.docker.com/engine/install/), or use Podman (`podman compose` or
`podman-compose`).

An **Arduino UNO Q** runs the stack on the board itself: see
[UNO Q: the stack on the board](#arduino-uno-q-the-stack-on-the-board) under Advanced.

## The access token

The cockpit can flash firmware and start motors, so every write needs a per-install token.

- The URL in the logs (`http://<robot-computer>:8000/?token=…`) carries it once. Open **that**
  link; the browser stores the token and strips it from the address bar, so later visits are
  plain `http://<robot-computer>:8000`.
- If you open the plain address on a fresh browser, a banner asks for the token. Find it in
  `docker compose logs` or in `~/linorobot2-config/.cockpit_token` (generated on first start,
  mode 0600).
- `COCKPIT_TOKEN=…` in the environment or `.env` chooses the token yourself.
- `COCKPIT_AUTH=off` turns the check off on a network you trust.

> [!WARNING]
> Don't paste the `?token=…` link into a chat or an issue — it is the key to your robot
> computer. Share the plain address instead.

## Rootless vs rootful

`docker compose` works with either. The difference is who owns the files the container
writes into `~/linorobot2-config/`:

- **Rootless Docker / Podman** — the container's root maps to your user, so files it writes
  are yours. This is what `install_docker.sh` sets up.
- **Rootful Docker** (including Ubuntu's `docker.io` package, which has no rootless support) —
  the container starts as real root; the entrypoint drops privileges to your user, so ownership
  still comes out right.

You do not have to choose; both are handled, with nothing to set. How the entrypoint
(`docker/entrypoint.sh`) works it out:

- **Whose files.** `docker-compose.yml` mounts itself read-only at `/run/host-anchor`. That file
  belongs to whoever cloned the repo, so one `stat` gives your uid and gid (its content is
  never read).
- **Rootless or rootful.** Under rootless the anchor shows up owned by container uid 0 (that is
  what the rootless mapping does), so the entrypoint stays root, which *is* you. Under rootful
  it shows your real uid, so the entrypoint creates a matching user, gives it a writable
  `HOME`, hands it the directories the stack writes into (never the whole checkout) and runs
  the cockpit as that user.
- **Serial ports.** `SERIAL_GID` (default 20, `dialout`) aligns the container's dialout group
  with the host's, so the unprivileged user can still open `/dev/ttyACM*` and `/dev/ttyUSB*`.

Overrides, for when the detection is wrong: `COCKPIT_UID` / `COCKPIT_GID` (not `UID`/`GID`,
which compose cannot see), and `COCKPIT_DROP_PRIVS=always|never`.

## Raspberry Pi 5 and other arm64 computers

The robot images are multi-arch: every `linorobot2-cockpit-robot` tag carries an **arm64**
image beside the amd64 one, and Docker picks the right one by itself. Nothing in the quick start
changes.

Verified on a **Raspberry Pi 5 Model B, 4 GB**, Ubuntu 24.04 (aarch64) with Docker Engine 29
and a Pico (RP2040) on USB: flash, env write, topic rates (`/odom` 50 Hz, `/imu/data` 50 Hz,
`/scan` 10 Hz), the drive manoeuvres and the eight-leg Nav2 goal test, on all three drivetrains
and on both Jazzy and Lyrical, in simulation mode.

Memory, measured across those runs with SLAM, Nav2, the EKF and rosbridge all up:

| | |
|---|---|
| Peak used (whole Pi) | 1.48 GB of 3.98 GB |
| Lowest available | 2.5 GB |
| Cockpit container, peak | 1.13 GiB |
| Memory pressure (PSI) | ≤ 0.5 % |

Most of the container is Python processes of ~100 MB each (the launchers, rosbridge, rosapi);
all of Nav2 in its composed container is about 180 MB and `slam_toolbox` about 100 MB. A 4 GB
Pi 5 runs the full stack with more than half its memory free.

> [!TIP]
> The images are several GB. The first pull on an SD card takes a while; let it finish before
> the first 1-Click run.

A robot computer on Wi-Fi should keep its address through a dropped link: see
[Keep the robot computer on the network](#keep-the-robot-computer-on-the-network) under Advanced.

## Without Docker

Only if you already run ROS 2 on the machine:

```bash
bash scripts/install_deps.sh            # python3-yaml python3-fastapi python3-uvicorn python3-serial
python3 web/backend/main.py             # supervisor on :8000
```

You must also have ROS 2 (Jazzy or Lyrical), `micro_ros_agent`, `slam_toolbox`,
`nav2_bringup`, `robot_localization`, `imu_tools`, `rosbridge_server`, `rosapi`,
`robot_state_publisher`, `joint_state_publisher`, `laser_filters`, `explore_lite` and
`ldlidar_stl_ros2` installed and
sourced, plus `esptool` and `picotool` to flash. The Docker image carries all of it, which is
why Docker is the recommended path.

## Updating

```bash
cd linorobot2-cockpit
git pull
docker compose pull && docker compose up -d
```

Your robot configs in `~/linorobot2-config/` are never touched by an update.

## Advanced (after the first run)

Nothing here is needed for a first run on a desktop or a Raspberry Pi on a cable.

### Arduino UNO Q: the stack on the board

On an **Arduino UNO Q** the stack runs on the board with a compose override,
`docker compose -f docker-compose.yml -f docker-compose.unoq.yml up -d`, after a one-time
boot-line setup: see [[Setup, step by step|Reference-Design-Arduino-UNO-Q#setup-step-by-step]].

The board has no swap and at most 4 GB, so memory decides whether Nav2 starts. The compose file sets the
containers' open-file limit (`ulimits: nofile` 65536 soft, 524288 hard): Docker on the UNO Q's
Debian 13 otherwise hands a container a limit of about a billion, and every ROS 2 Jazzy process
sizes its tracing library's (LTTng-UST) file table by it, about 128 MB each, some 2.3 GB for the
stack. Keep that limit in a compose file of your own. Bringup also starts the micro-ROS agent's
program directly rather than through `ros2 run`, and the 1-Click's battery logger reads
`/battery` through rosbridge, which saves a ROS process each.

### Keep the stack's shared memory when you log out

On a robot computer you reach over SSH, run this once. Otherwise logging out of the last session
deletes the stack's shared memory, and every reader started after that gets no data
([[details|Troubleshooting#a-reader-gets-no-data-after-you-logged-out]]):

```bash
sudo scripts/install_keep_ipc.sh
```

### Keep the robot computer on the network

A robot that loses its network address is a robot you cannot reach: no 1-Click, no image pull,
no Web UI. On Wi-Fi this happens quietly. The access point drops the robot for a moment, it
re-associates, and if its DHCP request then goes unanswered it can sit with **no IPv4 address**
for hours. **NetworkManager** gives up after 45 seconds and, when IPv6 came up, still reports the
connection as **connected**. Image pulls then fail with a DNS error such as
`lookup registry-1.docker.io on [::1]:53: ... connection refused`.

Which network service does the robot run?

```bash
systemctl is-active NetworkManager systemd-networkd
```

- **systemd-networkd** (Ubuntu Server's netplan default): its DHCP client keeps retrying on its
  own. Nothing to do.
- **NetworkManager** (Raspberry Pi OS, the Arduino UNO Q, desktop images): make it retry forever,
  and make "no IPv4" count as a failed connection so it reconnects. Note the old values first:

  ```bash
  nmcli con show --active                    # the Wi-Fi connection's NAME
  CON="<that name>"
  nmcli -g ipv4.dhcp-timeout,ipv4.may-fail,connection.autoconnect-retries con show "$CON"
  sudo nmcli con mod "$CON" ipv4.dhcp-timeout infinity ipv4.may-fail no \
       connection.autoconnect-retries 0
  sudo nmcli con up "$CON"                   # applies it (drops Wi-Fi for a few seconds)
  ```

  Run the last line from a keyboard, a USB shell (`adb` on the UNO Q) or an Ethernet session,
  not over the Wi-Fi it restarts.

For a second safety net on NetworkManager, a small watchdog reconnects the robot when it finds
no IPv4 address on two checks in a row (30 s apart):

```bash
sudo tee /usr/local/sbin/wifi-watchdog.sh >/dev/null <<'EOF'
#!/bin/sh
IF=wlan0; CON="<your connection name>"; MARK=/run/wifi-watchdog.miss
if ip -4 -o addr show dev "$IF" scope global | grep -q inet; then rm -f "$MARK"; exit 0; fi
if [ -f "$MARK" ]; then
  logger -t wifi-watchdog "$IF has no IPv4 address: nmcli con up $CON"
  rm -f "$MARK"; nmcli con up "$CON"
else
  touch "$MARK"
fi
EOF
sudo chmod 755 /usr/local/sbin/wifi-watchdog.sh
sudo tee /etc/systemd/system/wifi-watchdog.service >/dev/null <<'EOF'
[Unit]
Description=Re-activate Wi-Fi when it has no IPv4 address
After=NetworkManager.service
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/wifi-watchdog.sh
EOF
sudo tee /etc/systemd/system/wifi-watchdog.timer >/dev/null <<'EOF'
[Unit]
Description=Check the Wi-Fi IPv4 address every 30 s
[Timer]
OnBootSec=2min
OnUnitActiveSec=30s
AccuracySec=5s
[Install]
WantedBy=timers.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now wifi-watchdog.timer
journalctl -t wifi-watchdog                  # every reconnect it made
```

### Building a ROS 2 Rolling image (missing apt packages built from source)

ROS 2 **Jazzy** and **Lyrical** are the published prebuilt images. If you want to test **ROS 2 Rolling** (`resolute`), several navigation and SLAM binaries are not yet published in the Rolling apt archive:

- `ros-rolling-slam-toolbox`
- `ros-rolling-navigation2`, `ros-rolling-nav2-bringup`, `ros-rolling-nav2-map-server` (and the rest of `ros-rolling-nav2-*` / `opennav-*`)
- Optional camera drivers `ros-rolling-depthai-ros-driver` and `ros-rolling-openni2-camera`

To run the full SLAM + Nav2 + exploration stack on Rolling, build the missing packages from source into `/opt/nav2_ws/install` before building `/opt/lino_ws` (so `explore_lite` finds `nav2_msgs`):

1. **Dependencies & sources.** Install the build dependencies (`libceres-dev`, `libsuitesparse-dev`, `libboost-all-dev`, `libompl-dev`, `libgraphicsmagick++-dev`, `libxtensor-dev`, `nlohmann-json3-dev`, `ros-rolling-behaviortree-cpp`, `ros-rolling-bondcpp`, `ros-rolling-twist-mux`, etc.), clone `SteveMacenski/slam_toolbox` (`ros2` branch) and `ros-navigation/navigation2` (`main` branch) into `/opt/nav2_ws/src`, touch `COLCON_IGNORE` in `nav2_system_tests`, and run `rosdep install`.
2. **`slam_toolbox` Rolling patches.** Update `tf2_ros` calls for Rolling's `NodeInterfaces` API (`TransformBroadcaster(*node)`, `CreateTimerROS(*this)`, and `MessageFilter(..., *this, ...)`), and disable the optional Qt RViz plugin (`SlamToolboxPlugin`) in `slam_toolbox/CMakeLists.txt`. Build with `colcon build --merge-install --packages-up-to slam_toolbox --cmake-args -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF`.
3. **`navigation2` source build.** Source `/opt/nav2_ws/install/setup.sh` and build the core stack with `colcon build --merge-install --packages-up-to nav2_bringup nav2_map_server nav2_amcl nav2_navfn_planner nav2_regulated_pure_pursuit_controller nav2_dwb_controller nav2_bt_navigator nav2_behaviors nav2_waypoint_follower nav2_velocity_smoother nav2_collision_monitor nav2_lifecycle_manager nav2_costmap_2d nav2_msgs nav2_smoother --cmake-args -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF`.
4. **Workspace & Astra Pro camera.** Source `/opt/nav2_ws/install/setup.sh` before building `/opt/lino_ws`. `docker/astra_camera_fixes.sh` automatically applies Rolling GCC 15 (`<numeric>`), `image_transport` (`*node_` / `rclcpp::QoS`), `CameraInfoManager` (three node-interface pointers), and `tf2_ros::*TransformBroadcaster(*node_)` patches.
5. **Runtime Rolling handling.** The cockpit launchers handle Rolling's runtime changes automatically:
   - `launchers/bringup.launch.py` transitions `robot_localization`'s `ekf_filter_node` (`configure` → `activate`), which became a `LifecycleNode` in Rolling.
   - `launchers/nav2.launch.py` synchronizes `enable_stamped_cmd_vel` across `following_server` alongside `controller_server`, `behavior_server`, `velocity_smoother`, `collision_monitor`, and `docking_server`.

Verified on arm64 (Raspberry Pi 5 + Yahboom MC200 mecanum robot with ESP32-S3 micro-ROS firmware): SLAM mapping, 3-waypoint Nav2 patrol, and return-to-home completed cleanly on Rolling for both `linorobot2-cockpit` and `linorobot2_hardware`.

---

Next: [[Web UI Guide, step 1|Web-UI-Guide#step-1-open-the-cockpit--try-1-click-first]] (the Sim MCU, with no board), then your board's page under [[Reference Designs|Reference-Designs]], or [[Building a Real Robot|Building-a-Real-Robot]] for a robot of your own.
