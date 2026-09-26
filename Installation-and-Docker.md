# Installation & Docker

Everything runs on the **robot computer** — the Linux machine your board is plugged into.
Any Linux works (Raspberry Pi OS, Debian, Ubuntu, Fedora, Arch); ROS 2 and every tool run
inside the container, so the machine only has to provide a 64-bit kernel, the USB bus and a
container engine.

> **In This Guide:** [Docker Quick Start](#quick-start-docker) · [Web UI Access Tokens](#the-access-token) · [Rootless vs Rootful Docker](#rootless-vs-rootful) · [Running Without Docker (Native ROS 2)](#without-docker) · [Updating](#updating)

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

The first start downloads about 1.2 GB of images (a minute or so) and creates
`~/linorobot2-config/` with the reference robot configs, turning it into a git repository —
**that directory is yours** to edit and commit.

`install_docker.sh` installs Docker Engine (rootless) **only** when the machine has neither
Docker nor Podman, and never replaces one you already have.

## The access token

The cockpit can flash firmware and start motors, so every write needs a per-install token.

- The URL in the logs (`http://<robot-computer>:8000/?token=…`) carries it once. Open **that**
  link; the browser stores the token and strips it from the address bar, so later visits are
  plain `http://<robot-computer>:8000`.
- If you open the plain address on a fresh browser, a banner asks for the token. Find it in
  `docker compose logs` or in `~/linorobot2-config/.cockpit_token`.
- `COCKPIT_AUTH=off` in the environment turns the check off on a network you trust.

> [!WARNING]
> Don't paste the `?token=…` link into a chat or an issue — it is the key to your robot
> computer. Share the plain address instead.

## Rootless vs rootful

`docker compose` works with either. The difference is who owns the files the container
writes into `~/linorobot2-config/`:

- **Rootless Docker / Podman** — the container's root maps to your user, so files it writes
  are yours. This is what `install_docker.sh` sets up.
- **Rootful Docker** (including Ubuntu's `docker.io` package, which cannot run rootless) —
  the container runs as real root; the entrypoint detects this and drops privileges to match
  the owner of the mounted config directory, so ownership still comes out right.

You do not have to choose; both are handled. The full engineering details and UID/GID mapping explanation are in [[Technical Details & Developer Guide|Technical-Details#9-docker-platform-engineering--permissions]].

## Without Docker

Only if you already run ROS 2 on the machine:

```bash
bash scripts/install_deps.sh            # python3-yaml python3-fastapi python3-uvicorn python3-serial
python3 web/backend/main.py             # supervisor on :8000
```

You must also have ROS 2 (Jazzy or Lyrical), `micro_ros_agent`, `slam_toolbox`,
`nav2_bringup`, `robot_localization`, `imu_tools`, `rosbridge_server`,
`robot_state_publisher`, `joint_state_publisher` and `ldlidar_stl_ros2` installed and
sourced, plus `esptool` and `picotool` to flash. The Docker image carries all of it, which is
why Docker is the recommended path.

## Updating

```bash
cd linorobot2-cockpit
git pull
docker compose pull && docker compose up -d
```

Your robot configs in `~/linorobot2-config/` are never touched by an update.

---

Next: [[The One-Click Pipeline|The-One-Click-Pipeline]].
