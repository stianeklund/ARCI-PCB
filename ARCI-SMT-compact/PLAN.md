# ARCI-SMT compact: plan

2 Jan 2027, corrected the same day after a separate check of the plan and a layout review of the old board. Draft, not built, not for order. The existing board in `../ARCI` stays as it is. This folder gets its own copy.

## Goal

Make the main board as small as is sensible. It no longer has to match the Sunton display (137 x 84 mm). Keep 2.54 mm connectors of the same types as today, and keep some IO for later use. All Rev 4 cables and the present firmware must work without changes.

## What takes the space today

Measured in `ARCI/ARCI-SMT.kicad_pcb` (part areas are courtyards).

| Group | Area, mm2 |
|---|---|
| Board | 11508 |
| Connectors that Rev 4 uses (J1 to J7, J9, J11, J13) plus J8 | 1503 |
| Spare connectors J10, J12, J14 to J17 | 625 |
| ESP32-S3 module | 401 |
| All other parts | 639 |
| Mounting holes | 116 |

- The parts cover 29 % of the board. The outline came from the display, not from the circuit.
- J8 (interrupts) has no cable in Rev 4, but its three slow lines are 84 to 102 mm long because of it.
- 12 resistor places only select I2C addresses. 6 are never fitted, the other 6 are 0 ohm to GND.
- +5 V has 123 mm of track.
- Shortest possible signal connections: 2492 mm with 140 crossings. Without the spare connectors and address resistors: 1795 mm with 67 crossings (`routestat.py`, calculated).
- Ground vias of C18 and C19 (CP2102N) are 3.7 mm away. C3 is 3.15 mm from the regulator input.

## Target

**80 x 58 mm, 4 layers, all parts on top.** 4640 mm2, 60 % less. This is the size after placement. The courtyards fill 62 %.

Layers: L1 signals, L2 GND, L3 3.3 V, L4 signals and GND. Same as today.

## Circuit changes

1. Remove J8, J10, J12, J14, J15, J16, J17, TP4, TP5. The interrupt lines keep their pull-ups and go only to the ESP32-S3.
2. Remove R21 to R23, R25 to R27, R35 to R40. Connect A0 to A2 of U6 (TCA9548A, 0x70) and U9 (PCF8575, 0x20) straight to GND. Same addresses as today.
3. New J18, expansion: 2x7 box header, 2.54 mm, LCSC C429963 (the type of the old J16). A 10-way or 6-way ribbon may still go into the middle of a 14-way header. So the supply sits at the ends: pin 1 is 3.3 V, pins 2, 13 and 14 are GND. A 10-way plug in the middle covers pins 3 to 12, so it touches only signals. All have series resistors except SD3 and SC3. Print "EXPANSION". It carries:
   - 3.3 V through its own current limiter, and three GND pins
   - a spare I2C channel of U6 (SD3, SC3) with 10k pull-ups. A fault there can still block the main bus: the firmware selects all 8 channels at start (`scanTCA9548Channels`), and U6 RESET has no GPIO. With nothing connected there is no risk. Before the channel is used, change the firmware scan or give U6 RESET a GPIO
   - six free GPIOs, chosen for the shortest tracks: 40, 39, 48, 47, 10, 9 on pins 5 to 10. GPIO39 and 40 are also JTAG pins. The strapping pins 3, 45 and 46 stay free. 220 ohm in series in each
   - U9 P05 and P06, the RIT lines of the old J17 pins 4 and 5, 220 ohm in series in each
4. Status light: GPIO8 through 330 ohm to J7 pin 4. Replaces the wire in `rev4/KeyL/MAIN_BOARD_WIRE.md`. The resistor (R59, C25104) sits at the ESP32-S3 end.
5. J3 (VFO), same 4-pin order as today, **but pin 1 is now 5 V, not 3.3 V**. The encoder (Nidec RMS20, datasheet pages 1 and 3) wants 5 V +-5 % and has 10k from A and B to its own supply.
   - U14, TPS2553DBVR (C55266), now on +5V, ILIM tied to IN: 50 / 75 / 100 mA (min / typ / max, datasheet). The encoder takes 15 mA at most. EN to IN, 1 uF at IN and at J3, FAULT open.
   - U16, SN74LVC2G17DBVR (C10429), Schmitt buffer on 3.3 V between A, B and the ESP32-S3. Its inputs take up to 5.5 V, also with the 3.3 V off. 100 nF at its supply (C34).
   - In each of A and B, from the plug inwards: ESD9B5.0ST5G (C111566, D7 and D8), 330 ohm in series (C25104, R49 and R50), 100k to GND (C25741, R65 and R66), so that an empty plug reads low. Calculated: high 4.08 V against 2.44 V needed at most, low 0.5 V against 0.8 V allowed.
   - Known limit: +5V comes after a diode and a fuse, 4.6 to 4.7 V expected. That is under the 4.75 V of the encoder datasheet. Measure pin 1 of J3 with the encoder running, and count pulses over some full turns, before this board is trusted.
6. J13 (display): 1k in series in RX and TX, and one ESD9B3.3ST5G per line at the connector. R18 (10k pull-up) stays on the ESP32-S3 side.
7. Expansion supply limiter: a second TPS2553 (U15) with 232k 1 % (R60, C27000), about 100 to 137 mA by the datasheet formula. 1 uF at IN and at J18.
8. Test pads, bare, 1.5 mm, name printed. Only signals with no other place to probe: TP6 +5V, TP7 U0TXD (TX0), TP8 U0RXD (RX0), TP9 SDA, TP10 SCL. TP3 (GND) stays and sits beside TX0 and RX0. No pad for 3.3 V (pins of J5, J6, J7, J9), reset (SW2) and boot (SW1). TP4 and TP5 do not come back.
9. Not added: 4-pin USB plugs. J1 and J2 stay USB-C.

Every other net, connector pin order and GPIO stays the same.

## Placement

| Edge | Parts |
|---|---|
| Left | J1 (UART, upper), J2 (OTG, lower), J13 below. USB centres 18.4 mm apart |
| Top | SW2 (RESET), SW1 (BOOT), J11, J3, J18 |
| Right | J9 (upper), J4 (lower) |
| Bottom | J7, J6, J5 |
| Corners | four M3 holes, 3.5 mm in, joined to GND |

Inside: USB protection, CP2102N and regulator behind J1 and J2. Module in the middle. U8 beside J9, U9 beside J4, U7 above J6 and J7, U6 between them and the module. TP3, TP7 and TP8 below the CP2102N, TP9 and TP10 below U6, TP6 beside C3. D4 (status light) and its level shifter near the 5 V source, unless a light pipe decides otherwise.

Two placements were compared with `routestat.py` (signals only, calculated):

| Placement | Shortest length | Crossings |
|---|---|---|
| A, 88 x 58 mm | 1611 mm | 174 |
| B, 80 x 58 mm | 1559 mm | 167 |
| B with test pads | 1595 mm | 180 |
| **B with the encoder buffer, parts moved for routing (used)** | 1583 mm | 160 |

More crossings than the old board, so more layer changes. Pictures: `pictures/`.

## Routing

By hand, no autorouter: each track was chosen, a script only drew the coordinates. L2 is whole ground and L3 is whole 3.3 V, with no tracks on either.

- Smallest distance 0.2 mm, except 0.15 mm inside the USB pairs. Signals 0.2 mm wide, 3.3 V 0.25 mm or more, +5V 0.3 to 0.635 mm. One short piece of Multi-Knob SW is 0.15 mm wide between two module pads. Vias 0.6 mm with a 0.3 mm hole, two with 0.5 mm.
- Clearance of L2 and L3 is 0.2 mm, not 0.5 mm as the old board had until 2 Jan 2027. With 0.5 mm the holes of neighbouring pins and vias join into slots: the longest was 17.9 mm here, and it was the same on the old board under J16. Now the longest is 4 mm.
- `ARCI-SMT-compact.kicad_dru` adds five rules to the normal DRC: no tracks on L2, none on L3, a smallest width for 5 V and for 3.3 V, and 0.3 mm from copper fill to unplated holes. Each has been seen to report a real or planted fault.

### Distance to the limits of JLCPCB

Limits from jlcpcb.com/capabilities/pcb-capabilities, read 2 Jan 2027, multilayer, 1 oz outside. Board values are measured in the file.

| What | Smallest here | Limit |
|---|---|---|
| Track width | 0.15 mm (one short piece), else 0.2 | 0.09 |
| Gap between copper | 0.15 mm (USB pairs), else 0.2 | 0.09 to 0.10 |
| Via hole to copper, inner layers | 0.30 mm | 0.2 |
| Pin hole to copper, inner layers | 0.35 mm (CP2102N), connectors more | 0.3 |
| Via hole / via size | 0.3 / 0.5 mm (two), else 0.3 / 0.6 | 0.15 / 0.25 |
| Via hole to via hole | 0.40 mm | 0.2 |
| Copper ring at USB shield slots | 0.20 mm | 0.15, 0.20 recommended |
| Plated slot width | 0.6 mm | the page says both 0.35 and 0.5 |
| Unplated hole to copper fill | 0.30 mm | 0.2 |
| USB locating hole to nearest pad | 0.30 mm | 0.2 |
| Text height / line | 1.0 / 0.15 mm | 1.0 / 0.15 |

On a limit, and kept: the nine 0.2 mm holes in the CP2102N centre pad (ring 0.15 mm). They lie inside one large pad, so there is much more copper around them than the ring.

The four wide pads of J1 and J2 are 0.1 mm shorter at the locating peg holes than in the library footprint, the same as on the main board since 2 Jan 2027. "Update footprints from library" would undo this. KiCad's own footprint for this socket has 0.40 mm there. The maker's drawing (HRO, 2020-12-08) recommends 0.50 mm from peg centre to pad, now 0.60 mm. Scaled from that drawing, the flat part of the legs lies 0.88 to 1.48 mm from the peg centre, so it is still fully on the pad.

## Checks the result must pass

- ERC, DRC with schematic parity: no new errors, 0 unconnected
- Netlist comparison with the old board: only the changes above
- Pin order of J1 to J7, J9, J11, J13 the same as today
- Each supply pin within 3 mm of its capacitor, and the capacitor within 1.5 mm of its ground via
- Signal name and pin 1 mark at J3, J11, J13 and J18

## Known consequence

The mounting holes move. The present case holds the board by the 130.1 x 77 mm hole pattern, on the back of the display. The compact board needs a new holder, and the ribbon lengths and folds in BUILD.md must be worked out again. So must the leads to J13 (only 100 mm, soldered at the display), J3, J11 and USB.

## State, 2 Jan 2027

- Schematic, placement and routing are done. Not built. Order files for JLCPCB are in `fab/`, made 2 Jan 2027: gerbers, BOM (129 parts), CPL and a picture with pin 1 marked. R16 is left out on purpose, as on the old board. Rotations use the same correction per package as the old board's file. Check them in the JLCPCB preview against the picture, first U14 to U16, which the old board does not have.
- DRC with schematic parity and the added rules: 0 errors, 0 unconnected, 0 parity errors. 83 library warnings, all from footprints that differ from or are missing in the installed library.
- ERC: 291 messages, the same four types as before routing.
- Pins of J1 to J7, J9, J11 and J13 compared with the old board: only J3 (5 V, resistors in A and B), J7 pin 4 (LED) and J13 (resistors) differ, as listed above.
- 1052 track pieces, 256 vias, 1941 mm of signal tracks where 1581 mm is the shortest possible. Nothing crosses a gap in L2.
- An agent that did not route the board reviewed it. Corrected after that: J18 label rows were the wrong way round, half of the ground vias under the module touched no top copper, ground areas with one via, C17 moved to its clamp, a direct track from U12 to C28, ground via at C18.
- Ground via distance at layer changes: USB, SDA and SCL within 2 mm. Key, encoder, serial, GPIO and I2C branch lines up to 6.9 mm, accepted because they are slow.

Open:

- No part names (R1, C5 ...) are printed. The old board has them. Small labels are 1.0 mm high and 0.8 mm wide.
- The centre pads of U7 and U8 (TCA8418) are not connected, as on the old board. The TI datasheet (SCPS215G) does not say what they should be connected to.
- J11 (radio) has no ESD part at the connector, as on the old board.
- Measure +5V and the encoder, see item 5.
- Stock: every part was in stock at JLCPCB on 2 Jan 2027. Lowest: C601937 (J9), 908. R9 to R12 are 5.1K in the schematic, but C5948099 is a 5.0 kohm 0.1 % part, as on the old board. That is within the 10 % that USB-C allows.
- Not checked: real plug bodies, the antenna cable, the heat of U1.
