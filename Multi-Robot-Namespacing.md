# Multi-Robot Namespacing

> **Set `topic_prefix` and a robot's topics and TF frames move under `/<prefix>/`, so two
> robots can share one ROS 2 network without colliding.**

## How it works

`topic_prefix` in a robot's config is consumed on **both** sides:

- **The board** (firmware) prefixes every topic name it publishes. With `topic_prefix: lino1`
  a robot publishes `/lino1/odom/unfiltered`, `/lino1/imu/data_raw`, `/lino1/raw_scan`,
  `/lino1/cmd_vel`, `/lino1/sonar`. Because the prefix lives in the [env
  partition](The-Env-Partition-and-Prebuilt-Images), setting it is a 4 KB write — no rebuild.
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
  topic_prefix: lino1     # letters, digits, underscore, / ; slashes are normalised away
```

Then re-deploy. The board's env is rewritten with the prefix, and bringup/SLAM/Nav2 pick it up
from the same config. A nested prefix (`fleet/lino1`) is allowed; an invalid value is ignored
rather than passed to the middleware (which would reject it and leave the robot silent).

## Verified on two boards

Run on a Raspberry Pi Pico W (RP2040, `lino1`) and a Pico 2 W (RP2350, `lino2`), each on its
own robot computer, both on one subnet and one DDS domain:

| check | result |
|---|---|
| topics | both robots' full sets side by side — `/lino1/…` and `/lino2/…`, 13 each, no collision |
| rates, measured from one machine | `/lino1/odom/unfiltered` 50.0 Hz, `/lino2/odom/unfiltered` 49.9 Hz, both `/scan` 10 Hz |
| TF | one global `/tf`; frames `lino1/base_link`, `lino2/base_link`, scans stamped `lino1/laser` / `lino2/laser` |
| isolation | driving `/lino1/cmd_vel` moved lino1 0.42 m and lino2 0.0007 m; the reverse, 0.64 m and 0.0012 m |
| drive suite | 6/6 manoeuvres on each robot |

The second board is what made the last one provable. Everything above can be *inferred* from a
single robot; that driving one leaves the other where it stood cannot.

## What the second board found

Two robots exposed a bug a single robot hid. Both EKFs came up, advertised `/lino1/odom` and
`/lino2/odom`, and published nothing — and there was no `odom → base_footprint` transform from
either. A params file is matched against a node's **fully-qualified** name, so under a
namespace `/lino1/ekf_filter_node` never matched the `ekf_filter_node:` section the launcher
wrote, and a section that matches nothing is not an error. The EKF ran on its own defaults and
said so nowhere — including *no inputs at all*, which is why it was silent.

Fixed by re-keying every section to its full path (the same thing nav2's `RewrittenYaml` does),
in all three launchers. If you are debugging something similar, the tell is asking the node
what it thinks it was configured with:

```bash
ros2 param get /lino1/ekf_filter_node frequency   # the config's value, or the package default?
```

Re-checked after the firmware moved its prefix buffer to the heap: with `lino1` in the env the
board published `/lino1/cmd_vel`, `/lino1/imu/data_raw`, `/lino1/odom/unfiltered`,
`/lino1/raw_scan` and `/lino1/sonar`, and nothing was dropped.

If the firmware ever runs out of room to build a prefixed name it says so on the console —
`[topic] no room to prefix "<name>" -- publishing it unprefixed` — rather than dropping the
prefix quietly, because a silent drop would split one robot's graph across two namespaces. The
buffer holds twenty-four names, which is more than the firmware publishes.

---

Back to [[Home]] · [[Troubleshooting|Troubleshooting]].
