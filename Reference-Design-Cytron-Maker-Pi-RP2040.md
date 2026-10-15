# Reference Design: Cytron Maker Pi RP2040 (RP2040, 2WD)

> [Overview](#overview) · [Hardware](#key-hardware-specifications) · [Wiring](#wiring) · [Setup](#setup-step-by-step) · [Status](#status)

<img src="images/refdesign_cytron_maker_pi_rp2040.jpg" width="480" alt="Cytron Maker Pi RP2040: the RP2040, the Grove ports and the motor terminals"/>

<sub>The Maker Pi RP2040, Grove 2 and 3 (the encoders) at the front. Image: Cytron Technologies,
[MAKER-PI-RP2040](https://github.com/CytronTechnologies/MAKER-PI-RP2040), © 2021 Cytron Technologies,
[MIT License](https://github.com/CytronTechnologies/MAKER-PI-RP2040/blob/main/LICENSE) (cropped).</sub>

| | |
|---|---|
| Config | `cytron_maker_pi_rp2040_config.yaml` |
| Drivetrain | 2WD differential (the one default chassis) |
| MCU | RP2040, 2 MB flash, native USB |
| Firmware image | `pico-jazzy` / `pico-lyrical` plus the design's env block |
| micro-ROS link | USB serial (the RP2040's native USB, 921600 baud) |
| LiDAR | LD19 on the robot computer's USB (`/dev/ttyUSB0`, 230400 baud) |
| Status | ⬜ from the vendor's documentation; not yet run on a board |

---

## Overview

Cytron's **Maker Pi RP2040**: an RP2040 with an **MX1508** dual bridge, seven Grove ports, four servo
ports, two WS2812s, a buzzer and a supply sense on GPIO 29. The motors run at the supply voltage, 3.6-6 V,
so it suits small gearmotors. It has no encoder port: the encoders go on two Grove ports.

It is a controller design: applied to a robot that still has the one default chassis, it brings that
chassis too; applied to a robot with its own chassis, it brings only the controller. Pins are from
Cytron's [Maker Pi RP2040 datasheet](https://www.mouser.com/pdfDocs/MAKER-PI-RP2040Datasheet.pdf) and the board's CircuitPython pin map.

---

## Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | RP2040, 2 MB flash | native USB; no radio |
| **Motor driver** | MX1508 | IN1/IN2 with PWM on both, no enable (`MX1508`, the dual-PWM scheme), 1 A per channel (1.5 A peak) |
| **Encoders** | none on the board | Grove 2 (GP2/3) and Grove 3 (GP4/5), 3V3 and GND on each |
| **IMU** | none fitted (`AUTO`) | add one on Grove 4 (I2C0); the boot scan finds it |
| **Battery sense** | GPIO 29, a 1:1 divider (VM/2) | `/battery` from the supply |
| **Supply** | 3.6-6 V | USB, a 1S LiPo or VIN; the motors get the supply voltage: set **Drive & Motors** to the motors you fit |

---

## Wiring

| Function | GPIO | Notes |
|---|---|---|
| **Motor 1 (left) A / B** | 8 / 9 | M1 |
| **Motor 2 (right) A / B** | 10 / 11 | M2 |
| **Encoder 1 A / B** | 2 / 3 | Grove 2 |
| **Encoder 2 A / B** | 4 / 5 | Grove 3 |
| **I2C SDA / SCL** | 16 / 17 | I2C0, Grove 4 |
| **Battery sense (ADC)** | 29 | VM/2 |
| **Status LED** | 0 | its blue GPIO-status LED shows the blink |

**Check on the first boot.** The RP2040 release image is the Pico W build, whose boot-time radio check
reads GPIO 25 (not connected on this board) and GPIO 29 (the supply sense). If it guesses a radio, the
Wi-Fi driver starts on GPIO 23/24/25/29 and fails; if the board does not come up, build and flash the
plain `pico` firmware instead.

The boot banner's `radio=` says what the board answered: `radio=none` when the core found no W, `radio=noanswer(<rc>)` when it guessed a W and nothing answered, `radio=cyw43439r5:<MAC>` only on a real W. The flasher checks it against this design's `mcu: pico`: a board whose radio answers is refused as `[IS A W]` (use the `picow` controller), and a W controller on a board whose radio does not answer is refused as `[NO RADIO]`.

---

## Setup, step by step

1. **Install the cockpit** on the robot computer: [[Installation & Docker|Installation-and-Docker]].
2. **Run the bare module first, in simulation mode:** plug the board in by USB (`/dev/ttyACM0`). The header
   detects its MCU and selects the bare module; keep **No design** and press **🚀 Start 1-Click**
   ([[step 2|Building-a-Real-Robot#step-2-connect-the-board-alone-and-check-micro-ros]]). This proves the
   board and micro-ROS before anything is wired.
3. **Name your robot and select the design.** Type a name in the header's
   [[Robot field|Web-UI-Layout#1-application-header]] and press Enter, then pick *Cytron Maker Pi RP2040* under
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
