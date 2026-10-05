# Reference Design: Arduino UNO Q (experimental)

> [Overview](#overview) · [What you need](#what-you-need) · [Firmware](#firmware-the-same-firmware-on-zephyr) · [Hardware](#key-hardware-specifications) · [Wiring](#wiring) · [Setup](#setup-step-by-step) · [Other motor drivers](#other-motor-drivers-and-shields) · [Status](#status)

<img src="images/refdesign_unoq_board.jpg" width="560" alt="Arduino UNO Q board, top view"/>

<sub>Arduino UNO Q. Image: Arduino, from [arduino/docs-content](https://github.com/arduino/docs-content), CC BY-SA 4.0.</sub>

![Arduino UNO Q wiring](images/refdesign_unoq_wiring.svg)

| | |
|---|---|
| Config | `unoq_config.yaml` |
| Drivetrain | 2WD differential (the shared default chassis) |
| Robot computer | The board's own Qualcomm QRB2210 (4 × Cortex-A53, Debian) |
| MCU | The board's STM32U585 (Cortex-M33, 160 MHz), running Zephyr |
| Firmware image | `unoq-jazzy` / `unoq-lyrical` release archives (`firmware.elf`, `firmware.bin`), flashed over SWD from the board itself; or built from `firmware/zephyr/unoq` |
| micro-ROS link | The board's internal UART, `/dev/ttyHS1`, at 4 Mbaud |
| LiDAR | LD19 on the MCU (D0), sent to the robot computer as `raw_scan` |
| Status | ✅ Nav2, SLAM and exploration in simulation mode on the board, jazzy and lyrical; ⬜ motors, encoders and a real LD19 not yet run |

---

## Overview

The **Arduino UNO Q** is the whole robot on one board. Its Qualcomm **QRB2210** is the robot
computer that runs the cockpit's Docker stack, and its **STM32U585** is the base controller. The
two are wired together on the board, so micro-ROS needs no cable: the MCU's LPUART1 is Linux's
`/dev/ttyHS1`. An **AT8236** dual H-bridge, wired to the UNO header, drives two motors; an **Arduino
Modulino Movement** (LSM6DSOX) on the Qwiic connector is the IMU. The LD19 is wired to the MCU,
which forwards its packets to the robot computer as `raw_scan`.

---

## What you need

| Part | Notes |
|---|---|
| Arduino UNO Q (4 GB recommended) | Nav2, SLAM and the stack used 50–80 % of its four cores and left ≥ 380 MB free on the 4 GB board |
| AT8236 dual H-bridge module | Two-PWM; or any 3.3 V-logic driver from [the table below](#other-motor-drivers-and-shields) |
| Two DC gear motors with quadrature encoders | Encoder outputs at 3.3 V, or level-shifted (A0/A1 are not 5 V tolerant) |
| Arduino Modulino Movement | LSM6DSOX on the Qwiic connector |
| LD19 LiDAR | TX to D0, 5 V and GND from the header |
| Battery | For the motors through the AT8236; the board itself runs from USB-C 5 V / 3 A or VIN 7–24 V |
| A PC with Docker | To build the firmware (the board does not build it) |

---

## Firmware: the same firmware, on Zephyr

PlatformIO cannot build for the UNO Q's MCU, so the firmware is built with **Zephyr** and micro-ROS's
Zephyr module. It is not a port: `src/main.cpp` and every library are compiled unchanged against a
small Arduino layer (`firmware/zephyr/unoq/fw`), the way the [Sim MCU](Home#supported-microcontrollers)
runs them on a PC. So everything a board does, the UNO Q does:
- simulation mode with every simulated sensor;
- the env block and its keys;
- the diagnostic tools;
- the boot banner, where `uid=` is the STM32's 96-bit unique ID.

| | |
|---|---|
| Release | Every release carries `linorobot2-firmware-unoq-jazzy.tar.gz` and `linorobot2-firmware-unoq-lyrical.tar.gz`: `firmware.elf`, `firmware.bin` and a `manifest.json` with checksums, the commit and the env-block address. One image per distro: micro-ROS is fixed at link time, and the image's distro also sets its `cmd_vel` type (Twist on jazzy, TwistStamped on lyrical), which the release checks on the image's bytes before publishing it |
| Build it yourself | `MICROROS_DISTRO=jazzy\|lyrical firmware/zephyr/unoq/build.sh <workdir>` (Zephyr 4.4, in Zephyr's CI container), then `scripts/package_unoq.py <workdir>/build-fw <distro>` for the same layout as the release |
| Flash | From the UNO Q's own Linux side, over SWD with the board's OpenOCD (`/opt/openocd`); the env block goes in the last flash page (`0x081FE000`) |
| micro-ROS link | `/dev/ttyHS1` at **4 Mbaud**, the LPUART's hardware FIFOs on, interrupt-driven; at 115200 one odometry message would outlast the 20 ms control period |
| Measured on a bare board | `odom/unfiltered`, `imu/data` 50 Hz, simulated LD19 82 Hz; the MCU 12 % busy |

---

## Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **Robot computer** | Qualcomm QRB2210, 4 × Cortex-A53 2.0 GHz, 4 GB, 32 GB eMMC | Debian; runs Docker and the cockpit stack |
| **Base controller** | STM32U585, Cortex-M33 160 MHz, 2 MB flash, 786 KB SRAM | 3.3 V I/O, 5 V tolerant except A0/A1 |
| **Motor driver** | AT8236 dual H-bridge | Two PWM inputs per motor, no enable (`driver_type: AT8236`, the two-PWM scheme, as on the Yahboom YB-EET01) |
| **IMU** | Arduino Modulino Movement (ST LSM6DSOX) | Qwiic (the MCU's I2C4), 0x6A |
| **LiDAR** | LD19 on the MCU | TX → D0 (USART1 RX), P5V → 5 V, GND; whole packets travel as `raw_scan`, about 15 % of the 4 Mbaud link together with odometry and the IMU |
| **Power** | USB-C 5 V / 3 A, or VIN 7–24 V | The AT8236's motor supply is separate (its own terminal) |

---

## Wiring

Pins in the config are the UNO Q's **Arduino header numbers**: D0–D13 are 0–13, A0–A5 are 14–19, and
the on-board RGB LED3 is 20 (red), 21 (green), 22 (blue).

| Function | Header | STM32 | Notes |
|---|---|---|---|
| **Motor 1 (left) A / B** | D9 / D10 | PB8 / PB9 | AT8236 AIN1 / AIN2; TIM4 CH3 / CH4, 20 kHz |
| **Motor 2 (right) A / B** | D3 / D6 | PB0 / PB1 | AT8236 BIN1 / BIN2; TIM3 CH3 / CH4 |
| **Encoder 1 A / B** | D2 / D4 | PB3 / PA12 | Pin interrupts, ×4 quadrature |
| **Encoder 2 A / B** | D7 / D8 | PB2 / PB4 | |
| **LiDAR RX** | D0 | PB7 | USART1 RX, 230400 baud |
| **IMU** | Qwiic | PD12 / PD13 | I2C4 |
| **Battery sense** | A0 | PA4 | Through a divider to ≤ 3.3 V: A0 is **not** 5 V tolerant. Unset until fitted |
| **Status LED** | LED3 green (21) | PH11 | Active low |

1. **Motor driver:** AT8236 AIN1, AIN2, BIN1, BIN2 to D9, D10, D3, D6; its GND to the UNO Q's GND; its
   motor supply to the battery. Only those four header pins have PWM in this firmware.
2. **Encoders:** left A/B to D2/D4, right A/B to D7/D8, powered from 3.3 V.
3. **IMU:** the Modulino Movement on the Qwiic connector.
4. **LiDAR:** LD19 TX to D0, P5V to 5 V, GND to GND. Leave its PWM pin unconnected.

---

## Setup, step by step

1. **Prepare the board.** Connect the UNO Q to your network and make sure Docker runs on it. The
   root filesystem is 10 GB: move Docker's `data-root` to the user partition (`/home/arduino`,
   18 GB on the 4 GB board), which has room for the robot images (about 4–6 GB per distro).
2. **Free the link.** Arduino's `arduino-router` owns `/dev/ttyHS1`:
   `sudo systemctl disable --now arduino-router`.
3. **Back up the MCU flash** if you want Arduino's own firmware back later:

   ```bash
   sudo /opt/openocd/bin/openocd -s /opt/openocd -f openocd_gpiod.cfg \
     -c "init; reset halt; dump_image unoq_mcu_backup.bin 0x08000000 0x200000; reset run; shutdown"
   ```

4. **Get the firmware** for the distro of the robot image you will run. On the board, from a
   checkout of the cockpit (or inside its container):

   ```bash
   python3 scripts/fetch_prebuilt.py unoq-jazzy     # or unoq-lyrical
   ls firmware/prebuilt/unoq-jazzy/                 # firmware.elf  firmware.bin  manifest.json
   ```

   It must match the robot image's distro, or the agent never holds a session. To build it
   yourself instead, on a PC with Docker:

   ```bash
   python3 firmware/host/fetch_libdeps.py ~/unoq-libdeps          # the Arduino libraries; needs pio
   MICROROS_DISTRO=jazzy LINO_LIBDEPS=~/unoq-libdeps \
     firmware/zephyr/unoq/build.sh ~/unoq-work                      # -> ~/unoq-work/build-fw/zephyr/zephyr.elf
   python3 scripts/package_unoq.py ~/unoq-work/build-fw jazzy      # -> firmware/prebuilt/unoq-jazzy/
   ```

5. **Write the env block** from the design's config, renamed to your robot:

   ```bash
   python3 scripts/mcu_env.py build --params unoq_config.yaml --out env.bin
   ```

   Use `--sensors sim` instead for a first run in simulation mode, with nothing wired.
6. **Flash both** from the board (`firmware.elf` from step 4, `env.bin` from step 5):

   ```bash
   sudo systemctl stop arduino-router
   sudo /opt/openocd/bin/openocd -s /opt/openocd -f openocd_gpiod.cfg \
     -c "reset_config srst_only srst_push_pull; init; reset halt; program firmware.elf verify;
         flash write_image erase env.bin 0x081FE000 bin; reset run; shutdown"
   ```

7. **Start the stack on the board.** Install the cockpit as on any arm64 computer
   ([[Raspberry Pi 5 and other arm64 computers|Installation-and-Docker#raspberry-pi-5-and-other-arm64-computers]]),
   then let the container open `/dev/ttyHS1`: its character major (239 on the boards tested, see
   `ls -l /dev/ttyHS1`) is not among the device classes the compose file allows, so add it in
   `docker-compose.override.yml`:

   ```yaml
   services:
     cockpit:
       device_cgroup_rules:
         - 'c 239:* rwm'
   ```

8. **Run it.** The web UI's 1-Click cannot flash this board yet, so run the pipeline without the flash
   step, from the cockpit container:

   ```bash
   python3 scripts/one_click_pipeline.py --robot unoq --distro jazzy --mode auto --skip-flash
   ```

   With the simulation env from step 5, this runs bringup, SLAM, Nav2 and the drive suite on the board.
9. **The real robot:** wire it as above, write the env without `--sensors sim` (every simulation
   toggle off in the config), flash, and work through
   [[Building a Real Robot|Building-a-Real-Robot]] from step 4: IMU, motors (`test_motors`), the
   chassis measurements, the LiDAR mount, then teleop and Nav2. A diagnostic tool runs when the env
   names it (`--set app=test_motors`); its output is in the firmware's RAM console, read over SWD.

---

## Other motor drivers and shields

Any driver or UNO-header shield that accepts **3.3 V logic** works, since the firmware takes its pins
from the config. What decides the fit is the input scheme:

| Shield | Driver | Fit |
|---|---|---|
| **AT8236** dual H-bridge | two-PWM | This design |
| **Cytron MDD3A** (module) | 2 × 3 A, 4–16 V, two-PWM | Drop-in: the same scheme and pins |
| **Pololu DRV8835 Dual Motor Driver Shield** | 2 × 1.2 A, 2–11 V | Small motors; IN/IN mode is two-PWM |
| **Pololu Dual TB9051FTG / Dual G2 shields** | 2.6 A to 20 A+ | Larger robots; set their logic level to the board's IOREF |
| **SparkFun Ardumoto (TB6612)** | 2 × 1.2 A, PWM + direction | The PWM + direction scheme (`GENERIC_1_IN`) |
| **Adafruit Motor Shield V2** | 4 × 1.2 A over I2C (PCA9685) | Not supported: no I2C motor driver in the firmware |
| **Arduino Motor Shield Rev3** (L298P) | 2 × 2 A | Not recommended: its current-sense outputs sit on A0/A1, which are not 5 V tolerant |

None of these reads encoders; wire the encoders to free header pins.

---

## Status

In simulation mode, with the STM32 as base controller and the stack on the QRB2210:
- Nav2 reached 8/8 goals behind the obstacle wall, and the drive suite passed 8/8 manoeuvres, for
  2WD, skid steer and mecanum, on jazzy and lyrical.
- Frontier exploration mapped the rooms world (about 62 m²) and returned home on both distros.
- `/scan` ran at 10 Hz and the EKF's `/odom` at 50 Hz.
- The board ran 50–80 % busy across its four cores, kept ≥ 380 MB available, and peaked at 69 °C.

Motors, encoders and a real LD19 have not run yet.

---

[[All reference designs|Reference-Designs]] · [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]] · [[Building a Real Robot|Building-a-Real-Robot]]
