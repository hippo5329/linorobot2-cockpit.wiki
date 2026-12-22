# Reference Design: Yahboom YB-EET01 V2.0 (ESP32-S3)

> [Overview](#overview) · [What you need](#what-you-need) · [What is in each package](#what-is-in-each-package) · [Hardware](#key-hardware-specifications) · [Wiring](#wiring) · [Battery](#the-battery-divider) · [Setup](#setup-step-by-step) · [The Oradar MS200](#the-oradar-ms200-lidar) · [Status](#status)

**Photo:** see Yahboom's [microROS control board](https://category.yahboom.net/products/microros-board)
page. The photo there is Yahboom's; this wiki does not copy it.

![Yahboom YB-EET01 wiring](images/refdesign_yb_eet01_wiring.svg)

| | |
|---|---|
| Config | `yb_eet01_config.yaml` |
| Drivetrain | 4WD mecanum, the **MC200** kit (a skid steer on the same pins: `skid_steer` on **Base**; 2WD by setting channels 3 and 4 to `-1`) |
| MCU | ESP32-S3 (Xtensa dual-core, 240 MHz), 4 MB flash |
| Firmware image | `esp32s3-jazzy` / `esp32s3-lyrical` plus the design's env block |
| micro-ROS link | Wi-Fi (`transport: udp4`): there is no robot computer on the robot; the USB cable (CP2102, `console: uart0`) is for the first flash |
| LiDAR | The bundled Oradar MS200, or an LD19, on the board's LiDAR header (data in on GPIO 35); the board forwards it over Wi-Fi (`lidar.comm_mode: udp`, port 8889) |
| Status | ✅ real robot (MC200 mecanum): Nav2 1-Click and drive suite over Wi-Fi, an LD19 on the header |

---

## Overview

The Yahboom microROS control board is an integrated mobile-robot controller: an ESP32-S3, four
**AT8236** two-PWM H-bridge channels with encoder inputs, and an on-board IMU. The reference is the
**MC200 mecanum** kit on all four channels, the chassis the [[Pico 2 Mecanum|Reference-Design-Pico-2-Mecanum]]
and [[Arduino UNO Q|Reference-Design-Arduino-UNO-Q]] designs are built on. Channel *n* drives wheel *n* in the cockpit's
[wheel order](Pin-Matrix-and-Wiring#wheel-order-convention): 1 front-left, 2 front-right,
3 rear-left, 4 rear-right. Mount the kit's four wheels so their top rollers form the X pattern:
[[Mecanum X-Pattern Wheel Setup|Building-a-Real-Robot#mecanum-x-pattern-wheel-setup]].

Like those designs, it brings the MC200's measured numbers: 75 mm (as rolled) wheels, wheel centres
0.205 × 0.095 m, 177 rpm and 887 counts per wheel turn on a 3S pack, and the wheel loop tuned on the floor.
MC200s are also sold with other gear motors (one under this board has 120 rpm motors that count 473 and
roll as 81.4 mm), so measure yours: the tool's `motors` test and the speed check. On another chassis set
the wheel size, track, axle distance, RPM and encoder counts for it.

---

## What you need

A ready-to-build-and-go Wi-Fi robot takes just four items: **MC200 chassis kit + Yahboom YB-EET01 board + LD19 LiDAR (or bundled MS200) + a 2S/3S Li-Po pack (or two 18650 cells in the MC200's included 2-cell holder)**.

The complete bill of materials for the reference build — a working Wi-Fi micro-ROS robot with no
onboard robot computer: ROS 2 (the micro-ROS agent, SLAM and Nav2) runs on a PC, laptop or a
Raspberry Pi on the same Wi-Fi LAN. An optional Raspberry Pi 5 can be mounted later
([Carrying a Raspberry Pi 5](#carrying-a-raspberry-pi-5)).

| # | Item | What to get |
|---|---|---|
| 1 | Chassis kit | [MC200 4WD Mecanum Wheel Robot Car Chassis Kit](https://www.amazon.com/dp/B09KL37P43) — 200 x 150 mm plate, four gear motors with encoders, four 80 mm mecanum wheels. If a third-party seller rotates stock, search Amazon for `MC200 mecanum wheel robot chassis kit`. |
| 2 | Controller board | [Yahboom microROS Control Board YB-EET01 V2.0, ESP32-S3](https://category.yahboom.net/products/microros-board) — [Amazon](https://www.amazon.com/dp/B0CX3Z337D). Yahboom sells it alone and in its microROS robot kits. |
| 3 | 2D 360-degree ToF LiDAR | [LDROBOT LD19](https://www.amazon.com/dp/B0B1V8D36H), or the Oradar MS200 from the Yahboom bundle — plugs into the board's LiDAR header (GPIO 35) |
| 4 | Battery & charger | Either **a 2S (7.4 V) or 3S (11.1 V) Li-Po pack** (2000-5000 mAh, T-plug or XT60 with adapter) plus a compatible balance charger, **or two high-drain 18650 Li-ion cells** in the **2-cell 18650 holder included with the MC200** — that works out of the box as a 2S 7.4 V pack matching the board's factory voltage divider (cells not included). 3S is near the top of the factory voltage divider; a 4S pack (LiFePO4 or Li-ion) requires changing the divider resistor first ([the battery divider](#the-battery-divider)) |
| 5 | USB-C data cable | For the initial firmware flashing and the serial console; included in most board kits |
| 6 | Mounting hardware | M3 brass/nylon standoffs, screws, a battery Velcro strap or zip ties, and a simple riser/plate to elevate the LiDAR above the board |
| 7 | Host computer | Any PC, laptop or Raspberry Pi on the same Wi-Fi LAN running the cockpit ([Installation & Docker](Installation-and-Docker)). No onboard robot computer is needed in Wi-Fi mode; an optional Raspberry Pi 5 can be mounted later |

A 2WD build uses only two of the four motor channels (channels 3 and 4 set to `-1`); the four DC
gear motors with quadrature encoders plug into the four motor-with-encoder ports.

### What is in each package

**MC200 4WD Mecanum Wheel Robot Car Chassis Kit** ([Amazon](https://www.amazon.com/dp/B09KL37P43)):

- 3 mm sandblasted anodized aluminum alloy chassis plate, pre-drilled for common controller boards
- 4 x 80 mm mecanum wheels (2 left-roller + 2 right-roller)
- 4 x DC gear motors with hall quadrature encoders and 6-pin PH2.0 motor/encoder cables
- 4 x motor shaft couplings/hubs
- 4 x metal motor mounting brackets
- 2-cell 18650 battery holder (cells not included)
- screws, standoffs and a hardware pack

18650 cells / Li-Po battery, controller board, and LiDAR are not included — those are separate items in the BOM above.

**Yahboom microROS Control Board YB-EET01 V2.0 (ESP32-S3)** ([Yahboom product page](https://category.yahboom.net/products/microros-board), [Amazon](https://www.amazon.com/dp/B0CX3Z337D)):

- YB-EET01 V2.0 ESP32-S3 control board: 4 x AT8236 motor drivers with 4 x PH2.0-6P motor/encoder ports, onboard 6-axis IMU, a dedicated LiDAR UART header, 5.1 V / 5 A USB-C PD output for an optional Raspberry Pi 5, battery power/charge ports and a power switch, and a buzzer
- USB-C cable
- matching PH2.0 connection cables
- mounting standoffs and screws

Yahboom also sells a bundle that includes the Oradar MS200 360-degree ToF LiDAR.

---

## Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | ESP32-S3 (Xtensa dual-core 240 MHz) | Its only USB is a CP2102 bridge on UART0, so the board is `/dev/ttyUSBn` and the config says `console: uart0` |
| **Flash** | 4 MB Quad-SPI | 4 KB runtime `env` partition at the top of flash |
| **IMU** | TDK InvenSense ICM-42670-P | Address `0x68` (WHO_AM_I `0x67`), I2C at 400 kHz. Yahboom's docs say QMI8658; the V2.0 board answers as an ICM-42670-P |
| **Motor drivers** | 4 × **AT8236** (Zhongke), one single H-bridge per channel | 5.5–36 V, 6 A peak, thermal shutdown and undervoltage lockout. Two-PWM: PWM on IN1 with IN2 low turns one way, swapped the other; both low for over 1 ms puts the chip to sleep. No enable pin (`pwm: -1`) |
| **LiDAR port** | GPIO 35 (data in) / 36 | The bundled MS200 (`lidar.model: ms200`, read by the LD driver); an LD19 fits the same header (`ld19`) |
| **Battery divider** | GPIO 3 (ADC1 channel 2) | Factory R13 10 kΩ over R16 3.3 kΩ: 2S, or 3S at the top of the ADC's range |

---

## Wiring

| Function | GPIO | Inversion / notes |
|---|---|---|
| **Motor 1 (front-left) IN A / IN B** | 4 / 5 | `invert: false`. Yahboom's own 2WD firmware inverts channel 1; check every wheel with the tool's `motor` |
| **Motor 2 (front-right) IN A / IN B** | 15 / 16 | |
| **Motor 3 (rear-left) / Motor 4 (rear-right)** | 9 / 10, 13 / 14 | `-1` for a 2WD chassis |
| **Encoder 1 A / B** | 6 / 7 | Front-left |
| **Encoder 2 A / B** | 47 / 48 | Front-right |
| **Encoder 3 / 4 A / B** | 11 / 12, 1 / 2 | Rear-left, rear-right; `-1` for a 2WD chassis |
| **I2C SDA / SCL** | 40 / 39 | On-board IMU bus, 400 kHz |
| **Battery sense (ADC)** | 3 | ADC1 channel 2; check the reading against a meter ([The battery divider](#the-battery-divider)) |
| **Status LED** | 45 | A strapping pin: the pin check's one warning on this board |
| **USB serial (UART0)** | 43 / 44 | CP2102 bridge (`console: uart0`) |
| **LiDAR header** | 35 / 36 | The LiDAR's TX into GPIO 35 (`lidar.rx_pin: 35`); its other line (the LD19's PWM, the MS200's RX) on 36. PSRAM pins on octal-PSRAM modules: the pin check warns |
| **KEY1 / BOOT / buzzer** | 42 / 0 / 46 | Not used by the base |
| **Servos S1 / S2** | 8 / 21 | Not used by the base |

Everything except the motors and the LiDAR is on the board:

1. **Motors:** plug each motor's cable into the port for its wheel: port 1 front-left, 2 front-right,
   3 rear-left, 4 rear-right. Each port carries the motor leads and the encoder lines.
2. **LiDAR:** plug the MS200 (or LD19) into the LiDAR header. The MS200's 4-pin cable is TX, RX,
   GND, 5 V; its TX goes to the board's LiDAR RX (GPIO 35).
3. **Power:** the pack into the board's battery input (a 4S pack only after the [divider change](#the-battery-divider)). Nothing else rides on the robot: the
   cockpit runs on a computer on the same Wi-Fi network, which gets micro-ROS and the LiDAR's data
   over UDP. The USB cable is only for the first flash.

### Carrying a Raspberry Pi 5

A Pi 5 can ride on the robot as its robot computer. The board then stays on its USB cable to the Pi
(micro-ROS over serial), and a LiDAR or depth camera can plug into the Pi's USB instead of the
LiDAR header.

**Power the Pi 5 from the board's 5 V pin header, never from a USB port.** Run 5 V and GND from
the header to the Pi's GPIO 5 V and GND pins (header pins 2 or 4, and 6). Feeding the Pi through a
USB cable drops too much voltage for it: a Pi 5 that also powers a LiDAR and a depth camera from
its own USB ports idled at 4.86 V on a USB feed, logged `Undervoltage detected!` under load, and
browned out and restarted during an image download. Moved to the header, the same Pi idles at
4.98 V and stayed above 4.75 V with all four cores busy, with no undervoltage events.

A Pi 5 powered through its GPIO pins cannot negotiate a 5 A supply, so it limits its USB ports
to 600 mA in total. Set `usb_max_current_enable=1` in `/boot/firmware/config.txt` (and reboot) so the
LiDAR and the camera get their current. Without it, the Astra Pro starting at bringup tripped the
over-current limit on every USB port and all the USB devices dropped; the board's USB-serial bridge
then failed to enumerate (`error -71`) through a Pi reboot and a power-off of its USB port. Check the supply with `vcgencmd get_throttled` (`0x0` is clean) and
`vcgencmd pmic_read_adc EXT5V_V` after the first full-stack run.

---

## The battery divider

GPIO 3 reads the pack through a divider on the board: **R13 10 kΩ** from the battery input,
**R16 3.3 kΩ** to ground (`battery.r1: 10000`, `r2: 3300`, ratio 0.248). The ESP32-S3's ADC reads up
to about 3.1 V, and the pin must stay under its 3.3 V supply. The motor drivers take any of these packs
(AT8236: up to 36 V); the divider is what a 4S pack changes.

| Pack | Full | On GPIO 3, factory divider | |
|---|---|---|---|
| 2S Li-Po | 8.4 V | 2.08 V | ✅ |
| 3S Li-Po | 12.6 V | 3.13 V | ⚠️ at the top of the ADC's range: the top of the charge reads flat |
| 4S LiFePO4 | 14.6 V | 3.62 V | ❌ over the pin's supply: change the divider first |
| 4S Li-ion | 16.8 V | 4.17 V | ❌ change the divider first |

**For a 4S pack**, replace R13 and R16 with **15 kΩ over 3 kΩ** (ratio 0.167): a full LiFePO4 pack
(14.6 V) then puts 2.43 V on the pin, a 4S Li-ion (16.8 V) 2.80 V. Put the new values in the
robot's config with the pack's limits, for LiFePO4:

```yaml
battery:
  pin: 3
  r1: 15000
  r2: 3000      # then adjusted against a meter, below
  min_v: 10.0
  max_v: 14.6
```

**Then calibrate against a meter.** The ADC's error and the resistors' tolerance add up: with the
nominal 3 kΩ, one board read 12.91 V on `/battery` for a pack the meter put at 13.2 V (2.3 % low).
Scale `r2` by the meter over the reading's error (here `r2: 2920`), flash the env again, and
read again. On that board `r2: 2920` then agreed with the meter within 0.1 % from 13.2 V (resting) up
to 14.8 V (just off the charger). Above `max_v` the percentage reads 100 %: a LiFePO4 pack fresh off
its charger sits a little above 14.6 V and settles back over the next hours.

---

## Setup, step by step

The order is [[Building a Real Robot|Building-a-Real-Robot]]'s; this page fills in the board's own values.

1. **Install the cockpit** on the computer that will run the robot over Wi-Fi: [[Installation & Docker|Installation-and-Docker]].
2. **Prove the bare board first.** Plug in the board alone. The header names the silicon (`ESP32-S3`).
   Press **🚀 Start 1-Click** to flash the release image and run the whole robot in
   [[simulation mode|Simulation-Mode-and-the-Bare-Module]]. The run should end with a saved map.
3. **Name your robot and apply the design.** Type a name for your robot in the header's
   [[Robot field|Web-UI-Layout#1-application-header]] and press Enter, then pick *Yahboom microROS Control Board (YB-EET01-V2.0, ESP32-S3), MC200 mecanum* under
   **Reference Designs** on **MCU & Sim** (tab 1). The board's controller side becomes your
   robot's (MCU, pins, motor driver, sensors, link); a chassis you already set keeps its wheels,
   motors and Nav2 tuning. Your robot is real from then on: no simulated devices, and every change
   you make is saved to it as you go.
   On a 2WD chassis, set the drivetrain to `2wd` on **Base** (tab 2) and the channel 3 and 4 pins
   to `-1`.
4. **IMU:** run **Sensors** in the tool on **Hardware Tests** (tab 6): it should report the ICM-42670-P
   at `0x68`. Tilt the board: the axis that points up reads +9.8.
5. **Motors:** lift the robot so the wheels spin freely and run **`motors`** in the tool. Each wheel in
   turn must go forward in `FWD` with a positive RPM. Fix a backwards wheel with its motor
   **invert** (tab 3) and a negative RPM with its encoder **invert**. Yahboom's own 2WD firmware
   inverts channel 1, so expect to set at least one flag.
6. **Battery:** the tool's `sensors` prints `BAT:`; compare it with a multimeter on the pack and
   adjust `r2` until they agree ([The battery divider](#the-battery-divider)). The ESP32-S3 has no DAC,
   so the tool's `adc` does not apply.
7. **Measure the chassis** and enter it on **Base**: wheel diameter, track width, wheelbase, motor
   RPM and encoder counts per wheel revolution. Then run **`acc`** in the tool on the floor
   ([[step 7|Building-a-Real-Robot#step-7-assemble-the-chassis-and-measure-it]]).
8. **Mount the LiDAR** with its zero facing forward and enter its position and yaw on **Base**. On the
   MS200 the zero is the arrow on the top cover and the connector points to 90°. Check the scan on
   **LiDAR / Scan** (tab 7).
9. **First drive:** (the design made the robot real: the header's badge reads **🔧 Real**) leave the
   tool with **Back to robot (base)** so the board runs the robot firmware, start **Bringup**
   (tab 8) and drive gently with **Teleop** (tab 9).
10. **Speed check:** run the [[speed check against the LiDAR|Building-a-Real-Robot#check-the-speeds-against-the-lidar]]
    and put its ratios into the config before the first Nav2 goal.
11. **SLAM and Nav2:** on **Operations** (tab 11) press **▶ Start 1-Click Pipeline**
    (the robot runs real).

**Over Wi-Fi:** the design sets `transport: udp4` and `lidar.comm_mode: udp`. Fill in the
**Secrets** tool tab (Wi-Fi, and the agent address: the computer running the cockpit) and flash
once over USB; after that the board needs only power. micro-ROS goes to the agent over UDP, and the
board sends the LiDAR's bytes to UDP port 8889 on the same computer, where the LiDAR driver reads
them. Wi-Fi syslog and OTA are on. The serial console (921600 baud) carries the robot but not
comfortably a 10 Hz scan beside odometry and the IMU, which is why the design does not use it.

---

## The Oradar MS200 LiDAR

The board is sold with an Oradar MS200. Its scan packet is the LD19's:
- a `0x54` header, then 12 points of distance (mm) and intensity;
- start and end angles in 0.01°, a millisecond timestamp, and the same CRC-8;
- 230400 baud 8N1, clockwise, 4500 points/s at 10 Hz.

It is a time-of-flight sensor, so no angle correction is needed. With `lidar.model: ms200`, the
LDROBOT driver in the robot image reads it as its own product type, which handles the three ways it
differs from an LD19:

| MS200 behaviour | How the cockpit handles it |
|---|---|
| The second byte keeps only its low five bits fixed (the point count, 12); the top three are reserved | The driver accepts any byte whose low five bits are 12, where an LD19 must send `0x2C` |
| Intensities 0–15 are reserved codes (0 invalid, 2 high reflectivity, 3 low signal), not echoes | Those points are published as no return (NaN); the LD19-tuned near filter is not applied |
| It sends one serial-number frame (`0x55 0xAA ...`) at power-up and when it leaves standby | Skipped: it never matches the `0x54` header |

It starts ranging at power-up; no start command is needed. This support was checked against the
protocol in the compiled driver, not yet on a real unit.

---

## Status

- **In simulation mode:** the bench board runs the Nav2 test over Wi-Fi on jazzy and lyrical, and a
  real-sensor run (the ICM-42670-P read for real).
- **On the MC200 mecanum chassis, over Wi-Fi with no robot computer**, an LD19 on the board's header:
  the Web UI's 1-Click reached its goal 2/2 and the drive suite passed 7/7 (jazzy). The header's LD19
  gives `/scan` at 10 Hz, 456 beams, over 90 % valid, and the battery reads within 0.1 % of a meter
  on a 4S LiFePO4 pack ([The battery divider](#the-battery-divider)).
- **With a Pi 5 on board** ([Carrying a Raspberry Pi 5](#carrying-a-raspberry-pi-5)) and the Astra
  Pro as the only range sensor, a box patrol went 6/6 on both distros.
- The bundled MS200 has not run on a real unit.

---

[[All reference designs|Reference-Designs]] · [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]] · [[Building a Real Robot|Building-a-Real-Robot]]
