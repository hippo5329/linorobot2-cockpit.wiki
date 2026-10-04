# Troubleshooting

The cockpit's own rule: **a failure should tell you the one thing to do next.** When a run
fails at the bench, look for a banner at the top of the page (it outlives the collapsed Output
console) and open the Output console for the full text.

Entries are in the order you meet them: install, flash, bringup and topics, SLAM and Nav2,
heading, network. Each gives the symptom, the cause, the check or fix, and the page that
explains the topic.

> [!TIP]
> **Instant Search:** Press <kbd>Ctrl</kbd> + <kbd>F</kbd> (or <kbd>Cmd</kbd> + <kbd>F</kbd>) on this page and paste your exact terminal log or error message to jump directly to its cause and solution.

---

## 🔍 Quick-Reference Symptom Directory

| Observed Symptom / Error Message | Root Cause Area | Direct Link |
|---|---|---|
| **The page asks for a token** | Web UI authentication | [Jump to Fix](#the-page-asks-for-a-token) |
| **A robot config exists but the cockpit does not offer it** | Duplicate `robot.name` in YAML (old images) | [Jump to Fix](#a-robot-config-exists-but-the-cockpit-does-not-offer-it) |
| **`MCU MISMATCH — it won't flash`** | Board silicon vs selected robot config | [Jump to Fix](#mcu-mismatch--it-wont-flash) |
| **A flash failed (`NEXT ACTION:`)** | Bootloader state / USB port | [Jump to Fix](#a-flash-failed) |
| **`[TOOL REFUSED]`** | A hardware tool selected on simulated hardware | [Jump to Fix](#tool-refused) |
| **`[MIXED SIMULATION REFUSED]`** | A robot config with real and simulated parts | [Jump to Fix](#mixed-simulation-refused) |
| **The board reboots forever after a flash (SPI flash size assert)** | Image built for a larger flash than the chip | [Jump to Fix](#the-board-reboots-forever-after-a-flash-and-never-prints-a-banner) |
| **An ESP32-S3 on native USB answers nothing after its first flash (`error -71`)** | USB pins still routed to the old firmware's controller | [Jump to Fix](#an-esp32-s3-on-native-usb-answers-nothing-after-its-first-flash) |
| **A diagnostic tool "worked" but showed nothing** | Old firmware on the board | [Jump to Fix](#a-diagnostic-tool-worked-but-showed-nothing) |
| **`i2c_detect` says `SDA:-1, SCL:-1` but finds the chip** | Old image printed the compile-time macro | [Jump to Fix](#i2c_detect-says-sda-1-scl-1-but-finds-the-chip-anyway) |
| **The board connected but there are no topics / SLAM sees nothing** | micro-ROS transport / baud / boot banner | [Jump to Fix](#the-board-connected-but-there-are-no-topics--slam-sees-nothing) |
| **`/scan` says NO DATA on a bare module** | Absent LiDAR port vs simulated LD19 | [Jump to Fix](#scan-says-no-data-on-a-bare-module) |
| **Bringup health card shows red rows on an active robot** | Stack started as another user, or old image | [Jump to Fix](#the-bringup-health-card-shows-red-rows-on-a-robot-that-is-clearly-publishing) |
| **The map viewer / canvas shows nothing** | QoS mismatch (`SensorDataQoS` best-effort) | [Jump to Fix](#the-map-viewer--canvas-shows-nothing) |
| **`SLAM: no map was published`, and `/scan` is fine** | SLAM lifecycle state or TF lookup | [Jump to Fix](#slam-no-map-was-published-and-scan-is-fine) |
| **`Nav2 did not activate`** | Lifecycle manager service timeout race | [Jump to Fix](#nav2-did-not-activate) |
| **`SERVER velocity_smoother IS DOWN` or Nav2 reset** | Lifecycle bonds in a composed container (old images) | [Jump to Fix](#server-velocity_smoother-is-down-or-nav2-lifecycle-reset-during-long-runs) |
| **Nav2 fails a goal leg, or ends "goal not reached"** | Goal tolerance, detour time, or a surviving pose | [Jump to Fix](#nav2-fails-a-goal-leg-or-the-run-ends-goal-not-reached) |
| **Two 1-Click runs fight over one robot** | A kept stack from the previous run | [Jump to Fix](#two-1-click-runs-fight-over-one-robot) |
| **In simulation mode the robot veers into the wall** | Footprint mismatch or unanchored yaw (old images) | [Jump to Fix](#in-simulation-mode-the-robot-slowly-veers-then-parks-against-the-wall-and-never-leaves) |
| **Map view draws the live scan at an angle to the walls** | Unanchored or uncalibrated heading | [Jump to Fix](#the-map-view-draws-the-live-scan-at-an-angle-to-the-walls-it-just-mapped) |
| **Two robots interfere on one network** (or poses jump metres with no error) | Two stacks in one DDS domain on one subnet | [Jump to Fix](#two-robots-interfere-on-one-network) |
| **Where the logs are** | File locations | [Jump to Fix](#where-the-logs-are) |

---

## The page asks for a token

You opened the page without its access key. Open the `?token=…` link once and the browser
remembers it. Where to find the token: [[Installation & Docker|Installation-and-Docker#the-access-token]].

## A robot config exists but the cockpit does not offer it

Fixed 2026-09-21. Older images listed robots by the `robot.name` inside each file and dropped
any repeat, so two files with the same name cost one of them its place in the dropdown (the CLI,
which resolves `--robot <name>` by filename, still saw it). Now every file is listed and a
duplicate name is shown as a conflict. On an older image, give the files distinct `robot.name`
values, or select by filename from the CLI.

## `MCU MISMATCH` — it won't flash

The board on the USB bus is not the silicon the selected robot builds for (e.g. an RP2040 with
a `pico2`/RP2350 robot selected). The run stops **before writing anything**. Pick the robot
that matches the board, or edit `base_controller.name` in the config, and press Start again.

## A flash failed

`flash_mcu.py` prints a `NEXT ACTION:` line and the cockpit raises it as a banner:

- **RP2 (Pico / Pico 2):** unplug, hold **BOOTSEL**, replug, release, then Start again.
- **ESP32:** unplug/replug the USB cable (or hold **BOOT**, tap **EN**, release **BOOT**),
  check the port exists, then Start again.

## `[TOOL REFUSED]`

The flasher stops before writing anything with `❌ [TOOL REFUSED] …` and
`NEXT ACTION: run this tool on a robot whose config describes that hardware as real.`

The hardware tools measure real hardware, so each is refused when the part it tests is
simulated in the robot config: `test_sensors` when the IMU is, `test_motors` and `test_acc` when
the wheels are, `adc_calibrate` when the battery is. `i2c_detect` runs anywhere. An env written
some other way gets the same check on the board, which then boots `base` instead and says so on
serial. **Fix:** select a robot whose config has that subsystem real (`use_sim_imu`,
`use_sim_wheel`, `use_sim_battery` false), or run `i2c_detect`. The tools are listed under
[[Hardware Tests|Web-UI-Layout#tab-6-hardware-tests-tab-hw-tests--flash-free-hardware-diagnostics]].

## `[MIXED SIMULATION REFUSED]`

The flasher stops before writing anything with `❌ [MIXED SIMULATION REFUSED] Sim and real
cannot mix. This robot would run real … with simulated …`, or bringup stops with the same
message.

**Sim and real cannot mix, and the result of a mix is useless.** Simulated wheels drive a pose
the real IMU never feels, a simulated LiDAR scans a room the robot is not in, and a simulated IMU
on real wheels reports turns nothing measured. The odometry, the EKF and SLAM are each told about
a different robot, so nothing such a run measures or maps means anything. The cockpit refuses it
rather than run it.

**Fix:** a real robot simulates nothing. Turn every simulation toggle off on the **Sensors** tab
(tab 4), name the real IMU (`AUTO`, or `NONE` for a robot without one), and run in **Real** mode. Or run the whole robot in
**Sim** mode, which simulates every part. The message names the real and the simulated parts it
found. The diagnostic tools are not judged by this rule: each tests one real part of a half-built
robot ([[Building a Real Robot|Building-a-Real-Robot]]).

## The board reboots forever after a flash and never prints a banner

If the ROM output (which the flasher shows at 115200 when no application banner arrives) reads

```
E (211) spi_flash: Detected size(4096k) smaller than the size in the binary image header(8192k).
                   Probe failed.
assert failed: do_core_init startup.c:328 (flash_ret == ESP_OK)
```

the image was built for a bigger flash than the module has. The board is not damaged — the ROM
loader still answers, so flash a correct image over it. The usual cause is a stale prebuilt:
see [[Prebuilt images|The-Env-Partition-and-Prebuilt-Images#prebuilt-images]], and check the
`built … from commit …` line the flasher prints before it writes.

## An ESP32-S3 on native USB answers nothing after its first flash

The flash succeeds, then the board never prints a banner, the cockpit finds nothing on the bus,
and the kernel log says `can't set config #1, error -71`.

The S3 routes its USB pins to one of two controllers: USB-OTG (TinyUSB firmware such as
ESPHome, `303a:0009`) or the USB-Serial/JTAG controller the cockpit's S3 image uses
(`303a:1001`). The routing survives every reset except a power-on, so the first cockpit image
flashed over a TinyUSB firmware runs behind a controller that is not connected to the port.

**Fix:** unplug the board and plug it back in, once. It comes up as `303a:1001` and stays
there. Its `/dev/serial/by-id/` name changes with it, so point anything that used the old name
at the new one (or at `/dev/serial/by-path/`).

## A diagnostic tool "worked" but showed nothing

The tools are applications inside the [one firmware image](The-Env-Partition-and-Prebuilt-Images),
selected by the `app` env key. A tool that needs current firmware (e.g. the ADC calibrator's
`[ADC_JSON]` line) prints nothing useful on an old image: flash the **base** image once to update
every tool, then switch tools.

## `i2c_detect` says `SDA:-1, SCL:-1` but finds the chip anyway

Fixed 2026-09-21; your image predates the fix. The bus was always opened on the env partition's
pins, but the banner printed the compile-time macro, which is `-1` in a prebuilt image. The
wiring was read correctly and reported wrongly. Current images print
`Scanning I2C bus (SDA:0, SCL:1, from the env)...`. When a tool's output disagrees with its own
behaviour, suspect the macro/env split before you re-check your wiring.

## The board connected but there are no topics / SLAM sees nothing

The pipeline's rate gate checks `/odom`, `/imu/data` and `/scan` before SLAM. If it fails:

- Confirm the **micro-ROS agent** transport and baud match the board (`serial --dev … -b …`).
  A binary linked against a different ROS 2 build dies with `*** stack smashing detected ***`
  the moment it opens a tty — use the transport the robot actually has.
- Check the board's **boot banner** over serial: it prints `app=`, `distro=`, `git=`. If the
  git revision isn't the build you expect, the board is running something else — reflash.
- **Rates prove the board talks; only driving proves it moves.** Run the eight-manoeuvre drive
  suite, `python3 scripts/drive_suite.py`: perfect 50 Hz topics on a robot that spins in place
  is a failure the rate gate cannot see. See
  [[Proving the base actually moves|The-One-Click-Pipeline#proving-the-base-actually-moves]].

## `/scan` says NO DATA on a bare module

`/odom` and `/imu/data` are fine but `/scan` is not. The host LiDAR emulator takes over only
when `use_sim_ld19` is set **and** the configured LiDAR port does not exist
([[Where the virtual room is raycast|Simulation-Mode-and-the-Bare-Module#where-the-virtual-room-is-raycast]]).

- Check that the robot config really is a bare-module one.
- Check that nothing else holds the LiDAR port (default `/dev/ttyUSB1`). Any second USB-serial
  device takes that node, the real driver starts against it, and the log repeats
  `[ld19]: ldlidar communication is abnormal.` and `process has died`. The tell is `ld19` in
  `ros2 node list` where you expected `sim_laser_node`. Unplug the other device, or set
  `base_controller.lidar.serial_port` to a port that cannot collide.

## The bringup health card shows red rows on a robot that is clearly publishing

`/odom/unfiltered` and `/imu/data` read "no messages" while the 1-Click gate measured both at
50 Hz.

- **An image before 2026-09-22:** the card used `ros2 topic hz`, which does not find the agent's
  publishers under the cockpit's Fast DDS profile. Update the image.
- **A stack started as root** (`docker exec` without `-u`) leaves shared-memory segments the
  cockpit's user cannot read: every row goes red. Start the stack from the page.
- **A terminal without `FASTDDS_DEFAULT_PROFILES_FILE`** cannot see the cockpit's stack at all.
  Read from inside its environment.

## The map viewer / canvas shows nothing

`/scan` and `/imu/data` are published **best-effort** (SensorDataQoS). A tool subscribing
**reliable** never matches them and receives nothing, silently — which is also why
`ros2 topic hz` can report "none" on a topic that is publishing. rosbridge and the host filters
subscribe best-effort; if you probe by hand, match the QoS.

## `SLAM: no map was published`, and `/scan` is fine

Four faults print that one line. The pipeline reads `logs/slam.log` and prints which it was
(the last lifecycle transition, the node's own lifecycle answer, and the distinct complaints):

- **`slam_toolbox` stuck in `inactive`** (a missed configure event): the pipeline activates it
  directly (`ros2 lifecycle set --no-daemon /slam_toolbox activate`) and says so.
- **`slam_toolbox` stuck inside its configure** (no lifecycle answer at all): the pipeline
  restarts SLAM once into `logs/slam2.log` (`restarting SLAM once: a new process configures`).
- **A solver plugin would not load.**
- **Every scan dropped** because `odom`→`laser` was not in the TF buffer yet. `/scan` still
  publishes at its full rate, so the rate gate is green.

Nav2 then fails with `Invalid frame ID "map" ... frame does not exist`, often a hundred times.
**That is the symptom, not the fault:** a `map` frame only exists once something publishes a map.

## `Nav2 did not activate`

`nav2.log` shows `failed to send response to /<node>/change_state (timeout)`: a lifecycle reply
was lost (a DDS discovery race, about 1.5% of Nav2 starts) and the manager waits for ever. The
pipeline restarts Nav2 once into `logs/nav2_retry.log` and says so. If Nav2 instead reports
`Failed to bring up all requested nodes`, a server failed for a real reason (a plugin, a
parameter): the pipeline names the node and does not retry.

## `SERVER velocity_smoother IS DOWN` or Nav2 Lifecycle Reset During Long Runs

On an older image, a busy single-threaded Nav2 container missed its lifecycle bond heartbeats
and the lifecycle manager reset Nav2. Current images disable the bonds (`bond_timeout: 0.0` in
`launchers/nav2.launch.py`); update the image (`docker compose pull && docker compose up -d`).
Why: [[Composed Nav2 lifecycle management|Technical-Details#composed-nav2-lifecycle-management]].

## Nav2 fails a goal leg, or the run ends "goal not reached"

A default 1-Click run maps by frontier exploration (its log is `logs/explore_lite.log`). The goal
legs run with `--no-explore` or `--require-goal`: `--goal-round-trips` (default 4) round trips to
a goal behind the obstacle wall, each leg required to arrive within 180 s
([[The six stages|The-One-Click-Pipeline#the-six-stages]]).

- `logs/nav2.log` and the pipeline's verdict line say how far out a leg stopped and what Nav2
  reported.
- **A leg fails mid-detour after 25 s:** an image before 2026-09-25 gave UI runs the 25 s
  plan-only timeout. Update the image, or pass `--goal-timeout 180`.
- **On a simulated robot, a leg starts pressed against the wall:** the pose from an earlier run
  survived. The board's syslog says `simulated pose reset to origin (new run)` or
  `the same run, simulated pose kept`. Before SLAM the pipeline checks the start pose
  (`[4.7/6] [POSE]`) and restarts the bringup if the robot is not at the origin, unless you pass
  `--no-pose-reset`; a board reboot also zeroes it.

## Two 1-Click runs fight over one robot

A run leaves its stack running on purpose. Before 2026-09-25 a second Start launched a second
stack beside it: two agents on one serial port, `/imu/data` silent, the old Nav2 driving the new
run's robot. A new run now stops the kept stack first and says so
(`Stopping what the previous 1-Click run left running: …`). If it warns that something
`did not stop -- started by another user?`, stop it as that user with
`python3 scripts/robot_stack.py --stop`. See
[[After it finishes|The-One-Click-Pipeline#after-it-finishes]].

## In simulation mode the robot slowly veers, then parks against the wall and never leaves

Fixed 2026-09-22. On an older image the simulated robot's collision radius (0.20 m) was smaller
than Nav2's `robot_radius`, so it stopped inside its own footprint of the wall, a cell the
planner will not plan out of; and its simulated magnetometer was neither published nor fused,
so the heading drifted with the gyro bias. The radius now follows Nav2's `robot_radius` + 5 cm,
and a simulated field is always fused.

On an older image: reboot the board (the pose zeroes at boot). Check `/odom/unfiltered` yaw
against `/odom` yaw at rest; a difference of tens of degrees is this. See
[[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module]].

## The map view draws the live scan at an angle to the walls it just mapped

The angle grows all run, and nothing prints it: the error lives in `map -> odom`. It has
several independent causes (an unanchored or uncalibrated heading, the EKF not fusing absolute
yaw, an old viewer drawing in the wrong frame), listed under
[[How you find out it is wrong|Heading-and-Magnetometer-Calibration#how-you-find-out-it-is-wrong]].

Quick check: compare `ros2 topic echo /odom/unfiltered` with `/odom` at rest. A steady gap of
several degrees is the heading chain; a gap only in the *drawing*, with the two topics agreeing,
is the viewer (fixed 2026-09-23). Then calibrate:
[[Heading & Magnetometer Calibration|Heading-and-Magnetometer-Calibration]].

## Two robots interfere on one network

Give each a distinct `topic_prefix` — see [[Multi-Robot Namespacing|Multi-Robot-Namespacing]].
Without it, both publish `/odom`, `/scan`, `/map` and the same TF frames, and they fight.

It does not have to be two robots you know about. **Any** two stacks on the same subnet in the
same `ROS_DOMAIN_ID` discover each other — a second robot computer, a test box, a container on
the host network — and the failure is a wrong answer, not an error: the EKF fuses both robots'
odometry, SLAM matches the other robot's scans, and the map pose jumps by metres. Check:

```bash
ros2 topic info -v /odom/unfiltered      # Publisher count: 1 is right; 2 is another robot
```

The extra publisher's `Node name` names the other robot. Separate them by `topic_prefix`, by a
different `ROS_DOMAIN_ID` (and `base_controller.domain_id` for the board), or by a separate
network.

## Where the logs are

Each 1-Click run writes its own `logs/<stamp>/` next to the repo, with `logs/latest` and a
top-level symlink per file (`logs/nav2.log` …), so a later run does not overwrite an earlier
one. The file list: [[Running it from a shell|The-One-Click-Pipeline#running-it-from-a-shell]].

---

Back to [[Home]].
