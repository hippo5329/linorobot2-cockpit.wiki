# The One-Click Pipeline

**Start 1-Click** — in the header, or `scripts/one_click_pipeline.py` from a shell — takes a
board from plugged-in to a saved map without any further clicks. It is six numbered stages
(the console prints them as `[1/6]` … `[6/6]`, with checks in between such as `[4.7/6]`), each
gated on the last, and it stops at the first one that fails rather than pressing on.

> **In This Guide:** [The Run Outlives the Tab](#the-run-outlives-the-browser-tab) · [The 6 Pipeline Stages](#the-six-stages) · [Running from Shell / CLI Flags](#running-it-from-a-shell) · [Logs](#logs) · [Post-Run Process Management](#after-it-finishes) · [Drive Qualification Suite](#proving-the-base-actually-moves)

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

## The run outlives the browser tab

A run started from the Web UI belongs to the **server**, not to the tab that started it: the
pipeline's output is buffered whether or not a browser is reading, so closing, refreshing or
dropping the page mid-run does not stop a moving robot. Reopening the page — or a second tab —
re-attaches to the live run: it names the run's robot and options, replays the log from its first
line, and rebuilds the verdict when the run ends. Stopping is explicit only: **⏹ Abort** (header
or Operations tab) halts the run at once. A run's verdict never carries over to another robot:
changing the robot clears the terminal state.

## The six stages

Before stage 1, a new run stops whatever stack the previous run left running (see
[below](#after-it-finishes)), so two stacks never fight over one robot. It also refuses a
config carrying values that would fail a run silently, with one line per fault: an EKF
publishing to a frame other than `base_link`, or gravity removed a second time. Replace such a config rather than patching it:
select a `bare_<board>` robot, or copy one from `config/reference/` over it and re-apply your
own pins and kinematics. A `bare_<board>` config is regenerated from its rule on every run
(`[0/6]`).

**A real robot is held until its bring-up is done.** A robot with real wheels moves only once the
bench steps of its [[bring-up checklist|Building-a-Real-Robot#the-bring-up-checklist]] have
passed -- sensors, battery, motors, wheel speed and LiDAR, for the parts it has. Until then the
run stops before anything starts, with `[BRINGUP REQUIRED]` and one line per missing step; a pass
whose values have changed since counts as not done. `--skip-bringup-check` runs anyway.
`--topics-only` moves nothing and is never held, nor is a robot whose wheels are simulated.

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
4. **`[4/6] [BRINGUP]`** Starts `micro_xrce_agent` (the `MicroXRCEAgent` binary), the bringup launch (EKF, LiDAR, TF), and
   then a **rate gate**: `/odom`, `/imu/data` (unless the robot has [[no IMU|Sensors-and-Maps#no-imu]]) and `/scan` must publish at their expected rates
   with valid payloads before the run continues. This is the check that catches a board that
   connected but is not really producing data. Then **`[4.7/6] [POSE]`**: on a simulated robot
   the run checks that the robot starts at the origin, and if it does not, restarts the bringup
   with the agent down for over 3 s, which the firmware counts as a new run and answers by
   zeroing the simulated pose (`--no-pose-reset` skips this; a real base is never touched).
   Then **`[4.8/6] [CLEARANCE]`** on a real robot with a LiDAR: before SLAM, Nav2 or `test_acc`
   moves it, the LiDAR's **whole circle** must show nothing within `--clearance` (0.40 m, or the
   robot's radius + 0.15 m when that is more). Returns inside the robot's own outline (its Nav2
   radius less 5 cm) are the robot itself and are left out. A
   [[mask|Sensors-and-Maps#masking-the-robot-out-of-its-own-scan]] does not hide anything from
   this check: it reads the unmasked `scan_raw`. When something is nearer, the robot is
   **inched** out of the way: 5 cm at a time at 0.05 m/s, each step the one that most increases
   the nearest distance, with the robot's circle (Nav2's `robot_radius`) kept off the path it
   sweeps, straight steps only when it is too close to turn on the spot, every step stopped by
   the LiDAR. Every move stops at once when `/odom` or the scan stops coming (0.3 s and 0.5 s
   old). It gives up after `--inch-max` (0.6 m) and the run ends there, with nothing else
   moved. `--no-inch` stops instead of inching; a `--topics-only` run only reports. A simulated
   robot skips the step unless `--clearance` is given.

   **A LiDAR with a blind sector looks around first.** Where a mask marks the robot's own mast
   or deck, the LiDAR sees nothing beyond it, and those bearings are never counted as clear.
   So before it is judged, the robot moves onto ground its first scan already showed free, far
   enough that the whole circle a turn in place sweeps lies on that ground (straight ahead, or
   on a mecanum base aslant without turning; at most 0.8 m, and with no such spot the run
   stops with nothing moved). There it turns in place 30° at a time, matching each scan
   against the first, until every bearing has been seen; turns back to its heading; and
   retraces the move over the ground it has just swept, whether the look worked or not. A turn
   is refused when anything is already inside its circle and stops if a return comes into it.
   The retrace backs into the blind sector, so it runs only when the turn back ended within 5°
   of the heading; otherwise the robot stays on the open spot and the run says so. The robot
   ends where it was put, with the whole circle judged. A `--topics-only` run does
   not turn: it names the unseen sectors as not judged.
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
   leg. The leg home must also end facing the start heading within `--home-yaw-tolerance`, and
   it waits for Nav2 to report the goal done (or for the robot to hold inside both bounds for
   15 s). The heading is judged once the robot has stopped turning (held within 0.5° for 1 s,
   8 s at most), not when Nav2 reports success: Nav2's goal checker fires while the robot is
   still turning, and a tracked robot can coast 20–30° past the goal heading.

   **On a real robot a motion guard watches from the moment Nav2 is up** -- `test_acc`,
   exploration and every goal leg. Before anything moves and throughout: the scan must keep
   80 % of the LiDAR model's rate over 5 s (a LiDAR short of power slows down before it stops;
   a model the cockpit does not know is held to the rate it showed while the guard got ready),
   the same floor as the bring-up's LiDAR step, and never be older than 1 s (3 scan periods for
   a slow LiDAR, 2 s for one forwarded over Wi-Fi). The battery must hold 10 % to start and 5 %
   after: the board's percentage, or, where it reports none, its voltage placed between the
   config's `pins.battery` `min_v` and `max_v`, judged on the median of 3 s so a moment's sag
   under acceleration is not a trip; a robot with neither is said to be not judged. After a
   trip, `test_acc` is not run, exploration is stopped at once, any goal Nav2 accepts is
   cancelled as it is accepted, and the run ends with the reason (`MOTION GUARD STOPPED THE GOALS: …`; see [[Troubleshooting|Troubleshooting#motion-guard-stopped-the-goals]]). A goal
   whose plan ends outside the outline of the room the LiDAR saw at the start (less 0.30 m) is
   cancelled and reported, not a trip: an explorer chasing a frontier through a gap drives the
   robot into the wall. The floor the robot stood on while that outline was taken counts as room
   (a disc 0.25 m wider than the margin round each of its poses), so a leg home that ends behind a
   masked LiDAR sector, where the scan has no returns, stays inside. `--explore-beyond-room` lifts that for a robot meant to cross rooms.
   When those refusals keep coming and the map has not grown for 60 s, the room is explored:
   exploration ends (`room_explored`) and Nav2 drives the robot home from wherever it stopped,
   however near home that is. Before any of this, once Nav2 is up, a LiDAR that sees the robot's
   own mount inside its footprint (returns the mask does not cover) refuses the Nav2 step with
   nothing moved: Nav2's collision monitor would hold the robot still. The refusal names the
   sector to add to `lidar.mask.sectors`.

   **With `--test-acc`** the drivetrain is measured between the initial map and the goals. Nav2
   first runs on **half** the config's speed and acceleration limits while the map is built
   (by exploration, or what SLAM sees before the goals). Then **`[6.2/6] [TEST_ACC]`**: Nav2
   stops, and the robot is moved (after the same look round a blind sector) to where nothing is
   within the room `test_acc` needs: one planned move, up to 2.5 m, to the spot with the most open
   floor its scan saw free, then 5 cm steps if needed. That scan is kept. That room is
   `--test-acc-clearance` (1.0 m) or, for a fast robot, more: its radius plus the distance one
   full-power second at its top speed carries it (with 0.1 s of coasting and 5 cm);
   [`test_acc`](Building-a-Real-Robot#find-the-real-limits-acc) runs at full power, as the tool's `acc`
   command, entered by the boot escape as Hardware Tests enters it: on a Wi-Fi robot by
   `lino-tool` and the tool's terminal, and `lino-stop` halts it; on a serial robot (the UNO Q,
   or an ESP32 or RP2 on USB) the tool's console is the Micro-XRCE-DDS port itself, the agent is
   paused while the tool holds it, and the board's next session is proved by data before
   anything continues. Either way the board always leaves the tool with `stop` and `base` (a
   serial board that does not answer is reset), and nothing is written to its env. The robot then drives back to the kept scan by matching the LiDAR against it.
   The board restarted, so its odometry is a new count and is not used; the match starts from
   home's spot and from `test_acc`'s own count of the move (by its gyro and by its wheels), so
   a robot left 0.4 m off and turned 60° is found. A first fix that is weak or that another pose
   fits nearly as well stops the drive with nothing moved. A mecanum base slides home with its
   heading held and turns last, closed on `/odom`; where its LiDAR is blind, the way home is
   judged against what the start scan saw there. The EKF, which had no measurements while
   the tool ran, is set to the start scan's pose as soon as the board is back. Then the
   PID gains and Nav2 limits are derived from the measurement, as
   `drivetrain_report.py --from-test-acc` does: the speed it reached, an acceleration no higher
   than the measured step's (0.9 of the top speed over its time to 90 %), and on a mecanum
   base a sideways limit of 0.8 of the forward one. The rest of the run uses them, the new gains are
   written to the board, and **`[6.3/6] [NAV2]`** restarts Nav2 on the measured limits. The Web UI's 1-Click runs this step by default
(**Measure the drivetrain first (test_acc)**, ticked); the command line runs it only with
`--test-acc`. Your
   config file is not rewritten: the run prints the `drivetrain_report.py … --write` command that
   keeps the result. On the Sim MCU, whose firmware refuses `test_acc` on simulated wheels, the
   same drivetrain model is stepped on the robot computer instead and nothing moves.

Then **`[6.5/6] [DRIVE]`** runs the [drive suite](#proving-the-base-actually-moves) (it runs
here, after Nav2: run before SLAM, it would leave a residual in the pose that SLAM anchors its
map to; `--no-drive-test` skips it). Last, **`[MAP]`** saves the map under
`maps/` (`maps/one_click_map.yaml` / `.pgm` by default). A `--map` run has no new map to save,
a robot with no scan source ran no SLAM and has none either (the step says so; it is not a
failure), and a `--topics-only` run stops after the drive suite.

**The battery is watched all run.** From the topic gate on (unless nothing moves:
`--topics-only --no-drive-test`), a logger reads `/battery` about once a second through the
stack's rosbridge, and the run marks its steps: the clearance check, exploration, `test_acc`, the
Nav2 goals, the drive suite, and the stretches at rest. While `test_acc` runs the board is off
Micro-XRCE-DDS, so it measures the pack itself. The run ends with one line, which the Web UI's
Operations card also shows under the verdict:

```text
BATTERY_SAG: worst 10.42 V during test_acc, 0.56 V (5.1 %) below 10.98 V at rest; lowest per step: clearance 10.88 V, exploration 10.61 V, test_acc 10.42 V (612 /battery samples)
```

The rest voltage is the median at rest before the first motion; the run waits up to 15 s for the
logger's first readings. Without them it takes the later stretches at rest, where a recovering
pack reads a little low, so the sag is understated, never inflated. A dip shorter than a second
can fall between two readings. A board that publishes no `/battery` gives
`BATTERY_SAG: not measured`.

## Running it from a shell

```bash
python3 scripts/one_click_pipeline.py --controller pico2 --distro jazzy
python3 scripts/one_click_pipeline.py --controller gendrv --firmware prebuilt --no-nav2
python3 scripts/one_click_pipeline.py --robot my_robot --no-explore --shutdown-when-done
python3 scripts/one_click_pipeline.py --robot my_robot --map maps/one_click_map.yaml
python3 scripts/one_click_pipeline.py --robot my_robot                             # a real robot: auto
python3 scripts/one_click_pipeline.py --robot my_robot --topics-only --no-drive-test
```

With no `--mode`, the robot decides, as in the Web UI: a real robot (a reference design, a
robot built from one, or any robot with a pin assigned) runs in `auto`, everything else in
`sim`. A real robot simulates nothing, so a run that asks for Sim mode, or for the Sim MCU, is
refused before anything starts: `[SIM REFUSED] '<robot>' is ... a real robot, which simulates
nothing`. Leave `--mode` out, or give `--mode real` ([[SIM REFUSED|Troubleshooting#sim-refused]]).

Useful flags:

| Flag | Effect |
|---|---|
| `--robot NAME` | use `<config>/NAME_config.yaml` (default `bare_sim`, the Sim MCU robot) |
| `--controller ENV` | override the base controller / `pio_env` (`pico2`, `esp32`, `gendrv`, …); default: the robot config's own. Without `--robot` it also selects the config (`<ENV>_config.yaml`, or the one whose `base_controller.name` matches) |
| `--controller sim` | the **Sim MCU**: the firmware runs on the robot computer, nothing is built or flashed (see [Simulation Mode](Simulation-Mode-and-the-Bare-Module#the-whole-stack-with-no-board-at-all-the-sim-mcu)) |
| `--skip-bringup-check` | move a real robot even though its bring-up checklist is not complete |
| `--mode {sim,auto,real}` | `sim` forces every simulated-sensor flag on, `real` forces them off, `auto` lets the config decide (a robot with real wheels then runs with the room check, the motion guard and the bring-up hold). Default: `auto` for a real robot, `sim` for the rest. A real robot under `sim` is refused (`[SIM REFUSED]`) |
| `--distro {jazzy,lyrical,rolling,auto}` | ROS 2 distribution (default: `$ROS_DISTRO`, else the one installed under `/opt/ros`) |
| `--firmware {auto,build,prebuilt}` | where the image comes from (default `auto`) |
| `--flash` | write the app even if the probe says the board is up to date |
| `--no-auto-update` | never reflash on a stale verdict (`--flash` still overrides) |
| `--skip-build` | flash what is already built; do not run `pio` |
| `--skip-flash` | don't touch the board at all — this also skips the env block, so the run tests whatever the board already carries |
| `--require-board` | fail when no board is on the bus, instead of falling back to the Sim MCU |
| `--no-explore` | drive the fixed goal round trips instead of frontier exploration |
| `--require-goal` | the goal must actually be reached (judged by distance from the goal pose); also selects the fixed goal instead of exploration |
| `--goal-tolerance M` | metres from the goal pose that count as reached (default: the robot's Nav2 `xy_goal_tolerance` + 0.05) |
| `--home-yaw-tolerance R` | radians: the leg home must also end facing the start heading within this (default: the robot's Nav2 `yaw_goal_tolerance` + 0.05) |
| `--explore-timeout S` | seconds exploration may take (default 900) |
| `--explore-beyond-room` | a real robot's goals may lie outside the room its LiDAR saw at the start (several rooms); by default the motion guard cancels them |
| `--goal-round-trips N` | round trips to the goal and back (default 4; `0` = one goal) |
| `--goal-timeout S` | seconds per goal leg (default 180 when the goal must be reached or round trips are on, which is the default; 25 for a single goal that need not be reached) |
| `--no-nav2` | SLAM only, no Nav2 |
| `--map FILE.yaml` | navigate on a saved map: `map_server` + AMCL instead of SLAM, starting at the map's origin (see [Sensors and Maps](Sensors-and-Maps#navigating-on-a-saved-map)) |
| `--world {wall,rooms,map}` | the simulated world: one room with the obstacle wall (default), four rooms joined by doors (for exploration), or a saved map |
| `--world-map FILE.yaml` | the saved map the simulator raycasts as the world (`--world map`) |
| `--topics-only` | stop after the topic gate and the drive suite: no SLAM, Nav2 or map (the real-sensor run) |
| `--no-pose-reset` | don't return a simulated robot to the origin before SLAM |
| `--no-drive-test` | skip the drive suite |
| `--clearance M` | nothing within M metres of a real robot before anything moves it (default 0.40 m, or the robot's radius + 0.15 m when that is more; `0` skips the check; given on a simulated robot, the check runs there too) |
| `--no-inch` | when the room is short of `--clearance`, stop instead of inching the robot clear |
| `--inch-max M` | give up inching after M metres (default 0.60) |
| `--test-acc` | measure the drivetrain between the initial map and the goals, and finish the run on the gains and limits derived from it (a real robot on serial or Wi-Fi, or the Sim MCU) |
| `--test-acc-clearance M` | the least room `test_acc` needs all round (default 1.0; a fast robot is asked for more: its radius plus one full-power second at top speed) |
| `--shutdown-when-done` | tear the stack down when finished (default: leave it running) |
| `--skip-mcu-check` | flash even when the USB bus says the board is different silicon than the config builds for |
| `--host-laser` | Sim mode: `/scan` from the robot computer's simulated laser instead of the board's emulator, for a board whose link cannot carry its simulated scan (an ESP32 or ESP32-S3 on serial with no LiDAR bridge); refused on a real robot |
| `--explore-min-area M2` | the explored map must reach this many m² for the run to pass (default 0 = no check); "complete" alone only means no frontier was left |
| `--explore-sec S` | seconds of the mapping spin that runs when Nav2 is skipped (default 15) |

`--world` and `--world-map` are ignored on a real robot. `python3 scripts/one_click_pipeline.py --help`
lists the rest (the build and flash timeouts, `--goal-x` / `--goal-y`, `--map-output`).

## Logs

Each run writes into its own directory, `logs/<stamp>/` (for example `logs/20261003-141500/`),
so a second run cannot erase the first one's evidence. `logs/latest` points at the newest run,
and each file also has a top-level symlink (`logs/nav2.log` and so on).

| Log | Written by |
|---|---|
| `oneclick.log` | the run's whole output, as the terminal or the Web UI showed it |
| `battery_sag.jsonl` | the pack's voltage over the run, one reading a line (the `BATTERY_SAG` line is made from it) |
| `progress.log` | the run itself: one timestamped line per stage (`[3/6] FLASH ...`, with the seconds since the start), every failure and the verdict lines, a `still at <stage> for N s` heartbeat every minute while a stage lasts, and how the run ended. Read it first: it says where a run is, and whether it is still moving |
| `build.log` | the PlatformIO build, when one runs |
| `flash.log` | the flasher (application and env block) |
| `bringup.log` | the bringup launch |
| `bringup2.log` | the restarted bringup, when the pose check had to reset the simulated pose |
| `slam.log`, `slam2.log` | SLAM Toolbox, and its one restart |
| `nav2.log`, `nav2_retry.log` | Nav2, and its one restart |
| `explore_lite.log` | frontier exploration (the default Nav2 stage) |
| `test_acc.log` | the drivetrain measurement, with `--test-acc` |
| `test_acc_<stamp>.txt` | `test_acc`'s own output (the tool's transcript), from which the gains and limits are derived; `drivetrain_report.py --from-test-acc` takes it to keep them |
| `motion_guard.log` | the motion guard on a real robot: whether it let the robot move, and the reason for a trip |
| `drive.log` | the mapping spin that runs when Nav2 is skipped, or after a failed drive suite |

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
python3 scripts/drive_suite.py --config <robot>_config.yaml --real            # a real robot
python3 scripts/drive_suite.py --config <robot>_config.yaml --real geometry_msgs/msg/TwistStamped
```

The pipeline runs it at the end, after Nav2 (`--no-drive-test` skips it). Run it by hand
after bringup on any real board: `--config` reads the robot's namespace and drivetrain, and
`--real` drops the simulated room (a Lyrical stack takes `TwistStamped`). The robot moves, so
give it clear floor: [[Step 9 of Building a Real Robot|Building-a-Real-Robot#step-9-first-bringup-and-teleop]].

### Odometry against the room

The base's speed loop steers by its own odometry, so a wrong wheel diameter, a wrong track or a
track that slips in a turn leaves `/odom` agreeing with every command while the robot covers
another distance or turns another angle. With a LiDAR the suite also measures each manoeuvre
by the room: scans taken through the manoeuvre and the stop after it are matched one to the
next, and the distance (or turn) they show is compared with odometry's over the same
intervals. Each line gets a `lidar` column:

```text
forward    ... dist 1.17/1.25 m ok   lidar dist +1.25 m vs odom +1.25 (x1.000) ok
left spin  ... turn +7.04/+7.50 rad ok   lidar turn +7.69 rad vs odom +7.51 (x1.024) ok
LIDAR: straight runs went x0.999 of what odom reported
LIDAR: spins turned x1.004 of what odom reported
```

A difference past 5 % is reported; past 15 % the manoeuvre fails. When it is off, the last
lines name the value that would match: `wheel_diameter` from the straight runs, and
`kinematics.angular_scale` from the spins (`lr_wheels_distance + fr_wheels_distance` on
mecanum). A step the matcher cannot place is left out of both sums, and a bare room with too
little to match says `lidar n/a` rather than passing or failing. The 1-Click turns it on
whenever the scan comes from a LiDAR (`drive_suite.py --lidar` by hand). In simulation mode the
two agree by construction; on a real robot it is the calibration check.

---

Next: [[Sensors, LiDAR & Maps|Sensors-and-Maps]], or [[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module]] to try it with nothing wired.
