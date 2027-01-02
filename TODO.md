# To do: next version of the main board (ARCI-SMT)

Collect changes here. They are not worth a new board on their own.

- [ ] **4-pin USB plugs.** Add two JST XH 4-pin headers beside the USB-C sockets J1 (UART, through the CP2102N) and J2 (native USB of the ESP32-S3), so that the leads from the Rev 4 rear board (H1, H2) need no USB-C plugs.
  - Same pin order as on the rear board: 1 = 5 V, 2 = D-, 3 = D+, 4 = GND.
  - Keep J1 and J2 for work on the bench. Header and socket share one USB line, so never connect both at the same time. Decide how to prevent this: a choice of fitted parts, or a clear marking.
  - Keep the ESD parts U3 and U4 in the line. Route D+ and D- as a pair with no long branch to the unused connector.
  - Rear board H2 has no 5 V on purpose. H1 feeds the main board.
- [ ] **Status light.** Make the track from J14 pin 2 (GPIO8) to J7 pin 4 on the board. Today it is a wire, see [rev4/KeyL/MAIN_BOARD_WIRE.md](rev4/KeyL/MAIN_BOARD_WIRE.md).
- [x] **D4.** Done 29 Dec 2026. The part is now an SK6812-B (C5380881), which has the same pin numbers as the drawing. The old part C2874885 was sold out. The LED runs from 5 V and gets its data through the buffer U13. No firmware change.
- [x] **Ground slots, small labels and USB sockets.** Done 2 Jan 2027. The ground layer L2 had 16 gaps longer than 6 mm under the connectors (the longest 17.9 mm, under J16), because the copper kept 0.5 mm away from every pin. It now keeps 0.2 mm, so there is copper between the pins. The 20 smallest labels (address select, R21 to R23, R25 to R27, R35 to R40) are now 1.0 mm high with 0.15 mm lines. Boards already built have the old version. The 3.3 V layer L3 got the same change: its 18 long gaps are closed. On J1 and J2 the four wide pads are 0.1 mm shorter at the locating peg holes, so the gap is 0.30 mm (it was 0.20 mm, the JLCPCB minimum), and the copper fill keeps 0.3 mm from these holes. These pads differ from the library footprint on purpose: "Update footprints from library" would undo it. The maker's drawing (HRO, 2020-12-08) recommends 0.50 mm from peg centre to pad, now 0.60 mm. Scaled from that drawing, the flat part of the legs lies 0.88 to 1.48 mm from the peg centre, so it is still fully on the pad.
- [x] **J11 names.** Done 29 Dec 2026. The net names now agree with the firmware. The pins did not move.
- [ ] **Protection against wrong connections (J3, J11, J13).** Noted 28 Dec 2026, after a VFO encoder (Nidec RMS20-250-201-1) got warm on J3, probably from a wrong pin order in the plug. Today these connectors go straight to the ESP32-S3 and the 3.3 V supply, with no part in between. The Molex KK housings only stop a plug from being turned around, not a plug that is wired wrongly. Ideas, values to be checked:
  - **J3 supply:** feed 3.3 V to the connector through a current-limited switch (about 50 mA; the encoder uses 15 mA at most). A normal resettable fuse is slow and may not save the encoder. A series diode is no answer: it lowers the voltage, and it does not help if plus and minus are swapped in the plug.
  - **J3 pin order:** consider 5 pins, `GND - A - 3.3 V - B - GND`. If the order is reversed, only A and B are swapped, and the knob just turns the other way.
  - **J3 signals:** a series resistor and ESD protection on A and B.
  - **UARTs, J11 (radio) and J13 (display):** a series resistor on each RX and TX (330 ohm to 1 kohm is no problem at 57600 baud), and clamping to 3.3 V and GND. This is for two outputs connected together, 5 V signals, and a board without power being fed through its signal pins. **J11 is done, 29 Dec 2026:** the radio is connected only through 5 V TTL, so J11 has a 5 V output buffer (U11, 220 ohm in series) and an input buffer that accepts 5 V (U12, 1 kohm in series). It does not survive RS-232. `RX`, `TX`, `GND` and `5V TTL` are printed at J11. J13 is still open.
  - **Print on the board:** signal name at every pin (for example `GND`, `3V3`, `A`, `B`, `RX IN`, `TX OUT`) and a clear pin 1 mark. This costs nothing and prevents most mistakes.
  - Check the other plugs that carry 3.3 V (J5, J7, J8 and others) and the ARCI-P4 board for the same problem.
- [x] **README pin tables.** Done 29 Dec 2026. The connector tables in the README now come from the ARCI-SMT board file.

# To do later: firmware for the Rev 4 boards (ARCI repository)

Noted 27 Dec 2026. No firmware changes for now.

- [ ] **Status LED setting.** In `main/StatusLed.cpp`, line 25, change `LED_MODEL_WS2812` to `LED_MODEL_SK6812`. The new LED on KeyL rev E asks for a low time of 0.58 to 1 us in a "1" bit, and the present setting gives 0.3 us. It may work without the change. Do this before LED test 0.7 in the build guide: otherwise a wrong colour does not tell you if the cause is the 3.3 V supply or the timing.
- [ ] **Knob push filter.** Add a debounce of about 20 ms to the push switches of AF/RF and SHIFT/WIDTH. MULTI already has it. Without it, one push can count as two. This matters more with knob board rev B, because its filter is faster than on the older board.
