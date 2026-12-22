# Reference Design: Raspberry Pi Pico 2 Mecanum Robot (RP2350)

> [Overview](#overview) · [What you need](#what-you-need) · [Design highlights](#design-highlights) · [Wiring](#wiring) · [Setup](#setup-step-by-step) · [Status](#status)

<table><tr>
<td width="62%"><img src="images/robot_mecanum_hardware.jpg" alt="A 4WD mecanum robot with the same parts on another chassis: Raspberry Pi 5, LD19 LiDAR and camera, the base-controller perfboard under an acrylic deck"/></td>
<td><img src="images/refdesign_pico2_board.jpg" alt="Raspberry Pi Pico 2, top view"/></td>
</tr><tr>
<td><sub>The same parts on another mecanum chassis (not the MC200 kit this design brings): a Raspberry Pi 5 robot computer, an LD19 and a camera, with the base-controller perfboard under the deck.</sub></td>
<td><sub>Raspberry Pi Pico 2. Photo: Profpcde, <a href="https://commons.wikimedia.org/wiki/File:Top_view_of_a_Raspberry_Pi_Pico_2_microcontroller_board.jpg">Wikimedia Commons</a>, CC0.</sub></td>
</tr></table>

![Pico 2 mecanum wiring](images/refdesign_pico2_mecanum_wiring.svg)

| | |
|---|---|
| Config | `pico2_mecanum_config.yaml` |
| Drivetrain | 4WD mecanum on the **MC200** chassis kit (holonomic: `vx`, `vy`, `vyaw`) |
| MCU | Raspberry Pi Pico 2 (RP2350). A Pico 2 W runs its own image (`pico2w-<distro>`) and needs **Base Controller** `pico2w` (`base_controller.mcu`); a plain `pico2` config on a board whose image answers with a radio is refused (`[IS A W]`) |
| Firmware image | `pico2-jazzy` / `pico2-lyrical` / `pico2-rolling` (a Pico 2 W: `pico2w-<distro>`) plus the design's env block |
| micro-ROS link | USB serial (`/dev/ttyACM0`) |
| LiDAR | LD19 on the robot computer's USB (`/dev/ttyUSB0`, 230400 baud) |
| Status | ⬜ the config builds and its board passes the bench matrix in simulation mode; the full robot has not run on this config yet |

---

## Overview

The project's 4-wheel omnidirectional reference: a Raspberry Pi Pico 2 drives four mecanum wheels
through four AT8236 H-bridges and reads a 9-axis IMU. The LiDAR goes to the robot computer directly,
so the MCU's pins and its micro-ROS link carry only the base.

**A kit design, on the MC200 chassis** — the same kit, with the same numbers, as the
[[Arduino UNO Q design|Reference-Design-Arduino-UNO-Q#overview]]. Picking it brings the MC200's
chassis in, even on a robot with a chassis of its own. The numbers were measured on a built MC200:
the 80 mm wheels roll as **0.075 m**, the wheel centres are **0.205 m** left to right and **0.095 m**
front to rear, and the motors give **177 rpm** and **887 counts** per wheel turn on a 3S pack.
Yours will be close but not identical: check it with the
[[speed check against the LiDAR|Building-a-Real-Robot#check-the-speeds-against-the-lidar]] (step 11 below).

---

## What you need

| Part | Notes |
|---|---|
| Raspberry Pi Pico 2 | The base controller. A Pico 2 W runs the `pico2w` image: set **Base Controller** to `pico2w` (the Web UI adopts a running W board as its exact variant) |
| 4 × AT8236 motor driver modules | Two-PWM, one per wheel; or two dual-channel boards |
| An MC200 4WD mecanum chassis kit | 80 mm mecanum wheels, four 25 mm DC gear motors with Hall encoders (9–12 V; encoder outputs at 3.3 V, or level-shifted), 200 × 150 mm plates. Mount the wheels in the X pattern — the rollers form an X seen from above: [Mecanum X-Pattern Wheel Setup](Building-a-Real-Robot#mecanum-x-pattern-wheel-setup) |
| ICM-20948 breakout | 9-axis IMU with the AK09916 magnetometer inside |
| INA219 and BMP280 breakouts | Optional: pack current and voltage, pressure and temperature |
| HC-SR04+ (3.3 V version) | Optional: the firmware's forward collision stop |
| LD19 LiDAR + its USB adapter | Into the robot computer |
| 3S Li-ion pack (12.6 V full) | Plus a 30 kΩ / 7.5 kΩ divider to GP26 |
| Robot computer | A Raspberry Pi 5 or any arm64/x86 computer running the cockpit ([Installation & Docker](Installation-and-Docker)) |
| Perfboard, 2 kΩ I2C pull-ups, 220–470 µF capacitors | See [Building a Real Robot](Building-a-Real-Robot#step-0-what-you-need) |

---

## Design highlights

- **4WD mecanum kinematics:** full holonomic strafing and rotation.
- **AT8236 motor drivers:** four two-PWM bridges. All four share GP22 as their enable (`pwm: 22`),
  and each motor's two inputs sit on their own RP2350 PWM slice (GP2/3 slice 1, GP6/7 slice 3,
  GP8/9 slice 4, GP10/11 slice 5), so no slice is shared.
- **9-axis IMU:** I2C0 on GP20/GP21 carries the ICM-20948 (with its AK09916 magnetometer), the
  INA219 and the BMP280. The magnetometer gives `/imu/data` an absolute heading.
- **Debug headers:** GP0/GP1 (UART0) and GP4/GP5 (UART1) are left free for debug consoles.
- **LiDAR on the robot computer:** the LD19 connects to its USB (`/dev/ttyUSB0`), which saves MCU
  pins and keeps the scan off the micro-ROS link.
- **Collision stop in firmware:** an HC-SR04+ on GP27/GP28 stops the robot below ROS.

---

## Wiring

| Function | GPIO | Hardware slice / notes |
|---|---|---|
| **Motor 1 (front-left) IN A / IN B** | 2 / 3 | PWM slice 1 (AT8236) |
| **Motor 2 (front-right) IN A / IN B** | 6 / 7 | PWM slice 3 |
| **Motor 3 (rear-left) IN A / IN B** | 8 / 9 | PWM slice 4 |
| **Motor 4 (rear-right) IN A / IN B** | 10 / 11 | PWM slice 5 |
| **Motor driver enable** | 22 | Common enable for all four AT8236 bridges (`pwm: 22`) |
| **Encoder 1 (front-left) A / B** | 12 / 13 | Quadrature |
| **Encoder 2 (front-right) A / B** | 14 / 15 | |
| **Encoder 3 (rear-left) A / B** | 16 / 17 | |
| **Encoder 4 (rear-right) A / B** | 18 / 19 | |
| **I2C0 SDA / SCL** | 20 / 21 | ICM-20948, BMP280, INA219 |
| **Battery ADC (3S Li-ion)** | 26 | ADC0; 30 kΩ / 7.5 kΩ divider (5:1) |
| **Sonar trigger / echo** | 27 / 28 | HC-SR04+ forward hazard stop |
| **Status LED** | 25 | |
| **Debug UART0 (TX / RX)** | 0 / 1 | Reserved |
| **Debug UART1 (TX / RX)** | 4 / 5 | Reserved |

Wire in this order, testing each part before the next
([[Building a Real Robot|Building-a-Real-Robot]] explains why):

1. **I2C:** the ICM-20948 (and the INA219 / BMP280) to GP20/GP21, 3.3 V and GND, with 2 kΩ pull-ups
   to 3.3 V. Mount the IMU flat, its X axis forward.
2. **One wheel:** the AT8236 for motor 1 (IN A/B to GP2/3, enable to GP22, motor supply from the
   battery, its GND to the Pico's GND), motor 1, and encoder 1 to GP12/13. Test it, then add the others.
3. **Battery sense:** the 30 kΩ / 7.5 kΩ divider from the pack to GP26.
4. **Sonar:** trigger GP27, echo GP28 (a 3.3 V HC-SR04+, or divide a 5 V echo down).
5. **LiDAR:** the LD19 through its USB adapter into the robot computer.

The cockpit's **🔌 Wiring Table** on **Pin Matrix** (tab 5) prints this as a checklist from your own config.

---

## Setup, step by step

The order is [[Building a Real Robot|Building-a-Real-Robot]]'s; this page fills in the design's own values.

1. **Install the cockpit** on the robot computer: [[Installation & Docker|Installation-and-Docker]].
2. **Prove the bare Pico 2.** Plug it in alone. The header names the silicon (`RP2350`). Press
   **🚀 Start 1-Click** to flash the release image and run the whole robot in
   [[simulation mode|Simulation-Mode-and-the-Bare-Module]]. The run should end with a saved map.
3. **Name your robot and apply the design.** Type a name for your robot in the header's
   [[Robot field|Web-UI-Layout#1-application-header]] and press Enter, then pick *Raspberry Pi Pico 2 on the MC200 mecanum kit (4WD, real hardware)* under
   **Reference Designs** on **MCU & Sim** (tab 1). The board and the MC200 chassis become your
   robot's (it is a kit design: MCU, pins, motor driver, sensors, link, wheels and motors). Your
   robot is real from then on: no simulated devices, and every change you make is saved to it as
   you go.
4. **IMU:** run **Sensors** in the tool on **Hardware Tests** (tab 6). It should report the ICM-20948 and its
   magnetometer, the INA219 and the BMP280. Tilt the robot: the axis that points up reads +9.8.
5. **Motors:** lift the robot and run **`motors`** in the tool. Each wheel in turn must go forward in `FWD`
   with a positive RPM in its own column: 1 front-left, 2 front-right, 3 rear-left, 4 rear-right. Fix
   a backwards wheel with its motor **invert** (tab 3) and a negative RPM with its encoder **invert**.
6. **Battery:** `sensors` prints `BAT:`; compare it with a multimeter.
7. **Check the chassis:** it comes in with the MC200's measured numbers. Run **`acc`** in the tool on
   the floor ([[step 7|Building-a-Real-Robot#step-7-assemble-the-chassis-and-measure-it]]).
8. **Mount the LiDAR** on the centre line, zero facing forward. Enter its position on **Base** and
   check it on **LiDAR / Scan** (tab 7).
9. **Calibrate the magnetometer** on the finished robot:
   [[Calibrating the magnetometer|Heading-and-Magnetometer-Calibration#calibrating-the-magnetometer]].
10. **First drive:** (the design made the robot real: the header's badge reads **🔧 Real**) leave the
    tool with **Back to robot (base)** so the board runs the robot firmware, start **Bringup**
    (tab 8) and drive with **Teleop** (tab 9). On a mecanum base the stick's sideways axis strafes:
    the robot must slide left without turning. If it turns or drives diagonally, a wheel's invert or
    its position in the wheel order is wrong, or the rollers are not in the X pattern
    ([[Mecanum X-Pattern Wheel Setup|Building-a-Real-Robot#mecanum-x-pattern-wheel-setup]]).
11. **Speed check:** run the [[speed check against the LiDAR|Building-a-Real-Robot#check-the-speeds-against-the-lidar]]
    (on mecanum it adds sideways steps); correct the wheel diameter and wheel centres on **Base** (tab 2) if it says so,
    before the first Nav2 goal.
12. **SLAM and Nav2:** on **Operations** (tab 11) press **▶ Start 1-Click Pipeline**
    (the robot runs real).

---

## Status

The Pico 2 board this design runs on passes the bench matrix in simulation mode: Nav2 goals behind a
wall and the eight drive manoeuvres including strafing, on jazzy and lyrical, in all three
drivetrains. This exact config has not yet driven a real robot.

---

[[All reference designs|Reference-Designs]] · [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]] · [[Building a Real Robot|Building-a-Real-Robot]]
