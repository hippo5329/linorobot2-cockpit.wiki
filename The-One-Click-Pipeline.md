# The One-Click Pipeline

**Start 1-Click** — in the header, or `scripts/one_click_pipeline.py` from a shell — takes a
board from plugged-in to a saved map without any further clicks. It is six numbered stages
(the console prints them as `[1/6]` … `[6/6]`, with checks in between such as `[4.7/6]`), each
gated on the last, and it stops at the first one that fails rather than pressing on.

> **In This Guide:** [The 6 Pipeline Stages](#the-six-stages) · [Running from Shell / CLI Flags](#running-it-from-a-shell) · [Logs](#logs) · [Post-Run Process Management](#after-it-finishes) · [Drive Qualification Suite](#proving-the-base-actually-moves)

```mermaid
flowchart LR
    C["1 Config<br/>firmware header"]
    F["2 Firmware<br/>image source + probe"]
    P["3 Flash<br/>app only if it differs, env always"]
    B["4 Bringup + Topics<br/>agent, EKF, rate gate, pose check"]
    S["5 SLAM<br/>/map publishing"]
    N["6 Nav2<br/>exploration or goal"]
    D["Drive suite<br/>8 manoeuvres"]
    M["Map save"]
    C ==> F ==> P ==> B ==> S ==> N ==> D ==> M
    classDef s fill:#0b3b8c,stroke:#7db8ff,stroke-width:2px,color:#fff,font-weight:bold;
    class C,F,P,B,S,N,D,M s;
```

## The six stages

Before stage 1, a new run stops whatever stack the previous run left running (see
[below](#after-it-finishes)), so two stacks never fight over one robot. It also refuses a
config carrying values that would fail a run silently, with one line per fault: an EKF
publishing to a frame other than `base_link`, or gravity removed a second time. Replace such a config rather than patching it:
select a `bare_<board>` robot, or copy one from `config/reference/` over it and re-apply your
own pins and kinematics. A `bare_<board>` config is regenerated from its rule on every run
(`[0/6]`).

1. **`[1/6] [CONFIG]`** Generates the C fallback header from the robot's YAML. Nothing is
   written to the board yet. (The URDF is generated later, by the bringup, into `generated/`
   next to your config.)
2. **`[2/6] [FIRMWARE]` / `[PROBE]` / `[BUILD]`** Chooses the image for this MCU: the release
   image for the board (`prebuilt`), a local `pio run` (`build`), or build-if-PlatformIO-is-here
   (`auto`, the default). It reads what silicon is actually on the USB bus and refuses a
   mismatched image (`MCU MISMATCH`), then asks the board what it is running. A build runs only
   when the board's firmware is going to be updated.
3. **`[3/6] [FLASH]` / `[ENV]`** Writes the application only if the probe says the board
   differs (or `--flash` asks). The 4 KB env block is written fresh on every run that touches
   the board, so a board never inherits the previous run's settings. See
   [[The Env Partition & Prebuilt Images|The-Env-Partition-and-Prebuilt-Images]].
4. **`[4/6] [BRINGUP]`** Starts `micro_ros_agent`, the bringup launch (EKF, LiDAR, TF), and
   then a **rate gate**: `/odom`, `/imu/data` (unless the robot has [[no IMU|Sensors-and-Maps#no-imu]]) and `/scan` must publish at their expected rates
   with valid payloads before the run continues. This is the check that catches a board that
   connected but is not really producing data. Then **`[4.7/6] [POSE]`**: on a simulated robot
   the run checks that the robot starts at the origin, and if it does not, restarts the bringup
   with the agent down for over 3 s, which the firmware counts as a new run and answers by
   zeroing the simulated pose (`--no-pose-reset` skips this; a real base is never touched).
5. **`[5/6] [SLAM]`** Launches SLAM Toolbox and waits for `/map`. If none comes in 40 s it asks
   the node its lifecycle state: an `inactive` node is activated, and a node that answers
   nothing (stuck in its configure) is restarted once. With `--map` this stage is
   `[5/6] [MAP]` instead: `map_server` + AMCL on the saved map, no SLAM. When the first map
   does not surround the robot (a sensor with a limited field of view), `[5.5/6]` drives a short
   out-and-back to grow it before Nav2 starts. See [[Troubleshooting|Troubleshooting]].
6. **`[6/6] [NAV2]`** Brings up Nav2 (restarting it once if its lifecycle bringup hangs; a
   failure Nav2 itself reports is not retried). By default it then maps the space by **frontier
   exploration** (explore_lite driving Nav2, up to `--explore-timeout` s) and the robot returns
   to its start. With `--no-explore` or `--require-goal` it instead drives
   `--goal-round-trips` (default 4) round trips to a goal at x = 3.0, behind the obstacle wall
   at x = 2.0, and back home. Every leg must plan around the wall and arrive, with 180 s per
   leg.

Then **`[6.5/6] [DRIVE]`** runs the [drive suite](#proving-the-base-actually-moves) (it runs
here, after Nav2, because running it before SLAM left a residual in the pose that SLAM
anchored its map to; `--no-drive-test` skips it). Last, **`[MAP]`** saves the map under
`maps/` (`maps/one_click_map.yaml` / `.pgm` by default). A `--map` run has no new map to save,
and a `--topics-only` run stops after the drive suite.

## Running it from a shell

```bash
python3 scripts/one_click_pipeline.py --controller pico2 --distro jazzy
python3 scripts/one_click_pipeline.py --controller gendrv --firmware prebuilt --no-nav2
python3 scripts/one_click_pipeline.py --robot my_robot --no-explore --shutdown-when-done
python3 scripts/one_click_pipeline.py --robot my_robot --map maps/one_click_map.yaml
```

Useful flags:

| Flag | Effect |
|---|---|
| `--robot NAME` | use `<config>/NAME_config.yaml` (default `pico2_mecanum`) |
| `--controller ENV` | override the base controller / `pio_env` (`pico2`, `esp32`, `gendrv`, …); default: the robot config's own. Without `--robot` it also selects the config (`<ENV>_config.yaml`, or the one whose `base_controller.name` matches) |
| `--controller sim` | the **Sim MCU**: the firmware runs on the robot computer, nothing is built or flashed (see [[Simulation Mode|Simulation-Mode-and-the-Bare-Module#the-whole-stack-with-no-board-at-all-the-sim-mcu]]) |
| `--mode {sim,auto,real}` | `sim` (default) forces every simulated-sensor flag on, `real` forces them off, `auto` lets the config decide |
| `--distro {jazzy,lyrical,rolling,auto}` | ROS 2 distribution (default: `$ROS_DISTRO`, else the one installed under `/opt/ros`) |
| `--firmware {auto,build,prebuilt}` | where the image comes from (default `auto`) |
| `--flash` | write the app even if the probe says the board is up to date |
| `--no-auto-update` | never reflash on a stale verdict (`--flash` still overrides) |
| `--skip-build` | flash what is already built; do not run `pio` |
| `--skip-flash` | don't touch the board at all — this also skips the env block, so the run tests whatever the board already carries |
| `--require-board` | fail when no board is on the bus, instead of falling back to the Sim MCU |
| `--no-explore` | drive the fixed goal round trips instead of frontier exploration |
| `--require-goal` | the goal must actually be reached (judged by distance from the goal pose); also selects the fixed goal instead of exploration |
| `--explore-timeout S` | seconds exploration may take (default 900) |
| `--goal-round-trips N` | round trips to the goal and back (default 4; `0` = one goal) |
| `--goal-timeout S` | seconds per goal leg (default 180 when the goal must be reached, else 25) |
| `--no-nav2` | SLAM only, no Nav2 |
| `--map FILE.yaml` | navigate on a saved map: `map_server` + AMCL instead of SLAM, starting at the map's origin (see [[Sensors and Maps|Sensors-and-Maps#navigating-on-a-saved-map]]) |
| `--world {wall,rooms,map}` | the simulated world: one room with the obstacle wall (default), four rooms joined by doors (for exploration), or a saved map |
| `--world-map FILE.yaml` | the saved map the simulator raycasts as the world (`--world map`) |
| `--topics-only` | stop after the topic gate and the drive suite: no SLAM, Nav2 or map (the real-sensor run) |
| `--no-pose-reset` | don't return a simulated robot to the origin before SLAM |
| `--no-drive-test` | skip the drive suite |
| `--shutdown-when-done` | tear the stack down when finished (default: leave it running) |

`--world` and `--world-map` are ignored on a real robot. `python3 scripts/one_click_pipeline.py --help`
lists the rest (timeouts, goal position, map output path).

## Logs

Each run writes into its own directory, `logs/<stamp>/` (for example `logs/20261003-141500/`),
so a second run cannot erase the first one's evidence. `logs/latest` points at the newest run,
and each file also has a top-level symlink (`logs/nav2.log` and so on), so the old paths still
work.

| Log | Written by |
|---|---|
| `progress.log` | the run itself: one timestamped line per stage (`[3/6] FLASH ...`, with the seconds since the start), every failure and the verdict lines, a `still at <stage> for N s` heartbeat every minute while a stage lasts, and how the run ended. Read it first: it says where a run is, and whether it is still moving |
| `build.log` | the PlatformIO build, when one runs |
| `flash.log` | the flasher (application and env block) |
| `bringup.log` | the bringup launch |
| `bringup2.log` | the restarted bringup, when the pose check had to reset the simulated pose |
| `slam.log`, `slam2.log` | SLAM Toolbox, and its one restart |
| `nav2.log`, `nav2_retry.log` | Nav2, and its one restart |
| `explore_lite.log` | frontier exploration (the default Nav2 stage) |
| `drive.log` | the mapping spin that runs when the drive suite is skipped or has failed |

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

The pipeline runs it at the end, after Nav2 (`--no-drive-test` skips it). Run it by hand
after bringup on any real board.

---

Next: [[Web UI Guide|Web-UI-Guide]], or [[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module]] to try it with nothing wired.
