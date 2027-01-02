# ARCI (Amateur Radio Control Interface) PCB

This is the 1.1 revision of the ARCI PCB. It's also my first ever attempt at creating a board with a surface mount ESP32. 
I opted fo the ESP32-S3-WROOM-1U. This allowed me to not have to worry too much about having to deal with the cutout for the strip antenna. 
Since this board was to be mounted in an enclosure anyways, I wanted to be able to hook up an external antenna.

First revision (November 2025) had some mistakes. Four pairs of lines were swapped, all corrected in 1.1:

- USB D+ and D- between the ESD chip (U4) and the UART chip (U5)
- SDA and SCL at the keypad controller U8
- RX and TX between the UART chip (U5) and the ESP32
- Reset (`CHIP_PU`) and boot (`GPIO0`) at R5 and R6, next to the auto-reset transistors

Try to avoid using global labels everywhere in KiCad, it will fool you and the DRC. :P

The PCB is a 4 layer board that is designed to piggy back on the Sunton ESP32-8048S050C 5" display.

The firmware is called ARCI, which emulates a Kenwood TS‑590SG. It's purpose is to serve as a CAT command router, interface and middleman between the radio (or RemoteRig) and a PC or control interface. 
In my specific case it's used as an interface between a RemoteRig RRC-1258 and my computer where the PCB is hooked up to buttons and encoders for VFO control, AF/RF gain, band selection etc.

![ARCI](docs/ARCI-board-render.jpg)

## KiCad projects

- `ARCI/ARCI-SMT.kicad_pro` - main SMT board project.
- `ARCI/ARCI-Breakout.kicad_pro` - breakout variant (this can be mostly ignored, I stopped working on this and made the SMT variant which was produced)
- Custom symbols/footprints live in `ARCI/ARCI-eagle-import.kicad_sym` and `ARCI/Library.pretty/`.
- `rev4/` - the new boards around the main board: keys, encoders, microphone, rear connectors. None has been built or tested yet. See [rev4/README.md](rev4/README.md), and [rev4/ORDER.md](rev4/ORDER.md) for the files to order from.

## Hardware

- MCU: ESP32-S3 module
- USB: 2x USB-C with ESD protection; native USB D+/D- routed to the ESP32-S3 for CDC
- USB to UART is a CP2102N

ARCI and it's enclosure is effectively a "radio without the RF", meaning we need quite a bit of IO:

I2C stuff:

- TCA9548A is used for i2c muxing
- 2x TCA8418 keypad controller's (these are really handy IMO, simplifies the design a lot)
- Separate PCF8575 16‑bit I/O expander (primarily used as to hook up encoders)

Power: 

- 3.3 V LDO (TLV1117LV33, input 6 V at most; AMS1117-3.3 on the first boards) present on the ESP32-S3 module sheet.
- PCB stackup: 4-layer FR-4, 1.56 mm thickness.
- Board outline: ARCI-SMT is ~137.0 mm x 84.0 mm; ARCI-Breakout is ~136.7 mm x 84.0 mm; meant to piggy back a Sunton ESP32-8048S050C 5" display.

## Board renders

### ARCI-SMT

The pictures show revision 1.1, exported on 25 January 2026. It has the fixes for the mistakes in the first revision from November 2025. Changes made after January 2026 are not in the pictures.

![ARCI-SMT top](docs/arci-smt-top.svg)
![ARCI-SMT bottom](docs/arci-smt-bottom.svg)

## 3D models (ARCI-SMT)

- STEP: `docs/arci-smt.step`
- GLB: `docs/arci-smt.glb`

Both were exported from the present board on 29 Dec 2026. Five parts show only their pads, because their models came from part makers: U2 (ESP32-S3 module), U7 and U8 (TCA8418), J1 and J2 (USB-C).

## Connectors & I/O highlights

- UART headers labeled for radio and display: `UART1 (Radio)` and `UART2 (Display)`.
- Encoder connectors for VFO, multi-encoder, and generic encoder inputs.
- Switch matrix connectors for left/right key matrices and an F‑button matrix.
- I/O interrupt connector plus spare I/O headers for the PCF8575 and TCA8418.

## Connector pinout (from `ARCI/ARCI-SMT.kicad_pcb`)

Pin 1 has the pad with corners, the other pads are round or oval. **Until 29 December 2026 the tables for J4 to J9, J12, J14 and J15 had a wrong pin order.** The boards themselves did not change there. Check any cable that you made from the old tables.

[ARCI-SMT layout (ECAD Forge)](https://ecadforge.app/?url=https%3A%2F%2Fgithub.com%2Fstianeklund%2FARCI-PCB%2Fblob%2Fmaster%2FARCI%2FARCI-SMT.kicad_pcb&view=pcb)

### J3 - VFO Encoder

From the ARCI-SMT layout. Text on the board upright, USB-C sockets on the left: pin 4 is next to the printed `J3`, pin 1 is at the J16 end. Wire colours are those of the Nidec RMS20-250-201-1. No protection on the board: check the plug before you connect it.

| Pin | Signal | ESP32-S3 | Encoder wire |
| --- | --- | --- | --- |
| 1 | +3.3V | - | red |
| 2 | VFO Enc A | GPIO2 | white |
| 3 | VFO Enc B | GPIO1 | brown |
| 4 | GND | - | black |

### J4 - Encoder Connector

| Pin | Net |
| --- | --- |
| 1 | ENC 1 A1 |
| 2 | ENC 1 A2 |
| 3 | ENC 1 B1 |
| 4 | ENC 1 B2 |
| 5 | ENC 1 D1 |
| 6 | ENC 2 D1 |
| 7 | ENC 2 B2 |
| 8 | ENC 2 B1 |
| 9 | ENC 2 A2 |
| 10 | ENC 2 A1 |

### J5 - Multi Encoder Connector

| Pin | Net |
| --- | --- |
| 1 | GND |
| 2 | Multi-Knob SW |
| 3 | Multi-Knob CLK |
| 4 | not connected |
| 5 | Multi-Knob DT |
| 6 | +3.3V |

### J6 - Right Switch Matrix Connector

| Pin | Net |
| --- | --- |
| 1 | GND |
| 2 | +3.3V |
| 3 | R4_Right |
| 4 | not connected |
| 5 | R3_Right |
| 6 | C3_Right |
| 7 | R2_Right |
| 8 | C2_Right |
| 9 | R1_Right |
| 10 | C1_Right |

### J7 - Left Switch Matrix Connector

| Pin | Net |
| --- | --- |
| 1 | GND |
| 2 | R5_Left |
| 3 | R4_Left |
| 4 | not connected |
| 5 | R3_Left |
| 6 | +3.3V |
| 7 | R2_Left |
| 8 | C2_Left |
| 9 | R1_Left |
| 10 | C1_Left |

### J8 - I/O Interrupts Connector

| Pin | Net |
| --- | --- |
| 1 | GND |
| 2 | PCF8575 INT |
| 3 | TCA2_INT |
| 4 | not connected |
| 5 | TCA1_INT |
| 6 | +3.3V |

### J9 - F Button Switch Matrix Connector

| Pin | Net |
| --- | --- |
| 1 | GND |
| 2 | R3_F3 |
| 3 | R2_F |
| 4 | R1_F |
| 5 | C1_F |
| 6 | not connected |
| 7 | C2_F |
| 8 | +3.3V |

### J10 - Conn_01x06

| Pin | Net |
| --- | --- |
| 1 | GND |
| 2 | GPIO40 |
| 3 | GPIO39 |
| 4 | not connected |
| 5 | not connected |
| 6 | not connected |

From the ARCI-SMT layout. Pins 4 to 6 went to GPIO35 to GPIO37 on the first boards. The ESP32-S3 module N16R8 uses those three pins for its own memory, so they are no longer connected.

### J11 - UART1 (Radio)

From the ARCI-SMT layout. Text on the board upright, USB-C sockets on the left: pin 3 is next to the printed `J11`. **5 V TTL** signals for the TTL port of the radio, through the buffers U11 and U12. Never connect RS-232 to them. The first boards have no buffers: there the signals are 3.3 V and go straight to the ESP32-S3.

| Pin | Signal | ESP32-S3 |
| --- | --- | --- |
| 1 | GND | - |
| 2 | UART1 TX (output) | GPIO17 |
| 3 | UART1 RX (input) | GPIO18 |

### J12 - Conn_01x05

| Pin | Net |
| --- | --- |
| 1 | GND |
| 2 | GPIO7 |
| 3 | GPIO6 |
| 4 | GPIO5 |
| 5 | GPIO4 |

### J13 - UART2 (Display)

From the ARCI-SMT layout. Text on the board upright, USB-C sockets on the left: pin 1 is next to the printed `J13`. 3.3 V signals, never connect RS-232 to them.

| Pin | Signal | ESP32-S3 |
| --- | --- | --- |
| 1 | GND | - |
| 2 | UART2 RX (input) | GPIO11 |
| 3 | UART2 TX (output) | GPIO12 |

### J14 - Conn_01x06

| Pin | Net |
| --- | --- |
| 1 | GND |
| 2 | GPIO8 |
| 3 | GPIO10 |
| 4 | GPIO9 |
| 5 | GPIO46 |
| 6 | GPIO3 |

### J15 - Conn_01x04

| Pin | Net |
| --- | --- |
| 1 | GND |
| 2 | GPIO47 |
| 3 | GPIO48 |
| 4 | GPIO45 |

## Notes

- The pinout tables use the net names of the board. The board calls GPIO40 `GPI40`, and +3.3V `ESP_3.3VIN`.

## License

Copyright 2026 Stian Eklund

This source describes Open Hardware and is licensed under the CERN-OHL-S v2.

You may redistribute and modify this source and make products using it under the terms of the CERN-OHL-S v2 (https://ohwr.org/cern_ohl_s_v2.txt).

This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-S v2 for applicable conditions.

Source location: https://github.com/stianeklund/ARCI-PCB

As per CERN-OHL-S v2 section 4, should You produce hardware based on this source, You must where practicable maintain the Source Location visible on the external case of the Gizmo or other product you make.

SPDX-License-Identifier: CERN-OHL-S-2.0

### Symbols, footprints and 3D models from others

These files and parts come from others and keep their own licences.

- [KiCad libraries](https://www.kicad.org/libraries/license/): most parts, including the footprints copied into the project libraries under `rev4/` and the 3D models of resistors, capacitors and box headers there. CC BY-SA 4.0 with the KiCad exception.
- [SnapEDA / SnapMagic](https://support.snapmagic.com/en/articles/2957814-what-is-the-license-for-symbols-and-footprints): the key switches TL3301 and TL1105, the TCA8418RTWR and the USB-C socket TYPE-C-31-M-12. CC BY-SA 4.0 with the Design Exception 1.0.
- The ESP32-S3 module: [Espressif KiCad library](https://github.com/espressif/kicad-libraries).
- Adafruit: the symbols and breakout footprints of the older ARCI-Breakout board, and `ARCI/ARCI-eagle-import.kicad_sym`, which appears to be converted from Adafruit EAGLE files (no schematic uses it now). Adafruit publishes its breakout board designs under Creative Commons Attribution-ShareAlike (designed by Limor Fried/Ladyada for Adafruit Industries).
