# ARCI-P4-CHIP rev A

ESP32-P4 board for the ARCI enclosure with an ESP32-C5 for Wi-Fi 6 (2.4 and 5 GHz): MIPI DSI display, audio, microphone, PTT and CW keying. 63 x 94 mm, 4 layers, all parts on top. JLCPCB had every part in stock on 2026-12-28, so they can solder the whole board and nothing has to be sent to them.

An older design, ARCI-P4, uses a ready-made Waveshare module instead. It is not published. JLCPCB does not stock that module. Plug types, pin order and screw holes are the same on both boards, but J3, J5-J9, J11 and J13 stand in other places here.

**Status: design complete, not yet built. Close the open points below before ordering.**

![top](docs/top.png) ![bottom](docs/bottom.png)

All fitted parts have a 3D model. The models of U1, U301, J1 (USB-C), J4, J10 and the two buttons were drawn by script and are simplified: use them for pictures, not for exact clearances. The text on U1 is not the real chip marking. J12 and J14 are not fitted and show only their pads. U301 (the ESP32-C5) is on the left edge, above J10.

## Open points before ordering

| # | Point | Why it matters |
|---|---|---|
| 1 | **Check U1, U301, U302, U303 and L201 in the JLCPCB placement preview.** Pin 1: U1 top right, U301 bottom left, U302 top left, U303 bottom right, seen with the USB socket up. L201 must lie with its long side left to right. The same corners are marked on the board. | The angles in the CPL file match the LCSC drawings of the parts, but only the preview shows what JLCPCB will do. A wrong angle destroys the part. **CPL files made before this change had U1 and L201 turned by 90 degrees: do not use them.** |
| 2 | **A second person should review schematic and layout**, above all the ESP32-P4 supplies. | Nobody but the designer has checked it. This board carries the bare chip, so its core supply, flash and crystal are our own work. EMC/radio approval is not covered. |
| 3 | **Check the cables against the larger board.** It grew 18 mm to the left. That was checked against the solid parts of the enclosure, not against cables. The plugs have also been regrouped: J3, J9, J10 and J11 in one column on the left edge, J5, J7, J8 and J13 in one row, J6 and J4 below them. | The routes drawn for the 45 mm board no longer apply to the moved plugs. Lay all leads out again in the enclosure model; lead 16 (VFO) needed a new path before this change too. |
| 4 | **Try the display ribbon with a paper strip.** It cannot leave straight forward, the USB plug at main board J2 is there. J10 is now at the new left edge, so the fold differs from the 45 mm board. | The fold also decides which side the contacts face. |
| 5 | **Antenna.** Buy a dual-band antenna with a **W.FL / MHF IV** plug. The common U.FL (MHF I) plug is larger and does not fit. The enclosure has one antenna hole and the S3 uses it: add a second one or use an internal antenna. | The C5 module has no antenna of its own. |
| 6 | **Measure the polarity of the display power lead.** J11: pin 1 = +5 V, pin 2 = GND, + and - are printed. | A bought 2-pin lead can be crossed. Reversed supply can destroy the display. |
| 7 | **Check the DSI ribbon with a meter before power.** With the ribbon in both sockets, J10 pin 22 (the end marked 3V3) must connect to the 3.3 V contact of the panel (pin 1 on the panel's drawing), and the end marked GND to GND. | J10 grips both faces of the ribbon, so it also fits upside down. Then 3.3 V meets GND. |
| 8 | **Print and try the holder**, `mech/ARCI_P4_HOLDER.step` and `.stl` (first draft, never printed). The screw holes did not move, so it still fits. H3/H4 take M3x6 screws that cut their own thread in 2.5 mm holes. | The left 18 mm of the board has no support below it. Hold the board when you push anything into J3, J9, J10 or J11. The strength was not calculated. |
| 9 | **5 V source: 5.0 to 5.2 V, 3 A, short thick leads.** Measure at J11 under full load: at least 4.75 V. See the power budget. | The display needs 4.75 V. The speaker amplifier U502 has an absolute maximum of 5.25 V. |

Order 2 to 5 boards first.

## Block diagram

```
J1 USB-C --+-- VBUS --\
           |           U101 mux --> +5V --+--> U102 buck --> +3V3 --> P4, C5, logic
J2 hub ----|-- 5V ----/ (J2 first)        +--> U103 LDO ---> +3V3A -> codec, mic bias, headphones
           |                              +--> U502 speaker amplifier, J11 display
           |                              +--> U106 switch, 0.8 A --> J3 OTG VBUS
           |                              +--> U104 + U105 -> +8V_MIC (off at start)
           +-- U202 CH343P --> UART0, automatic reset
J2 D+/D- --> native USB-Serial/JTAG     J3 --> USB 2.0 high speed (OTG)
U1 ESP32-P4 <-- SDIO, 4 bit --> U301 ESP32-C5 --> antenna socket
+3V3 --> U303 buck --> P4 core          U302 --> 16 MB flash
J10 <-- MIPI DSI, 2 lanes               J4 --> ES8311 codec --> J9 speaker, J8 audio out
```

## Connectors

| Plug | Type | Pins, from pin 1 |
|---|---|---|
| J1 | USB-C, board edge | Programming and power; UART bridge with automatic reset |
| J2 HUB | JST XH 4 | 5V, D-, D+, GND (same order as the rear hub board) |
| J3 OTG | JST PH 4 | VBUS, D-, D+, GND |
| J4 MIC | JST PHD 2x5 | 1 DOWN, 2 -, 3 MIC, 4 MIC GND, 5 PTT, 6 GND, 7 +8 V, 8 UP, 9/10 screen (Kenwood order) |
| J5 PTT | JST PH 2 | PTT, GND |
| J6 PADDLE | JST PH 3 | DOT, GND, DASH |
| J7 KEY | JST PH 2 | KEY, GND |
| J8 AUDIO | JST PH 3 | TIP, GND, RING (mono on both contacts) |
| J9 SPK | JST PH 2 | +, - (bridge output: never connect either wire to GND) |
| J10 DSI | FFC 22 pins, 0.5 mm | As on the Waveshare board |
| J11 | MX1.25, 2 pins | +5V, GND for the display |
| J13 CAT | JST PH 3 | TX, RX, GND to the ARCI main board, 3.3 V levels |
| J12, J14 | 2.54 mm holes, not fitted | Spare GPIO, names printed on the back |

Where they are: J11, J3 and J9 stand below J10 on the left edge with pin 1 towards the USB socket. J5, J7, J8 and J13 are the upper row at the bottom, J6 and J4 the lower row. Names are printed on top, pin names on the back.

Flashing: `idf.py flash` works through J1 or J2 without the buttons. If firmware has turned off the native USB or GPIO24/25, hold BOOT once, or use J1.

Microphone: electret or dynamic. Bias is off until firmware turns it on. For line level fit R603 = 10k and R604 = 1k.

Left out: microSD slot and camera plug. The GPIOs of the SD slot are on J12.

## GPIO

| GPIO | Use | GPIO | Use |
|---|---|---|---|
| 2 / 3 / 4 | Free, J14 | 26 | Headphone amplifier enable |
| 5 | +8V_MIC enable | 27 / 28 | KEY / PTT, low = active |
| 7 / 8 | I2C SDA / SCL (codec 0x18, display, J14) | 29 / 30 | Mic UP / DOWN |
| 9 / 10 / 11 / 12 / 13 | I2S DOUT / LRCK / DIN / SCLK / MCLK | 31 / 32 | DASH / DOT, low = active |
| 20 / 23 | OTG enable / fault | 33 / 34 | CAT TX / RX |
| 21 | Speaker amplifier enable | 35 / 37 / 38 | BOOT / UART0 TX / RX |
| 22 | Mic bias, low = on | 36, 39-53 | Free, J12 |
| 24 / 25 | Native USB D- / D+ | 0, 1, 6, 14-19, 54 | ESP32-C5, see below |

Both are 2-row, 2.54 mm. Pin 1 has a square pad. The left column below is the row with pin 1.

| J12 (2x10) | odd | even | | J14 (2x4) | odd | even |
|---|---|---|---|---|---|---|
| 1 / 2 | 3V3 | 5V | | 1 / 2 | 3V3 | GND |
| 3 / 4 | 52 | 53 | | 3 / 4 | 2 | 3 |
| 5 / 6 | 50 | 51 | | 5 / 6 | SDA | 4 |
| 7 / 8 | 48 | 49 | | 7 / 8 | SCL | GND |
| 9 / 10 | 46 | 47 | | | | |
| 11 / 12 | 44 | 45 | | | | |
| 13 / 14 | 42 | 43 | | | | |
| 15 / 16 | 40 | 41 | | | | |
| 17 / 18 | 36 | 39 | | | | |
| 19 / 20 | GND | GND | | | | |

GPIO34-38 are strapping pins. Do not pull GPIO36 on J12 during reset. The speaker enable is on GPIO21, not GPIO53 as on the Waveshare board; firmware must follow this table.

GPIO39-48 get their supply from +3V3 on this board, so they work without any LDO setting in firmware.

## Firmware

| Item | Setting |
|---|---|
| Chip revision | U1 is ESP32-P4NRW32X, **revision 3 or later**. The present firmware for rev 1.3 does not start on it. Set `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=n` and use ESP-IDF 5.5.3, 6.0 or later |
| Flash | 16 MB, quad SPI (W25Q128JV) |
| Wi-Fi | ESP-Hosted over SDIO: esp_hosted 2.4.2 or later, esp_wifi_remote 1.0.0 or later, `CONFIG_SLAVE_IDF_TARGET_ESP32C5=y` |
| SDIO pins | CLK 17, CMD 16, D0 18, D1 19, D2 14, D3 15 |
| C5 control | Reset GPIO54, BOOT GPIO6, serial: GPIO0 sends to C5 RXD0, GPIO1 receives from C5 TXD0 |

**The C5 has no usable program at first.** Load the ESP-Hosted slave program into it once: either the P4 does it through the control pins above, or use the four test points "C5 UART" on the back (G, BOOT, TX, RX; 3.3 V levels).

## Power budget at 5 V

Planning values, not measurements.

| Load | Current | Basis |
|---|---|---|
| P4, C5 and logic, 1.0 A at 3.3 V | 0.74 A | P4 at least 380 mA, C5 peak 426 mA (Espressif), rest about 0.2 A; buck at 90 % |
| Display | 0.50 A | Panel minimum supply |
| Speaker, 8 ohm, full level | 0.35 A | About 1.5 W at 85 % |
| Codec, headphones, mic, 8 V | 0.15 A | Allowance |
| **Sum without OTG** | **1.74 A** | |
| OTG device at the limit | 0.80 A | U106 limit |
| **Sum with OTG** | **2.54 A** | At the limit of U101 (2.5 A) |

The rear hub board gives 1.34 A at worst. On J2 alone, keep the speaker level down and do not power an OTG device. For everything at once, use a USB-C supply of 3 A on J1 and leave the 5 V wire out of the J2 lead, because J2 has priority. The board changes to J1 when J2 falls below 3.7 V (3.4 to 4.0 V with tolerance of the switch).

Voltage margin for the display: U101 has up to about 55 mohm, so and FB401 up to 20 mohm at 0.5 A, so on J1 the input must be at least 4.82 V at 1.1 A and 4.88 V at 2.1 A to give 4.75 V, before copper and lead loss. On J2 add 30 mohm for FB201: 4.86 V at 1.1 A, 4.94 V at 2.1 A. J11 has no current limit of its own.

| Check (`pcbcalc.py`, planning estimates) | Result |
|---|---|
| U103 analog LDO, 60 mA, 50 C ambient, 180 C/W assumed | 0.12 W, junction 71 C |
| U105 8 V regulator, 30 mA, 50 C ambient, 200 C/W assumed | 0.08 W, junction 65 C |
| U102 buck, 2 A, 1.2 MHz | 1.5 uH needed, 2.2 uH fitted |
| Buck output, 31.6k / 10k | 3.33 V |

The 3.3 V supply is a buck converter, not an LDO: an LDO would turn about 1.7 W into heat at 1 A. The LDO is used where it helps, for the analog supply.

## Radio interference filters

The board sits inside a transmitter, so every cable has its filter near its plug. This follows an EMC review of the first layout; it is a risk estimate, not a measurement. "Path" is copper length from the plug pin.

| Plug | Parts | Path |
|---|---|---|
| J7 KEY, J5 PTT | ESD diode, then 1k + 10 nF | Diode 3.7 / 3.8 mm, 1k at 5.2 / 6.7 mm |
| J6 DASH / DOT | U601, then 1k + 10 nF | 1k at 14 / 22 mm |
| J4 PTT, UP | 1 nF and U602 at the plug, 1k + 10 nF further in | 1 nF at 3.6 / 5.9 mm, 1k at 26 / 30 mm |
| J4 DOWN | U601, then 1k + 10 nF | 1k at 20 mm |
| J4 MIC, MIC GND | D601, bead FB601; C626 1 nF on the return; C627 1 nF and C628 220 pF at the codec | C626 at 7.9 mm |
| J8 audio | ESD diode, 470 pF, 600 ohm bead per contact | 4.4 to 9.8 mm |
| J13 CAT | ESD diode, 100 pF, 220 ohm | 220 ohm at 5.7 / 8.9 mm |
| J3 OTG | U204, then choke L201 | 7.3 / 7.7 mm |
| J2, J11 supply | Beads FB201 (3 A) and FB401 (4 A) | At the plug |

Effect on sound: calculated, not measured. With a 2.2k microphone the upper limit (-3 dB) moves from about 49 to 43 kHz; speech is not affected. At J8 the filter starts above 1 MHz.

R116 (0 ohm) sets the frequency of U102. If one of its harmonics lands on a band you use, another resistor there moves it; see the TPS62933F datasheet for values.

The plugs have no contact for cable screens except J4 pins 9/10. Bond screens to the metal at the enclosure sockets.

## Stackup and layout

JLCPCB **JLC04161H-3313**, 1.6 mm, impedance control on, ENIG. The same stackup is stored in the board file.

| Layer | Use |
|---|---|
| Top | Parts, DSI, OTG pair, ground pour |
| Inner 1 | Unbroken ground |
| Inner 2 | +3V3, with areas for +5V, for the P4 core supply and for ground below the DSI lanes |
| Bottom | Slow signals, hub USB (12 Mbit/s), short parts of the DSI lanes above a ground area |

| Lines | Target | Calculated | Lengths |
|---|---|---|---|
| DSI | 100 ohm | 98.2 ohm | D0 31.63/31.61, D1 31.69/31.78, CLK 31.39/31.39 mm; largest difference 0.39 mm (Espressif: 0.76 mm) |
| OTG and hub USB | 90 ohm | 89.3 ohm | OTG 52.9/54.5 mm with the choke's two sides added and a short branch to R207 on D+, hub 53.2/49.4 mm with branches (12 Mbit/s) |
| SDIO to the C5 | 50 ohm | 51.2 ohm | 25.8 to 28.7 mm |

Impedances come from a 2D field solver with an assumed Dk of 4.1. JLCPCB has not confirmed them.

## Checks

| Check | Result |
|---|---|
| ERC | 0 errors, 3 warnings: FET symbols stored in flattened form |
| DRC with JLCPCB 4-layer limits | 0 errors, 0 unconnected, 6 warnings: J1, J5, J7, J10 and J14 have trimmed printing; the name J7 KEY touches the outline of J8 |
| Schematic against board | 0 differences |
| Gerber files against netlist (`gerber_check.py`) | 0 shorts, 0 opens, 0 pads without copper |
| Release audit (`audit_release.py`) | 0 errors, 0 warnings; 273 parts in both BOM and CPL |
| Placement angles against the LCSC drawings | All parts except resistors and capacitors agree, compared pad by pad |
| Stock on 2026-12-28 | All 78 LCSC part numbers in stock; parts about $25 per board at single-piece prices, without board, assembly and fees; 43 types are "extended" |

Known compromises:

- The crystal Y301 is 10.4 mm from the inductor L101 (rule of thumb: 15 mm).
- J6 DOT is 6 mm from its ESD part in a straight line and about 11 mm along the trace (target 5 mm). J4 DOWN is 7.8 mm away along the trace.
- I2S clocks change from the top to the bottom layer near R501 and R502, where the plane beside them is +5V. Ground vias were added 1 to 3 mm away, but no capacitor from +5V to ground.
- Slow signals still cross gaps between the +3V3 and +5V areas. Hub D+ runs about 3 mm over the P4 core supply area and its edge; at 12 Mbit/s that does not matter.
- The heat vias in the pads below U1 and U301 are not filled. Solder-mask dots of 0.6 mm cover them on top, so that solder does not run in. Filled or capped vias are not needed.
- U1 pin 41 has one 1 uF capacitor (C337, 1.75 mm away), and no 100 nF or 10 nF beside it. There was no room for them close to the pin.
- C325 is 5 to 6 mm from U1 pins 75 and 77, and the traces that leave these pins are thin. R323 (4.02k at CSI_REXT) is about 6.5 mm from pin 48.
- Places for series resistors in the DSI lanes (R401-R406) are kept for tuning.
- No autorouter was used. The path of every trace and the position of every via were chosen one by one; a script only drew them and measured clearances.

## Size and JLCPCB

63 x 94 mm, the lower right corner cut back. Plugs of the main board stand beside and below the right side: that is the reason for the corner, and why the board could only grow to the left. It stays under 100 x 100 mm, the low-price size at JLCPCB. JLCPCB limits read on 2026-12-28:

| | Economic assembly | Standard assembly |
|---|---|---|
| Board size | 10 x 10 to 470 x 500 mm | 70 x 70 mm or more: this board needs wider rails or a panel |
| Rails, fiducials | not needed | needed, JLCPCB can add them |
| Stackup | "standard stack-up only" | any |
| Sides, quantity | one side, 2 to 50 | both |

Pads of J1, J4, J10, J11, J13, SW1, SW2, U301, C303, D402, R321 and R322 are closer than 2.5 mm to the edge. Rails solve this.

Copper stays 0.29 mm or more from the edge (limit 0.2). Tracks and gaps are 0.127 mm or more (limit 0.09), vias 0.45/0.30 mm (no extra charge), printed text 1.0 mm high with 0.15 mm lines (their minimum).

## Ordering: JLCPCB solders everything

Files in `fab/`: `ARCI-P4-CHIP_gerbers.zip`, `ARCI-P4-CHIP_BOM.csv`, `ARCI-P4-CHIP_CPL.csv`, `ARCI-P4-CHIP_schematic.pdf`, `ARCI-P4-CHIP_assembly_top.pdf`. BOM and CPL hold all 273 parts, with all through-hole plugs. Not fitted on purpose: J12 and J14 (spare GPIO) and R604 (only for line level). The assembly drawing shows the number of every part.

1. Check the stock of U1 (ESP32-P4NRW32X, 974) and U301 (ESP32-C5-MINI-1U-N4, 312) first: they are the scarce parts. Numbers from 2026-12-28.
2. Board: 4 layers, 1.6 mm, ENIG, impedance control on, stackup **JLC04161H-3313**. Do not accept another stackup without new trace widths for USB, DSI and SDIO. Via covering: "tented" is enough.
3. Assembly: top side, **Standard**, with rails, fiducials and tooling holes added by JLCPCB. Leave the edge at J1 free: the USB socket stands 0.8 mm over it.
4. Order remark: "Please solder all parts, including the through-hole connectors J2-J9 and J13. Add rails on the two long sides. J1 overhangs the board edge by 0.8 mm. U301 is moisture sensitivity level 3."
5. Choose "confirm parts placement" and check U1, U301, U302, U303, L201 (open point 1), then all other ICs, diodes and plugs.

## First power-up

1. No display, no speaker, supply limited to 0.3 A on J1, nothing programmed yet. Raise the limit to 1 A before the first program with Wi-Fi. Expect 5 V on +5V, 3.33 V on +3V3 and 3.3 V on +3V3A (test point "3V3A" on the back).
2. Load a program for chip revision 3 through J1, then through J2, without the buttons.
3. Check J11 polarity against the display lead, then connect the display.
4. Turn on MIC8V_EN and measure 8 V on J4 pin 7 (test point "8V" on the back shows the supply before its filter) before a microphone is connected.
5. Load the C5 program, connect the antenna, then measure the 3.3 V ripple during Wi-Fi transmission.
