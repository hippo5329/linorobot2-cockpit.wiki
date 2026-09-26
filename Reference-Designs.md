# Reference Designs

> **Turnkey reference builds for commercial boards and reference robots: Yahboom ESP32-S3, Waveshare General Driver, and Raspberry Pi Pico 2 Mecanum.**

Linorobot2 Cockpit provides tested reference configurations with complete pin assignments, motor driver mappings, and validated sensor stacks.

> **In This Guide:** [Yahboom ESP32-S3 (YB-EET01)](#yahboom-esp32-s3-yb-eet01-v20) · [Waveshare General Driver Board](#waveshare-general-driver-board-esp32) · [Raspberry Pi Pico 2 Mecanum](#raspberry-pi-pico-2-mecanum-reference-robot-rp2350)

---

## Yahboom ESP32-S3 (YB-EET01 V2.0)

The Yahboom microROS control board (`yahboom_esp32s3_config.yaml`) is an integrated mobile robot controller featuring an ESP32-S3 microcontroller, dual-channel motor drivers, and an on-board IMU.

### Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | ESP32-S3 (Xtensa Dual-Core 240 MHz) | Native USB CDC and CP2102 USB-to-UART bridge |
| **Flash** | 4 MB Quad-SPI | 4 KB runtime `env` partition at top of flash |
| **IMU** | TDK InvenSense ICM-42670-P | Address `0x68` (WHO_AM_I `0x67`), I2C bus at 400 kHz |
| **Motor Drivers** | Dual-input `BTS7960` scheme | Enable lines tied HIGH in hardware (`pwm: -1`) |
| **LiDAR Port** | UART1 (`TX: 17, RX: 18`) | MS200 / LD19 connector |
| **Console Port** | UART0 (`TX: 43, RX: 44`) | CP2102 bridge on `ttyUSBn` |
| **Battery Divider** | GPIO 3 (ADC1 Ch 2) | Factory divider scaled for 2S Li-Po |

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
- **Independent PWM Slices:** Four BTS7960-class motor drivers wired in the two-PWM complementary scheme. All four drivers share GP22 as their master enable line (`pwm: 22`), while direction/PWM lines are mapped to distinct RP2350 hardware PWM slices (GP2/3 slice 1, GP6/7 slice 3, GP8/9 slice 4, GP10/11 slice 5) so no slice is shared.
- **Dedicated Sensor Buses:** I2C0 is isolated on GP20/GP21 for the MPU6050 6-axis IMU, INA219 current monitor, and BMP280 barometer.
- **Dedicated Debug Headers:** GP0/GP1 (UART0) and GP4/GP5 (UART1) are intentionally kept open as hardware debug consoles.
- **Host LiDAR Path:** The LD19 LiDAR connects directly to the robot computer USB (`/dev/ttyUSB0` at 230400 baud), conserving MCU GPIOs and avoiding scan bandwidth contention on the micro-ROS link.
- **Firmware Collision Stop:** Ultrasonic sonar (HC-SR04+) on GP27/GP28 triggers a hardware safety stop in firmware below ROS.

### Complete Pin Assignment Table

| Function | GPIO | Hardware Slice / Notes |
|---|---|---|
| **Motor 1 (Front-Left) IN A / IN B** | 2 / 3 | PWM Slice 1 |
| **Motor 2 (Front-Right) IN A / IN B** | 6 / 7 | PWM Slice 3 |
| **Motor 3 (Rear-Left) IN A / IN B** | 8 / 9 | PWM Slice 4 |
| **Motor 4 (Rear-Right) IN A / IN B** | 10 / 11 | PWM Slice 5 |
| **Motor Driver Master Enable** | 22 | Common enable for all 4 bridges (`pwm: 22`) |
| **Encoder 1 (Front-Left) A / B** | 12 / 13 | Quadrature encoder |
| **Encoder 2 (Front-Right) A / B** | 14 / 15 | Quadrature encoder |
| **Encoder 3 (Rear-Left) A / B** | 16 / 17 | Quadrature encoder |
| **Encoder 4 (Rear-Right) A / B** | 18 / 19 | Quadrature encoder |
| **I2C0 SDA / SCL** | 20 / 21 | MPU6050, BMP280, INA219 bus |
| **Battery ADC (3S Li-Po)** | 26 | ADC0; 30k/7.5k resistor divider (5:1 ratio) |
| **Sonar Trigger / Echo** | 27 / 28 | HC-SR04+ forward obstacle hazard stop |
| **Status LED** | 25 | Active indicator |
| **Debug UART0 (TX / RX)** | 0 / 1 | Reserved for serial debug console |
| **Debug UART1 (TX / RX)** | 4 / 5 | Reserved for auxiliary serial devices |

---

## Virtual Simulation (Sim MCU)

Looking for zero-hardware testing? The **Sim MCU** runs pure-software kinematics, sensor noise models, and room raycasting directly on the host CPU without any physical board or wiring.

See [[Built-in Simulator & Simulation Mode|Built-in-Simulator]].

---

Back to [[Home]] · [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]].
