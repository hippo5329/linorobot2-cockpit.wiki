# Reference Design: Yahboom YB-EET01 V2.0 (ESP32-S3)

> [Overview](#overview) · [What you need](#what-you-need) · [Hardware](#key-hardware-specifications) · [Wiring](#wiring) · [Setup](#setup-step-by-step) · [The Oradar MS200](#the-oradar-ms200-lidar) · [Status](#status)

**Photo:** see Yahboom's [microROS control board](https://category.yahboom.net/products/microros-board)
page. The photo there is Yahboom's; this wiki does not copy it.

![Yahboom YB-EET01 wiring](images/refdesign_yb_eet01_wiring.svg)

| | |
|---|---|
| Config | `yb_eet01_config.yaml` |
| Drivetrain | 4WD skid steer (2WD by setting channels 3 and 4 to `-1`) |
| MCU | ESP32-S3 (Xtensa dual-core, 240 MHz), 4 MB flash |
| Firmware image | `esp32s3-jazzy` / `esp32s3-lyrical` plus the design's env block |
| micro-ROS link | Wi-Fi (`transport: udp4`): there is no robot computer on the robot; the USB cable (CP2102, `console: uart0`) is for the first flash |
| LiDAR | The bundled Oradar MS200, or an LD19, on the board's LiDAR header (UART1, RX on GPIO 18); the board forwards it over Wi-Fi (`lidar.comm_mode: udp`, port 8889) |
| Status | ✅ bench board: Nav2 over Wi-Fi, both distros, in simulation mode |

---

## Overview

The Yahboom microROS control board is an integrated mobile-robot controller: an ESP32-S3, four
**AT8236** two-PWM H-bridge channels with encoder inputs, and an on-board IMU. The reference is a
**4WD skid steer** using all four channels. Channel *n* drives wheel *n* in the cockpit's
[wheel order](Pin-Matrix-and-Wiring#wheel-order-convention): 1 front-left, 2 front-right,
3 rear-left, 4 rear-right. Its kinematics are the default-chassis placeholders: set the wheel
size, track, axle distance, RPM and encoder counts for the chassis the board is mounted on.

---

## What you need

| Part | Notes |
|---|---|
| Yahboom microROS control board (YB-EET01 V2.0) | The board; Yahboom sells it alone and in its microROS robot kits |
| Four DC gear motors with quadrature encoders | Into the four motor-with-encoder ports; two for a 2WD chassis |
| Oradar MS200 (bundled) or LD19 | Into the LiDAR header |
| 2S Li-Po | The board's battery divider is scaled for 2S |
| Robot computer | A computer running the cockpit: a Raspberry Pi 5 or any arm64/x86 machine ([Installation & Docker](Installation-and-Docker)). Either on the same Wi-Fi, off the robot, or a Pi 5 riding on it ([Carrying a Raspberry Pi 5](#carrying-a-raspberry-pi-5)) |

---

## Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | ESP32-S3 (Xtensa dual-core 240 MHz) | Its only USB is a CP2102 bridge on UART0, so the board is `/dev/ttyUSBn` and the config says `console: uart0` |
| **Flash** | 4 MB Quad-SPI | 4 KB runtime `env` partition at the top of flash |
| **IMU** | TDK InvenSense ICM-42670-P | Address `0x68` (WHO_AM_I `0x67`), I2C at 400 kHz. Yahboom's docs say QMI8658; the V2.0 board answers as an ICM-42670-P |
| **Motor drivers** | On-board **AT8236** dual H-bridges | Two-PWM complementary scheme; enable lines tied high in hardware (`pwm: -1`) |
| **LiDAR port** | UART1 (TX 17, RX 18) | The bundled MS200 (`lidar.model: ms200`, read by the LD driver); an LD19 fits the same header (`ld19`) |
| **Battery divider** | GPIO 3 (ADC1 channel 2) | Factory 10 kΩ / 3.3 kΩ divider, scaled for a 2S Li-Po |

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
| **Battery sense (ADC)** | 3 | ADC1 channel 2; measure the divider before trusting the percentage |
| **Status LED** | 45 | A strapping pin: the pin check's one warning on this board |
| **USB serial (UART0)** | 43 / 44 | CP2102 bridge (`console: uart0`) |
| **LiDAR port (UART1)** | 17 / 18 | Dedicated LiDAR header |
| **KEY1 / BOOT / buzzer** | 42 / 0 / 46 | Not used by the base |
| **Servos S1 / S2** | 8 / 21 | Not used by the base |
| **Expansion I2C** | 35 / 36 | PSRAM pins on octal-PSRAM modules; the pin check says so if you use them |

Everything except the motors and the LiDAR is on the board:

1. **Motors:** plug each motor's cable into the port for its wheel: port 1 front-left, 2 front-right,
   3 rear-left, 4 rear-right. Each port carries the motor leads and the encoder lines.
2. **LiDAR:** plug the MS200 (or LD19) into the LiDAR header. The MS200's 4-pin cable is TX, RX,
   GND, 5 V; its TX goes to the board's LiDAR RX (GPIO 18).
3. **Power:** the 2S pack into the board's battery input. Nothing else rides on the robot: the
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

## Setup, step by step

The order is [[Building a Real Robot|Building-a-Real-Robot]]'s; this page fills in the board's own values.

1. **Install the cockpit** on the computer that will run the robot over Wi-Fi: [[Installation & Docker|Installation-and-Docker]].
2. **Prove the bare board first.** Plug in the board alone. The header names the silicon (`ESP32-S3`).
   Press **🚀 Start 1-Click** to flash the release image and run the whole robot in
   [[simulation mode|Simulation-Mode-and-the-Bare-Module]]. The run should end with a saved map.
3. **Name your robot and apply the design.** Type a name for your robot in the header's
   [[Robot field|Web-UI-Layout#1-application-header]] and press Enter, then pick *Yahboom microROS Control Board (YB-EET01-V2.0, ESP32-S3), 4WD skid steer* under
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
6. **Battery:** the tool's `sensors` prints `BAT:`; compare it with a multimeter on the pack. The
   ESP32-S3 has no DAC, so the tool's `adc` does not apply.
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

The bench board runs the Nav2 test over Wi-Fi on jazzy and lyrical, and a real-sensor run (the
ICM-42670-P read for real). Motors and a real MS200 on a built chassis have not run yet.

---

[[All reference designs|Reference-Designs]] · [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]] · [[Building a Real Robot|Building-a-Real-Robot]]
