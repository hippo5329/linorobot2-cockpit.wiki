# Reference Design: NULLLAB Maker-ESP32 (ESP32, 2WD)

> [Overview](#overview) · [Hardware](#key-hardware-specifications) · [Wiring](#wiring) · [Setup](#setup-step-by-step) · [Status](#status)

| | |
|---|---|
| Config | `nulllab_esp32_config.yaml` |
| Drivetrain | 2WD differential (the one default chassis) |
| MCU | ESP32-WROOM-32E, CH340G USB serial |
| Firmware image | `esp32-jazzy` / `esp32-lyrical` plus the design's env block |
| micro-ROS link | USB serial (CH340G, 1.5 Mbaud; the chip runs to 2 Mbaud); syslog and OTA run only on the Wi-Fi transport (`udp4`) |
| LiDAR | LD19 on the robot computer's USB (`/dev/ttyUSB1`, 230400 baud) |
| Status | ⬜ from the vendor's documentation; not yet run on a board |

---

## Overview

NULLLAB's (emakefun's) **Maker-ESP32**: an ESP32-WROOM-32E on an Uno-sized motor board with four
Toshiba **TB67H450FNG** bridges (3.5 A), servo, I2C, SPI and analog headers, and four WS2812 LEDs. This
design drives two of the four motor channels as a 2WD robot. The board has no encoder port, so the
encoders go on two header pairs, and no battery sense or IMU.

It is a controller design: applied to a robot that still has the one default chassis, it brings that
chassis too; applied to a robot with its own chassis, it brings only the controller. Pins are from
[nulllaborg/maker-esp32](https://github.com/nulllaborg/maker-esp32) (schematic V1.7).

---

## Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | ESP32-WROOM-32E, 4 MB flash | CH340G USB serial, auto-reset on DTR/RTS |
| **Motor driver** | 4 × TB67H450FNG | IN1/IN2 with PWM on both, no enable (`TB67H450`, the dual-PWM scheme); M1 and M2 used |
| **Encoders** | none on the board | wired to the SPI-header pins 18/19 and 5/23 (3V3, GND, internal pull-ups) |
| **IMU** | none fitted (`AUTO`) | add one on the IIC headers; the heading then comes from it; the boot scan finds it |
| **Battery sense** | none | the DC jack (6-16 V) reaches no ADC pin; wire a divider to 34/35/36/39 for `/battery` |
| **Supply** | DC 6-16 V | 5.5 × 2.1 mm jack |

---

## Wiring

| Function | GPIO | Notes |
|---|---|---|
| **Motor 1 (left) IN1 / IN2** | 27 / 13 | M1 |
| **Motor 2 (right) IN1 / IN2** | 4 / 2 | M2; GPIO 2 is a strapping pin |
| **Encoder 1 (left) A / B** | 18 / 19 | SPI-header pins |
| **Encoder 2 (right) A / B** | 5 / 23 | SPI-header pins |
| **I2C SDA / SCL** | 21 / 22 | IIC and OLED headers |
| **Status LED** | 33 | a servo header pin with nothing fitted; plug an LED in to see the blink (GPIO 2 is a motor, 16 the WS2812s) |

M3 and M4 (17/12, 14/15) sit behind the DIP switch SW1 and stay free. GPIO 2 is a strapping pin on
motor 2, the vendor's own wiring: confirm the board still boots and flashes with the motors connected.

---

## Setup, step by step

1. **Install the cockpit** on the robot computer: [[Installation & Docker|Installation-and-Docker]].
2. **Run the bare module first, in simulation mode:** plug the board in by USB (`/dev/ttyUSB0`). The header
   detects its MCU and selects the bare module; keep **No design** and press **🚀 Start 1-Click**
   ([[step 2|Building-a-Real-Robot#step-2-connect-the-board-alone-and-check-micro-ros]]). This proves the
   board and micro-ROS before anything is wired.
3. **Name your robot and select the design.** Type a name in the header's
   [[Robot field|Web-UI-Layout#1-application-header]] and press Enter, then pick *NULLLAB Maker-ESP32* under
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
