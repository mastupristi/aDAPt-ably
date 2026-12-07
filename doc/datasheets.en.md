# Datasheets

English | [Italiano](datasheets.it.md)

This document gives the documents used for the design of the board, with links to the official sources. The PDF files are not in the repository: the copyright of the manufacturers does not permit their distribution. [component-selection.en.md](component-selection.en.md) describes the selected components, with the reasons and the alternatives.

The "Document" column gives the revision read during the design. If the manufacturer publishes a newer revision, examine the differences before you change the circuit.

## Module

| Ref. | Component | Document | Source |
|---|---|---|---|
| A1 | Raspberry Pi RP2040 | RP2040 Datasheet, build 2026-11-19, version 4c5ccacb2c2f | [Raspberry Pi PDF](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf) |
| A1 | Raspberry Pi RP2350 | RP2350 Datasheet, build 2026-11-19, version f6dffdf503a8 (erratum E9) | [Raspberry Pi PDF](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf) |
| A1 | Waveshare RP2040-Zero | Wiki page, schematic, STEP model (2022-01-08) | [Wiki](https://www.waveshare.com/wiki/RP2040-Zero), [schematic](https://files.waveshare.com/upload/4/4c/RP2040_Zero.pdf), [STEP](https://files.waveshare.com/upload/f/f7/RP2040_Zero_stp.zip) |
| A1 | Waveshare RP2350-Zero | Wiki page, schematic | [Wiki](https://www.waveshare.com/wiki/RP2350-Zero), [schematic](https://files.waveshare.com/wiki/RP2350-Zero/RP2350_Zero.pdf) |
| - | Richtek RT9013-33, regulator of the RP2040-Zero | LCSC datasheet | [LCSC C47773](https://www.lcsc.com/product-detail/C47773.html) |

## Integrated circuits

| Ref. | Component | Document | Manufacturer | LCSC |
|---|---|---|---|---|
| U5, U6 | TI SN74AVC4T245PW | SCES576I | [TI page](https://www.ti.com/product/SN74AVC4T245), [datasheet](https://www.ti.com/lit/ds/symlink/sn74avc4t245.pdf) | [C81461](https://www.lcsc.com/product-detail/C81461.html) |
| U8, U9 | TI TPD4E02B04DQAR | SLVSD85B | [TI page](https://www.ti.com/product/TPD4E02B04), [datasheet](https://www.ti.com/lit/ds/symlink/tpd4e02b04.pdf) | [C106794](https://www.lcsc.com/product-detail/C106794.html) |
| U10 | TI SN74LVC1G07DBVR | SCES296AG | [TI page](https://www.ti.com/product/SN74LVC1G07), [datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g07.pdf) | [C7829](https://www.lcsc.com/product-detail/C7829.html) |

## Transistor and LEDs

| Ref. | Component | Document | LCSC |
|---|---|---|---|
| Q2 | hongjiacheng MMBT3904 | Rev. 2.0 | [C7420353](https://www.lcsc.com/product-detail/C7420353.html) |
| D1, D5 | KENTO KT-0805G, green | LCSC datasheet | [C2297](https://www.lcsc.com/product-detail/C2297.html) |
| D2, D4 | KENTO KT-0603R, red | LCSC datasheet | [C2286](https://www.lcsc.com/product-detail/C2286.html) |
| D3 | NationStar NCD0603Y2, yellow | LCSC datasheet, rev. A.0 | [C89811](https://www.lcsc.com/product-detail/C89811.html) |

## Connectors

| Ref. | Component | Document | LCSC |
|---|---|---|---|
| J2 | hanxia HX JN1.27-2x5 TP H4.9 | LCSC drawing | [C42372555](https://www.lcsc.com/product-detail/C42372555.html) |
| J3 | hanxia HX JN1.27-2x10 TP H4.9 | LCSC drawing | [C42455947](https://www.lcsc.com/product-detail/C42455947.html) |

## Passive components

For resistors and capacitors, the data on the LCSC page is sufficient.

| Component | LCSC |
|---|---|
| Samsung CL05B104KO5NNNC, 100 nF 16 V X7R 0402 | [C1525](https://www.lcsc.com/product-detail/C1525.html) |
| Samsung CL05A105KA5NQNC, 1 µF 25 V X5R 0402 (not fitted) | [C52923](https://www.lcsc.com/product-detail/C52923.html) |
| UNI-ROYAL 0402WGF, 0402 resistors 1% | [C17168](https://www.lcsc.com/product-detail/C17168.html) (0 Ω), [C25092](https://www.lcsc.com/product-detail/C25092.html) (22 Ω), [C25076](https://www.lcsc.com/product-detail/C25076.html) (100 Ω), [C25862](https://www.lcsc.com/product-detail/C25862.html) (1.2 kΩ), [C25900](https://www.lcsc.com/product-detail/C25900.html) (4.7 kΩ), [C25744](https://www.lcsc.com/product-detail/C25744.html) (10 kΩ), [C25756](https://www.lcsc.com/product-detail/C25756.html) (15 kΩ), [C25768](https://www.lcsc.com/product-detail/C25768.html) (22 kΩ), [C25792](https://www.lcsc.com/product-detail/C25792.html) (47 kΩ), [C25741](https://www.lcsc.com/product-detail/C25741.html) (100 kΩ) |

## Firmware and enclosure

| Document | Use | Link |
|---|---|---|
| `debugprobe` source code | Pin modes (`PROBE_IO_OEN`), reset, LEDs | [GitHub](https://github.com/raspberrypi/debugprobe) |
| Arm CMSIS-DAP | Protocol of the probe | [GitHub](https://github.com/ARM-software/CMSIS-DAP) |
| Hammond 1551K, drawing of 31.08.2023 | PCB shape and mounting holes | [Hammond PDF](https://www.hammfg.com/files/parts/pdf/1551KBK.pdf) |
