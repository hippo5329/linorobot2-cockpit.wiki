# Multi-Robot Namespacing

> **Set `topic_prefix` and a robot's topics and TF frames move under `/<prefix>/`, so two
> robots can share one ROS 2 network without colliding.**

> **In This Guide:** [How Namespacing Works](#how-it-works) · [Configuring topic_prefix](#setting-it) · [Hardware Verification on Two Boards](#verified-on-two-boards) · [Silent Traps & Debugging](#what-the-second-board-found)

## How it works

`topic_prefix` in a robot's config is consumed on **both** sides:

- **The board** (firmware) prefixes every topic name it uses *and* every frame_id it stamps
  inside them. With `topic_prefix: lino1` a robot publishes `/lino1/odom/unfiltered`,
  `/lino1/imu/data`, `/lino1/imu/mag`, `/lino1/raw_scan` and `/lino1/sonar`, and listens on
  `/lino1/cmd_vel`, with frames `lino1/odom`, `lino1/base_footprint`, `lino1/base_link`,
  `lino1/imu_link` and `lino1/sonar_link`. Both matter:
  a prefixed topic holding a bare frame names something absent from the robot's own TF tree,
  and its EKF will drop the message without a word. Because the prefix lives in the [[env
  partition|The-Env-Partition-and-Prebuilt-Images#the-env-partition]], setting it is a 4 KB
  write — no rebuild.
- **The host stack** (bringup, SLAM, Nav2) runs under the matching ROS namespace and prefixes
  its TF frames, so the EKF, SLAM and Nav2 all refer to *this* robot's topics and frames.

```mermaid
flowchart LR
    subgraph r1["Robot lino1"]
      b1["board → /lino1/…"] --- h1["host stack ns=/lino1<br/>frames lino1/…"]
    end
    subgraph r2["Robot lino2"]
      b2["board → /lino2/…"] --- h2["host stack ns=/lino2<br/>frames lino2/…"]
    end
    r1 --- dds(("one DDS domain")) --- r2
```

TF stays on the **global `/tf`** with the frame *names* prefixed (`lino1/base_link`,
`lino1/odom`) — the ROS 2 multi-robot convention — so the two robots' transform trees coexist
on one `/tf` without collision.

## Setting it

Add to the robot's config `base_controller`:

```yaml
base_controller:
  topic_prefix: lino1     # letters, digits, underscore and /; `lino1` and `lino1/` mean the same
```

Then re-deploy. The board's env is rewritten with the prefix, and bringup/SLAM/Nav2 pick it up
from the same config. A nested prefix (`fleet/lino1`) is allowed; an invalid value is ignored
rather than passed to the middleware (which would reject it and leave the robot silent).

## Or a domain each

Robots that should not see each other at all go on different DDS domains instead:

```yaml
base_controller:
  domain_id: 42           # 0..232; absent = the ROS_DOMAIN_ID the stack was started with
```

The board is flashed for it, and the Sim MCU, the 1-Click and every command the Web UI starts
run on it (the Hardware tab's **ROS Domain ID** field sets it). The micro-ROS agent puts a
board in the domain the *board* asks for and does not read `ROS_DOMAIN_ID`, which is why the
domain is written into the board's env rather than set on the agent. 233 and up have no port on
Fast DDS's default mapping, and the agent refuses them.

## Verified on two boards

Run on a Raspberry Pi Pico W (RP2040, `lino1`) and a Pico 2 W (RP2350, `lino2`), each on its
own robot computer, both on one subnet and one DDS domain:

| check | result |
|---|---|
| topics | both robots' full sets side by side — `/lino1/…` and `/lino2/…`, 13 each, no collision |
| rates, measured from one machine | `/lino1/odom/unfiltered` 50.0 Hz, `/lino2/odom/unfiltered` 49.9 Hz, both `/scan` 10 Hz |
| TF | one global `/tf`; frames `lino1/base_link`, `lino2/base_link`, scans stamped `lino1/laser` / `lino2/laser` |
| isolation | driving `/lino1/cmd_vel` moved lino1 0.42 m and lino2 0.0007 m; the reverse, 0.64 m and 0.0012 m |
| drive suite | 6/6 manoeuvres on each robot (the suite had six then; it has [[eight|The-One-Click-Pipeline#proving-the-base-actually-moves]] now) |

The second board is what made the last one provable. Everything above can be *inferred* from a
single robot; that driving one leaves the other where it stood cannot.

## What the second board found

Two robots exposed two bugs a single robot hid, and both had the same shape: **a namespace
mismatch that nothing reports as an error.** Each left the EKF silent — no `/lino1/odom`, no
`odom → base` transform — while the board's own 50 Hz odometry was perfect all the way to the
EKF's front door.

**1. A params file is matched by the node's fully-qualified name.** Under a namespace the node
is `/lino1/ekf_filter_node`, and the launcher wrote a file keyed `ekf_filter_node:`. Nothing
matched — and a section that matches nothing is not an error. The EKF started on its own
defaults and reported them as its configuration, *including no inputs at all*, which is why it
had nothing to publish. Fixed by re-keying every section to its full path, the same thing
nav2's `RewrittenYaml` does. If you are debugging something similar, the tell is asking the
node what it thinks it was configured with:

```bash
ros2 param get /lino1/ekf_filter_node frequency   # the config's value, or the package default?
```

**2. The board prefixed its topic names but not the frame_ids inside them.** So
`/lino1/odom/unfiltered` arrived stamped `frame_id: odom` — naming a frame that does not exist
in this robot's TF tree, where `robot_state_publisher` publishes `lino1/odom`. The EKF could
not relate the message to its own frames and dropped every one, silently, because an
unrelatable input is not a failure. The firmware now puts the namespace on every frame it
stamps (`odom`, `base_footprint`, `imu_link`, `sonar_link`, `base_link`) as well as every topic
name. Check it with:

```bash
ros2 topic echo /lino1/odom/unfiltered --once | grep frame_id   # expect lino1/odom
```

The audit for that one also turned up an older bug with nothing to do with namespaces: the
**simulated** sonar filled its message field by field and never set a frame at all, so every
simulation-mode board published `/sonar` with an empty `frame_id`.

Re-checked after the firmware moved its prefix buffer to the heap: with `lino1` in the env
every topic came up under `/lino1/` and nothing was dropped.

If the firmware ever runs out of room to build a prefixed name it says so on the console —
`[topic] no room to prefix "<name>" -- publishing it unprefixed` — rather than dropping the
prefix quietly, because a silent drop would split one robot's graph across two namespaces. The
buffer holds twenty-four names, which is more than the firmware uses.

---

Back to [[Home]] · [[Troubleshooting|Troubleshooting]].
