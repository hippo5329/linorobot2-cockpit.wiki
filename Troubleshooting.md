# Troubleshooting

The cockpit's own rule: **a failure should tell you the one thing to do next.** When a run
fails at the bench, look for a banner at the top of the page (it outlives the collapsed Output
console) and open the Output console for the full text.

> [!TIP]
> **Instant Search:** Press <kbd>Ctrl</kbd> + <kbd>F</kbd> (or <kbd>Cmd</kbd> + <kbd>F</kbd>) on this page and paste your exact terminal log or error message to jump directly to its cause and solution.

---

## 🔍 Quick-Reference Symptom Directory

| Observed Symptom / Error Message | Root Cause Area | Direct Link |
|---|---|---|
| **The page asks for a token** | Web UI authentication | [Jump to Fix](#the-page-asks-for-a-token) |
| **`MCU MISMATCH — it won't flash`** | Board silicon vs selected robot config | [Jump to Fix](#mcu-mismatch--it-wont-flash) |
| **A flash failed (`NEXT ACTION:`)** | Bootloader state / USB port permission | [Jump to Fix](#a-flash-failed) |
| **The board connected but there are no topics / SLAM sees nothing** | Micro-ROS transport / baud / boot banner | [Jump to Fix](#the-board-connected-but-there-are-no-topics--slam-sees-nothing) |
| **`SLAM: no map was published`, and `/scan` is fine** | SLAM lifecycle node state or TF lookup | [Jump to Fix](#slam-no-map-was-published-and-scan-is-fine) |
| **`Nav2 did not activate`** | Lifecycle manager service timeout race | [Jump to Fix](#nav2-did-not-activate) |
| **`/scan` says NO DATA on a bare module** | Absent LiDAR port vs simulated LD19 | [Jump to Fix](#scan-says-no-data-on-a-bare-module) |
| **The board reboots forever after a flash (SPI flash size assert)** | Binary header built for larger flash than chip | [Jump to Fix](#the-board-reboots-forever-after-a-flash-and-never-prints-a-banner) |
| **Nav2 fails a goal leg, or ends "goal not reached"** | Goal tolerance, path detours, or residual pose | [Jump to Fix](#nav2-fails-a-goal-leg-or-the-run-ends-goal-not-reached) |
| **Two 1-Click runs fight over one robot** | Stale processes from previous run | [Jump to Fix](#two-1-click-runs-fight-over-one-robot) |
| **The map viewer / canvas shows nothing** | QoS mismatch (`SensorDataQoS` best-effort) | [Jump to Fix](#the-map-viewer--canvas-shows-nothing) |
| **A diagnostic tool "worked" but showed nothing** | Firmware version mismatch in swiss-army image | [Jump to Fix](#a-diagnostic-tool-worked-but-showed-nothing) |
| **An ESP32-S3 on native USB answers nothing after its first flash (`error -71`)** | USB pins still routed to the old firmware's controller | [Jump to Fix](#an-esp32-s3-on-native-usb-answers-nothing-after-its-first-flash) |
| **Two robots interfere on one network** (or poses jump metres with no error) | Two stacks in one DDS domain on one subnet | [Jump to Fix](#two-robots-interfere-on-one-network) |
| **`i2c_detect` says `SDA:-1, SCL:-1` but finds chip** | Displaying compile-time macro vs runtime env | [Jump to Fix](#i2c_detect-says-sda-1-scl-1-but-finds-the-chip-anyway) |
| **A robot config exists but the cockpit does not offer it** | Duplicate `robot.name` in YAML | [Jump to Fix](#a-robot-config-exists-but-the-cockpit-does-not-offer-it) |
| **In simulation mode the robot veers into the wall** | Footprint mismatch or unanchored gyro yaw | [Jump to Fix](#in-simulation-mode-the-robot-slowly-veers-then-parks-against-the-wall-and-never-leaves) |
| **Map view draws live scan at an angle to walls** | Hard iron offset or unanchored EKF yaw | [Jump to Fix](#the-map-view-draws-the-live-scan-at-an-angle-to-the-walls-it-just-mapped) |
| **Bringup health card shows red rows on active robot** | `ros2 topic hz` graph lookup under Fast DDS | [Jump to Fix](#the-bringup-health-card-shows-red-rows-on-a-robot-that-is-clearly-publishing) |
| **`SERVER velocity_smoother IS DOWN` or Nav2 reset** | Composed single-threaded lifecycle bond starvation | [Jump to Fix](#server-velocity_smoother-is-down-or-nav2-lifecycle-reset-during-long-runs) |
| **Where the logs are** | File locations on host and container | [Jump to Fix](#where-the-logs-are) |

---

## The page asks for a token

You opened `http://<robot-computer>:8000` without the key. Open the `?token=…` link the
supervisor printed (`docker compose logs | grep token`) once — the browser then remembers it.
The token is in `~/linorobot2-config/.cockpit_token`. See [[Installation & Docker|Installation-and-Docker]].

## `MCU MISMATCH` — it won't flash

The board on the USB bus is not the silicon the selected robot builds for (e.g. an RP2040 with
a `pico2`/RP2350 robot selected). The run stops **before writing anything**. Pick the robot
that matches the board, or edit `base_controller.name` in the config, and press Start again.

## A flash failed

`flash_mcu.py` prints a `NEXT ACTION:` line and the cockpit raises it as a banner:

- **RP2 (Pico / Pico 2):** unplug, hold **BOOTSEL**, replug, release, then Start again.
- **ESP32:** unplug/replug the USB cable (or hold **BOOT**, tap **EN**, release **BOOT**),
  check the port exists, then Start again.

## The board connected but there are no topics / SLAM sees nothing

The pipeline's rate gate checks `/odom`, `/imu/data` and `/scan` before SLAM. If it fails:

- Confirm the **micro-ROS agent** transport and baud match the board (`serial --dev … -b …`).
  A binary linked against a different ROS 2 build dies with `*** stack smashing detected ***`
  the moment it opens a tty — use the transport the robot actually has.
- Check the board's **boot banner** over serial: it prints `app=`, `distro=`, `git=`. If the
  git revision isn't the build you expect, the board is running something else — reflash.
- **Rates prove the board talks; only driving proves it moves.** Run the six-manoeuvre drive
  suite: `python3 scripts/drive_suite.py`. Perfect 50 Hz topics on a robot spinning in place
  is a real failure mode the rate gate cannot see.

## `SLAM: no map was published`, and `/scan` is fine

Four different faults produce that one line, and they are four different repairs:

- **`slam_toolbox` is stuck in `inactive`.** It is a lifecycle node and its own launch file
  drives the transitions from an event handler; when the configure result event is missed it
  logs `Configuring`, picks its solver, and then says nothing. The pipeline asks for the
  transition directly (`ros2 lifecycle set --no-daemon /slam_toolbox activate`) and tells you
  if that was what it took.
- **`slam_toolbox` is stuck *inside* its configure.** The log looks exactly the same, but the
  node answers no lifecycle query at all, so an activate cannot reach it. The pipeline asks the
  node its state first, and when there is no answer it restarts SLAM once (`logs/slam2.log`)
  and says so: `restarting SLAM once: a new process configures`. Seen on 11 of 1668 SLAM starts
  on the bench, on every board kind. A node that answers `active` and still publishes no map is
  reported, not restarted.
- **A solver plugin would not load.**
- **Every scan is being dropped** because `odom`→`laser` was not in the TF buffer yet. This is
  the confusing one: `/scan` publishes at its full rate throughout, so the rate gate is green
  and nothing looks wrong from outside.

Nav2 fails about half a minute later with `planner_server` unable to transform `base_link` to
`map`, and prints `Invalid frame ID "map" ... frame does not exist` — often a hundred times.
**That is the symptom, not the fault.** A `map` frame only exists once something publishes a map.

The pipeline prints which it was: the last lifecycle transition reached, the node's own
lifecycle answer (`inactive` is the missed event, no answer is the configure that never finished) and the distinct complaints, counted. It reads
`logs/slam.log` for you rather than telling you to, because on a bench that file lives inside a
container the next run destroys.


## `Nav2 did not activate`

Nav2 is a dozen lifecycle servers that `lifecycle_manager` configures and activates one service call
at a time. If one server's reply cannot be delivered, `nav2.log` says so in one line,
`failed to send response to /<node>/change_state (timeout)`, and the manager waits for that reply
forever. It is a DDS discovery race, about 1.5% of Nav2 starts, and a fresh launch clears it. The
pipeline notices the line at once, restarts Nav2 once into `logs/nav2_retry.log`, and says so. If
Nav2 instead reports `Failed to bring up all requested nodes`, a server failed for a real reason (a
plugin, a parameter): the pipeline names the node and does not retry.
## `/scan` says NO DATA on a bare module

A bare board has no LiDAR tty. If the run reports `/scan : NO DATA` while `/odom` and
`/imu/data` are fine, check that your robot config really is a bare-module one: the host
emulator takes over only when `use_sim_ld19` is set **and** the configured LiDAR port does not
exist. A config that names a serial LiDAR port which happens to be absent used to leave the
real driver dying on a missing device and SLAM waiting forever; it now falls back to the
virtual room. See [[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module]].

The fallback keys on the port being **absent**, so the other way to lose `/scan` on a bare
module is to have something else occupy that port. The LiDAR port defaults to `/dev/ttyUSB1`;
plug in any second USB-serial device — another board, a debug bridge, a USB-to-TTL cable — and
it takes that node, the real driver starts against it, and you get:

```
[ld19]: ldlidar communication is abnormal.
[ldlidar_stl_ros2_node-8]: process has died ... exit code 1
```

on repeat, with `/odom` and `/imu/data` both healthy. The tell is `ld19` in `ros2 node list`
where you expected `sim_laser_node`. Unplug the other device, or give the LiDAR an explicit
`base_controller.lidar.serial_port` that cannot collide with it.

## The board reboots forever after a flash and never prints a banner

If the ROM output (which the flasher shows at 115200 when no application banner arrives) reads

```
E (211) spi_flash: Detected size(4096k) smaller than the size in the binary image header(8192k).
                   Probe failed.
assert failed: do_core_init startup.c:328 (flash_ret == ESP_OK)
```

the image was built for a bigger flash than the module has. The board is not damaged — the ROM
loader still answers, so just flash a correct image over it. The usual cause is a stale prebuilt:
see the warning under
[[Prebuilt images|The-Env-Partition-and-Prebuilt-Images#prebuilt-images]], and check the
`built … from commit …` line the flasher prints before it writes.

## Nav2 fails a goal leg, or the run ends "goal not reached"

The pipeline's Nav2 check requires **arrival**. By default it drives four round trips to a goal
behind the obstacle wall (x = 3.0) and back home, and every leg must plan around the wall and
arrive within the goal tolerance. Each leg gets 180 s: the detour is 7–8 m at the ~0.26 m/s the
configs cap at. (`--goal-round-trips 0` without `--require-goal` is the loose check: one goal,
25 s, passing on a plan around the wall.) Before 2026-09-25, a run started from the UI inherited
the 25 s timeout and failed mid-detour; update the image if yours still does.

If a leg fails, `logs/nav2.log` and the pipeline's own verdict line say how far out it stopped
and what Nav2 reported. On a simulated robot, a leg that starts pressed against the wall usually
means the pose from an earlier run survived. A board reboot zeroes it, and so does a new run: a
micro-ROS session after the agent was gone for 3 s or more. A session rebuilt after a shorter blip
is the same run and keeps the pose (since 2026-09-26; before that, every rebuilt session reset it,
and one reset teleported a robot home in the middle of a goal). The board's syslog says which:
`simulated pose reset to origin (new run)` or `the same run, simulated pose kept`. The pipeline
restarts the bringup to get a new run between the drive suite and SLAM unless you pass
`--no-pose-reset`.

## Two 1-Click runs fight over one robot

A run leaves its stack running (bringup, SLAM, Nav2) on purpose. Before 2026-09-25, pressing
Start again launched a second stack beside it. The old launch respawned its micro-ROS agent onto
the serial port the flasher had just released, two agents shared one port and `/imu/data` went
silent, and the old Nav2 kept driving the new run's robot. A new run now stops the kept stack
first and says so (`Stopping what the previous 1-Click run left running: …`). If it warns that
something `did not stop -- started by another user?`, stop that stack as that user
(`python3 scripts/robot_stack.py --stop`); the cockpit cannot signal another user's processes.

## The map viewer / canvas shows nothing

`/scan` and `/imu/data` are published **best-effort** (SensorDataQoS). A tool subscribing
**reliable** never matches them and receives nothing silently — this is why `ros2 topic hz`
can report "none" on a topic that is in fact publishing. rosbridge and the host filters
subscribe best-effort; if you probe by hand, match the QoS.

## A diagnostic tool "worked" but showed nothing

The diagnostic tools are applications inside the [one firmware image](The-Env-Partition-and-Prebuilt-Images),
selected by the `app` env key — switching to one is an env write, and the cockpit streams its
serial output. If a tool needs current firmware (e.g. the ADC calibrator's `[ADC_JSON]` line),
flash the **base** image once to update the whole swiss-army knife, then switch tools.

## An ESP32-S3 on native USB answers nothing after its first flash

The flash succeeds, then the board never prints a banner, the cockpit finds nothing on the bus,
and the kernel log says `can't set config #1, error -71`.

The S3 routes its USB pins to **one of two** controllers: the USB-OTG controller (used by
TinyUSB firmware — ESPHome, or Arduino in USB-OTG mode, which enumerates as `303a:0009`) or the
built-in USB-Serial/JTAG controller the cockpit's S3 image uses (`303a:1001`, "USB JTAG/serial
debug unit"). That routing survives every reset except a power-on. So the first time you flash
the cockpit image over a TinyUSB firmware, the new application runs behind a controller that
is not connected to the port.

**Fix:** unplug the board and plug it back in, once. It comes up as `303a:1001` and stays
there; later flashes need nothing. Expect its `/dev/serial/by-id/` name to change with it, so
point anything that used the old name at the new one (or at `/dev/serial/by-path/`).

## Two robots interfere on one network

Give each a distinct `topic_prefix` — see [[Multi-Robot Namespacing|Multi-Robot-Namespacing]].
Without it, both publish `/odom`, `/scan`, `/map` and the same TF frames, and they will fight.

It does not have to be two robots you know about. **Any** two stacks on the same subnet in the
same `ROS_DOMAIN_ID` discover each other — a second robot computer, a test box, a container on
the host network — and the failure is not an error but a wrong answer: the EKF fuses both
robots' odometry, SLAM matches the other robot's scans, and the map pose jumps by metres while
the drive commands look correct. Check for it directly:

```bash
ros2 topic info -v /odom/unfiltered      # Publisher count: 1 is right; 2 is another robot
```

The `Node name` of the extra publisher names the other robot. Separate them by `topic_prefix`,
by a different `ROS_DOMAIN_ID` (and `base_controller.domain_id` for the board), or by putting
one of them on its own network.

## Where the logs are

`logs/{build,flash,bringup,slam,nav2,drive}.log` next to the repo. A sweep over several boards
overwrites them each leg — copy them aside between legs.


## `i2c_detect` says `SDA:-1, SCL:-1` but finds the chip anyway

Fixed 2026-09-21; if you see it, your image predates the fix. The bus was always opened
from the **env partition** (`envInt("i2c_sda", SDA_PIN)`), but the scan banner printed the
compile-time macro alone — and a prebuilt release image is built from a generated bare
config where that macro is `-1`. So the wiring was being read correctly and reported
wrongly, on every shipped image. It now prints what the bus is actually on, and where the
value came from:

```
Scanning I2C bus (SDA:0, SCL:1, from the env)...
```

The general shape is worth remembering: **when a tool's output disagrees with its own
behaviour, suspect the macro/env split before you re-check your wiring.**

## A robot config exists but the cockpit does not offer it

Fixed 2026-09-21. The robot list keyed on `robot.name` *inside* the file and silently
skipped any repeat, so two files declaring the same name cost one of them its place in the
dropdown — while the CLI, which resolves `--robot <name>` to `<name>_config.yaml` by
filename, could still see and use it. On one bench box three of nineteen configs were
invisible this way.

Every file is listed now, named by its content, and a duplicate name is shown as a conflict
on each file that claims it rather than costing one of them its entry. If you hit this on
an older image: give the files distinct `robot.name` values, or select by filename from the
CLI. A dotfile is never offered — `.active_robot` was briefly selectable as a robot.

## In simulation mode the robot slowly veers, then parks against the wall and never leaves

Fixed 2026-09-22. Two independent settings described one simulated robot and disagreed.

**Its footprint.** The simulation holds the robot `SIM_ROBOT_RADIUS` from a wall — it has always
collided — but that radius was 0.20 m while Nav2 plans with a `robot_radius` of 0.22–0.26 m. So the
robot stopped *inside its own footprint* of the wall: a lethal cell the planner will not plan out of.
The planner keeps emitting correct escape paths and the controller executes none of them, and
`Spin` cannot help because turning does not change which cell you occupy. The simulated radius is
now derived from the same `robot_radius` Nav2 uses, plus 5 cm.

**Its heading.** The simulated magnetometer exists to anchor Madgwick to the room, but it was
neither fused (`bringup.launch.py`) nor published (`pub_mag`). Madgwick integrated the gyro alone,
the simulated gyro bias sat on its clamp at 13.7°/min, and the EKF drifted 52° from the wheels in an
hour. (This paragraph said "the EKF — which trusts Madgwick's yaw as absolute". That was the
intent, not the configuration: `imu0_config` fused only the yaw *rate* until 2026-09-23. See
[[Heading & Magnetometer Calibration|Heading-and-Magnetometer-Calibration]].) The body follows the wheels; Nav2 steers by the
EKF; every goal veers. Both halves now agree: a simulated mag is fused *and* published.
(Since 2026-09-25 the fusion is on the board rather than in Madgwick, and a simulated field is
always fused. See [[Heading & Magnetometer Calibration|Heading-and-Magnetometer-Calibration]].)

If you see it on an older image: reboot the board (the pose zeroes at boot) and expect it again
after tens of goals. Check `/odom/unfiltered` yaw against `/odom` yaw at rest — if they differ by
tens of degrees, it is this.

## The map view draws the live scan at an angle to the walls it just mapped

Fixed 2026-09-23. The angle grows all run, and nothing anywhere prints it — the error lives in
`map -> odom`, which no page displays. One symptom, **five** independent causes, and each one
produces it alone:

1. **The viewer drew in the wrong frame.** `rosviz.js` plotted the robot at its `/odom` pose on a
   map published in `map`. Whatever `map -> odom` correction SLAM had applied was exactly the
   amount by which the drawing was wrong. It now subscribes `/tf` and composes the two.
2. **The EKF was not told to use absolute yaw.** `imu0_config` index 5 was false in every shipped
   config, so the filter fused only rates and had no absolute reference at all.
3. **The wheels did not contribute `vy`.** On a differential base that zero is the non-holonomic
   constraint, and withholding it is withholding information.
4. **Madgwick's `world_frame` was inherited rather than set.** The package default is `enu` today
   and used to be `nwu` — a quarter turn, silently, on an upgrade. (Since 2026-09-25 the board
   fuses the orientation itself, in ENU fixed in the firmware, and madgwick is gone.)
5. **The simulated magnetometer was permanently uncalibrated.** Worth 7.4° at rest.

If you are on an older image, the quickest confirmation is to compare the fused heading with the
wheels' at rest: `ros2 topic echo /odom/unfiltered` against `/odom`. A steady several-degree gap
that does not integrate away is causes 2–5; a gap that appears only in the *drawing*, with the two
topics agreeing, is cause 1.

The whole chain, and how to calibrate, is on
[[Heading & Magnetometer Calibration|Heading-and-Magnetometer-Calibration]].

## The bringup health card shows red rows on a robot that is clearly publishing

Fixed 2026-09-22. `/odom/unfiltered` and `/imu/data` read "no messages" while the 1-Click gate had
just measured both at 50 Hz. The card shelled out to `ros2 topic hz`, whose graph lookup does not
find the micro-ROS agent's publishers under the cockpit's Fast DDS profile; it now subscribes
directly, the way the gate always did, and waits long enough for the agent's endpoints to match.

Two things that produce the same picture and are **not** the cockpit: a stack you launched as root
(`docker exec` without `-u`) leaves shared-memory segments the cockpit's user cannot read — every
row goes red; and a terminal reader without `FASTDDS_DEFAULT_PROFILES_FILE` exported cannot see the
cockpit's stack at all. Start the stack from the page, or read from inside its environment.

## `SERVER velocity_smoother IS DOWN` or Nav2 Lifecycle Reset During Long Runs

In single-threaded composed containers (`component_container --isolated --executor-type single-threaded`), all Nav2 nodes run on one thread. During heavy costmap updates or long path calculations, the single thread is occupied with planning, causing nodes to miss their periodic lifecycle bond heartbeat. Upstream `nav2_lifecycle_manager` interpreted this as a dead server, resetting the navigation nodes and sometimes crashing `route_server`.

Linorobot2 Cockpit disables lifecycle bonds across intra-process nodes by setting `bond_timeout: 0.0` and `bond_heartbeat_period: 0.0` in `launchers/nav2.launch.py`. If you see this on an older release image, update to the latest image (`docker compose pull && docker compose up -d`).

---

Back to [[Home]].

