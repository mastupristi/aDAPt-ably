# Components

English | [Italiano](component-selection.it.md)

This document gives the components of the board, the reason for each selection and the alternatives that were examined. [design.en.md](design.en.md) describes how the circuit operates. The full JLCPCB bill of materials is in [`aDAPt-ably/production/bom.csv`](../aDAPt-ably/production/bom.csv). [datasheets.en.md](datasheets.en.md) gives the datasheets used, with links to their sources.

Most of the parts on the target side are the same as in [Probe-ably](https://github.com/mastupristi/Probe-ably), where the same block was designed first.

## Criteria

- **Assembly:** JLCPCB assembles all the SMD components, connectors included. Thus each component has an LCSC code, in the `LCSC`, `JLC` and `MFR.Part #` fields of the symbols. The module is the only part that you buy and solder yourself.
- **Footprints:** standard IPC footprints (not `_HandSolder`) for resistors, capacitors and LEDs, because a machine assembles them.
- **Passive components:** 0402 and JLCPCB Basic class where possible.
- **Alternatives:** each active component has 2-3 alternatives with their LCSC codes. "Same footprint" tells if you can install an alternative without a change to the PCB.
- **Prices and stock** are not in this document because they change. Examine them on LCSC and JLCPCB before each order.

## Module

| Module | Chip | Notes |
|---|---|---|
| **Waveshare RP2040-Zero** | RP2040 | Reference for the footprint. LDO RT9013-33 |
| Waveshare RP2350-Zero | RP2350A | Same dimensions and edge pins. LDO ME6217C33. Stepping A2 has the erratum E9 on inputs with a weak pull-down: the carrier is designed for it |
| Clones of the RP2040-Zero | RP2040 | Usually sold with pin headers. Examine the dimensions and the pins before you solder: the regulator can be different |

- The module is **not in the BOM** (`A1`, excluded from the bill of materials): it has no LCSC code. Buy it separately.
- The carrier uses **only the 23 edge pins**. The pads under the module are different on the two modules, and the carrier does not use them.
- The footprint (`aDAPt-ably:RP2xxx-Zero_Castellated_THT`) has the hole positions of the Waveshare STEP model. It accepts the castellated mounting over the milled slot, or 2.54 mm pin headers.

## Level translators

| Component | LCSC | Package | Same footprint |
|---|---|---|---|
| **2 × TI SN74AVC4T245PWR (used)** | C81461 | TSSOP-16 | - |
| 2 × Nexperia 74AVC4T245PW,118 | C80082 | TSSOP-16 | Yes, confirm the pinout on the AVC datasheet |
| 2 × Nexperia 74AVCH4T245PW,118 | C426697 | TSSOP-16 | Yes |
| 2 × Diodes 74AVC4T245T16-13 | not on LCSC (Mouser) | TSSOP-16 | Yes, same pinout as TI |

- TI pinout: VCCA 1, 1DIR 2, 2DIR 3, 1A1 4, 1A2 5, 2A1 6, 2A2 7, GND 8 and 9, 2B2 10, 2B1 11, 1B2 12, 1B1 13, 2OE 14, 1OE 15, VCCB 16.
- **Nexperia AVCH:** it has bus-hold on the inputs, which keeps the last level. The 100 kΩ resistors would then be unnecessary, but you must examine the effect of bus-hold on TDO and SWDIO.
- **Not selected:** TXU (only necessary for 5 V targets), 74LVC1T45 and 74LVC2T45 (no OE), TXS and TXB (automatic direction, not applicable to JTAG/SWD).

## No data return selector

Probe-ably has an analog switch (SN74LVC1G3157) that sends TDO or SWDIO to the single data input of the FT2232H. Here SWDI and TDO go to two different GPIOs, thus the switch is not necessary.

## ESD on the target side

| Component | LCSC | Package | Same footprint |
|---|---|---|---|
| **2 × TI TPD4E02B04DQAR (used)** | C106794 | USON-10 | - |
| 2 × Tech Public TPD4E02B04DQAR-TP | C2841426 | USON-10 | Yes, to be checked |
| 2 × TI TPD4E1U06DBVR | C124691 | SOT-23-6 | No |

Standoff 3.6 V, 0.25 pF, clamp 8.8 V at 5 A TLP. The clamp is higher than the 4.6 V absolute maximum of the translators, but it is a pulse value, and the 100 Ω series resistors (22 Ω on VTref) limit the current. The TPD4E1U06 has a standoff of 5.5 V and a clamp of 11 V at 1 A, thus it gives less protection to the translators. The USON package is very small: it is difficult to repair by hand.

## Target reset

| Component | LCSC | Package | Same footprint |
|---|---|---|---|
| **TI SN74LVC1G07DBVR (used)** | C7829 | SOT-23-5 | - |
| TECH PUBLIC 74LVC1G07W5-TP | C52098148 | SOT-23-5 | Yes, confirm the pinout |
| Nexperia 74LVC1G07GW,125 | C282345 | SOT-353 (TSSOP-5) | No |

- Open-drain buffer that does not invert, output tolerant to 5.5 V, supply 1.65-5.5 V. It operates with the standard reset code of `debugprobe` (refer to [design.en.md](design.en.md)).
- **Not selected:** the BSS138 of Probe-ably. It inverts, thus the firmware would need a change.

## Target detection

| Component | LCSC | Notes |
|---|---|---|
| **hongjiacheng MMBT3904 (used)** | C7420353 | SOT-23: 1 B, 2 E, 3 C |
| JSMSEMI MMBT3904 | C916374 | Same footprint |
| GOODWORK MMBT3904 | C909754 | Same footprint |

Do not use a MOSFET for the target detection. The threshold of the BSS138 goes up to 1.6 V, which is too near the 1.65 V minimum of VTref.

## Target connectors

**J2, 10 pins, 1.27 mm:**

| Component | LCSC | Notes |
|---|---|---|
| **hanxia HX JN1.27-2x5 TP H4.9 (used)** | C42372555 | Shrouded header with notch, body 12.65 × 5.0 mm, height 5.2 mm, no pegs |
| Samtec SHF-105-01-L-D-SM | C5188550 | Gold, no pegs: it fits the same footprint |

**J3, 20 pins, 1.27 mm:** hanxia HX JN1.27-2x10 TP H4.9, `C42455947`, the same series as the 10-pin part: body 19.0 × 5.0 mm, height 5.2 mm, no pegs.

- The footprints `aDAPt-ably:BoxHeader_2x05_P1.27mm_SMD` and `aDAPt-ably:BoxHeader_2x10_P1.27mm_SMD` come from Probe-ably. They have **no holes**: they are correct for the parts without pegs. The pads have a local clearance of 0.17 mm.
- A solid triangle on the silkscreen, above the outer corner of pad 1, shows pin 1. **The notch of the connector goes on that side**, the odd-pin side. The hanxia drawing does not give pin numbers, thus examine the rotation in the JLCPCB preview.
- 3D models: hanxia from EasyEDA, in `aDAPt-ably/3dModels/`.

## Passive components and LEDs

One code is sufficient for each passive component, because there are many equivalent parts.

| Value | Where | LCSC |
|---|---|---|
| 100 Ω 0402 | Series on the signals to the target (R15-R17, R19, R20) and on the reset (R30) | C25076 |
| 22 Ω 0402 | Series on VTref (R27) | C25092 |
| 1.2 kΩ 0402 | Yellow LED D3 (R35) | C25862 |
| 4.7 kΩ 0402 | Pull-downs on side A (R37-R39); red LEDs D2, D4 (R4, R40) | C25900 |
| 10 kΩ 0402 | Pull-ups: OE (R32-R34), GP8 (R5), GP1 (R6), side A of TDO and SWDIO read (R12, R13), collector of Q2 (R43) | C25744 |
| 15 kΩ 0402 | Green LEDs D1, D5 (R3, R44) | C25756 |
| 22 kΩ 0402 | Pull-up of nRESET to VTREF (R36) | C25768 |
| 47 kΩ 0402 | Base of the target detection (R41) | C25792 |
| 100 kΩ 0402 | Target-side nodes (R21-R23, R25), VTREF (R28), base of Q2 (R42). R26 not fitted | C25741 |
| 0 Ω 0402 | nOE_MAIN from the target detection (R2), pin 9 of the connector to ground (R31). R1 not fitted | C17168 |
| 100 nF 0402 | Bypass (C19, C21, C23), VTREF (C20, C22) | C1525 |
| 1 µF 0402 | VTREF (C24), **not fitted** | C52923 |
| LED 0805 green | 3V3 (D1), VTREF (D5): KENTO KT-0805G | C2297 |
| LED 0603 red | RUN (D2), DBG (D4): KENTO KT-0603R | C2286 |
| LED 0603 yellow | USB (D3): NationStar NCD0603Y2 | C89811 |

- **Not fitted (DNP):** R1 (nOE_MAIN from GP7, alternative to R2), R26 (second pull-up on pin 2) and C24 (VTREF).
- **LEDs:** the resistors give approximately the same brightness. The yellow LED is less efficient than the red one, thus it has the lowest resistor. The brightness changes much from one LED to another.

## Enclosure

The PCB has the outline of Probe-ably: **74 × 34 mm, with two opposite corners cut**. This is the maximum PCB size for the **Hammond 1551K** plastic enclosure (80 × 40 × 20 mm). The end walls of the enclosure also hold the board in position.

- **Holes:** H1-H4, Ø2.7 mm, not plated. Use #2 screws in the posts of the 1551K, and M2.5 spacers in the other cases.
- **USB-C:** the connector is on the module, on the left short edge. Its front is approximately at the PCB edge (estimate from a photo of the module, not measured). Make the hole in the wall as wide as the molded part of the plug.
- **J2 and J3 are vertical:** the cable goes in from the top. A closed enclosure needs a slot in the lid above the connectors.
- **LEDs:** you see them through holes or light pipes in the lid.
- No enclosure with holes for USB-C and 1.27 mm connectors is available. The alternatives are a 3D-printed enclosure or a lid made as a PCB.
