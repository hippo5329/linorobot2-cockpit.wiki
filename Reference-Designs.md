# Reference Designs

> **Turnkey reference builds for commercial boards and reference robots: Yahboom ESP32-S3, Waveshare General Driver, Raspberry Pi Pico 2 Mecanum, the SparkFun XRP robot kit and the Maker's Pet mini.**

Linorobot2 Cockpit provides tested reference configurations with complete pin assignments, motor driver mappings, and validated sensor stacks.

> **In This Guide:** [Yahboom ESP32-S3 (YB-EET01)](#yahboom-esp32-s3-yb-eet01-v20) · [Waveshare General Driver Board](#waveshare-general-driver-board-esp32) · [Raspberry Pi Pico 2 Mecanum](#raspberry-pi-pico-2-mecanum-reference-robot-rp2350) · [SparkFun XRP Robot Kit](#sparkfun-xrp-robot-kit-rp2350b) · [Maker's Pet Mini Robot Kit](#makers-pet-mini-robot-kit-esp32) · [Component Recommendations (AT8236 & ICM-20948)](#component-recommendations-why-at8236--icm-20948) · [Virtual Simulation (Sim MCU)](#virtual-simulation-sim-mcu)

---

## Yahboom ESP32-S3 (YB-EET01 V2.0)

The Yahboom microROS control board (`yb_eet01_config.yaml`) is an integrated mobile robot controller featuring an ESP32-S3 microcontroller, **AT8236** dual-channel H-bridge motor drivers, and an on-board IMU.

### Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | ESP32-S3 (Xtensa Dual-Core 240 MHz) | Native USB CDC and CP2102 USB-to-UART bridge |
| **Flash** | 4 MB Quad-SPI | 4 KB runtime `env` partition at top of flash |
| **IMU** | TDK InvenSense ICM-42670-P | Address `0x68` (WHO_AM_I `0x67`), I2C bus at 400 kHz |
| **Motor Drivers** | Onboard **AT8236** Dual H-Bridge | Dual-PWM complementary scheme; enable lines tied HIGH in hardware (`pwm: -1`) |
| **LiDAR Port** | UART1 (`TX: 17, RX: 18`) | MS200 / LD19 connector |
| **Console Port** | UART0 (`TX: 43, RX: 44`) | CP2102 bridge on `ttyUSBn` |
| **Battery Divider** | GPIO 3 (ADC1 Ch 2) | Factory 10 kΩ / 3.3 kΩ divider scaled for 2S Li-Po |

### Complete Pin Assignment Table

| Function | GPIO | Inversion / Notes |
|---|---|---|
| **Motor 1 IN A / IN B** | 4 / 5 | Right wheel, `invert: true` |
| **Motor 2 IN A / IN B** | 15 / 16 | Left wheel |
| **Motor 3 / Motor 4** | 9 / 10, 13 / 14 | 4WD / Mecanum only (`-1` on 2WD reference) |
| **Encoder 1 A / B** | 6 / 7 | Right wheel quadrature encoder |
| **Encoder 2 A / B** | 47 / 48 | Left wheel quadrature encoder |
| **Encoder 3 / 4** | 11 / 12, 1 / 2 | 4WD / Mecanum only |
| **I2C SDA / SCL** | 40 / 39 | Onboard IMU bus |
| **Battery Sense (ADC)** | 3 | ADC1 Ch 2 |
| **Status LED** | 45 | Strapping pin (warning emitted during validation) |
| **USB Serial (UART0)** | 43 / 44 | CP2102 bridge (`console: uart0`) |
| **LiDAR Port (UART1)** | 17 / 18 | Dedicated LiDAR header |

---

## Waveshare General Driver Board (ESP32)

The Waveshare General Driver Board (`gendrv_config.yaml`) is a popular robotics controller with an onboard ESP32 and high-speed USB bridge.

### Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | ESP32-WROOM-32 | Xtensa dual-core, Wi-Fi & Bluetooth |
| **USB Bridge** | Silicon Labs CP2102N | Supports **1.5 Mbaud** high-speed serial micro-ROS |
| **Motor Drivers** | Onboard Toshiba TB6612FNG | Two-PWM scheme with shared bridge enable (`PWMA/PWMB`) |
| **LiDAR Port** | `LIDAR_RXD` pin | Wired to serial bridge for direct `/scan` reception |

---

## Raspberry Pi Pico 2 Mecanum Reference Robot (RP2350)

Shipped as `pico2_mecanum_config.yaml`, this is the project's 4-wheel omnidirectional reference platform built on the high-performance Raspberry Pi Pico 2 (RP2350).

### Key Architecture & Design Highlights

- **4WD Mecanum Kinematics:** Full holonomic strafing and rotation (`vx, vy, vyaw`).
- **Modern AT8236 Motor Drivers:** Four **AT8236** dual H-bridge motor drivers wired in the two-PWM complementary scheme. All four drivers share GP22 as their master enable line (`pwm: 22`), while direction/PWM lines are mapped to distinct RP2350 hardware PWM slices (GP2/3 slice 1, GP6/7 slice 3, GP8/9 slice 4, GP10/11 slice 5) so no slice is shared.
- **9-Axis IMU with Magnetometer:** I2C0 is isolated on GP20/GP21 for the **ICM-20948** 9-axis IMU (with integrated AK09916 magnetometer), INA219 current monitor, and BMP280 barometer. The internal magnetometer provides absolute ENU heading on `/imu/data`, eliminating heading drift.
- **Dedicated Debug Headers:** GP0/GP1 (UART0) and GP4/GP5 (UART1) are intentionally kept open as hardware debug consoles.
- **Host LiDAR Path:** The LD19 LiDAR connects directly to the robot computer USB (`/dev/ttyUSB0` at 230400 baud), conserving MCU GPIOs and avoiding scan bandwidth contention on the micro-ROS link.
- **Firmware Collision Stop:** Ultrasonic sonar (HC-SR04+) on GP27/GP28 triggers a hardware safety stop in firmware below ROS.

### Complete Pin Assignment Table

| Function | GPIO | Hardware Slice / Notes |
|---|---|---|
| **Motor 1 (Front-Left) IN A / IN B** | 2 / 3 | PWM Slice 1 (AT8236) |
| **Motor 2 (Front-Right) IN A / IN B** | 6 / 7 | PWM Slice 3 (AT8236) |
| **Motor 3 (Rear-Left) IN A / IN B** | 8 / 9 | PWM Slice 4 (AT8236) |
| **Motor 4 (Rear-Right) IN A / IN B** | 10 / 11 | PWM Slice 5 (AT8236) |
| **Motor Driver Master Enable** | 22 | Common enable for all 4 AT8236 bridges (`pwm: 22`) |
| **Encoder 1 (Front-Left) A / B** | 12 / 13 | Quadrature encoder |
| **Encoder 2 (Front-Right) A / B** | 14 / 15 | Quadrature encoder |
| **Encoder 3 (Rear-Left) A / B** | 16 / 17 | Quadrature encoder |
| **Encoder 4 (Rear-Right) A / B** | 18 / 19 | Quadrature encoder |
| **I2C0 SDA / SCL** | 20 / 21 | ICM-20948 (9-axis IMU + AK09916 mag), BMP280, INA219 |
| **Battery ADC (3S Li-Po)** | 26 | ADC0; 30k/7.5k resistor divider (5:1 ratio) |
| **Sonar Trigger / Echo** | 27 / 28 | HC-SR04+ forward obstacle hazard stop |
| **Status LED** | 25 | Active indicator |
| **Debug UART0 (TX / RX)** | 0 / 1 | Reserved for serial debug console |
| **Debug UART1 (TX / RX)** | 4 / 5 | Reserved for auxiliary serial devices |

---

## SparkFun XRP Robot Kit (RP2350B)

Shipped as `xrp_config.yaml`: SparkFun's **XRP Controller** on the XRP kit's 2WD chassis, with
the kit's two encoder gearmotors and its 4×AA pack. It is a complete commercial robot, so it carries the kit's own wheels, motors and weight rather than the
shared default chassis, and its Nav2 speed limits are the ones `drivetrain_report.py` derives for
those motors.

### Firmware: the Pico 2 W image with an XRP env block

The XRP has no image of its own. It runs the RP2350 release, **`pico2-jazzy`** or
**`pico2-lyrical`**, the same image as a Pico 2 and a Pico 2 W. That image numbers all 48 GPIO
of the RP2350B, and the cockpit writes the XRP's own wiring into its env block when it flashes:

| Env key | XRP value | What it does |
|---|---|---|
| `cyw43_pins` | `26,29,28,27` | The RM2 radio's REG_ON, DATA, CLOCK and CS, set before the radio starts |
| `i2c_sda` / `i2c_scl` | 38 / 39 | The IMU's bus: an I2C1 pair, so the firmware runs `Wire` on I2C1 |
| `battery_pin` | 46 | The VIN divider, on ADC6 |

Pick **SparkFun XRP Controller** as the base controller and the cockpit does the rest: it
downloads `pico2-<distro>`, flashes it with picotool, and writes this env.

### Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | RP2350B (dual Cortex-M33, 150 MHz) | 48 GPIOs; 16 MB flash, 8 MB PSRAM |
| **Radio** | Raspberry Pi RM2 (CYW43439) on GP26–29 | Wi-Fi for syslog and OTA; micro-ROS runs over USB serial. Pins from `cyw43_pins` |
| **Motor Drivers** | Onboard TI **DRV8411A** | Two PWM inputs per motor, no enable (`pwm: -1`) |
| **Encoders** | Kit gearmotors | 585 counts per wheel revolution |
| **IMU** | ST **LSM6DSOX** (6-axis) | I2C1; 0x6B with the ADR jumper (JP4) closed as shipped, 0x6A open |
| **Battery Sense** | VIN → 100 kΩ (R22) / 33 kΩ (R23) → GP46 | ADC6; 13.3 V full scale |
| **LiDAR** | LD19 on the robot computer's USB | `/dev/ttyUSB0`, 230400 baud |
| **USB** | SparkFun firmware `1b4f:0046`; Pico 2 W image `2e8a:f00f`; BOOTSEL `2e8a:000f` | Detected by the cockpit as an RP2350 |

### Kinematics & Nav2 Limits

| Setting | Value |
|---|---|
| Base | 2WD differential |
| Wheel diameter / track | 60 mm / 155 mm |
| Motor | 140 rpm at 4.5 V, 0.75 A stall |
| Robot mass | 0.8 kg |
| Path speed (`desired_linear_vel`) | 0.16 m/s |
| Velocity smoother ceiling | 0.19 m/s, 1.32 rad/s |

### Complete Pin Assignment Table

| Function | GPIO | Notes |
|---|---|---|
| **Motor 1 (Left) IN A / IN B** | 35 / 34 | DRV8411A; forward drives IN1 (GP34) |
| **Motor 2 (Right) IN A / IN B** | 32 / 33 | DRV8411A; forward drives IN2 (GP33) |
| **Encoder 1 (Left) A / B** | 30 / 31 | `invert: true`: the left encoder is mounted mirrored |
| **Encoder 2 (Right) A / B** | 24 / 25 | |
| **I2C1 SDA / SCL** | 38 / 39 | On-board LSM6DSOX and the Qwiic port J13; the firmware runs `Wire` on I2C1 for this pair |
| **Battery Sense (ADC)** | 46 | 100k / 33k divider |
| **Sonar Trigger / Echo** | 0 / 1 | The kit's HC-SR04 header; also a Nav2 collision-monitor source |
| **Status LED** | 64 | On the RM2 radio |
| **Wi-Fi radio** | 26–29 | Reserved; the pin check rejects them |

> [!NOTE]
> The pin map agrees across SparkFun's KiCad PCB, the pico-sdk board header and XRPLib. The motor
> and encoder directions are confirmed by the drive suite the first time a kit is flashed. The XRP
> runs the Pico 2 W release (`pico2-jazzy`, `pico2-lyrical`) with the env block above.

---

## Maker's Pet Mini Robot Kit (ESP32)

Shipped as `makerspet_mini_config.yaml`: the Maker's Pet **120 mm Arduino ROS 2 self-driving
robot build pack**, which is an ESP32 30-pin DevKit on Maker's Pet's **BDC-30P** motor board, two
12 V N20 encoder gearmotors, an **LDROBOT LD14P** LiDAR, and 6×AA or 2S 18650 power. Like the XRP,
it is a complete commercial kit: it uses the kit's own wheels, motors and weight, and its Nav2
limits are the ones `drivetrain_report.py` derives for those motors. Every pin and constant comes
from the vendor's own firmware config (`kaiaai/firmware`, `config_mini_bdc_30p.yaml`).

### Firmware: the ESP32 image with a Maker's Pet env block

The kit has no image of its own. It runs the ESP32 release, **`esp32-jazzy`** or
**`esp32-lyrical`**, and the cockpit writes the kit's wiring into the env block when it flashes.
micro-ROS runs over Wi-Fi (`udp4`), and the ESP32 forwards the LiDAR's bytes over Wi-Fi beside it,
the way the kit itself runs.

The LD14P speaks the LD19 packet format, but it needs two things an LD19 does not, and the cockpit
handles both when `lidar.model` is `ld14p`:

| Need | How the cockpit handles it |
|---|---|
| It does not spin until it receives a start command | The env carries `lidar_tx: 27` and `lidar_init: 54A004000000005E`; the firmware sends those bytes on the LiDAR's RX line once its UART opens (three times, a second apart) |
| It is a triangulation sensor, so each point's angle shifts with its range (about 1.4° at 0.2 m, 4.6° at 0.5 m, 6.2° at 2 m) | The LDROBOT driver in the robot image reads `LDLiDAR_LD14P` with LDROBOT's angle correction and no ToF filter, and sends the start command itself when the LiDAR is on the robot computer's own serial port |

### Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | ESP32 30-pin DevKit (dual Xtensa LX6, 240 MHz) | Wi-Fi micro-ROS transport |
| **Motor Driver** | Maker's Pet **BDC-30P** | IN1/IN2 with PWM on both inputs, no enable (`pwm: -1`) |
| **Motors** | 12 V 200 rpm N20 gearmotors with encoders | Run to 180 rpm; 1035 counts per wheel revolution |
| **LiDAR** | LDROBOT **LD14P** on the MCU | 230400 baud, about 6 Hz; power enable on GPIO32 |
| **IMU** | None | The heading comes from the wheels |
| **Battery Sense** | GPIO33 through a 7:1 divider | 7.2 V empty, 9.9 V full |
| **Base** | 120 mm round, 2WD differential | 0.34 kg |

### Kinematics & Nav2 Limits

| Setting | Value |
|---|---|
| Base | 2WD differential |
| Wheel diameter / track | 43 mm / 105 mm |
| Motor | 180 rpm (12 V N20) |
| Robot mass | 0.34 kg |
| Path speed (`desired_linear_vel`) | 0.12 m/s |
| Velocity smoother ceiling | 0.14 m/s, 1.49 rad/s |

### Complete Pin Assignment Table

| Function | GPIO | Notes |
|---|---|---|
| **Motor 1 (Left) IN1 / IN2** | 26 / 25 | BDC-30P, PWM on both |
| **Motor 2 (Right) IN1 / IN2** | 23 / 22 | BDC-30P, PWM on both |
| **Encoder 1 (Left) A / B** | 39 / 36 | Input-only pins |
| **Encoder 2 (Right) A / B** | 17 / 16 | |
| **LiDAR TX → ESP32** | 35 | `lidar.rx_pin` |
| **ESP32 → LiDAR RX** | 27 | `lidar.tx_pin`, carries the start command |
| **LiDAR power enable** | 32 | Driven high at boot (`gpio_out: 32=1`) |
| **Battery Sense (ADC)** | 33 | 7:1 divider |
| **Status LED** | 2 | The DevKit's own |

> [!NOTE]
> The pin map and constants are the vendor's own config. This design has not yet run on a kit:
> the motor and encoder directions and the LD14P path are confirmed the first time a kit is
> flashed and driven.

---

## Component Recommendations: Why AT8236 & ICM-20948?

### 1. Motor Drivers: AT8236 vs TB6612 & L298N

For new robot builds, **AT8236** is strongly recommended over older bipolar (L298N) and early DMOS (TB6612FNG) drivers:

| Feature | AT8236 (Recommended) | TB6612FNG | L298N (Obsolete) |
|---|---|---|---|
| **H-Bridge Architecture** | Modern Low-$R_{DS(on)}$ Power MOSFET | Dual DMOS H-Bridge | Bipolar BJT Transistors |
| **Internal Resistance / Drop** | **~0.28 Ω total** (<0.05 V drop) | ~0.50 Ω total (~0.3–0.5 V drop) | **1.5 V – 2.0 V** drop (massive loss) |
| **Thermal Dissipation** | Runs cool at 2A without heatsink | Gets warm under load | Requires large aluminum heatsink |
| **Control Scheme** | **2-PWM complementary** (`IN1/IN2`) | 3-pin (`PWMA + AIN1 + AIN2` + `STBY`) | 3-pin (`ENA + IN1 + IN2`) |
| **Pin Efficiency (4WD)** | **8 GPIOs** (or 8 PWM + 1 shared enable) | **12 GPIOs** | **12 GPIOs** |
| **Protection** | Built-in cycle current limit & OTP | Thermal shutdown only | None (burns easily on stall) |
| **Typical Usage** | Yahboom YB-EET01, Pico 2 Mecanum | Waveshare General Driver Board | Legacy hobby kits |

> [!TIP]
> **Saving 4 GPIOs matters:** By switching from a 3-pin driver (TB6612/L298N) to the 2-PWM AT8236 scheme on a 4WD or mecanum robot, you save 4 full GPIO lines. On a microcontroller like the RP2350 or ESP32, those 4 saved lines allow wiring a 9-axis I2C IMU bus, a LiDAR UART, and an ultrasonic sensor without running out of pins.

### 2. Inertial Measurement: ICM-20948 (9-DOF) vs MPU-6050 (6-DOF)

For mobile robot localization, SLAM, and Nav2, **ICM-20948** is strongly recommended over 6-DOF units like the MPU-6050:

| Capability | ICM-20948 (Recommended) | MPU-6050 / LSM6DSOX (6-DOF) |
|---|---|---|
| **Degrees of Freedom** | **9-DOF** (3-axis Accel + 3-axis Gyro + 3-axis Mag) | 6-DOF (3-axis Accel + 3-axis Gyro) |
| **Magnetometer** | **Internal AK09916** on auxiliary bus | None |
| **Yaw Drift Over Time** | **Zero accumulated drift** (anchored to Earth's magnetic field) | **Continuous unbounded drift** (integrates gyro bias) |
| **EKF Fusion Mode** | Fuses absolute yaw (`imu0_config[5] = true`) | Velocity only (`imu0_config[11] = vyaw`) |
| **Long-duration SLAM** | Maps retain precise orthogonality over hours | Maps visibly shear or warp as heading drifts |
| **Onboard AHRS** | Firmware Madgwick fuses orientation into ENU `/imu/data` | Firmware fuses roll/pitch only; yaw is relative |

---

## Virtual Simulation (Sim MCU)

Looking for zero-hardware testing? The **Sim MCU** runs pure-software kinematics, sensor noise models, and room raycasting directly on the host CPU without any physical board or wiring.

See [[Built-in Simulator & Simulation Mode|Built-in-Simulator]].

---

Back to [[Home]] · [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]].
