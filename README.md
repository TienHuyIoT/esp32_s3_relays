# ESP32-S3 Relay Controller

**English** | [Tiếng Việt](README.vi.md)

A 3-channel 220 VAC relay board built around the ESP32-S3, with RS485, USB host, microSD, a header for a W5500 Ethernet module, a keypad input and an I2C port. It runs from a 12 V adapter and measures 93 x 87 mm.

**[Schematic, PDF, 11 pages](hardware/schematic/esp32_s3_relay_controller_RevA.pdf)** | [System diagram](#system-diagram) | [Pinout](#pinout) | [Enclosure](#enclosure) | [PCB layout](#pcb) | [Schematic sheets](#schematic) | [GPIO map](#gpio-map) | [Connectors](#connectors) | [Firmware](#firmware) | [Design notes](hardware/documentation/DESIGN_REVIEW.md) | [PCB project prompt set (Vietnamese)](docs/BO_PROMPT_DU_AN_PCB.md) | [License](#license-and-availability) | [Support](#support)

<p align="center">
  <a href="https://youtu.be/NFObThD74Vk"><img src="hardware/360_video/ESP32_S3_Relay_360_preview.webp" alt="360 degree view of the ESP32-S3 relay controller board" width="800"/></a>
</p>

<p align="center">
  <a href="https://youtu.be/NFObThD74Vk"><img src="https://img.shields.io/badge/YouTube-Watch%20the%20video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch the introduction video on YouTube"/></a>
</p>

<p align="center">
  Introduction video on YouTube, in Vietnamese | <a href="hardware/360_video/ESP32_S3_Relay_360.mp4">360 degree view only (MP4, 10 s)</a>
</p>

> [!IMPORTANT]
> **Public:** the schematic and images of the PCB layout. **Not published, for commercial reasons:** the PCB layout source (KiCad board file) and the Gerber and other production files. See [License and availability](#license-and-availability).

> [!WARNING]
> **Electrical safety:** this board switches 220 VAC. Please read the [Mains safety](#mains-safety) notes before wiring or testing it. Rev A is a preliminary design and has not been built or tested yet.

## System diagram

What is on the board, how it is powered, and which GPIO drives each function.

[![System diagram with power rails, functions and GPIO numbers](docs/system_diagram.png)](docs/system_diagram.png)

## Pinout

Every connector with its pins and ESP32-S3 GPIO. Click the image to enlarge it. The same data is available as text in the [GPIO map](#gpio-map) and [connector table](#connectors).

[![Pinout of all connectors, seen from the top](docs/pcb_pinout.png)](docs/pcb_pinout.png)

## Features

| Block | Details |
|---|---|
| MCU | ESP32-S3-WROOM-1-N16R8: 16 MB flash, 8 MB PSRAM, Wi-Fi and Bluetooth LE |
| Relays K1, K2 | Panasonic ALQ312, normally open contact, 5 A 250 VAC resistive max |
| Relay K3 | Songle SLA-12VDC-SL-C, design limit 15 A on NO or 10 A on NC, selected by the position of fuse F7 |
| Power input | 12 VDC, 5.5 x 2.1 mm jack, centre positive, with fuse, reverse polarity diode and TVS |
| 5 V supply | TPS54331 buck converter, 2.5 A design limit |
| 3.3 V supplies | AMS1117-3.3 for the ESP32-S3, RT9013-33 for microSD and RS485 |
| USB-C | Programming and USB device. Also powers the logic when the 12 V adapter is absent |
| USB-A | USB host, full speed (12 Mbit/s) |
| RS485 | SP3485, half duplex, not isolated. Gas tubes, PPTC, TVS, common-mode choke, switchable 120 ohm termination |
| microSD | SDMMC 4-bit, ESD protected |
| Ethernet | 2x5 header for an external W5500 module (SPI) |
| I2C | 4-pin header, 3.3 V or 5 V, level shifted |
| User interface | 4 keys, keypad header, status LED, one LED per relay, buzzer |
| PCB | 4 layers, 1.6 mm, 93 x 87 mm, laid out for the SZOMK AK-P-01 enclosure |

## Enclosure

The board is laid out for the SZOMK AK-P-01 box, 115 x 90 x 40 mm. Low-voltage connectors are on one side, USB-C and the 220 VAC relay outputs on the other, with a label above each row.

| Low-voltage side | Relay output side |
|---|---|
| ![Closed box, low-voltage side](docs/box_lv_side.png) | ![Closed box, relay output side](docs/box_mains_side.png) |
| ![Label and connectors on the low-voltage side](docs/box_front.png) | ![Label and connectors on the relay output side](docs/box_back.png) |

| Closed, top view | Open, top view | Open, low-voltage side |
|---|---|---|
| ![Closed box from above](docs/box_top.png) | ![Open box from above](docs/open_top.png) | ![Open box from the low-voltage side](docs/open_lv_side.png) |

The fit was checked against a 3D model made from the manufacturer's drawing, not against a real box. Both inner walls of the lid must be trimmed by 1.5 mm.

## PCB

[![Exploded view of the 4-layer PCB stackup with vias](docs/ESP32_S3_Relay_V2_cover_en.png)](docs/ESP32_S3_Relay_V2_cover_en.png)

Exploded view of the 4-layer stackup, with the vias between the layers. Below are the two outer copper layers. Click an image to enlarge it. The layout source is [not published](#license-and-availability).

| Top layer | Bottom layer, seen from below |
|---|---|
| [![PCB layout, top layer](hardware/pcb-layout/pcb_layout_top.png)](hardware/pcb-layout/pcb_layout_top.png) | [![PCB layout, bottom layer](hardware/pcb-layout/pcb_layout_bot.png)](hardware/pcb-layout/pcb_layout_bot.png) |

The 220 VAC zone is separated from the low-voltage side by 8 mm on all four layers. K3 is the exception: see [Mains safety](#mains-safety).

| Top view | Low-voltage side | 220 VAC side |
|---|---|---|
| ![PCB top side](docs/pcb_top.png) | ![3D view from the low-voltage side](docs/pcb_render_high.png) | ![3D view from the 220 VAC terminals](docs/pcb_3d_mains.png) |

RV1 and RV2, the two small blue discs behind TB1 and TB2, appear in the renders but are optional and not fitted by default.

## Schematic

The [PDF](hardware/schematic/esp32_s3_relay_controller_RevA.pdf) is the complete schematic, with design notes on each sheet. The main choices and known limits are explained in the [design notes](hardware/documentation/DESIGN_REVIEW.md). Click a sheet below to enlarge it.

![System overview sheet](docs/sheet_system.png)

| PDF page | Sheet | Image |
|---|---|---|
| 1 | System overview | [View](docs/sheet_system.png) |
| 2 | 01 Power input and protection | PDF only |
| 3 | 02 Buck converter, 12 V to 5 V | [View](docs/sheet_buck.png) |
| 4 | 03 Regulators, 5 V to 3.3 V | PDF only |
| 5 | 04 ESP32-S3 core | [View](docs/sheet_esp32_core.png) |
| 6 | 05 Relay coil drivers | [View](docs/sheet_relay_drivers.png) |
| 7 | 06 Relay contacts, 220 VAC | [View](docs/sheet_relay_contacts.png) |
| 8 | 07 Connectors and USB | [View](docs/sheet_connectors.png) |
| 9 | 08 RS485 | [View](docs/sheet_rs485.png) |
| 10 | 09 Keys, keypad and I2C | [View](docs/sheet_keys_i2c.png) |
| 11 | 10 microSD and Ethernet | [View](docs/sheet_sd_ethernet.png) |

<details>
<summary><b>Show the main sheets here</b></summary>

### ESP32-S3 core
![ESP32-S3 core sheet](docs/sheet_esp32_core.png)

### Buck converter
![Buck converter sheet](docs/sheet_buck.png)

### Relay coil drivers
![Relay coil drivers sheet](docs/sheet_relay_drivers.png)

### Relay contacts
![Relay contacts sheet](docs/sheet_relay_contacts.png)

### Connectors and USB
![Connectors and USB sheet](docs/sheet_connectors.png)

### RS485
![RS485 sheet](docs/sheet_rs485.png)

### Keys, keypad and I2C
![Keys, keypad and I2C sheet](docs/sheet_keys_i2c.png)

### microSD and Ethernet
![microSD and Ethernet sheet](docs/sheet_sd_ethernet.png)

</details>

## GPIO map

| Function | GPIO | Notes |
|---|---|---|
| Relay K1, K2, K3 | IO4, IO5, IO6 | HIGH = on. Pulled down, so the relays stay off during reset |
| KEY1, KEY2, KEY3 | IO13, IO14, IO15 | LOW when pressed |
| KEY4 / BOOT | IO0 | LOW when pressed |
| Status LED | IO21 | HIGH = on |
| Buzzer | IO16 | 2.7 kHz PWM, 50 % duty. Do not leave it HIGH with BZ1 fitted |
| I2C SDA, SCL | IO8, IO9 | |
| RS485 TXD, RXD, DE | IO10, IO11, IO12 | DE HIGH = send |
| microSD CLK, CMD | IO40, IO41 | |
| microSD D0, D1, D2, D3 | IO39, IO38, IO2, IO42 | |
| W5500 SCLK, MOSI, MISO, CS | IO17, IO18, IO47, IO48 | |
| W5500 INT, RST | IO7, IO1 | |
| USB D-, D+ | IO19, IO20 | Routed to USB-C or USB-A by SW8 |
| UART0 TXD, RXD | IO43, IO44 | Header J4 |
| Spare | IO3, IO45, IO46 | Header J12. Strapping pins: do not drive or pull them during reset |

IO35, IO36 and IO37 are used by the PSRAM inside the module and are not connected.

## Connectors

| Ref | Purpose | Pins, starting at pin 1 |
|---|---|---|
| J1 | 12 VDC input | Centre positive |
| J2 | 5 V output | 5V, GND |
| J3 | USB-C | Programming, USB device, logic supply |
| J4 | UART0 service header | VCC, GND, RST, TX, RX, BOOT. TX is the ESP32 output |
| J5 | I2C | GND, VCC, SCL, SDA |
| J6 | RS485 | A, B, PE. Use J2 GND as the bus ground |
| J7 | Keypad | GND, KEY1, KEY2, KEY3, KEY4 |
| J8 | USB-A host | 5V, D-, D+, GND |
| J9 | microSD socket | D2, D3, CMD, VDD, CLK, GND, D0, D1 |
| J10 | W5500 module, 2x5 | GND (via JP11), SCLK, INT, CS, RST, MOSI, GND, MISO, 5V, 3V3 (via JP10) |
| J11 | External buzzer | +, -. Fit either BZ1 or J11, not both |
| J12 | Spare I/O | GND, IO3, IO45, IO46 |
| TB1, TB2 | Relays K1, K2 | COM, NO |
| TB3 | Relay K3 | COM, OUT |

J2, J4, J5, J8 and J10 may draw 1.4 A from 5 V in total. With JP4 and JP5 set to 3V3, J4 and J5 may draw 50 mA together. The signals on J4 and J12 are 3.3 V only.

### Switches and solder jumpers

| Ref | Setting |
|---|---|
| SW8 | 1+2 ON = USB-C (default). 3+4 ON = USB-A host. Never all four. Change it with the power off |
| SW7 | ON = 120 ohm RS485 termination. Use it only at a cable end |
| JP4, JP5 | Supply of J4 and J5: bridge 3V3 (default) **or** 5V. Bridging both destroys the ESP32 |
| JP8 | RS485 PE to GND. Open by default. Bridge it only when no earth is available |
| JP9 | USB-C host test. Leave it open. Never connect a PC or charger to J3 while it is closed |
| JP10 | 3.3 V on J10 pin 10. Open by default. Bridge it only for a module without a 5 V input |
| JP11 | GND on J10 pin 1. Open by default. Bridge it when pin 1 of the module is GND |

## Programming

Disconnect mains first: the USB-C port is next to the 220 VAC terminals.

1. Set SW8 to 1+2 ON, 3+4 OFF.
2. Connect USB-C to the computer. The 12 V adapter is not needed for flashing.
3. If the board does not enter download mode by itself, hold **KEY4 / BOOT**, press and release **RESET**, then release KEY4.

In USB-A host mode, program through UART0 on J4 instead.

The relays need the 12 V adapter; they do not work on USB power alone. Do not load J2, J5, J8 or J10 from a computer port.

### Power from USB-C

Q6 and Q7 connect USB-C to the 5 V rail when no 12 V adapter is present, and disconnect it when the adapter is plugged in. Plugging or unplugging the adapter may reset the ESP32.

| Circuit | Simulation (ngspice, generic MOSFET model) |
|---|---|
| ![USB-C power switch with Q6 and Q7](docs/sheet_q6_q7_usb_power.png) | ![Simulated voltages and USB current](docs/usb_power_simulation.png) |

## Firmware

Test firmware for the board is planned and will be published in [firmware/test-firmware](firmware/test-firmware/README.md). It is not available yet.

## Mains safety

- Only qualified people should wire or test the 220 VAC side. Disconnect mains before touching the board.
- **All three relays provide basic insulation only.** Do not touch the connectors, cables, card or keypad while mains is connected.
- **Mounting holes H2, H3 and H4 are connected to the low-voltage GND, which is not earthed.** After a relay fault, metal screws could become live. Use nylon screws, cover the screw heads, or earth GND.
- The screws of TB3 are exposed and live, also with the box closed. Cover them in use.
- The sixth pin of K3, between the coil pins, is **live**. Do not solder it; cut it flush. The distance there is smaller than 8 mm: 5 mm to other low-voltage copper and 3.6 mm to the coil pads.
- Fit an external fuse or breaker for every channel: 5 A for TB1 and TB2; for TB3, 16 A with NO or 10 A with NC. F7 does not replace it.
- F7: fit **one** fuse only, 20 A 250 V in the NO position (default) or 10 A 250 V in the NC position. With NC selected, the load is **on** whenever the board has no power.
- RV3 across the K3 output can fail short. The load then switches on and F7 is bypassed.
- The 15 A limit of K3 is a design value. It has not been confirmed by a temperature test.
- Lamps and power adapters draw a high inrush current that can weld relay contacts.

No surge, EMC or electrical safety compliance is claimed.

## Status

| Check | Result |
|---|---|
| Electrical rules check (KiCad 10.0.7) | 0 errors, 0 warnings |
| Design rules check | 0 errors, 0 warnings, 0 unconnected |
| Hardware test | Not done |
| Released for fabrication | No |

The text and markings on parts in the 3D renders are for appearance and should not be used to identify components.

<a id="support"></a>

## ❤️ Support TienHuyIoT

If you find my open-source projects useful, consider supporting my work.

Your support helps me maintain existing projects, develop new features, and contribute more to the ESP32 and Open Source community.

<p align="center">
  <a href="https://me.momo.vn/JRtJCqUxsQtXTMiw">
    <img src="https://img.shields.io/badge/Donate-MoMo-A50065?style=for-the-badge&logo=momo&logoColor=white" alt="Donate via MoMo"/>
  </a>
</p>

<p align="center">
  <a href="https://me.momo.vn/JRtJCqUxsQtXTMiw"><img src="docs/momo_qr.png" alt="MoMo QR code" width="200"/></a>
</p>

<p align="center">
  Thank you for supporting TienHuyIoT! ❤️
</p>

## License and availability

| Item | Available here | License |
|---|---|---|
| Firmware (`firmware/`) | Planned | [MIT](firmware/LICENSE) |
| Schematic, sheet images, design notes and documentation | Yes | [CERN-OHL-P-2.0](hardware/LICENSE) |
| PCB layout images: top, bottom and stackup view | Yes, for viewing only | All rights reserved |
| 360 degree video, PCB and enclosure renders, pinout image, MoMo QR code | Yes | All rights reserved |
| PCB layout source | Not published | - |
| Gerber / production files | Not published | - |

The [LICENSE](LICENSE) file lists exactly what each license covers.

Copyright (c) 2026 TienHuyIoT.
