# aDAPt-ably

English | [Italiano](README.it.md)

**An open hardware CMSIS-DAP probe: a carrier board for the Waveshare RP2040-Zero module (or the RP2350-Zero), with the `debugprobe` firmware of Raspberry Pi. Target voltage from 1.65 V to 3.6 V, set automatically by VTref.**

![Rendering of aDAPt-ably, top side](img/rendering-castellated_front.png)

## Status

The hardware design is complete, and **the first prototype operates**. It has a clone of the RP2040-Zero on pin headers, and its target was a NUCLEO-F411RE board (STM32F411) at 3.3 V.

- **SWD:** tested with pyOCD and OpenOCD: debug, RAM, flash and target reset.
- **JTAG:** a test program confirmed the signals of the board. The `debugprobe` firmware does not support JTAG yet.
- **Not tested yet:** other target voltages, the castellated mounting, the RP2350-Zero, SWO, and the enclosure.

[doc/design.en.md](doc/design.en.md), "Bench checks", gives the results and the open items.

## Motivation

aDAPt-ably is the sibling of [Probe-ably](https://github.com/mastupristi/Probe-ably), a JTAG/SWD probe with the FTDI FT2232H for the `ftdi` driver of OpenOCD. aDAPt-ably keeps the part of Probe-ably towards the target, and replaces the FT2232H with a small RP2040 module:

- **CMSIS-DAP** is the standard probe protocol of Arm. OpenOCD, pyOCD, probe-rs and many IDEs support it without special drivers.
- **The module has the difficult parts:** USB-C, microcontroller, flash, crystal, 3.3 V regulator. The carrier has only level translators, protection and connectors, thus two layers are sufficient.
- **The firmware is open:** [`debugprobe`](https://github.com/raspberrypi/debugprobe) is the firmware of the Raspberry Pi Debug Probe. It already has a pin mode for level translators.

## Key features

- **RP2040-Zero or RP2350-Zero module**, or a clone. The carrier uses only the 23 castellated pins on the edges, which are the same on the two modules.
- **Two ways to mount the module:** castellated, flat over a milled slot (the module has parts on its bottom side), or on 2.54 mm pin headers.
- **Targets from 1.65 V to 3.6 V.** Two **SN74AVC4T245** dual-supply translators get their target-side supply from VTref. **No jumpers or switches.** The module never connects directly to the target.
- **The probe does not supply power to the target.** VTref is only a voltage reference.
- **SWD** with the `PROBE_IO_OEN` mode of `debugprobe`: one translator channel for each direction of SWDIO, and the firmware enables the write channel.
- **JTAG and SWO are ready in the hardware** (TDI with its own OE, TDO/SWO on a UART RX pin). The firmware does not support them yet.
- **Protection** on all the target signals: 100 Ω series resistors and **TPD4E02B04** ESD arrays, VTref included.
- **Target reset** (nRESET) open-drain, with a **74LVC1G07** buffer that operates with the standard code of `debugprobe`.
- **Target detection:** a transistor reads VTref. The firmware can read the result, and a green LED shows it. The same signal enables the translators.
- **LEDs:** 3.3 V, USB connected, target running, debugger connected, VTref present.
- **Two target connectors, 1.27 mm, in parallel:** Arm 10-pin (J2) and Arm Cortex Debug+ETM 20-pin (J3).
- **Debug UART** of the firmware on two test points (TP9 TX, TP10 RX).
- **Hammond 1551K** enclosure: the PCB is 74 × 34 mm, the same outline as Probe-ably.
- Every symbol has the fields for **JLCPCB assembly** (LCSC code, manufacturer part number).

## Block diagram

![Block diagram](doc/block-diagram.en.svg)

## Target connectors

J2 (10 pins) and J3 (20 pins) are in parallel. **Connect one target at a time.**

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | VTref | 2 | TMS / SWDIO |
| 3 | GND | 4 | TCK / SWCLK |
| 5 | GND | 6 | TDO / SWO |
| 7 | key, not connected | 8 | TDI |
| 9 | GND through R31 (0 Ω) | 10 | nRESET |

- **J3:** pins 1-10 are the same as J2. Pins 11 and 13 are not connected. The trace pins (12, 14, 16, 18, 20) are not used. Pins 15, 17 and 19 are GND.
- **Pin 9:** remove R31 for compatibility with J-Link, which uses this pin as GNDDetect.
- **Orientation:** the notch of the connector is on the odd-pin side, the side of the pin-1 triangle on the silkscreen.
- **Do not connect 5 V targets.** The translators have an absolute maximum of 4.6 V.

## Firmware

The firmware is a fork of `debugprobe`, in the submodule [`firmware/debugprobe`](https://github.com/mastupristi/debugprobe). Clone this repository with `git clone --recursive`, or get the submodules later:

```
git submodule update --init --recursive
```

**Ready to load:** the UF2 file for the RP2040-Zero is in the [releases](https://github.com/mastupristi/aDAPt-ably/releases).

The `adapt-ably` branch of the fork has the board configuration for aDAPt-ably, with SWD in the `PROBE_IO_OEN` mode. To compile it, use pico-sdk 2.3 and the Arm GNU toolchain (`arm-none-eabi`):

```
cmake -S firmware/debugprobe -B firmware/build -DPICO_BOARD=waveshare_rp2040_zero -DPICO_SDK_PATH=/path/to/pico-sdk
cmake --build firmware/build
```

The result is `firmware/build/debugprobe_on_waveshare_rp2040_zero.uf2`.

- **Do not load the standard builds of `debugprobe`:** their pins do not match the carrier. The `debug_probe` build drives GP12, which is an output of a translator here.
- **RP2350-Zero:** there is no configuration yet.
- **Next:** JTAG, as a change suitable for the upstream project (discussion in [debugprobe issue #44](https://github.com/raspberrypi/debugprobe/issues/44)). SWO later.
- To load the firmware, keep the BOOT button of the module pushed while you connect the USB cable, then copy the UF2 file to the disk that appears. The SWD port of the module is not on the carrier.

**To use the probe** with pyOCD or OpenOCD, read [doc/usage.en.md](doc/usage.en.md).

## Mounting the module

- **Castellated (default):** put the module flat on the carrier, with its USB edge at the board edge. Solder each half-hole by hand on its pad: the pads extend 1.2 mm out of the module. The parts on the bottom side of the module go into the milled slot.
- **Pin headers:** solder 2.54 mm headers (1 × 9, 1 × 9, 1 × 5) in the plated holes. With female headers you can change the module, for example from RP2040-Zero to RP2350-Zero.
- **Clones:** before you solder, examine the dimensions and the pins against the Waveshare module.

## Manufacturing (JLCPCB)

The files for JLCPCB are in [`aDAPt-ably/production/`](aDAPt-ably/production/):

- [`aDAPt-ably_RP2040-Zero_CMSIS-DAP_probe_carrier_1.0.zip`](aDAPt-ably/production/aDAPt-ably_RP2040-Zero_CMSIS-DAP_probe_carrier_1.0.zip): Gerber and drill files, ready to upload;
- [`bom.csv`](aDAPt-ably/production/bom.csv): bill of materials with the LCSC codes;
- [`positions.csv`](aDAPt-ably/production/positions.csv): component positions for the assembly (top side only).

Two layers, with a milled slot under the module (an inner outline, open on the USB side). JLCPCB assembles all the SMD components, connectors included. **The module (A1) is not in the BOM:** buy it separately and solder it by hand. It is in `positions.csv`, without a BOM line: JLCPCB does not place it. **Not fitted:** R1, R26 and C24 (refer to [doc/component-selection.en.md](doc/component-selection.en.md)).

Assembly drawing: [`aDAPt-ably/aDAPt-ably-assembly.pdf`](aDAPt-ably/aDAPt-ably-assembly.pdf).

## 3D model of the module

Waveshare publishes the STEP model of the RP2040-Zero without a license, thus it is not in this repository. To see the module in the KiCad 3D viewer, download it as [`aDAPt-ably/3dModels/README.md`](aDAPt-ably/3dModels/README.md) tells. The renderings in this page include it.

![Rendering of aDAPt-ably, bottom side](img/rendering-castellated_rear.png)

## Documentation

| Document | Contents |
|---|---|
| [doc/usage.en.md](doc/usage.en.md) | How to debug a Cortex-M through SWD with pyOCD and OpenOCD: connections, commands, problems |
| [doc/design.en.md](doc/design.en.md) | The circuit, the reasons for each decision, pin assignment, firmware, bench checks |
| [doc/component-selection.en.md](doc/component-selection.en.md) | Components, reasons and alternatives with LCSC codes, enclosure |
| [doc/provenance.en.md](doc/provenance.en.md) | The reference design or document of each block, and the confidence level |
| [doc/datasheets.en.md](doc/datasheets.en.md) | Datasheets used, with links to the official sources |

Each document is also available in Italian (`.it.md`).

## Repository contents

- [`aDAPt-ably/`](aDAPt-ably/): KiCad 10 project (schematic, PCB, local libraries), schematic PDF [`aDAPt-ably.pdf`](aDAPt-ably/aDAPt-ably.pdf), assembly drawing [`aDAPt-ably-assembly.pdf`](aDAPt-ably/aDAPt-ably-assembly.pdf);
- [`aDAPt-ably/production/`](aDAPt-ably/production/): JLCPCB files;
- [`aDAPt-ably/3dModels/`](aDAPt-ably/3dModels/): 3D models of the connectors, with their sources and licenses;
- [`doc/`](doc/): documentation and block diagram;
- [`firmware/debugprobe`](https://github.com/mastupristi/debugprobe): the firmware, a submodule.

## Design tools

KiCad 10.0. pico-sdk 2.3 for the firmware.

## License

The hardware is licensed under the **CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S v2)**. Refer to the [LICENSE](LICENSE) file. The firmware in `firmware/debugprobe` keeps the MIT license of `debugprobe`. The third-party 3D models in `aDAPt-ably/3dModels/` have their own licenses: refer to [their README](aDAPt-ably/3dModels/README.md).

## Acknowledgments

- [debugprobe](https://github.com/raspberrypi/debugprobe) of Raspberry Pi: the firmware, with its `PROBE_IO_OEN` mode for level translators;
- [Arm CMSIS-DAP](https://github.com/ARM-software/CMSIS-DAP): the protocol and its reference code;
- [Waveshare RP2040-Zero](https://www.waveshare.com/wiki/RP2040-Zero): the module, its schematic and its STEP model;
- [Probe-ably](https://github.com/mastupristi/Probe-ably): the design of the target side ([doc/provenance.en.md](doc/provenance.en.md) gives the details).

## Contributions

Open an issue or a pull request for errors, suggestions and test results. Results of tests on a real board are particularly useful.
