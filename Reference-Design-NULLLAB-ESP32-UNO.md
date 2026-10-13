# Reference Design: NULLLAB ESP32-UNO (ESP32, 2WD)

> [Overview](#overview) · [Hardware](#key-hardware-specifications) · [Wiring](#wiring) · [Setup](#setup-step-by-step) · [Status](#status)

| | |
|---|---|
| Config | `nulllab_esp32_uno_config.yaml` |
| Drivetrain | 2WD differential (the one default chassis) |
| MCU | ESP32-D0WD-V3, CH340G USB serial |
| Firmware image | `esp32-jazzy` / `esp32-lyrical` plus the design's env block |
| micro-ROS link | USB serial (CH340G, 1.5 Mbaud; the chip runs to 2 Mbaud); syslog and OTA run only on the Wi-Fi transport (`udp4`) |
| LiDAR | LD19 on the robot computer's USB (`/dev/ttyUSB1`, 230400 baud) |
| Status | ⬜ from the vendor's documentation; not yet run on a board |

---

## Overview

NULLLAB's **ESP32-UNO**: an ESP32 on the Arduino Uno R3 footprint with an **AT8833** dual bridge
(1.2 A per channel) and two encoder-motor ports. A small 2WD robot's whole base controller. No IMU and no
battery sense.

It is a controller design: applied to a robot that still has the one default chassis, it brings that
chassis too; applied to a robot with its own chassis, it brings only the controller. Pins are from
[nulllaborg/esp32-uno](https://github.com/nulllaborg/esp32-uno) (schematic V1.1).

---

## Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | ESP32-D0WD-V3, 4 MB flash | CH340G USB serial, auto-reset on DTR/RTS |
| **Motor driver** | AT8833 | IN1/IN2 with PWM on both, no enable (`AT8833`, the dual-PWM scheme), 1.2 A per channel |
| **Encoders** | E0/E1 ports (GH1.25) | they supply 5 V; use open-collector or 3.3 V encoder outputs |
| **IMU** | none fitted (`AUTO`) | add one on the I2C headers; the boot scan finds it |
| **Battery sense** | none | the DC jack (6-16 V) reaches no ADC pin |
| **Supply** | DC 6-16 V | 5.5 × 2.1 mm jack, or USB-C |

---

## Wiring

| Function | GPIO | Notes |
|---|---|---|
| **Motor 1 (left) + / -** | 27 / 13 | M0 |
| **Motor 2 (right) + / -** | 4 / 2 | M1; GPIO 2 is a strapping pin |
| **Encoder 1 A / B** | 19 / 18 | E0, A/B as the vendor labels them |
| **Encoder 2 A / B** | 23 / 5 | E1 |
| **I2C SDA / SCL** | 21 / 22 | the four I2C headers |
| **Status LED** | 33 | the analog header (JP1), nothing fitted; the board's LED on GPIO 13 is motor 1's second input |

The DIP switch SW1 must be on the motor side: on the other side GPIO 2, 4, 13 and 27 are header pins
and the wheels do nothing. GPIO 2 is a strapping pin on motor 2: confirm the board still boots and
flashes with the motors connected.

---

## Setup, step by step

1. **Install the cockpit** on the robot computer: [[Installation & Docker|Installation-and-Docker]].
2. **Run the bare module first, in simulation mode:** plug the board in by USB (`/dev/ttyUSB0`). The header
   detects its MCU and selects the bare module; keep **No design** and press **🚀 Start 1-Click**
   ([[step 2|Building-a-Real-Robot#step-2-connect-the-board-alone-and-check-micro-ros]]). This proves the
   board and micro-ROS before anything is wired.
3. **Name your robot and select the design.** Type a name in the header's
   [[Robot field|Web-UI-Layout#1-application-header]] and press Enter, then pick *NULLLAB ESP32-UNO* under
   **Reference Designs** on **MCU & Sim** (tab 1). Your robot is real from then on (**🔧 Real**).
4. **Enter the Wi-Fi keys** in the **Secrets** tool tab only if the robot uses the Wi-Fi transport (`udp4`).
   On USB serial the firmware never starts the radio: no Wi-Fi, no syslog, no OTA.
5. **Motors:** lift the robot and run **All motors** in the tool on **Hardware Tests** (tab 6). Each wheel must go
   forward in `FWD` with a positive RPM; fix them with the invert flags on **Drive & Motors** (tab 3).
6. **LiDAR:** plug the LD19 into the robot computer and check the scan on **LiDAR / Scan** (tab 7).
7. **First drive:** leave the tool with **Back to robot (base)**, start **Bringup** (tab 8) and drive gently with **Teleop** (tab 9). With no IMU there is
   no `/imu/data`, and the health check says so.
8. **Speed check:** run the [[speed check against the LiDAR|Building-a-Real-Robot#check-the-speeds-against-the-lidar]]
   and put its ratios into the config before the first Nav2 goal.
9. **SLAM and Nav2:** press **🚀 Start 1-Click**.

---

## Status

The pin map is from the vendor's documentation and passes the pin check and the env generator. It has
not run on a board yet: motor and encoder directions are confirmed the first time one is flashed and driven.

---

[[All reference designs|Reference-Designs]] · [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]] · [[Building a Real Robot|Building-a-Real-Robot]]
