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

## Verified

On a single ESP32 the prefixed path was checked end to end: `/lino1/odom/unfiltered` at 49 Hz,
`/lino1/scan` carrying data with `frame_id: lino1/laser`, and TF frames `lino1/base_link →
lino1/left_wheel_link` and the EKF's `lino1/odom → lino1/base_footprint`. The default
(no-prefix) layout is unchanged.

Re-checked after the firmware moved its prefix buffer to the heap: with `lino1` in the env the
board published `/lino1/cmd_vel`, `/lino1/imu/data_raw`, `/lino1/odom/unfiltered`,
`/lino1/raw_scan` and `/lino1/sonar`, and nothing was dropped.

If the firmware ever runs out of room to build a prefixed name it says so on the console —
`[topic] no room to prefix "<name>" -- publishing it unprefixed` — rather than dropping the
prefix quietly, because a silent drop would split one robot's graph across two namespaces. The
buffer holds twenty names, which is more than the firmware publishes.

> [!NOTE]
> Running two full robots on one network is the last piece still to be exercised on a
> two-robot bench; the single-robot prefixed path (board + SLAM + Nav2) is validated.

---

Back to [[Home]] · [[Troubleshooting|Troubleshooting]].
