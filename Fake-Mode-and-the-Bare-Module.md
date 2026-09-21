# Fake Mode & the Bare Module

> **A bare Pico 2 or ESP32 with nothing soldered to it runs the whole pipeline —
> odometry, IMU, a LiDAR scan, SLAM, Nav2 and a saved map — before you wire anything.**

![Base & MCU tab with the Fake Mode preview](images/base_mcu_fake_mode.jpg)

This is the cockpit's first-run promise. Flash a board with no wiring, and the firmware
publishes:

- **simulated odometry** — synthetic wheel-encoder ticks (`USE_FAKE_WHEEL`),
- **a simulated 6-DOF IMU** — quaternion telemetry from the fake wheels
  (`USE_FAKE_IMU`),
- **a virtual room's LiDAR scan** — a 10×6 m room raycast from the robot's simulated pose
  (`USE_FAKE_LD19`).

So SLAM Toolbox maps the virtual room, Nav2 plans a path across it, and the map saver writes
it — all on a board with nothing attached.

## Why it matters

You can prove the entire host stack (micro-ROS agent, EKF, SLAM, Nav2, rosbridge, the map
viewer) works before you own a single motor. When something fails later, you already know the
software side is sound — the fault is in the wiring you just added.

## The bare module is the default test subject

Fake Mode is **on by default**. The `Robot` selector's bare-module configs (`bare_esp32`,
`bare_pico2`, …) have every pin set to `-1` (not connected) and every sensor set to fake. This
is deliberately the safest possible starting point: nothing can be driven, so nothing can be
damaged.

## Building up from a bare board

Turn Fake Mode off one subsystem at a time, in the order you build the robot:

```mermaid
flowchart LR
    Bare["Bare module<br/>(all fake)"]
    IMU["Wire IMU<br/>use_fake_imu: false"]
    Batt["Wire battery"]
    Drv["Motor driver + motors"]
    Enc["Encoders"]
    Lidar["LiDAR"]
    Bare ==> IMU ==> Batt ==> Drv ==> Enc ==> Lidar
    classDef s fill:#0b3b8c,stroke:#7db8ff,stroke-width:2px,color:#fff;
    class Bare,IMU,Batt,Drv,Enc,Lidar s;
```

Set only that part's fields on its tab, press **Save robot settings**, and re-deploy. A
half-built robot still flashes and runs — the parts you haven't wired stay simulated. Because
it is [one image with the facts in the env](The-Env-Partition-and-Prebuilt-Images), most of
these changes are a 4 KB env write, not a reflash.

> [!NOTE]
> Real-sensor tests do not want Fake Mode at all — configure only what is actually wired.
> Fake and real can't both own the same subsystem: `use_fake_imu: true` means the firmware is
> synthesising IMU data, so a real IMU on the bus is ignored until you turn it off.

---

Next: [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]] when you start wiring real hardware.
