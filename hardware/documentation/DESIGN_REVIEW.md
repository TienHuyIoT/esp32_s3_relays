# Design notes: ESP32-S3 Relay Controller, Rev A

These notes explain the main choices and known limits behind the [schematic](../schematic/esp32_s3_relay_controller_RevA.pdf). The PCB layout source is not published, so layout details are left out.

**All figures are calculated, simulated or taken from datasheets. Nothing has been measured on hardware.** Thermal figures assume 50 degC inside the enclosure unless stated otherwise.

## Buck converter, 12 V to 5 V

TPS54331, input 10.8 to 13.2 V, 570 kHz.

| Quantity | Value |
|---|---|
| Output voltage | 5.01 V nominal. R5, R6 and R31 must be 1 % parts |
| Ripple current with L1 = 10 uH | 0.68 A peak to peak |
| Peak current at 2.5 A load | 2.84 A, against a minimum switch limit of 3.5 A |
| Undervoltage lockout | Starts at 8.3 V, stops at 7.3 V |
| Soft start | 4 ms |
| Loop, averaged model | About 19 kHz crossover, 78 deg phase margin |

- The chip can supply 3 A, but this SOIC-8 version has no thermal pad. The calculated junction temperature is 110 degC at 2.5 A and 133 degC at 3 A, so the design limit is 2.5 A.
- L1 is 10 uH because 6.8 uH would bring the peak current at 3 A to the minimum switch limit.
- R4 (0 ohm) is the place to inject a signal and measure the real loop.

## Input protection

- Order: J1, fuse F1, series diode D2, TVS D1. D2 blocks a reversed adapter without blowing F1.
- D1 (SMBJ13A) stands off 13 V and clamps at 21.5 V maximum at 27.9 A (10/1000 us). U1 is rated for 28 V operation. Use a 12 V +/-5 % adapter; a steady voltage above about 14.3 V overheats D1.
- **F1 has only a 250 VAC rating.** Its ability to interrupt DC is not verified. A 3 A adapter may not blow a 2 A time-lag fuse on a downstream short, so use an adapter with its own short-circuit protection.
- J1 (XKB DC-005-5A-2.0) is listed at 5 A. The calculated input current at rated load is 0.99 A. If another jack is fitted, check its rating: similar ones are listed at only 1 A.

## 5 V budget

- J2, J4, J5, J8 and J10 may draw 1.4 A together. With 0.35 A for the 3.3 V supply, the 5 V load is 1.75 A.
- F2 (MF-MSMF200-2) has been discontinued by Bourns and needs a replacement. It protects the external 5 V output, but a short there can still reset the ESP32 before F2 trips.

## 3.3 V supplies

| Regulator | Load | Limit |
|---|---|---|
| U2 AMS1117-3.3 | ESP32-S3, supply pins of J4 and J5 (50 mA together) | 0.35 A average, and only with enough copper on its tab |
| U8 RT9013-33 | microSD, RS485 | About 0.15 A average. Estimated 114 degC junction at that load, against 125 degC maximum |

C11 is a tantalum capacitor because the AMS1117 datasheet uses 22 uF solid tantalum for stability. The fitted part is 100 uF 6.3 V with an ESR of 1.7 ohm. Do not replace it with a ceramic capacitor without checking.

## 5 V from USB-C

- Without the 12 V adapter, R54 pulls the gates of Q6 and Q7 low and USB-C feeds the 5 V rail. With the adapter, R53 and R54 lift the gates to 7.2 V and both transistors turn off.
- Two transistors are used back to back. With one, its body diode would charge the 5 V rail at once and could trip the USB port.
- Simulated with a generic MOSFET model: the 5 V rail is up after 8 to 16 ms, with a peak USB current of 0.42 to 0.48 A.

## Relay drivers

- IO4, IO5 and IO6 are not strapping pins, and each gate has a pull-down, so the relays stay off during reset and boot.
- **Pick-up voltage is marginal when hot.** K3 needs at most 9.0 V at 23 degC, but about 11.0 V with an 80 degC coil. An adapter at 11.4 V leaves about 10.8 V at the coil.
- The flyback diodes slow the release of the relays, which increases contact arcing with heavy motor loads.

## Mains side

| Channel | Limit | External fuse or breaker |
|---|---|---|
| K1, K2 (TB1, TB2) | 5 A 250 VAC, resistive | 5 A |
| K3 on NO (TB3) | 15 A, design value | 16 A |
| K3 on NC (TB3) | 10 A | 10 A |

- **Insulation inside the relays is basic, not reinforced:** 4000 VAC for K1 and K2, 2000 VAC for K3. USB, RS485, Ethernet, the keypad and the card slot can all be touched, so nobody may touch them while mains is connected.
- For reinforced insulation, all three relays must be replaced. Candidates are ALQ6F12 for K1 and K2, and TE T9GV5L14-12 for K3. They have not been designed in.
- The board uses 8 mm as its design target between mains and low-voltage copper. The live sixth pin of K3 is the exception: 5 mm to other low-voltage copper and 3.6 mm to the coil pads, with milled slots.
- **F7 cannot be relied on for a mains short circuit.** Fuses of this size break about 50 A at 250 VAC, and a mains short can be much higher. The external breaker is mandatory. A 20 A fuse also gives no protection against a 15 to 20 A overload.
- RV1, RV2 and RV3 limit the voltage spike when an inductive load switches off. They do not limit the switch-on current. A varistor can fail short, which turns the load on.
- Lamps, power adapters and PC supplies draw a short, very high current at switch-on. It can weld relay contacts, and the load then cannot be switched off.
- Measure K3, F7 and TB3 at 15 A for one hour in the closed enclosure before relying on that rating.

## RS485

- Protection from the connector inwards: gas tubes G1 and G2, PPTC F4 and F5, TVS D14 to D16, common-mode choke L2, series resistors R21 and R22, TVS D13.
- D14 to D16 are 12 V types because the bus is not isolated and RS485 allows -7 V to +12 V common mode.
- Wire J6 PE to protective earth or the cable shield. The bus ground is J2 GND.
- R24 and R25 bias the bus. Fit them on only one board per bus.
- 220 VAC on A or B is not covered. Use an isolated transceiver if other nodes run from a different mains supply.

## USB, microSD, Ethernet and I2C

- The ESP32-S3 has one USB port, limited to 12 Mbit/s. SW8 routes it to USB-C or USB-A.
- Start the microSD card at 20 MHz and raise the clock only after testing.
- The W5500 module connects by a 2x5 ribbon cable of 10 cm or less. A reversed plug puts 5 V on SCLK. Other W5500 modules may use another pin order.
- With J5 at 5 V, use 100 kHz I2C. Use 400 kHz only with short cables.

## Buzzer

BZ1 is passive and needs a 2.7 kHz square wave. If IO16 stays HIGH with BZ1 fitted, R57 dissipates 0.37 W, above its 0.25 W rating.

## Check before building

- Confirm the pinout and dimensions of J1, F1, F2, J2, J6, J8, L1, TB3, K3 and BZ1 on the delivered parts.
- Confirm the key order of the keypad with a multimeter. The common pin must be pin 1 of J7.
- Test on hardware: buck loop, ripple and short circuit, regulator temperatures, relay pick-up when hot, RS485, USB host, microSD and Ethernet.

No surge, EMC or electrical safety compliance is claimed.
