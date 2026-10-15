# Reference Design: Pimoroni Motor 2040 (RP2040, mecanum or 4WD)

> [Overview](#overview) · [Hardware](#key-hardware-specifications) · [Wiring](#wiring) · [Setup](#setup-step-by-step) · [Status](#status)

| | |
|---|---|
| Config | `pimoroni_motor2040_config.yaml` |
| Drivetrain | 4WD mecanum, or a 4WD skid steer with `kinematics.base_type: skid_steer` (the same pins) |
| MCU | RP2040, 2 MB flash, native USB |
| Firmware image | `pico-jazzy` / `pico-lyrical` plus the design's env block |
| micro-ROS link | USB serial (the RP2040's native USB, 921600 baud) |
| LiDAR | LD19 on the robot computer's USB (`/dev/ttyUSB0`, 230400 baud) |
| Status | ⬜ from the vendor's documentation; not yet run on a board |

---

## Overview

Pimoroni's **Motor 2040**: an RP2040 with two **DRV8833** dual bridges, four JST-SH encoder ports,
a Qw/ST I2C connector and a sense mux that reads the supply voltage and each motor's current. This design
runs four motors as a mecanum robot (or a 4WD skid steer) and publishes `/battery` from the mux.

It is a controller design: applied to a robot that still has the one default chassis, it brings that
chassis too; applied to a robot with its own chassis, it brings only the controller. Pins are from
Pimoroni's board header, [`motor2040.hpp`](https://github.com/pimoroni/pimoroni-pico/blob/main/libraries/motor2040/motor2040.hpp).

---

## Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | RP2040, 2 MB flash | native USB; no radio |
| **Motor driver** | 2 × DRV8833 | IN1/IN2 with PWM on both, no enable (`DRV8833`, the dual-PWM scheme); rated to 10.8 V, so check your motors' supply against it |
| **Encoders** | four JST-SH ports | B = A + 1, as the RP2 PIO encoder needs: a reversed count is an invert |
| **IMU** | none fitted (`AUTO`) | add one on Qw/ST; the boot scan finds it |
| **Battery sense** | GPIO 29 through the sense mux and a 10k / 3.9k divider | `gpio_out: 22=0,24=0,25=1` puts the mux on its voltage channel at boot |
| **Status LED** | GPIO 16 | the sensor header's TRIG, nothing fitted; the board's own LED is a WS2812 on GPIO 18 |

---

## Wiring

| Function | GPIO | Notes |
|---|---|---|
| **Motors A-D P / N** | 4/5, 6/7, 8/9, 10/11 | one PWM slice each |
| **Encoders A-D A / B** | 0/1, 2/3, 12/13, 14/15 |  |
| **I2C SDA / SCL** | 20 / 21 | I2C0, the Qw/ST connector |
| **Battery sense (ADC)** | 29 | the sense mux's output |
| **Mux address** | 22, 24, 25 | driven 0, 0, 1 at boot |
| **Status LED** | 16 | move it before wiring an HC-SR04 to the sensor header |

**Check on the first boot.** The RP2040 release image is the Pico W build, and arduino-pico decides at
boot whether a radio is fitted by reading GPIO 25 and the ADC on GPIO 29 -- this board's sense mux. A
misread starts the Wi-Fi driver on GPIO 23/24/25/29, which a board with no radio does not answer. If the
board does not come up on the release image, build and flash the plain `pico` firmware instead.

The boot banner's `radio=` says what the board answered: `radio=none` when the core found no W, `radio=noanswer(<rc>)` when it guessed a W and nothing answered, `radio=cyw43439r5:<MAC>` only on a real W. The flasher checks it against this design's `mcu: pico`: a board whose radio answers is refused as `[IS A W]` (use the `picow` controller), and a W controller on a board whose radio does not answer is refused as `[NO RADIO]`.

---

## Setup, step by step

1. **Install the cockpit** on the robot computer: [[Installation & Docker|Installation-and-Docker]].
2. **Run the bare module first, in simulation mode:** plug the board in by USB (`/dev/ttyACM0`). The header
   detects its MCU and selects the bare module; keep **No design** and press **🚀 Start 1-Click**
   ([[step 2|Building-a-Real-Robot#step-2-connect-the-board-alone-and-check-micro-ros]]). This proves the
   board and micro-ROS before anything is wired.
3. **Name your robot and select the design.** Type a name in the header's
   [[Robot field|Web-UI-Layout#1-application-header]] and press Enter, then pick *Pimoroni Motor 2040* under
   **Reference Designs** on **MCU & Sim** (tab 1). Your robot is real from then on (**🔧 Real**).
4. **Motors:** lift the robot and run **All motors** in the tool on **Hardware Tests** (tab 6). Each wheel must go
   forward in `FWD` with a positive RPM; fix them with the invert flags on **Drive & Motors** (tab 3).
5. **LiDAR:** plug the LD19 into the robot computer and check the scan on **LiDAR / Scan** (tab 7).
6. **First drive:** leave the tool with **Back to robot (base)**, start **Bringup** (tab 8) and drive gently with **Teleop** (tab 9). With no IMU there is
   no `/imu/data`, and the health check says so.
7. **Speed check:** run the [[speed check against the LiDAR|Building-a-Real-Robot#check-the-speeds-against-the-lidar]]
   and put its ratios into the config before the first Nav2 goal.
8. **SLAM and Nav2:** press **🚀 Start 1-Click**.

---

## Status

The pin map is from the vendor's documentation and passes the pin check and the env generator. It has
not run on a board yet: motor and encoder directions are confirmed the first time one is flashed and driven.

---

[[All reference designs|Reference-Designs]] · [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]] · [[Building a Real Robot|Building-a-Real-Robot]]
