# Reference Designs & Virtual Simulation

> **Turnkey reference builds for commercial robotics driver boards and pure-software simulation.**

Linorobot2 Cockpit ships complete, pre-validated hardware configurations for integrated commercial boards, as well as a zero-hardware virtual controller.

> **In This Guide:** [Yahboom ESP32-S3 (YB-EET01)](#yahboom-esp32-s3-yb-eet01-v20) · [Waveshare General Driver Board](#waveshare-general-driver-board-esp32) · [Sim MCU (Host Virtual Simulation)](#sim-mcu-virtual-simulation)

---

## Yahboom ESP32-S3 (YB-EET01 V2.0)

The Yahboom microROS control board (`yahboom_esp32s3_config.yaml`) is an integrated robotics platform featuring an ESP32-S3 microcontroller, dual-channel motor drivers, and an on-board IMU.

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

The Waveshare General Driver Board (`gendrv_config.yaml`) is a popular robotics chassis controller with an onboard ESP32 and high-speed USB bridge.

### Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | ESP32-WROOM-32 | Xtensa dual-core, Wi-Fi & Bluetooth |
| **USB Bridge** | Silicon Labs CP2102N | Supports **1.5 Mbaud** high-speed serial micro-ROS |
| **Motor Drivers** | Onboard Toshiba TB6612FNG | Two-PWM scheme with shared enable (`PWMA/PWMB`) |
| **LiDAR Port** | `LIDAR_RXD` pin | Wired to serial bridge for direct `/scan` reception |

---

## Sim MCU (Virtual Simulation)

The **Sim MCU** (`bare_sim`) is a pure-software virtual microcontroller running directly on the host computer inside the cockpit Docker container.

- **Zero Hardware Required:** Run full micro-ROS bringup, SLAM Toolbox mapping, and Nav2 autonomous path planning without any physical microcontroller or wiring connected.
- **Physics-Accurate Simulation:** Emulates real brushed DC motor torque-speed curves, gearbox drag, battery voltage sag with lag $\tau$, sensor noise models, and raycasts a virtual 10×6 m room with interior obstacles.
- **Automatic Fallback:** The cockpit automatically switches to the Sim MCU if no physical board is detected on the USB bus upon clicking **Start 1-Click**.

To learn more about bare-module and zero-hardware testing, see [[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module]].

---

Back to [[Home]] · [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]].
