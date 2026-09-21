# Troubleshooting

The cockpit's own rule: **a failure should tell you the one thing to do next.** When a run
fails at the bench, look for a banner at the top of the page (it outlives the collapsed Output
console) and open the Output console for the full text.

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

## `/scan` says NO DATA on a bare module

A bare board has no LiDAR tty. If the run reports `/scan : NO DATA` while `/odom` and
`/imu/data` are fine, check that your robot config really is a bare-module one: the host
emulator takes over only when `use_fake_ld19` is set **and** the configured LiDAR port does not
exist. A config that names a serial LiDAR port which happens to be absent used to leave the
real driver dying on a missing device and SLAM waiting forever; it now falls back to the
virtual room. See [[Fake Mode & the Bare Module|Fake-Mode-and-the-Bare-Module]].

## Nav2 says "Goal failed" but the pipeline passed

The pipeline's Nav2 check passes on *a path planned around the obstacle and the base
responding*, not on goal completion — a deliberately loose gate, because a full goal on a fake
map is not what proves the stack works. A `Goal failed` in `logs/nav2.log` alongside a green
pipeline is usually a TF-timing transient, not a stack fault.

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

## Two robots interfere on one network

Give each a distinct `topic_prefix` — see [[Multi-Robot Namespacing|Multi-Robot-Namespacing]].
Without it, both publish `/odom`, `/scan`, `/map` and the same TF frames, and they will fight.

## Where the logs are

`logs/{build,flash,bringup,slam,nav2,drive}.log` next to the repo. A sweep over several boards
overwrites them each leg — copy them aside between legs.

---

Back to [[Home]].
