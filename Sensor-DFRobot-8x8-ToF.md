# Sensor: DFRobot 8x8 Matrix ToF (SEN0628)

> [Overview](#overview) · [Specifications](#specifications) · [Connecting it](#connecting-it) · [The USB output](#the-usb-output) · [Reading it from a computer](#reading-it-from-a-computer) · [Firmware updates](#firmware-updates) · [On a robot](#on-a-robot) · [Status](#status)

| | |
|---|---|
| Product | DFRobot Gravity 8x8 Matrix ToF 3D Distance Sensor, SKU **SEN0628** |
| Sensor | ST **VL53L7CX** multizone time-of-flight, 64 zones (8 × 8) |
| On-board MCU | Raspberry Pi **RP2040**, running DFRobot's firmware |
| Interfaces | USB-C (CDC serial), Gravity I2C (addresses 0x30–0x33) or UART (115200 baud) |
| Status | ⬜ checked on its own over USB; the cockpit does not read it yet |

---

## Overview

The SEN0628 puts ST's VL53L7CX on a board with an RP2040 that runs the sensor and hands out finished
distances. Each frame is 64 distances in a 60° × 60° square, one per zone, out to about 3.5–4 m. For a
small robot that is a short-range depth image of what is straight ahead: a chair leg, a step or a box below
the LiDAR's plane, which a 2D LiDAR passes over.

The RP2040 does the work the VL53L7CX's own driver would ask of the robot's MCU: loading the sensor's
firmware at power-on and decoding its results. The robot's side only reads distances.

---

## Specifications

From DFRobot's [product wiki](https://wiki.dfrobot.com/sen0628/):

| | |
|---|---|
| Supply | 3.3–5 V |
| Zones | 8 × 8 (64); the I2C/UART library also offers 4 × 4 |
| Field of view | 60° horizontal, 60° vertical, 90° diagonal |
| Range | 20–4000 mm (DFRobot's overview says up to 3.5 m) |
| Accuracy | ±11 mm (white) / ±12 mm (grey) from 20 to 200 mm; ±5 % (white) / ±6 % (grey) from 200 to 4000 mm |
| Frame rate | 15–60 Hz; 15 Hz measured over USB in 8 × 8 |
| I2C | four addresses, 0x30–0x33 (DFRobot's library defaults to 0x33), so up to four on one bus |
| UART | 115200 baud, fixed |
| USB | USB-C, a CDC serial port that streams 8 × 8 frames as text (USB output is 8 × 8 only) |
| Connector | Gravity 4-pin PH2.0 |
| Laser | Class 1 |

---

## Connecting it

- **USB-C** to a computer: the board powers from the cable and shows up as a serial port at once.
  Linux sees an RP2040 with the stock Raspberry Pi USB IDs (`2e8a:000a`, product "Pico") and a
  `cdc_acm` port. **It looks exactly like a Raspberry Pi Pico.** Name it by its serial number
  (`/dev/serial/by-id/usb-Raspberry_Pi_Pico_<serial>-if00`), never by `ttyACMn`, and keep it apart from
  any Pico you flash: a tool that takes it for a Pico may try to flash it.
- **Gravity I2C or UART** to an MCU: the 4-pin connector carries power, ground and the bus. DFRobot's
  wiki shows how to pick I2C or UART and the address; its Arduino library is
  [DFRobot_MatrixLidar](https://github.com/DFRobot/DFRobot_MatrixLidar) (`DFRobot_MatrixLidar_I2C`,
  `DFRobot_MatrixLidar_UART`, `setRangingMode(eMatrix_8X8)`, `getAllData()`, `getFixedPointData(x, y)`).

---

## The USB output

At power-on the board streams frames on its USB port with nothing sent to it (115200 baud is DFRobot's
setting; a CDC port ignores the rate). One frame is eight lines, `y0` to `y7`, each with eight distances
in millimetres and a trailing comma:

```
y0:4000,4000,2551,4000,4000,4000,4000,4000,
y1:4000,4000,4000,4000,4000,4000,1640,1196,
...
y7:1383,1411,1421,1421,1394,1480,1132,875,
```

**4000 means no valid reading** in that zone: nothing in range, or a result the sensor rejected. DFRobot's
firmware V1.3 sets every invalid zone to 4000 (earlier versions could repeat a stale value). Which corner
of the scene `y0`'s first value is depends on how the board is mounted: cover one edge of the lens and
see which zones drop.

---

## Reading it from a computer

Python 3 with no extra packages, Linux:

```python
#!/usr/bin/env python3
"""Print the DFRobot SEN0628's 8x8 frames from its USB serial port: tof_read.py /dev/serial/by-id/..."""
import sys
import termios
import time

port = sys.argv[1]
with open(port, "rb", buffering=0) as f:
    attrs = termios.tcgetattr(f)
    attrs[0] = attrs[1] = attrs[3] = 0                      # raw: no input, output or line processing
    attrs[4] = attrs[5] = termios.B115200
    termios.tcsetattr(f, termios.TCSANOW, attrs)
    rows, frames, t0, buf = {}, 0, time.monotonic(), b""
    while True:
        buf += f.read(256)
        *lines, buf = buf.split(b"\n")
        for line in lines:
            name, _, values = line.decode(errors="replace").strip().partition(":")
            if len(name) != 2 or name[0] != "y" or not name[1].isdigit():
                continue
            rows[int(name[1])] = [int(v) for v in values.split(",") if v.strip()]
            if name == "y7" and len(rows) == 8:
                frames += 1
                rate = frames / (time.monotonic() - t0)
                print(f"frame {frames}  {rate:4.1f} Hz  nearest {min(min(r) for r in rows.values())} mm")
                for y in range(8):
                    print("  " + " ".join(f"{d:5d}" if d < 4000 else "    -" for d in rows[y]))
                rows = {}
```

It skips the partial frame it starts in and prints each whole one, with `-` for an invalid zone:

```
frame 75  15.1 Hz  nearest 875 mm
      -     -     -     -     -     -     -     -
      -     -     -     -     -  2731     -     -
      -     -     -     -     -     -     -     -
   2482     -     -     -     -     -     -  1351
      -     -     -  2523     -     -     -  1254
   1455     -     -     -     -     -  1518  1142
   1434  1437     -     -     -  1516  1346  1036
   1383  1411  1421  1421  1394  1480  1132   875
```

Your user needs access to the port (the `dialout` group on most distributions).

---

## Firmware updates

The RP2040 takes DFRobot's firmware as a UF2 file, the usual RP2040 way: hold the board's **BOOT** button
while plugging in the USB cable, and copy the `.uf2` from DFRobot's wiki to the drive that appears. The
drive goes away by itself when the update is done. DFRobot recommends V1.3 or later (the fix for invalid
zones above).

---

## On a robot

The cockpit has no driver for this sensor yet: nothing turns its frames into a topic. What it could give a
robot, and where it would go:

- **Low obstacles ahead.** Mounted low and level, the bottom rows see what stands under the LiDAR's plane.
  As a point cloud it would belong in the local costmap only, like a depth camera's obstacle layer, and the
  floor must be cut out of it (a level mount sees the floor in its lower rows at a distance set by its
  height).
- **A stop zone** for the collision monitor, the way a [sonar](Sensors-and-Maps#other-sensors) is used
  now, with 64 rays instead of one cone.

Over USB it needs a robot computer near it; on the Gravity connector it would hang off the robot's MCU like
the other I2C sensors.

---

## Status

- **Checked on its own** (USB to a Linux PC, stock firmware): it enumerates as described above, streams
  15 frames a second (151 in 10 s), every line with eight zones, and its distances were steady across
  frames for a still scene. The reader above ran against it.
- **Not done yet:** the I2C and UART connections, a ranging check against a measured target, a mount on a
  robot, and a cockpit driver.

---

[[Sensors, LiDAR & Maps|Sensors-and-Maps]] · [[Building a Real Robot|Building-a-Real-Robot]] · [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]]
