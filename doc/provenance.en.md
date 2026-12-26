# Origin of each part of the design

English | [Italiano](provenance.it.md)

For each block of the circuit, this document gives the board or the document that it comes from, and how much confidence it has. A block copied from another design decreases the risk, but it does not prove the combination. The first prototype operates with a target at 3.3 V: [design.en.md](design.en.md), "Bench checks", gives the results.

[design.en.md](design.en.md) describes the circuit. Block diagram: [block-diagram.en.svg](block-diagram.en.svg), in Italian [block-diagram.it.svg](block-diagram.it.svg).

## Confidence level

| Level | Meaning |
|---|---|
| **Copied** | Same circuit as a design that exists |
| **Same topology** | Same idea in a different design, with different components or values |
| **From firmware** | It follows the source code of `debugprobe` |
| **From datasheet** | It follows the datasheet, but no reference board does it |
| **Original** | A decision of this design, without a reference |

## Reference boards and documents

| Reference | What was read | Notes |
|---|---|---|
| [Probe-ably](https://github.com/mastupristi/Probe-ably) | Schematic, PCB, documentation | FT2232H probe of the same author. The target side of aDAPt-ably comes from it. Probe-ably itself is not built yet: its own [provenance](https://github.com/mastupristi/Probe-ably/blob/master/doc/provenance.en.md) gives the origin of its blocks |
| [debugprobe](https://github.com/raspberrypi/debugprobe) | `include/board_*_config.h`, `src/probe.c`, `src/probe_oen.pio`, `include/DAP_config.h` | Firmware of the Raspberry Pi Debug Probe. It defines the pin modes, the reset and the LEDs |
| [Waveshare RP2040-Zero](https://www.waveshare.com/wiki/RP2040-Zero) and [RP2350-Zero](https://www.waveshare.com/wiki/RP2350-Zero) | Wiki pages, schematics, STEP model of the RP2040-Zero | Dimensions, pins, hole positions, parts on the bottom side |
| RP2040 and RP2350 datasheets | GPIO functions, internal pull resistors, erratum RP2350-E9 | Primary source for the pin assignment and the resistor values |
| TI SN74AVC4T245, SN74LVC1G07 | Datasheets | Primary source for the translators and the reset buffer |

## Block by block

| Block | Level | Origin | Differences |
|---|---|---|---|
| 74AVC4T245 with fixed DIR pins | Copied | Probe-ably | TMS uses the SWDIO write channel (refer to "Original items"); spare channels with open outputs |
| 100 Ω in series with the signals to the target | Copied | Probe-ably | None |
| ESD TPD4E02B04 on all the lines, VTref included | Copied | Probe-ably | None |
| 100 kΩ resistors on the target-side nodes | Copied | Probe-ably | None |
| VTref: 22 Ω in series, 100 nF, 100 kΩ to ground | Copied | Probe-ably | None |
| Target detection with an NPN | Copied | Probe-ably | R43 10 kΩ instead of 100 kΩ, for the internal pull-down of GP26; R44 15 kΩ |
| J2 and J3 in parallel, pin 9 with 0 Ω | Copied | Probe-ably | None |
| Exposed ground ring on the board edge, outline, mounting holes | Copied | Probe-ably | The ring stops around the module |
| SWDIO write channel with its own OE (SWDIOEN) | From firmware | `debugprobe`, `PROBE_IO_OEN` mode: SWDIOEN, SWCLK, SWDIO, SWDI on four consecutive pins | Same idea as `SWDIO_OE` in Probe-ably, now controlled by the PIO program |
| LEDs on GP27-GP29 | From firmware | `debugprobe`: `PROBE_USB_CONNECTED_LED`, `PROBE_DAP_CONNECTED_LED`, `PROBE_DAP_RUNNING_LED` | Colors and resistors of this design |
| Reset with 74LVC1G07 and pull-up on GP8 | From datasheet | The reset code of `debugprobe` (open-drain GPIO, not inverted) and the TI datasheet | Probe-ably uses a BSS138, which inverts |
| Pull-downs of 4.7 kΩ and pull-ups on the GPIOs | From datasheet | Erratum RP2350-E9; internal pull resistors of the RP2040 and the RP2350 | Probe-ably has 10 kΩ pull-downs for the FT2232H |
| Module footprint for two mountings, milled slot | **Original** | Hole positions from the Waveshare STEP model | Castellated over the slot, or 2.54 mm headers |
| nOE_MAIN from the target detection (R2), or from GP7 (R1) | **Original** | Probe-ably controls it from OpenOCD | No firmware code is necessary with R2 |

## Original items

No reference board proves these items. This is their condition after the tests of the first prototype, with a target at 3.3 V:

1. The `PROBE_IO_OEN` mode of `debugprobe` with the 74AVC4T245 translators: **it operates.**
2. TMS on the SWDIO write channel: **it operates**, with a separate JTAG test program. The JTAG firmware does not exist yet.
3. nOE_MAIN from the target detection: **it operates** with VTref at 3.3 V. The low level with VTref at 1.65 V is still to be measured.
4. The reset with the 74LVC1G07: **it operates.** The level at power-up and in BOOTSEL mode is still to be examined.
5. The module footprint: the mounting on pin headers **operates.** The castellated mounting over the slot is still to be tested.
