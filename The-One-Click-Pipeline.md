# The One-Click Pipeline

**Start 1-Click** — in the header, or `scripts/one_click_pipeline.py` from a shell — takes a
board from plugged-in to a saved map without any further clicks. It is six stages, each
gated on the last, and it stops at the first one that fails rather than pressing on.

> **In This Guide:** [The 6 Pipeline Stages](#the-six-stages) · [Running from Shell / CLI Flags](#running-it-from-a-shell) · [Post-Run Process Management](#after-it-finishes) · [Drive Qualification Suite](#proving-the-base-actually-moves)

```mermaid
flowchart LR
    C["1 Config<br/>generate header + URDF"]
    F["2 Firmware<br/>image for this MCU"]
    P["3 Probe + Flash<br/>only if the board differs"]
    B["4 Bringup + Topics<br/>agent, EKF, rate gate"]
    S["5 SLAM<br/>/map publishing"]
    N["6 Nav2<br/>goal + saved map"]
    C ==> F ==> P ==> B ==> S ==> N
    classDef s fill:#0b3b8c,stroke:#7db8ff,stroke-width:2px,color:#fff,font-weight:bold;
    class C,F,P,B,S,N s;
```

## The six stages

1. **Config.** Generates the C fallback header and the URDF (`generated/` next to your
   config) from the robot's YAML. Nothing is written to the board yet. A config carrying values
   that would fail a run silently is refused here, with one line per fault: the pre-rename
   `use_fake_*` keys or `FAKE` sensors, an EKF publishing to a frame other than `base_link`, or
   gravity removed a second time. Replace such a config rather than patching it: select a
   `bare_<board>` robot, or copy one from `config/reference/` over it and re-apply your own
   pins and kinematics.
2. **Firmware.** Chooses the image for this MCU: the release image for the board
   (`prebuilt`), a local `pio run` (`build`), or build-if-PlatformIO-is-here (`auto`, the
   default). On a robot computer this is almost always the prebuilt release image — no
   toolchain required.
3. **Probe + Flash.** Reads what silicon is actually on the USB bus and refuses to flash a
   mismatched image (`MCU MISMATCH`). Then it asks the board what it is running; if the build
   already matches, the application is **not** rewritten. The 4 KB env block is written fresh on
   every run that touches the board, so a board never inherits the previous run's settings. See [[The Env Partition & Prebuilt Images|The-Env-Partition-and-Prebuilt-Images]].
4. **Bringup + Topics.** Starts `micro_ros_agent`, the bringup launch (EKF, LiDAR, TF), and
   then a **rate gate**: `/odom`, `/imu/data` and `/scan` must publish at their expected rates
   with valid payloads before the run continues. This is the check that catches a board that
   connected but is not really producing data. Then the **drive suite** (below) proves the base
   moves the way it is told. On a simulated robot the run then checks that the robot is back at
   the origin, and if it is not, restarts the bringup with the agent down for over 3 s, which the
   firmware counts as a new run and answers by zeroing the simulated pose.
5. **SLAM.** Launches SLAM Toolbox and waits for `/map`. If none comes in 40 s it asks the node
   its lifecycle state: an `inactive` node is activated, and a node that answers nothing (stuck
   in its configure) is restarted once. See [[Troubleshooting|Troubleshooting]].
6. **Nav2.** Brings up Nav2 (restarting it once if its lifecycle bringup hangs; a failure Nav2
   itself reports is not retried) and drives **four round trips** to a goal behind the virtual
   obstacle wall (x = 3.0) and back home. Every leg must plan around the wall and arrive, with
   180 s per leg. Then it saves the map under `maps/`.

Before stage 1, a new run stops whatever stack the previous run left running (see below), so
two stacks never fight over one robot.

## Running it from a shell

```bash
python3 scripts/one_click_pipeline.py --controller pico2 --distro jazzy
python3 scripts/one_click_pipeline.py --controller gendrv --firmware prebuilt --no-nav2
python3 scripts/one_click_pipeline.py --robot my_robot  --shutdown-when-done
```

Useful flags:

| Flag | Effect |
|---|---|
| `--robot NAME` | use `<config>/NAME_config.yaml` (default `pico2_mecanum`) |
| `--mode {sim,auto,real}` | `sim` (default) forces every simulated-sensor flag on, `real` forces them off, `auto` lets the config decide |
| `--controller ENV` | override the base controller / `pio_env` (`pico2`, `esp32`, `gendrv`, …) |
| `--distro {jazzy,lyrical}` | ROS 2 distribution |
| `--firmware {auto,build,prebuilt}` | where the image comes from |
| `--flash` | write the app even if the probe says the board is up to date |
| `--no-auto-update` | never reflash on a stale verdict (`--flash` still overrides) |
| `--skip-flash` | don't touch the board at all |
| `--controller sim` | the **Sim MCU**: `sim_base_node` is the base, nothing is built or flashed |
| `--require-board` | fail when no board is on the bus, instead of falling back to the Sim MCU |
| `--no-nav2` | SLAM only, then an exploration spin |
| `--explore` | run autonomous frontier exploration instead of fixed waypoint navigation |
| `--sim-world-map FILE.yaml` | use custom obstacle map geometry for simulated raycasting |
| `--map FILE.yaml` | navigate on a saved map: `map_server` + AMCL instead of SLAM, starting at the map's origin (see [[Sensors and Maps|Sensors-and-Maps]]) |
| `--topics-only` | stop after the topic gate and the drive suite: no SLAM, Nav2 or map (the real-sensor run) |
| `--goal-round-trips N` | round trips to the goal and back (default 4; `0` = one goal) |
| `--goal-timeout S` | seconds per goal leg (default 180 when the goal must be reached, else 25) |
| `--shutdown-when-done` | tear the stack down when finished (default: leave it running) |

Logs land in `logs/{build,flash,bringup,slam,nav2,drive}.log` (`bringup2.log`, `slam2.log` and
`nav2_retry.log` when the pose reset, the SLAM restart or the Nav2 restart ran).

## After it finishes

By default the robot **stays running** — bringup, SLAM and Nav2 keep going so you can drive
it, view the map, or send more goals. `scripts/robot_stack.py` remembers the process groups,
so the **Stop** buttons in the UI (Bringup / SLAM / Nav2) still work, or:

```bash
python3 scripts/robot_stack.py --stop
```

Pass `--shutdown-when-done` (or the UI's shutdown control) to have the pipeline tear
everything down itself instead.

The next run stops the kept stack before it starts, and prints what it stopped. The record is
only trusted inside the container that wrote it (it notes the PID namespace and each process's
start time), so a restarted container never signals someone else's processes by a recycled PID.
A stack another user started cannot be stopped from here; the run warns and names it.

## Proving the base actually moves

Rates prove the board *talks*; only driving proves it *moves*, and moves the way it was told.
`scripts/drive_suite.py` runs eight manoeuvres (forward, backward, both turns, both spins,
and a strafe each way) and checks each for the right sign and a plausible magnitude against
`/odom/unfiltered`. The strafe pair runs on every drivetrain: a mecanum base must strafe
without turning, and a 2wd or skid-steer base must not move at all.

```bash
python3 scripts/drive_suite.py                              # plain Twist
python3 scripts/drive_suite.py geometry_msgs/msg/TwistStamped
```

The pipeline runs it after the topic gate (`--no-drive-test` skips it). Run it by hand after
bringup on any real board.

---

Next: [[Web UI Guide|Web-UI-Guide]], or [[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module]] to try it with nothing wired.
