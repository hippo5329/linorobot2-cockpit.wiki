# Pin Matrix & Wiring

The **Pin Matrix** tab (workflow step 4) is where you assign GPIOs for motors, encoders, the
I2C bus, the battery divider and sonar — and where the cockpit checks the pinout against what
the chip can actually do.

> **Quick Jump:** [Per-MCU Validation](#per-mcu-validation) · [Wiring Table View](#the-wiring-chart) · [Motor Driver Schemes](#motor-driver-schemes) · [Why AT8236 & ICM-20948?](#why-at8236-is-recommended-over-tb6612--l298n) · [Wheel-Order Convention](#wheel-order-convention) · [Yahboom ESP32-S3 Reference Board](#reference-yahboom-microros-control-board-yb-eet01-v20-esp32-s3)


## One optional line worth wiring

It is not required — the cockpit runs without it — and it removes an error that nothing in
the system prints.

### A magnetometer (Prefer 9-DOF ICM-20948 over 6-DOF MPU-6050)

**Recommended on any robot that maps.** A wheeled robot's EKF fuses velocities, and
velocities integrate: with no absolute reference the heading error only grows. It grows
into `map -> odom`, which nothing displays, and reaches you as a map view whose live scan
sits at an angle to the walls it has just built.

Fitting one is half the job — **calibrate it**. Using an integrated 9-axis IMU like the
**ICM-20948** (which includes an onboard AK09916 magnetometer) provides absolute ENU orientation
and permanently anchors yaw, eliminating the heading drift inherent in 6-DOF sensors like the MPU-6050.
See [[Heading & Magnetometer Calibration|Heading-and-Magnetometer-Calibration]].


## Per-MCU validation

Every pin you assign is checked against a per-MCU catalogue (`scripts/pin_catalog.py`) that
knows, for RP2040, RP2350, ESP32 and ESP32-S3:

- which pins are **input-only** (an output assigned there is an error),
- which are **strapping** pins (a driver holding one at boot can change the boot mode — a
  warning),
- which pins are **ADC** inputs (the battery divider must land on one),
- which pairs a hardware **I2C** block accepts.

Findings appear right under the matrix, so an impossible pinout says so before you wire it —
`GPIO 23/24 don't exist on a Pico 2`, `GPIO 2 is a strapping pin`, `not an ADC input on this
MCU`.

## The wiring chart

Press **🔌 Wiring Table** in the Pin Matrix header for the sheet you actually want at the
bench: **function → GPIO** (where each wire goes) and **GPIO → function** (what's already on
each pin). Copy it as Markdown or download it.

![The wiring chart in the Pin Matrix](images/pin_matrix_wiring_table.jpg)

- A **shared pin** — for example one bridge-enable GPIO driving four motors in the two-PWM
  scheme — is shown as a single ⚠ row, not four collisions.
- The **battery divider** ratio, the **DAC sweep** pin (ESP32 calibration only), sonar's 5 V
  echo-divider note and the like are annotated.
- Motor **inversion** is noted on the direction pins, not the PWM.
- The pin-catalogue findings are printed on the same sheet, so an impossible pinout is visible
  where the chart is read.

> [!TIP]
> The chart is generated from the **saved** config. Press **Save robot settings** after
> editing pins, then open it. The cockpit also writes `<robot>_wiring.md` next to the generated
> URDF at every bringup, so the sheet exists as a file without the browser.

## Motor driver schemes

On the **Drive & Motors** tab, the motor-driver type sets how many pins each motor needs — and
on a microcontroller, pins are the budget that runs out first.

| Driver | Pins per motor | How it steers |
|---|---|---|
| **AT8236 / BTS7960** (also DRV8833) — **recommended** | **2** | IN A and IN B carry the **complementary PWM**: one side drives, the other rests, and swapping them reverses the motor |
| **GENERIC_2_IN** (L298N, TB6612 with STBY, VNH5019) | **3** | IN A and IN B are plain direction lines and a third pin carries the PWM |
| **GENERIC_1_IN** (Cytron MD10C / MD30C) | 2 | one direction line and one PWM |
| **ESC** | 1 | a servo-style pulse; brushless controllers |

**Prefer AT8236 or BTS7960: two pins per motor instead of three.** On a 4-wheel robot that is
**8 GPIOs instead of 12**, and the four you save are usually the four you need for the I2C bus,
the LiDAR UART or the sonar pair. On a Pico or an ESP32 DevKit that difference decides whether
a mecanum build fits at all.

### Why AT8236 is Recommended Over TB6612 & L298N
- **Low $R_{DS(on)}$ MOSFET H-Bridge:** The AT8236 features ultra-low internal resistance (~0.28 Ω total) compared to TB6612 (~0.50 Ω) and obsolete bipolar L298N (massive 1.5–2.0 V drop). Nearly 100% of battery voltage reaches the motor, producing minimal heat without bulky heatsinks.
- **Integrated Overcurrent & Thermal Protection:** Built-in cycle-by-cycle current limiting protects the driver from burning out when a wheel is stalled against an obstacle.
- **Native Dual PWM:** Direct complementary drive via `IN1` and `IN2` without requiring awkward `STBY` logic pins. Used in both Yahboom YB-EET01 and the Pico 2 Mecanum reference design.

> [!NOTE]
> In the two-PWM scheme the config's **`pwm` pin is not a PWM pin**. If you give one, the
> firmware treats it as the driver's **enable** — a BTS7960 module's R_EN/L_EN, or the
> Waveshare TB6612's PWMA/PWMB, or the AT8236 enable pin — and simply holds it HIGH for as long as the motor exists.
> Because it is one level rather than a signal, **several motors may share one enable GPIO** (e.g. GP22 on the Pico 2 Mecanum),
> and the pin checker allows that deliberately: a shared enable is one ⚠ row on the wiring
> chart, not four collisions. Leave it at `-1` on a module whose enable is already tied high
> in hardware (such as Yahboom YB-EET01).

Whichever you pick, it is an env key (`motor_driver`), so changing driver is a 4 KB write and a
re-wire — not a rebuild.

## IMU Selection: Recommend ICM-20948 (9-DOF) over MPU-6050 (6-DOF)

When choosing an IMU for your robot:
- **MPU-6050 is 6-DOF only (gyro + accel):** Without an absolute magnetic reference, the yaw angle is calculated strictly by integrating gyroscope angular velocity. Inevitable sensor bias causes yaw to drift continuously over time, resulting in rotational mapping errors and distorted costmaps in Nav2.
- **ICM-20948 is 9-DOF (gyro + accel + internal AK09916 magnetometer):** The on-board AHRS fuses the magnetic field into absolute ENU heading on `/imu/data`. In your robot config, setting `ekf.imu0_config[5] = true` anchors the robot's heading to geographic north, permanently eliminating heading drift.

## Wheel-order convention

Motors number 1 = front-left, 2 = front-right, 3 = rear-left, 4 = rear-right; the right side is
inverted. The wiring chart and the config comments carry this so you don't have to remember it.

## Reference: Yahboom microROS control board (YB-EET01 V2.0, ESP32-S3)

Shipped as `yb_eet01_config.yaml`; load it from the **Reference Build** dropdown on **Tab 1 (MCU & Sim)**. The
motor drivers are onboard **AT8236** dual H-bridges (`AT8236` scheme with the enable tied high in hardware, so `pwm` is `-1`),
the IMU is a TDK ICM-42670-P at 0x68 (Yahboom's docs say QMI8658; the V2.0 board answers WHO_AM_I 0x67) with its INT broken out, the module's flash is 4 MB, and the battery input expects a 2S
pack through the board's own divider.

| function | GPIO | note |
|---|---|---|
| M1 A / B | 4 / 5 | right (AT8236), `invert: true` as in Yahboom's own firmware |
| M2 A / B | 15 / 16 | left (AT8236) |
| M3 A / B, M4 A / B | 9 / 10, 13 / 14 | 4WD only (AT8236); `-1` in the 2WD reference |
| encoder 1 A / B | 6 / 7 | |
| encoder 2 A / B | 47 / 48 | |
| encoder 3, 4 | 11 / 12, 1 / 2 | 4WD only |
| I2C SDA / SCL | 40 / 39 | 400 kHz, the onboard IMU's bus |
| battery ADC | 3 | ADC1 ch2; measure the divider before trusting the percentage |
| LED | 45 | a strapping pin -- the inspector's one warning on this board |
| USB (UART0 TX / RX) | 43 / 44 | a CP2102 bridge, so the board is `ttyUSBn`; the config says `console: uart0` to put the console and micro-ROS there |
| UART1 TX / RX | 17 / 18 | the LiDAR header (MS200 on Yahboom's own stack) |
| KEY1 / BOOT / buzzer | 42 / 0 / 46 | not used by the base |
| servos | 8, 21 | not used by the base |

---

Next: wire and calibrate the ESP32 battery ADC — [[ADC Calibration (ESP32)|ADC-Calibration-ESP32]].
