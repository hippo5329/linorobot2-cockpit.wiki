# Choosing a Battery

A cockpit robot runs four kinds of load from one pack: the robot computer (a Raspberry Pi 5,
a Jetson or a mini-PC), the sensors (a 2D LiDAR, perhaps a depth camera), the Micro-XRCE-DDS
board, and the DC motors, whose current jumps every time they start, stall or reverse. The
pack has to deliver the motors' peaks without its voltage sagging far enough to reset the
robot computer. Pick it by continuous discharge current, energy, and sag under peak load.

For most robots -- a 2WD base, a 4WD or mecanum one, the popular TS100 tracked and MC200
mecanum chassis among them: a **3S 21700 lithium-ion pack** (11.1 V nominal, 12.6 V full)
feeding the motor drivers directly, and the electronics through a buck converter of their own.

## Pack chemistries compared

| Pack | Voltage | Capacity and energy | Discharge (continuous / peak) | Sag under peak load | Weight | For a cockpit robot |
|---|---|---|---|---|---|---|
| **3S 21700** (e.g. Samsung 50E) | 9.0–12.6 V, 11.1 V nominal | ~5000 mAh, ~55 Wh | ~9.8 A / ~15 A | Moderate: give the robot computer its own buck converter | ~210 g, compact | **Best overall** for 2–3 hours of mapping and navigation on a compact chassis |
| **3S 18650** (e.g. Samsung 30Q, Sony VTC6) | 9.0–12.6 V, 11.1 V nominal | ~3000 mAh, ~33 Wh | 15–30 A | Low: handles bursts well | ~145 g, smallest | When the chassis is tight, or the motors draw high bursts |
| **3S LiPo** (pouch, 30C–50C) | 9.0–12.6 V, 11.1 V nominal | 2200–3300 mAh, ~25–36 Wh | 40–100 A+ | Almost none | Lightest per amp of burst | More discharge than a robot needs; shorter cycle life, and a pouch needs careful charging and storage |
| **6S / 8S NiMH** | 7.2–9.6 V nominal | 2000–3000 mAh, ~20 Wh | 5–10 A | High: the steep sag curve resets a robot computer | ~350 g+, bulky | Not recommended with a Linux robot computer and Nav2 |

Ratings are typical; check your cells' datasheet.

## What decides it

**Energy against discharge headroom.** A 3S 21700 pack (5000 mAh) runs about 65 % longer
than a 3S 18650 pack (3000 mAh) for about 65 g more. It sustains a navigating stack's
1.5–2.5 A (robot computer, LiDAR, Micro-XRCE-DDS board) plus 3–6 A motor peaks. A 4WD or mecanum
base with high-torque gearmotors and frequent hard velocity changes draws more: there, a
high-drain 21700 (e.g. Molicel P42A or P45B, 30–45 A) avoids the sag of a high-capacity cell
such as the 50E, rated at ~9.8 A continuous.

**A separate rail for the robot computer.** Even a good lithium pack dips toward 9 V for an
instant when a motor stalls or reverses. Power the robot computer through its own wide-input
buck converter (for example 9–24 V in, 5 V / 5 A out, low ripple), not from the motor
driver's 5 V logic output, and keep the motor drivers' back-EMF away from it.

**Low-voltage cutoff.** Bare cylindrical cells (18650, 21700) need a BMS that cuts the pack
off at 3.0–3.1 V per cell: 9.0–9.3 V for 3S. A microcontroller shrugs off a sudden power
loss; a Linux robot computer can corrupt its file system. Shut it down cleanly
(`sudo shutdown -h now`) before the BMS trips. The cockpit publishes the pack voltage on
`/battery` but does not shut the computer down for you: a small node of your own that
watches `/battery` and shuts down a little above the BMS cutoff does it.

## Wiring a 3S pack

| Rail | From | Feeds |
|---|---|---|
| **Drive** | the pack directly, 9.0–12.6 V | the motor drivers (rated for 12 V: AT8236, BTS7960, TB6612FNG) |
| **Logic** | the pack through a 5 V buck converter | the Micro-XRCE-DDS board, the LiDAR and the robot computer |
| **Encoders** | the 5 V logic rail through a 3.3 V LDO of their own | the wheel encoders, never the board's 3.3 V pin |

The drive rail never goes through a regulator. Why, and why the encoders get 3.3 V: [[Power the motors and encoders|Building-a-Real-Robot#power-the-motors-and-encoders]].

Add 220–470 µF capacitors on the power lines close to the motor drivers
([[Building a Real Robot|Building-a-Real-Robot#step-7-assemble-the-chassis-and-measure-it]]).

## Tell the cockpit about the pack

On the **Sensors** tab (tab 4), Battery section:

| Field | 3S lithium-ion |
|---|---|
| Max Full Voltage (100% V) | 12.6 V |
| Nominal Voltage (V) | 11.1 V |
| Min Cutoff Voltage (0% V) | 9.0–9.3 V (your BMS's cutoff) |
| Rated Battery Capacity (Ah) | the pack's Ah (5.0 for a 50E pack) |

Then wire the battery sense, a resistor divider or an INA219, and check the reading against a
multimeter: [[Building a Real Robot, step 6|Building-a-Real-Robot#step-6-battery-sense]]. The
percentage and charge the board publishes on `/battery`, and the simulated pack's sag in
simulation mode, follow these values.

---

[[Building a Real Robot|Building-a-Real-Robot]] · [[ADC Calibration (ESP32)|ADC-Calibration-ESP32]] · Next: [[Reference Designs|Reference-Designs]]
