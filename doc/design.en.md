# Circuit description

English | [Italiano](design.it.md)

aDAPt-ably is a CMSIS-DAP probe: a carrier board for the Waveshare **RP2040-Zero** module (or the **RP2350-Zero**, or a clone), with the [`debugprobe`](https://github.com/raspberrypi/debugprobe) firmware of Raspberry Pi. This document describes the circuit and the reasons for each design decision. The components and their alternatives are in [component-selection.en.md](component-selection.en.md). The origin of each block is in [provenance.en.md](provenance.en.md).

Schematic: [`aDAPt-ably/aDAPt-ably.pdf`](../aDAPt-ably/aDAPt-ably.pdf). Block diagram: [block-diagram.en.svg](block-diagram.en.svg), in Italian [block-diagram.it.svg](block-diagram.it.svg).

**Status:** the hardware design is complete. The first prototype operates in SWD with a target at 3.3 V. "Bench checks" gives the results and the items that are still open.

## Range of use

- **Targets from 1.65 V to 3.6 V** (VTref), SWD. **JTAG and SWO** are available in the hardware, but the firmware does not support them yet. The probe does not support 5 V targets: the translators have an absolute maximum of 4.6 V, and 5 V causes damage to them.
- **The probe does not supply power to the target.** VTref is only a voltage reference for the target side of the translators.
- **Connect one target at a time:** J2 (10 pins) and J3 (20 pins) are in parallel.
- **The probe is not isolated:** the ground of the target connects to the ground of the PC (refer to "Noisy targets and isolation").

## Structure

```
USB-C ── RP2040-Zero module ── 74AVC4T245 translators ── 100 Ω ── ESD ── J2 (10 pins) / J3 (20 pins)
          │ RP2040 or RP2350, flash,        ▲
          │ crystal, 3.3 V LDO              └─ VTref from the target
          └─ +3V3 to the carrier
```

The module has the USB-C connector, the microcontroller, the flash, the crystal, the 3.3 V regulator and the BOOT and RESET buttons. The carrier only has the part towards the target. This part comes from [Probe-ably](https://github.com/mastupristi/Probe-ably), the FT2232H probe of the same author: level translators with fixed direction, series resistors, ESD protection, reset, target detection and the two connectors.

Side A of the translators is at 3.3 V. VTref supplies side B, thus the signal levels to the target follow the target voltage. The module never connects directly to the target.

## Module and mounting

- **Only the 23 castellated pins on the edges** are used. The RP2040-Zero and the RP2350-Zero have the same dimensions (18 × 23.5 mm) and the same edge pins. The pads under the module are different, and the carrier does not use them. Thus both modules fit. The firmware is compiled separately for each chip.
- **GP16** controls the WS2812 LED on the module. The carrier does not use it.
- **The module has components on its bottom side.** For this reason, the carrier has a **milled slot** under the module, open on the USB side. The board edge on that side is flush with the USB edge of the module.
- **Two ways to mount the module** (the same footprint):
  1. **Castellated, flat over the slot.** The module sits on the carrier, and you solder each half-hole by hand on its pad. The pads extend 1.2 mm out of the module edge for the soldering iron.
  2. **On 2.54 mm pin headers.** Each module hole has a plated hole on the carrier under it. With female headers, you can change the module.
- The SWD port of the RP2040 is not on the edge pins: you cannot debug the probe itself through the carrier. The firmware loads over USB (UF2 file, BOOT button).

## Pin assignment

| GPIO | Signal | Function | Resistor on the carrier |
|---|---|---|---|
| GP0 | DBG_TX | `uart0` TX: log of the firmware, test point TP9 | - |
| GP1 | DBG_RX | `uart0` RX, test point TP10 | R6, 10 kΩ pull-up |
| GP2, GP3, GP6 | - | Not used | - |
| GP4, GP5 | - | Not connected: UART bridge of `debugprobe` (`uart1`), not available in this revision | - |
| GP7 | nOE_GP7 | Optional control of nOE_MAIN, through R1 (not fitted) | R32, 10 kΩ pull-up |
| GP8 | NRST_OUT | Target reset, through U10 | R5, 10 kΩ pull-up |
| GP9 | SWDIOEN | OE of the SWDIO write channel (U6, group 1), active low | R34, 10 kΩ pull-up |
| GP10 | TCK_A | SWCLK / TCK | R37, 4.7 kΩ pull-down |
| GP11 | SWDIO_WR_A | SWDIO write / TMS | R39, 4.7 kΩ pull-down |
| GP12 | SWDIO_RD_A | SWDI: SWDIO read | R13, 10 kΩ pull-up |
| GP13 | TDO_A | TDO / SWO (also `uart0` RX) | R12, 10 kΩ pull-up |
| GP14 | TDI_A | TDI | R38, 4.7 kΩ pull-down |
| GP15 | NOE_JTAG | OE of the TDI channel (U6, group 2), active low | R33, 10 kΩ pull-up |
| GP26 | TGT_SENSE | Target detection, low = target present | R43, 10 kΩ pull-up |
| GP27 | - | LED D3, USB connected | R35, 1.2 kΩ |
| GP28 | - | LED D4, debugger connected | R40, 4.7 kΩ |
| GP29 | - | LED D2, target running | R4, 4.7 kΩ |

- **GP9-GP12 are consecutive, in this order:** SWDIOEN, SWCLK, SWDIO, SWDI. This is the `PROBE_IO_OEN` mode of `debugprobe` (`PROBE_PIN_OFFSET 9`). The PIO program drives SWDIOEN and SWCLK with side-set, thus the order is not a free choice.
- **GP13 for TDO/SWO:** it can be the RX input of `uart0` on both chips. SWO in UART mode can then use the UART hardware.
- The signals to the target are on the short edge of the module, opposite to the USB-C connector, towards the target connectors.

## Translators and signal paths

There are two SN74AVC4T245 (U5, U6). **Each direction has its own channel, and the DIR pins have fixed connections.** Thus there is no direction logic and no contention on the module side.

| Chip | Channel | Signal | J2 pin | Direction | OE |
|---|---|---|---|---|---|
| U5 | 1A1 → 1B1 | TCK/SWCLK | 4 | to the target | nOE_MAIN |
| U5 | 1A2 → 1B2 | spare: input to ground, output open | - | - | nOE_MAIN |
| U5 | 2B1 → 2A1 | SWDIO read (SWDI) | 2 | to the probe | nOE_MAIN |
| U5 | 2B2 → 2A2 | TDO/SWO | 6 | to the probe | nOE_MAIN |
| U6 | 1A1 → 1B1 | SWDIO write, TMS in JTAG mode | 2 | to the target | SWDIOEN (GP9) |
| U6 | 1A2 → 1B2 | spare: input to ground, output open | - | - | SWDIOEN (GP9) |
| U6 | 2A1 → 2B1 | spare: input to ground, output open | - | - | nOE_JTAG (GP15) |
| U6 | 2A2 → 2B2 | TDI | 8 | to the target | nOE_JTAG (GP15) |

- **Bidirectional SWDIO:** SWDIO uses two channels, one for each direction. The read channel (U5) is on when a target is present. The write channel (U6) is on only when SWDIOEN is low: `debugprobe` controls it in the `PROBE_IO_OEN` mode. No chip changes its direction: the probe only turns off an output.
- **Pin 2 of the connector (TMS/SWDIO):** two channels connect to this pin, each with its own 100 Ω resistor (R20 write, R17 read). In JTAG mode, the write channel carries TMS.
- **No data return selector:** Probe-ably needs an analog switch because the FT2232H has only one data input (TDO). Here SWDI (GP12) and TDO (GP13) are two separate GPIOs.
- **TDI has its own OE (nOE_JTAG):** in SWD mode, pin 8 stays in high impedance. A target that uses JTDI as a GPIO does not see a driven pin.
- **Spare channels:** the unused inputs are connected to ground and the unused outputs stay open, as the TI datasheet recommends.
- **Without a target:** R28 (100 kΩ) keeps VTref at 0 V. When a supply is at 0 V, the 74AVC4T245 sets both ports to high impedance.
- **100 Ω series resistors** are on all the signals to the target (R15-R17, R19, R20, and R30 on nRESET). If a pin has a short circuit to 3.6 V, the current stays below 36 mA, in the ±50 mA absolute maximum of the outputs.
- **ESD:** two TPD4E02B04 (U8, U9) are on the connector side of all the lines, VTref included. Standoff 3.6 V, 0.25 pF.

### nOE_MAIN

nOE_MAIN enables U5: TCK to the target, TDO and SWDIO read to the probe. Two 0 Ω resistors select its source. Fit only one:

- **R2 (fitted):** from the collector of the target detection (TGT_SENSE). U5 turns on when a target is connected, with no firmware code. TCK is then driven low (R37) also when the probe is not in use.
- **R1 (not fitted):** from GP7. The firmware can then turn on U5 only during a debug session, and keep the lines in high impedance at other times, as CMSIS-DAP recommends. This needs code in the board configuration of the firmware.

### Resistors on the target-side nodes

The inputs of the 74AVC4T245 are always active, also on the disabled side. Do not let them float. Each B node has a 100 kΩ resistor, and each A node has a resistor to a defined level:

| Node | Resistor | To | Reason |
|---|---|---|---|
| TCK, TDO, side B | R21, R22, 100 kΩ | GND | Low idle level |
| SWDIO read, TDI, side B | R23, R25, 100 kΩ | VTREF | IEEE 1149.1 and SWD specify these signals at 1 when no device drives them. A pull-down would fight with the pull-up of the target |
| SWDIO write, side B | R26 | - | **Not fitted:** pin 2 joins the two nodes, thus R23 is sufficient |
| TCK, SWDIO write, TDI, side A | R37-R39, 4.7 kΩ | GND | Before the firmware starts, the GPIOs are inputs. The resistors prevent floating inputs on the translators |
| TDO, SWDIO read, side A | R12, R13, 10 kΩ | +3V3 | When U5 is off, the GPIO inputs do not float |
| nOE_GP7, SWDIOEN, nOE_JTAG | R32-R34, 10 kΩ | +3V3 | The translators stay off until the firmware starts |

- **Values for the RP2350 (erratum E9):** on the RP2350 stepping A2, an input with a weak pull-down can stay at approximately 2.2 V. A pull-down must be 8.2 kΩ or less, and a pull-up operates normally. For this reason, the pull-downs on the GPIOs are 4.7 kΩ, and the inputs that can float have pull-ups.
- **At power-up** the GPIOs have the internal pull-down on (RP2040: 50-80 kΩ; RP2350: 36-113 kΩ). Against the minimum 36 kΩ, a 10 kΩ pull-up gives 2.58 V, above the 2 V high level of the OE inputs.
- Side B never has a pull-up to +3V3. Without a target, such a pull-up would supply power to the target through its pins. A 100 kΩ resistor is weak enough to have no effect on the target. The tests with a target at 3.3 V found no problem.

## Target reset

nRESET (pin 10) is open-drain. GP8 controls a **74LVC1G07** (U10), an open-drain buffer that does not invert, supplied from +3V3. The output goes to the connector through R30 (100 Ω) and the ESD part. R36 (22 kΩ to VTREF) is the pull-up. The probe never drives the reset line high.

- **Why a buffer that does not invert:** the standard code of `debugprobe` uses the reset GPIO as an open-drain pin: output low to assert, input to release. The BSS138 of Probe-ably inverts, thus it would need a firmware change. With the 74LVC1G07, the standard code operates.
- **R5 (10 kΩ pull-up on GP8):** at power-up and in BOOTSEL mode, the internal pull-down of GP8 is on. Without R5, the target would stay in reset. With R5, the input of U10 is at 2.58 V or more (high level), and the reset stays released.
- The output of the 74LVC1G07 has no diode to its supply. A target with power and a probe without power do not exchange current through this line.
- The firmware reads the level of GP8, not the real reset line of the target.

## Target detection

An NPN transistor (Q2, MMBT3904) reads VTref. R41 (47 kΩ) connects VTREF to the base, R42 (100 kΩ) connects the base to ground, and R43 (10 kΩ) connects the collector to +3V3. The collector goes to GP26 (`TGT_SENSE`): **low = target present**. With R2 fitted, it also drives nOE_MAIN.

- **R43 is 10 kΩ, not 100 kΩ as in Probe-ably:** the internal pull-down of GP26 is on at power-up (RP2350: down to 36 kΩ). With 100 kΩ, TGT_SENSE would stay at 0.9-1.75 V without a target. With 10 kΩ it is 2.58 V or more.
- With VTref at 1.65 V, the base current is sufficient for saturation with a forced beta of approximately 28. The low level is 0.09 V with VTref at 3.3 V. At 1.65 V it is not measured yet.
- The green LED D5 (with R44, 15 kΩ) connects from +3V3 to the collector of Q2. It comes on when VTref is present.
- GP26 is also the ADC0 input. The firmware could measure the level, but it is not a measurement of VTref.

## VTref

- **R27 (22 Ω)** in series, with C20 and C22 (100 nF) on VTREF: a filter for noise from the target. The footprint of C24 (1 µF) is on the board, but the part is not fitted.
- **R28 (100 kΩ)** to ground keeps VTREF at 0 V without a target.

## LEDs

| LED | Silkscreen | Color | Control | Resistor |
|---|---|---|---|---|
| D1 | 3V3 | green | +3V3 present | R3, 15 kΩ |
| D3 | USB | yellow | GP27, USB connected | R35, 1.2 kΩ |
| D2 | RUN | red | GP29, target running | R4, 4.7 kΩ |
| D4 | DBG | red | GP28, debugger connected | R40, 4.7 kΩ |
| D5 | VTREF | green | VTref present (collector of Q2) | R44, 15 kΩ |

- The three GPIOs are the LED signals that `debugprobe` already has: `PROBE_USB_CONNECTED_LED`, `PROBE_DAP_CONNECTED_LED`, `PROBE_DAP_RUNNING_LED`. They operate when the board configuration defines them.
- The resistors give approximately the same brightness to all the LEDs: the yellow LED is less efficient than the red one, thus it has a lower resistor. The brightness changes much from one LED to another. Examine it on the bench.

## Power supply

- **+3V3 comes from the module** (pin 3, output of its LDO). The carrier has no regulator. The RP2040-Zero has an RT9013-33 (500 mA), and the RP2350-Zero has an ME6217C33. The regulator of a clone can be different.
- **Loads on +3V3:** side A of U5 and U6, U10, the pull-ups, the LEDs and the collector of Q2. Estimate for the full probe, module included: approximately 60 mA. This value is not measured.
- **5V of the module (pin 1)** is not used on the carrier.
- **Bypass:** C19 (U5), C21 (U6) and C23 (U10), 100 nF each, near the supply pins.

## Target connectors

- **J2, 10 pins, 1.27 mm** (Arm 10-pin): 1 VTref, 2 TMS/SWDIO, 3 and 5 GND, 4 TCK/SWCLK, 6 TDO/SWO, 7 key, 8 TDI, 9 GND through R31, 10 nRESET.
- **Pin 9:** it connects to ground through R31 (0 Ω). Remove R31 for compatibility with J-Link, which uses this pin as GNDDetect.
- **J3, 20 pins, 1.27 mm** (Arm Cortex Debug+ETM): pins 1-10 are in parallel with J2. Pins 11 and 13 are not connected. The even pins from 12 to 20 (trace) are not used. Pins 15, 17 and 19 are GND.
- **Orientation:** the notch of the connector goes on the odd-pin side. This is the side of the pin-1 triangle on the silkscreen.

## Firmware

The firmware is `debugprobe` of Raspberry Pi (MIT license), in a fork: the submodule [`firmware/debugprobe`](https://github.com/mastupristi/debugprobe).

- **SWD:** `debugprobe` already has the `PROBE_IO_OEN` mode, made for level translators: SWDIOEN, SWCLK, SWDIO and SWDI on four consecutive GPIOs. The carrier uses this mode without changes to the code, and the tests confirm it.
- **Board configuration:** `include/board_adapt_ably_config.h`, in the `adapt-ably` branch of the fork, with the pins of this document. `PICO_BOARD=waveshare_rp2040_zero` selects it (commands in the [README](../README.md)). The standard builds of `debugprobe` do not match the pins of the carrier. **Do not load the `debug_probe` build:** it drives GP12, and U5 also drives this pin when a target is present.
- **RP2350:** there is no configuration yet. From the source code, `debugprobe` does not enable the input of the SWDI pin in the `PROBE_IO_OEN` mode, and on the RP2350 this input is off after a reset. Correct this first. This is not tested.
- **JTAG:** not available in the firmware: `debugprobe` has `DAP_JTAG 0`. A separate test program confirmed the signals of the board (refer to "Bench checks"). The hardware has TDI (GP14) with its own OE (GP15), TDO (GP13) and TMS on the SWDIO write channel. The plan is a change suitable for the upstream project, after a discussion in [issue #44](https://github.com/raspberrypi/debugprobe/issues/44).
- **SWO:** the hardware is ready (pin 6 to GP13, a `uart0` RX pin), but the firmware does not support SWO.
- **UART bridge to the target:** `debugprobe` has one (USB CDC on GP4/GP5). This revision does not connect it, because the 10-pin connector has no free pin.

## Board

- **Two layers.** The complex part of the circuit is on the module, and the carrier has no USB pair with controlled impedance.
- **Outline:** 74 × 34 mm with two opposite corners cut, the same as Probe-ably: it fits the Hammond 1551K enclosure. Four holes H1-H4, Ø2.7 mm, not plated.
- **Milled slot** under the module: copper stays at least 0.2 mm from the milled edge, the minimum of JLCPCB.
- **Ground:** an exposed copper ring along the board edge, on both sides, with stitching vias; it stops around the module. A ground plane on the bottom side.
- All the components are on the top side. The bottom side has only logos.

## Noisy targets and isolation

**aDAPt-ably is not isolated:** the ground of the target connects to the ground of the PC through the probe and the USB cable.

- **When you need an isolator:** for targets with mains power, with power stages (motors, inverters, switching power supplies), or with a ground at a different potential from the PC ground. In these conditions, the ground loop PC - probe - target carries common-mode currents. Only isolation stops them. If the target operates at dangerous voltages that are not referred to earth, isolation is a safety function. Select an isolator with the correct isolation voltage.
- **How:** put a USB isolator between the PC and the probe. The RP2040 and the RP2350 operate at USB full speed, thus a full-speed isolator (ADuM3160/4160 and similar) does not decrease the speed.
- **Noise on VTref:** R27 with C20 and C22 already filters it. You do not need an isolator for this.

## Bench checks

### Results

First prototype, December 2026: a clone of the RP2040-Zero on pin headers, a NUCLEO-F411RE board (STM32F411) as the target, VTref at 3.3 V. The connection from J2 was a flat cable of 10 cm, an adapter board and jumper wires of 20 cm.

| Item | Result |
|---|---|
| Module solder joints, resistors on the GPIOs | Correct, no short circuits (self-test program) |
| Target detection | TGT_SENSE at 2.7 V without a target, with the internal pull-down of GP26 on, and at 0.09 V with VTref at 3.3 V |
| Translators with fixed DIR | SWDIO write to SWDIO read: 0 errors in 20000 changes. SWDIOEN and nOE_JTAG turn off their channels |
| SWD, pyOCD 0.46.1 | Identification, halt, step, resume, RAM. The 512 KB of flash read correctly |
| SWD, OpenOCD 0.12.0 | Identification, flash read, erase and write: 128 KB of random data read back correctly at 1 MHz and 4 MHz |
| SWCLK frequency | RAM with random data, no errors at all the requested frequencies from 500 kHz to 24 MHz. The real maximum is 15.6 MHz (calculated from the clock of the PIO program, not measured) |
| Reset | The target saw 150 pulses out of 150 (20 ms and 1 ms), and no other resets. Before that, 6 pulses had no effect until the NUCLEO board was disconnected and connected again. The cause is not known: possibly a jumper wire, or the ST-LINK on the NUCLEO board |
| JTAG signals | Tested with a separate program, not with `debugprobe`. IDCODEs `0x4BA00477` and `0x06431041`. In BYPASS, 0 errors in 128000 random bits at each TCK frequency from 100 kHz to 5.3 MHz, the maximum of the program. TDO is valid at the RP2040 40-48 ns after the falling edge of TCK, cables and target included |

### Open items

1. The target detection and the translators with VTref at 1.65 V and at 3.6 V: the low level of TGT_SENSE and nOE_MAIN.
2. The edges and the real frequency of SWCLK and SWDIO, with an oscilloscope.
3. The reset at power-up and in BOOTSEL mode: it must stay released.
4. The voltage and the current on +3V3, and the temperature of the module regulator.
5. The brightness of the LEDs.
6. The USB-C connector at the board edge, and its hole in the enclosure.
7. The castellated mounting of the module over the slot: the fit and the soldering by hand. The original Waveshare module.
8. The RP2350-Zero module.
