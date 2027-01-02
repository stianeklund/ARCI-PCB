# Rev 4: the new boards around the main board

**28 Dec 2026. None has been ordered or built.** The key and mic designs have been reviewed. The knob board is new (two encoders): its encoder circuits and its layout have been reviewed, on paper only. Their factory files are in each `fab` folder. The simple rear board (`rear_io_simple`) is released for a first prototype. **The large rear board (`rear_io`), the OpenRRC core board and the OpenRRC interface board are still drafts: do not order them.** All boards in the table pass the KiCad 10 checks (ERC and DRC). Before ordering, check the 1:1 print with a real key cap for both key boards, the paper test, shaft mapping and clamp clearance for the knob board, and the real jack and plug for the mic board. If JLCPCB fits the parts, look at every diode and switch in its placement preview.

> **Connecting ARCI to the ESP32-P4 board (decided 28 Dec 2026):** two separate boards, [rear_io_simple](rear_io_simple/README.md) at the back and [openrrc_core](openrrc_core/README.md) inside the case. Nothing is sawn or snapped.
>
> **[openrrc_interface](openrrc_interface/README.md) is the old split board. It is PARKED and not for ARCI.** Do not fix, improve or order it unless a standalone radio panel project (for example TM-V71A) is started. Changes to the mic, PTT and key circuit go into `openrrc_core` only.

**To order boards, use only [ORDER.md](ORDER.md).** It names the files to upload for each board.

Open the `.kicad_pro` file in KiCad 10, or look at the PDF. In KiCad, press Alt+3 in the board window for the 3D view.

| Board | Step | Size, mm | KiCad project | Schematic | 3D model |
|---|---|---|---|---|---|
| Rear board, simple, rev 4S, for a console without the RRC-1258. See its [README](rear_io_simple/README.md) | 1 | 92.5 x 25, 4 layers | [rear_io_simple.kicad_pro](rear_io_simple/kicad/rear_io_simple.kicad_pro) | [PDF](rear_io_simple/pdf/rear_io_simple_schematic.pdf) | not in git |
| Rear board, large, rev 4 draft, for the RRC-1258 | 1 | 150 x 25, 4 layers | [rear_io.kicad_pro](rear_io/kicad/rear_io.kicad_pro) | [PDF](rear_io/pdf/rear_io_schematic.pdf) | not in git |
| OpenRRC core, rev A, not released: hand mic, PTT and key to the ESP32-P4 board. See its [README](openrrc_core/README.md) | 1 | 53 x 25, 2 layers | [openrrc_core.kicad_pro](openrrc_core/kicad/openrrc_core.kicad_pro) | [PDF](openrrc_core/pdf/openrrc_core_schematic.pdf) | not in git |
| **PARKED, not for ARCI:** OpenRRC interface, draft C, the core plus a radio section. See its [README](openrrc_interface/README.md) | - | 53 x 82, 2 layers | [openrrc_interface.kicad_pro](openrrc_interface/kicad/openrrc_interface.kicad_pro) | [PDF](openrrc_interface/pdf/openrrc_interface_schematic.pdf) | not in git |
| Left keys, rev E | 2 | 30 x 62 | [KeyL.kicad_pro](KeyL/kicad/KeyL.kicad_pro) | [PDF](KeyL/pdf/KeyL_revE_schematic.pdf) | not in git |
| Right keys, rev D | 2 | 45.5 x 54.6 | [KeyR.kicad_pro](KeyR/kicad/KeyR.kicad_pro) | [PDF](KeyR/pdf/KeyR_revD_schematic.pdf) | not in git |
| Knob board V37, rev A, 2 knobs 37 apart. **Paper test first** | 2 | 21 x 77.8 | [enc2_v37.kicad_pro](encoders_V37/kicad/enc2_v37.kicad_pro) | [PDF](encoders_V37/pdf/enc2_v37_revA_schematic.pdf) | not in git |
| Mic board, front, rev C | 2 | 37.4 x 23.1 with its two ears | [mic_jack.kicad_pro](mic/kicad/mic_jack.kicad_pro) | [PDF](mic/pdf/mic_jack_schematic.pdf) | not in git |

**Old audio board, do not use:** [old/audio](old/audio) (draft B, parts placed, no tracks) is replaced by the OpenRRC core board and is kept only for reference. **Its plug J2 has another pin order than J2 on the core board. Never use a lead made for one of them on the other.**

The STEP exports of the boards (`step/`) are not in git, because some contain 3D models from part makers. The key switch and the encoder have simple models of our own, made by [tools/simple_models.py](tools/simple_models.py).

The F1 to F6 board stays as it is. If you fit the status light, add the wire with a 330 ohm resistor near J14 as shown in [MAIN_BOARD_WIRE.md](KeyL/MAIN_BOARD_WIRE.md).

The left key board has a place for a WS2812B-Mini-V6 status LED (D11), left of POWER. Fit it by hand only after a loose LED passes the bench test at 3.3 V and 3.1 V with the intended firmware. You can order KeyL with D11 left off. The keys work without it.

## Rear board

The one to order is the simple board, rev 4S. It has two 3.5 mm jacks (PTT and KEY) and two USB-C sockets (PC and 5 V charger). Its sockets, inner plugs and power limits are in its [README](rear_io_simple/README.md).

![Simple rear board](rear_io_simple/pictures/board_rear_simple_top.png)
![Simple rear board in 3D](rear_io_simple/pictures/board_rear_simple_3d.png)

## Large rear board (draft, for the RRC-1258)

Not part of the ESP32-P4 setup. The sockets, plugs and notes in this section apply to this board only.

![Large rear board](pictures/board_rear_top.png)
![Large rear board in 3D](pictures/board_rear_3d.png)

| Name on the rear plate | Type | Goes to |
|---|---|---|
| RADIO 6-PIN | RJ12, 6 pins. The only RJ12 in the unit | COM0 of the RRC-1258 |
| COM1, option | DE-9 | COM port of a TS-590, or COM1 of the RRC-1258. Not needed when all goes over COM0 |
| MIC | RJ45. Not a network socket: never connect it to a network switch | MIC of the RRC-1258 |
| MIC, on the front (mic board) | RJ45 | your microphone, Kenwood pin order only |

An RJ12 plug also goes into any RJ45 socket. So never put the COM0 cable into a MIC socket: it brings 8 V to a microphone line.

**Rev 4, draft, not for order.** It holds the fixes from the review of rev 2 and passes the checks in KiCad. It fits in the 3D model of the case, if the pins of H9 and H10 are cut short. The factory files are in [DRAFT_NOT_FOR_ORDER](rear_io/fab/DRAFT_NOT_FOR_ORDER). Rev 1, 2 and 3 were never ordered. New since rev 1:

- **H10, PTT:** 8-pin JST PHD header with all eight microphone wires. Now only pins 1 and 2 are used, for a PTT switch in parallel with the PTT of the microphone: pin 1 is PTT (MIC5), pin 2 is the microphone ground (MIC6), not GND. D6 limits a static voltage between the two lines. The other pins are for a later audio board. **The pin order is not the same as at H8**, see the table.
- **Never use the RRC-1258 and an audio board on H10 at the same time.**
- **H9, speaker link:** 2x2 header. Put one jumper cap on pins 1-2 and one on pins 3-4. Without the caps the speaker is silent. Caps on 1-3 and 2-4 swap + and - of the speaker. For a later module take both caps off: module input = pins 1 and 4 (from the radio), output = pins 2 and 3 (to the speaker and phones).
- **H4, spare USB port:** data only, for use inside the case. Pin 1 has no 5 V, because its limiter (U6, R11, R14, C11, C12) is not fitted. A module there needs its own 5 V.
- **5 V limits:** main board 0.55 to 0.67 A (R12 43k), display 1.34 to 1.52 A (R13 18k). Together at most about 2.2 A, so the source switch U3 stays under its 2.5 A. With the third limiter fitted it would be 2.49 A. Never make one of these resistors smaller.
- **COM1 (RS-232) is an option:** J104, U10 and C21 to C25. The factory lists come in two pairs: the normal ones without COM1, and `WITH_COM1`. JP1: 2-3 = answers from COM0, 1-2 = answers from COM1.
- **R29 and R34, both 0 ohm, are fitted:** R29 sends the commands to COM1. R34 is new and holds RTS (pin 7) on, or a TS-590 does not answer. Not tried with a real radio yet.
- **Warning for an RRC-1258 in mode 7** (commands on COM0, answers on COM1): take R29 off, or leave wire 3 of the cable open. In this mode the RRC also passes on what arrives on COM1, so the radio would get each command twice.
- **Soldered by hand:** only the plugs and jacks with pins through the board. JLCPCB fits all surface-mount parts, the two USB-C jacks too.

| H10 pin | MIC contact | Use |
|---|---|---|
| 1 | 5 | PTT |
| 2 | 6 | ground of the radio unit |
| 3 | 3 | microphone |
| 4 | 4 | microphone return |
| 5 | 1 | DOWN |
| 6 | 2 | not known yet, measure it |
| 7 | 7 | 8 V |
| 8 | 8 | UP |

**Cut the pins of H9 and H10 after soldering.** The board lies flat on the rear bracket. The pins there may stick out at most 1.4 mm below the board, solder included. The bracket gets pockets at these two places.

H9 is under the plug of the F-key board, with 16.5 mm free height. The caps fit. A normal long jumper wire plug does not.

## Left and right keys

![Left keys](pictures/board_KeyL_top.png)
![Right keys](pictures/board_KeyR_top.png)

Both key boards fit in the 3D model of the case. The GND areas on the front and back are joined by extra vias: 8 on KeyR, 9 on KeyL.

## Knob board

Two double encoders, 37 apart, the same as on the Rev 3 front and the old two-encoder board. 21 x 77.8 mm. It replaces the board with three encoders: MULTI and RIT/XIT are now on the FILTER knob (ARCI firmware, PR #5).

| Place | Height in the case (Z) | Inner shaft | Ring | Push |
|---|---|---|---|---|
| Top | 40 | SHIFT, and the value in MULTI | WIDTH, and the item in MULTI | MULTI |
| Bottom | 3 | AF | RF | MUTE |

It has two plugs. J4 (10 pins) carries both encoders. J5 (6 pins, ribbon 13) carries only GND and 3.3 V. **J17 on the main board stays empty**, and ribbon 14 is not needed. J5, J8 and J17 on the main board have the same plug: do not swap them.

R301, R302 and R303 (2.2k) hold the three unused MULTI lines of J5 at 3.3 V, so that the open lines cannot pick up false steps from noise.

**Rev A, not ordered yet.** Each encoder has the same circuit as on the reviewed three-encoder board. The part places and the tracks are new. A separate layout review on 29 Dec 2026 found no errors. Later that day three small parts beside each encoder (C13, R113, R103 and C23, R213, R203) moved 0.9 mm towards the board edge: the push pin D1 is now 1.27 mm from the nearest ground pad (was 0.46), which is easier to solder by hand. Each filter now sits beside its encoder pin, on the way to J4, so no line runs round the board edge any more. Both halves of the board are the same drawing, turned 180 degrees. The factory files are in [fab](encoders_V37/fab). Before ordering:

- The knob spacing is the same as today. Only the distance from the lower knob to the VFO knob is new: test that on paper. The old paper test in [BUILD.md](https://github.com/stianeklund/ARCI-Enclosure/blob/rev4-proposal/rev4/BUILD.md) (0.2) shows three knobs.
- Do the shaft mapping test (0.4) and the clamp fit test (0.6).
- The +3.3 V tracks on the front stay 0.87 mm away from the metal clamps in the EC11EBB24C03 STEP model (0.185 mm on the old board). Still look at a real encoder on the 1:1 print.
- Measure ribbons 12 and 13 again. The old folding drawings do not fit: J4 is lower and J5 is in a new place.

![Knob board, front](pictures/board_encoders_V37_front.png)
![Knob board, back](pictures/board_encoders_V37_back.png)

**Old board, do not order:** [old/encoders_V30](old/encoders_V30) has three encoders, 30 apart. It is kept only for reference.

## Mic board

**Rev C, not ordered yet. Kenwood pin order only; other radios need an adapter.** New since rev B: plug J2 is 1.1 mm further from the jack, solder jumper JP1 is gone, new tracks, 1 via instead of 16. It fits in the 3D model of the case. The factory files are in [fab](mic/fab).

![Mic board, front](pictures/board_mic_front.png)
![Mic board, back](pictures/board_mic_back.png)

## Versions and orders

- This folder is the only place where these boards are edited. The case, the build guide and the parts list with prices are in [ARCI-Enclosure](https://github.com/stianeklund/ARCI-Enclosure/blob/rev4-proposal/rev4/BUILD.md).
- The main board is in [../ARCI](../ARCI). Its connectors must fit these boards.
- When a board is ordered, tag that commit with board and revision, for example `KeyL-rev-D`.
- Do not upload the `kicad` and `pdf` folders or the files in `fab/not_for_upload` to the factory. [ORDER.md](ORDER.md) names the files to upload. Files in `DRAFT_NOT_FOR_ORDER` (rear board) must not be uploaded at all yet.
