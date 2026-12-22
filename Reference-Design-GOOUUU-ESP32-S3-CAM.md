# Reference Design: GOOUUU ESP32-S3-CAM (2WD, Wi-Fi)

> [Overview](#overview) · [What you need](#what-you-need) · [Pins](#pins) · [Switching the LiDAR's power](#switching-the-lidars-power) · [Battery](#battery) · [Setup](#setup-step-by-step) · [Status](#status)

| | |
|---|---|
| Config | `goouuu_s3_cam_config.yaml` |
| Drivetrain | 2WD differential drive |
| MCU | ESP32-S3 (N16R8: 16 MB flash, 8 MB octal PSRAM) on the GOOUUU ESP32-S3-CAM v1.3 |
| Firmware image | `esp32s3-jazzy` / `esp32s3-lyrical` / `esp32s3-rolling` plus the design's env block |
| Motor driver | An external dual-input bridge rated for the 4S pack (a DRV8871 per motor, or a BTS7960 pair), driven two-PWM (`driver_type: AT8236`, `pwm: -1`) |
| micro-ROS link | Wi-Fi (`transport: udp4`); the board's CH340 (`console: uart0`) for the first flash |
| LiDAR | LD19 on GPIO 41, forwarded over Wi-Fi (`lidar.comm_mode: udp`, port 8889); its 5 V switched by GPIO 46 |
| Status | ⬜ pins checked on a real board; the cockpit firmware has not run on it yet |

![GOOUUU ESP32-S3-CAM wiring](images/refdesign_goouuu_s3_cam_wiring.svg)

---

## Overview

The GOOUUU ESP32-S3-CAM is an inexpensive camera board: an ESP32-S3 module with octal PSRAM, an OV3660
camera, a microSD slot, a CH340 USB-serial bridge and the chip's native USB. This design makes it the
robot's **only MCU**: two motors through an external bridge, two quadrature encoders, an I2C bus for the
IMU and other sensors, a battery divider, and an LD19 LiDAR. There is no robot computer on the robot:
micro-ROS and the LiDAR's data go over Wi-Fi to the computer running the cockpit.

The camera takes most of the board's pins, so the design uses nearly every one that is left, including
the native USB pins (the console moves to the CH340). The camera itself is not used by this firmware.

The same board is the camera of the sister project's hexapod, where it streams video and forwards an
LD19's data over Wi-Fi: [hexapod-cockpit's camera page](https://github.com/hippo5329/hexapod-cockpit/wiki/Camera).

---

## What you need

| Part | Notes |
|---|---|
| GOOUUU ESP32-S3-CAM v1.3 | The N16R8 module. Leave the microSD slot empty: it shares GPIO 38-40 |
| A dual-input motor bridge | Two PWM inputs per motor, rated past the pack's 14.6 V: a DRV8871 per motor (45 V) or a BTS7960 module. A DRV8833 (10.8 V) or a TB6612 (13.5 V) fits only a smaller pack, with its own `min_v`/`max_v` and divider |
| Two DC gear motors with quadrature encoders | 3.3 V encoder outputs |
| An LD19 LiDAR | Its TX into GPIO 41 |
| An NPN transistor and a P-MOSFET, three resistors | The LiDAR's power switch ([below](#switching-the-lidars-power)), for example a 2N3904 and an IRF4905 |
| An IMU on I2C (optional) | Found at boot (`sensors.imu: AUTO`) |
| A battery and its divider | The config's divider is sized for a 4S LiFePO4 pack ([Battery](#battery)) |
| Robot computer | Any computer running the cockpit on the same Wi-Fi ([Installation & Docker](Installation-and-Docker)) |

---

## Pins

| Function | GPIO | Notes |
|---|---|---|
| **Motor 1 (left) IN A / IN B** | 21 / 47 | No pull-up at boot: the wheel stays still through every reset and OTA restart |
| **Motor 2 (right) IN A / IN B** | 1 / 2 | The same |
| **Encoder 1 (left) A / B** | 38 / 39 | The board's microSD pull-ups hold them high: fine for an encoder input, never a motor line |
| **Encoder 2 (right) A / B** | 19 / 20 | The native USB pins (D− / D+), free because the console is on the CH340. Nothing may be plugged into the native USB port |
| **I2C SDA / SCL** | 42 / 14 | 400 kHz; the camera's SCCB keeps the chip's other I2C controller |
| **Battery (ADC)** | 3 | ADC1 channel 2. A strapping pin only once its eFuse is burnt, which a stock chip is not |
| **LD19 data** | 41 | `lidar.rx_pin: 41` |
| **LD19 power** | 46 | `gpio_out`, driven high at boot ([below](#switching-the-lidars-power)) |
| **Console (UART0)** | 43 / 44 | The CH340: the board shows up as `/dev/ttyUSBn`, flashed by its auto-reset |
| **Status LED** | none | The board's only drivable LED, the RGB one on GPIO 48, is left free (`led: -1`) |

Taken by the board, never to be configured: the camera (GPIO 4-13, 15-18) and the flash and octal PSRAM
(26-37). GPIO 0 (boot) and 45 (flash voltage) are strapping pins and stay unused. The cockpit's pin check
reads the boot-time outputs (`gpio_out`) and the LiDAR's pin as well as the motor and encoder pins, and warns
about any strapping or flash pin among them.

Also free on the board, and not driven by this firmware: UART2 on TX 40 / RX 48, for example for serial
bus servos through a bus-servo driver module.

---

## Switching the LiDAR's power

The LD19 draws its 5 V through a high-side switch, so it is off until the firmware runs:

- GPIO 46 → 2.2 kΩ → the NPN's base, 10 kΩ from the base to GND;
- the NPN's collector to the P-MOSFET's gate, 10 kΩ from the gate to 5 V;
- the P-MOSFET's source to 5 V, its drain to the LD19's 5 V.

GPIO 46 is held low by its internal pull-down through reset, boot and flashing, so the LiDAR stays off
until the firmware turns it high early in its start-up (`gpio_out: [{pin: 46, level: 1}]`). GPIO 46
is a strapping pin that must be low in download mode, and nothing in this circuit pulls it high.

---

## Battery

GPIO 3 reads the pack through **10 kΩ over 2.2 kΩ** (`battery.r1: 10000`, `r2: 2200`, ratio 0.180): a full
4S LiFePO4 pack (14.6 V) puts 2.63 V on the pin, inside the ESP32-S3 ADC's calibrated range. The config's
limits are that pack's: `min_v: 10.0`, `max_v: 14.6`. These are the design's values, not a measurement:
compare the tool's `BAT:` reading with a multimeter on the pack and adjust `r2` until they agree, as on the
[[Yahboom YB-EET01|Reference-Design-Yahboom-YB-EET01#the-battery-divider]].

---

## Setup, step by step

The order is [[Building a Real Robot|Building-a-Real-Robot]]'s; this page fills in the board's own values.

1. **Install the cockpit** on the computer that will run the robot over Wi-Fi: [[Installation & Docker|Installation-and-Docker]].
2. **Prove the bare board first**, with nothing wired. Plug in its **native USB** port (a bare ESP32-S3
   image keeps its console there) and press **🚀 Start 1-Click** to flash the release image and run the
   robot in [[simulation mode|Simulation-Mode-and-the-Bare-Module]].
3. **Name your robot and apply the design** under **Reference Designs** on **MCU & Sim** (tab 1). The design
   moves the console to the CH340 (`console: uart0`), so from here on use the board's **CH340** port. Fill
   in the **Secrets** tool tab (Wi-Fi, and the agent address: the computer running the cockpit) and flash
   once over it; after that the board needs only power.
4. **Wire the rest** with the board unpowered: the bridge and motors, the encoders, the I2C sensors, the
   LiDAR and its switch, the battery divider. Nothing goes into the native USB port once the right encoder
   is on 19/20.
5. **Check each part with the tool** on **Hardware Tests** (tab 6): `sensors` for the IMU and `BAT:`,
   `motors` with the wheels off the floor (fix a backwards wheel with its motor **invert**, a negative RPM
   with its encoder **invert**), then the LiDAR on **LiDAR / Scan** (tab 7).
6. **Measure the chassis** and enter it on **Base**: wheel diameter, track, motor RPM and encoder counts.
   The design's kinematics are the default-chassis placeholders.
7. **First drive, speed check, then SLAM and Nav2**, as on [[Building a Real Robot|Building-a-Real-Robot]].

---

## Status

- **Checked on a real board:** the pin plan, the eFuses (GPIO 3 free for the ADC; the flash voltage forced,
  so GPIO 45's strap is ignored), and an LD19 on GPIO 41 read by a test sketch: 415-418 packets/s, no CRC
  errors, 9.9 Hz.
- **Not run yet:** the cockpit firmware on this board, the motors and encoders, the LiDAR's power switch, and
  the battery reading against a meter.

---

[[All reference designs|Reference-Designs]] · [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]] · [[Building a Real Robot|Building-a-Real-Robot]]
