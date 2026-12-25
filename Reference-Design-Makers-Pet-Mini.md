# Reference Design: Maker's Pet Mini Robot Kit (ESP32)

> [Overview](#overview) · [What you need](#what-you-need) · [Firmware](#firmware-the-esp32-image-with-a-makers-pet-env-block) · [Hardware](#key-hardware-specifications) · [Wiring](#wiring) · [Setup](#setup-step-by-step) · [Status](#status)

<img src="images/refdesign_esp32_devkit.jpg" width="420" alt="A 30-pin ESP32 DevKit board"/>

<sub>A 30-pin ESP32 DevKit, the controller the kit plugs into its BDC-30P motor board. Photo: Edwiyanto,
[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:ESP32_Dev_Board.jpg), CC BY-SA 4.0 (cropped).
For the kit itself, see Maker's Pet's [BLD-120MM-PACK build instructions](https://makerspet.com/blog/BLD-120MM-PACK/).</sub>

![Maker's Pet Mini wiring](images/refdesign_makerspet_mini_wiring.svg)

| | |
|---|---|
| Config | `makerspet_mini_config.yaml` |
| Drivetrain | 2WD differential, 120 mm round body (the kit's own chassis) |
| MCU | ESP32 30-pin DevKit (dual Xtensa LX6, 240 MHz) |
| Release firmware | `esp32` / `esp32` / `esp32` plus the kit's env block |
| Micro-XRCE-DDS link | Wi-Fi (`udp4`) |
| LiDAR | LDROBOT LD14P on the MCU; its bytes travel over Wi-Fi beside Micro-XRCE-DDS |
| Status | ⬜ vendor config; no kit has run yet |

---

## Overview

The Maker's Pet **120 mm Arduino ROS 2 self-driving robot build pack**: an ESP32 30-pin DevKit on Maker's
Pet's **BDC-30P** motor board, two 12 V N20 encoder gearmotors, an **LDROBOT LD14P** LiDAR, and 6 × AA or
2S 18650 power. Like the XRP, it is a complete commercial kit: it uses the kit's own wheels, motors and
weight, and its Nav2 limits are the ones `drivetrain_report.py` derives for those motors. Every pin and
constant comes from the vendor's own firmware config (`kaiaai/firmware`, `config_mini_bdc_30p.yaml`).

---

## What you need

| Part | Notes |
|---|---|
| Maker's Pet 120 mm build pack | BDC-30P board, two N20 encoder gearmotors, 43 mm wheels, the LD14P, the 3D-printed body |
| ESP32 30-pin DevKit | Plugs into the BDC-30P |
| 6 × AA, or 2 × 18650 | 7.2 V empty, 9.9 V full |
| Robot computer | Any computer on the same Wi-Fi running the cockpit ([Installation & Docker](Installation-and-Docker)); it does not ride on the robot |
| A 2.4 GHz Wi-Fi network | The ESP32 and the robot computer on the same network |

---

## Firmware: the ESP32 image with a Maker's Pet env block

The kit has no image of its own. It runs the ESP32 release, **`esp32`** (one distro-independent firmware),
and the cockpit writes the kit's wiring into the env block when it flashes. Micro-XRCE-DDS runs over Wi-Fi
(`udp4`), and the ESP32 forwards the LiDAR's bytes over Wi-Fi beside it, the way the kit itself runs.

The LD14P speaks the LD19 packet format, but it needs two things an LD19 does not, and the cockpit
handles both when `lidar.model` is `ld14p`:

| Need | How the cockpit handles it |
|---|---|
| It does not spin until it receives a start command | The env carries `lidar_tx: 27` and `lidar_init: 54A004000000005E`; the firmware sends those bytes on the LiDAR's RX line once its UART opens (three times, a second apart) |
| It is a triangulation sensor, so each point's angle shifts with its range (about 1.4° at 0.2 m, 4.6° at 0.5 m, 6.2° at 2 m) | The LDROBOT driver in the robot image reads `LDLiDAR_LD14P` with LDROBOT's angle correction and no ToF filter, and sends the start command itself when the LiDAR is on the robot computer's own serial port |

---

## Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | ESP32 30-pin DevKit (dual Xtensa LX6, 240 MHz) | Wi-Fi Micro-XRCE-DDS transport |
| **Motor driver** | Maker's Pet **BDC-30P** | IN1/IN2 with PWM on both inputs, no enable (`pwm: -1`) |
| **Motors** | 12 V 200 rpm N20 gearmotors with encoders | Run to 180 rpm; 1035 counts per wheel revolution |
| **LiDAR** | LDROBOT **LD14P** on the MCU | 230400 baud, about 6 Hz; power enable on GPIO 32 |
| **IMU** | None | The heading comes from the wheels and the scan |
| **Battery sense** | GPIO 33 through a 7:1 divider | 7.2 V empty, 9.9 V full |
| **Base** | 120 mm round, 2WD differential | 0.34 kg |

### Kinematics & Nav2 limits

| Setting | Value |
|---|---|
| Base | 2WD differential |
| Wheel diameter / track | 43 mm / 105 mm |
| Motor | 180 rpm (12 V N20) |
| Robot mass | 0.34 kg |
| Path speed (`desired_linear_vel`) | 0.12 m/s |
| Velocity smoother ceiling | 0.14 m/s, 1.49 rad/s |

---

## Wiring

| Function | GPIO | Notes |
|---|---|---|
| **Motor 1 (left) IN1 / IN2** | 26 / 25 | BDC-30P, PWM on both |
| **Motor 2 (right) IN1 / IN2** | 23 / 22 | BDC-30P, PWM on both |
| **Encoder 1 (left) A / B** | 39 / 36 | Input-only pins |
| **Encoder 2 (right) A / B** | 17 / 16 | |
| **LiDAR TX → ESP32** | 35 | `lidar.rx_pin` |
| **ESP32 → LiDAR RX** | 27 | `lidar.tx_pin`, carries the start command |
| **LiDAR power enable** | 32 | Driven high at boot (`gpio_out: 32=1`) |
| **Battery sense (ADC)** | 33 | 7:1 divider |
| **Status LED** | 2 | The DevKit's own |

The BDC-30P routes all of these: seat the DevKit in its socket, plug the motors into the BDC-30P's
motor ports and the LD14P into its LiDAR connector, and assemble the kit as Maker's Pet's build
instructions show.

---

## Setup, step by step

1. **Install the cockpit** on a computer on the robot's Wi-Fi: [[Installation & Docker|Installation-and-Docker]].
2. **Run the bare module first, in simulation mode:** plug the DevKit in by USB. The header detects it as
   an **ESP32** and creates a robot `lino_esp32`, a bare module of the board (serial, everything simulated); keep **No
   design** and press **🚀 Start 1-Click**
   ([[step 2|Building-a-Real-Robot#step-2-connect-the-board-alone-and-check-micro-xrce-dds]]). This proves the
   board and Micro-XRCE-DDS. No Wi-Fi keys are needed yet: the bare module runs over USB serial.
3. **Name your robot and select the kit's design.** Type a name in the header's
   [[Robot field|Web-UI-Layout#1-application-header]] and press Enter, then pick *Maker's Pet mini* under
   **Reference Designs** on **MCU & Sim** (tab 1). The design brings the kit's wiring and its defaults:
   **Wi-Fi transport** (`udp4`) and **no I2C** (the kit has no I2C sensors, so the tool's `i2c` is
   refused on it and `sensors` reads `none`). It also brings the kit's motors, wheels and chassis; if yours
   differ, change them on **Base** (tab 2) and **Drive & Motors** (tab 3). Your robot is real from then on
   (**🔧 Real**).
4. **Enter the Wi-Fi keys** in the **Secrets** tool tab: the network (SSID) and its password. With Wi-Fi
   transport selected they must be there before any flash: the first flash is what gives the board its
   network, and the cockpit refuses it without them (`[NO WI-FI KEYS]`). The agent address defaults to
   this computer. The keys go into the env block, never into the image.
5. **Flash it once over USB, then unplug it.** With the DevKit still on USB, press **🚀 Start 1-Click**.
   It installs the distro-independent `esp32` firmware with the kit's env and your Wi-Fi keys, gives the robot its OTA password,
   and records its IP address when it first joins the network (shown as **Robot IP Address** on **MCU &
   Sim**). From then on the robot needs only its batteries:
   [[A Wi-Fi robot leaves the cable|Building-a-Real-Robot#a-wi-fi-robot-leaves-the-cable]].
6. **Motors**, over Wi-Fi: lift the robot and run **All motors** in the tool on **Hardware Tests** (tab 6); its
   output streams in the tool's terminal. The left wheel (`MOTOR 1`) then the right must go forward in `FWD` with a
   positive RPM; fix them with the invert flags on **Drive & Motors** (tab 3).
7. **Battery:** start **Bringup** (tab 8) and compare `/battery` (from the 7:1 divider) with a multimeter.
   On a classic ESP32 the ADC benefits from [[ADC Calibration|ADC-Calibration-ESP32]].
8. **LiDAR:** on **LiDAR / Scan** (tab 7), check that the LD14P spins after boot (the firmware sends its
   start command) and that the scan matches the room. The body sets its position; set **LiDAR Yaw** on
   **Base** (tab 2) if the scan is rotated.
9. **First drive:** leave the tool with **Back to robot (base)**, start **Bringup** (tab 8) and drive gently with **Teleop** (tab 9). With no IMU there
   is no `/imu/data`, and the health check says so.
10. **Speed check:** run the [[speed check against the LiDAR|Building-a-Real-Robot#check-the-speeds-against-the-lidar]]
    and put its ratios into the config before the first Nav2 goal.
11. **SLAM and Nav2:** press **🚀 Start 1-Click**. The robot is small and slow (0.14 m/s at most): give it
    a small room.

---

## Status

The pin map and constants are the vendor's own config. This design has not run on a kit yet: the motor
and encoder directions and the LD14P path will be confirmed the first time a kit is flashed and driven.

---

[[All reference designs|Reference-Designs]] · [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]] · [[Building a Real Robot|Building-a-Real-Robot]]
