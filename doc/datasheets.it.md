# Datasheet

[English](datasheets.en.md) | Italiano

Questo documento elenca i documenti usati per progettare la scheda, con i link alle fonti ufficiali. I PDF non sono nel repository: il copyright dei costruttori non ne permette la distribuzione. [component-selection.it.md](component-selection.it.md) descrive i componenti scelti, con i motivi e le alternative.

La colonna "Documento" indica la revisione letta durante il progetto. Se il costruttore pubblica una revisione più nuova, controllare le differenze prima di cambiare il circuito.

## Modulo

| Rif. | Componente | Documento | Fonte |
|---|---|---|---|
| A1 | Raspberry Pi RP2040 | RP2040 Datasheet, build 2026-11-19, versione 4c5ccacb2c2f | [PDF Raspberry Pi](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf) |
| A1 | Raspberry Pi RP2350 | RP2350 Datasheet, build 2026-11-19, versione f6dffdf503a8 (errata E9) | [PDF Raspberry Pi](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf) |
| A1 | Waveshare RP2040-Zero | Pagina wiki, schema, modello STEP (2022-01-08) | [Wiki](https://www.waveshare.com/wiki/RP2040-Zero), [schema](https://files.waveshare.com/upload/4/4c/RP2040_Zero.pdf), [STEP](https://files.waveshare.com/upload/f/f7/RP2040_Zero_stp.zip) |
| A1 | Waveshare RP2350-Zero | Pagina wiki, schema | [Wiki](https://www.waveshare.com/wiki/RP2350-Zero), [schema](https://files.waveshare.com/wiki/RP2350-Zero/RP2350_Zero.pdf) |
| - | Richtek RT9013-33, regolatore del RP2040-Zero | Datasheet LCSC | [LCSC C47773](https://www.lcsc.com/product-detail/C47773.html) |

## Circuiti integrati

| Rif. | Componente | Documento | Costruttore | LCSC |
|---|---|---|---|---|
| U5, U6 | TI SN74AVC4T245PW | SCES576I | [Pagina TI](https://www.ti.com/product/SN74AVC4T245), [datasheet](https://www.ti.com/lit/ds/symlink/sn74avc4t245.pdf) | [C81461](https://www.lcsc.com/product-detail/C81461.html) |
| U8, U9 | TI TPD4E02B04DQAR | SLVSD85B | [Pagina TI](https://www.ti.com/product/TPD4E02B04), [datasheet](https://www.ti.com/lit/ds/symlink/tpd4e02b04.pdf) | [C106794](https://www.lcsc.com/product-detail/C106794.html) |
| U10 | TI SN74LVC1G07DBVR | SCES296AG | [Pagina TI](https://www.ti.com/product/SN74LVC1G07), [datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g07.pdf) | [C7829](https://www.lcsc.com/product-detail/C7829.html) |

## Transistor e LED

| Rif. | Componente | Documento | LCSC |
|---|---|---|---|
| Q2 | hongjiacheng MMBT3904 | Rev. 2.0 | [C7420353](https://www.lcsc.com/product-detail/C7420353.html) |
| D1, D5 | KENTO KT-0805G, verde | Datasheet LCSC | [C2297](https://www.lcsc.com/product-detail/C2297.html) |
| D2, D4 | KENTO KT-0603R, rosso | Datasheet LCSC | [C2286](https://www.lcsc.com/product-detail/C2286.html) |
| D3 | NationStar NCD0603Y2, giallo | Datasheet LCSC, rev. A.0 | [C89811](https://www.lcsc.com/product-detail/C89811.html) |

## Connettori

| Rif. | Componente | Documento | LCSC |
|---|---|---|---|
| J2 | hanxia HX JN1.27-2x5 TP H4.9 | Disegno LCSC | [C42372555](https://www.lcsc.com/product-detail/C42372555.html) |
| J3 | hanxia HX JN1.27-2x10 TP H4.9 | Disegno LCSC | [C42455947](https://www.lcsc.com/product-detail/C42455947.html) |

## Passivi

Per resistenze e condensatori bastano i dati della pagina LCSC.

| Componente | LCSC |
|---|---|
| Samsung CL05B104KO5NNNC, 100 nF 16 V X7R 0402 | [C1525](https://www.lcsc.com/product-detail/C1525.html) |
| Samsung CL05A105KA5NQNC, 1 µF 25 V X5R 0402 (non montato) | [C52923](https://www.lcsc.com/product-detail/C52923.html) |
| UNI-ROYAL 0402WGF, resistenze 0402 1% | [C17168](https://www.lcsc.com/product-detail/C17168.html) (0 Ω), [C25092](https://www.lcsc.com/product-detail/C25092.html) (22 Ω), [C25076](https://www.lcsc.com/product-detail/C25076.html) (100 Ω), [C25862](https://www.lcsc.com/product-detail/C25862.html) (1,2 kΩ), [C25900](https://www.lcsc.com/product-detail/C25900.html) (4,7 kΩ), [C25744](https://www.lcsc.com/product-detail/C25744.html) (10 kΩ), [C25756](https://www.lcsc.com/product-detail/C25756.html) (15 kΩ), [C25768](https://www.lcsc.com/product-detail/C25768.html) (22 kΩ), [C25792](https://www.lcsc.com/product-detail/C25792.html) (47 kΩ), [C25741](https://www.lcsc.com/product-detail/C25741.html) (100 kΩ) |

## Firmware e contenitore

| Documento | Uso | Link |
|---|---|---|
| Codice sorgente di `debugprobe` | Modi dei pin (`PROBE_IO_OEN`), reset, LED | [GitHub](https://github.com/raspberrypi/debugprobe) |
| Arm CMSIS-DAP | Protocollo della sonda | [GitHub](https://github.com/ARM-software/CMSIS-DAP) |
| Hammond 1551K, disegno del 31.08.2023 | Forma del PCB e fori di fissaggio | [PDF Hammond](https://www.hammfg.com/files/parts/pdf/1551KBK.pdf) |
