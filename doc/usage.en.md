# How to use the probe: SWD with pyOCD and OpenOCD

English | [Italiano](usage.it.md)

This document gives the steps to debug an Arm Cortex-M target through SWD with aDAPt-ably. It is for persons and for AI agents: each command stops by itself, unless the text tells that it starts a server.

**Tested** on Linux with a NUCLEO-F411RE (STM32F411RE, Cortex-M4, 3.3 V), pyOCD 0.46.1, OpenOCD 0.12.0 and `arm-none-eabi-gdb` 15.3. For a different target, change the values in "Values to change".

## Rules

- **VTref must be from 1.65 V to 3.6 V. Never connect a 5 V target:** it causes damage to the probe.
- **The probe does not supply the target.** The target must have its own power, and its supply voltage must go to VTref (pin 1).
- **SWD only.** The firmware does not support JTAG and SWO. The probe also shows a serial port on the PC, but the board does not connect it to the target.
- **The probe is not isolated.** For targets with mains power or power stages, read "Noisy targets and isolation" in [design.en.md](design.en.md) first.
- **One debugger at a time** on the target, and one server at a time on the PC: pyOCD and OpenOCD use the same port, 3333.
- The commands `load`, `program` and `erase` change the flash of the target.
- **A halt does not continue from one command to the next:** when pyOCD or OpenOCD ends, the target runs again. Put all the operations on a stopped target in one command, or use a GDB server.

## 1. Connect

Use a 10-pin 1.27 mm cable from J2 to the Arm 10-pin connector of the target, or wires:

| J2 pin | Signal | Target | Necessary |
|---|---|---|---|
| 1 | VTref | Supply of the I/O pins | Yes |
| 2 | SWDIO | SWDIO | Yes |
| 3, 5 or 9 | GND | GND | Yes |
| 4 | SWCLK | SWCLK | Yes |
| 10 | nRESET | Reset pin | Recommended: "connect under reset" needs it |

If the target board has its own debugger (for example the ST-LINK of a NUCLEO board), disconnect it from the SWD pins. On a NUCLEO-64 board, remove the two jumpers of CN2.

**Check:** the VTREF LED is on. If it is off, the probe does not see the target and the signals are off.

## 2. Examine the USB connection

```
lsusb -d 2e8a:000c
```

The result must contain `aDAPt-ably (CMSIS-DAP)`. If it does not, load the UF2 file of the [releases](https://github.com/mastupristi/aDAPt-ably/releases): keep the BOOT button of the module pushed while you connect the USB cable, then copy the file to the `RPI-RP2` disk.

- **Linux:** the user needs access to the USB device. The `openocd` package of Debian and Ubuntu installs a rule for this. Without it, write this line in `/etc/udev/rules.d/60-adapt-ably.rules`, then run `sudo udevadm control --reload` and connect the probe again:

  ```
  ATTRS{idVendor}=="2e8a", ATTRS{idProduct}=="000c", MODE="660", GROUP="plugdev", TAG+="uaccess"
  ```

- **Windows:** the firmware tells Windows to use the WinUSB driver, thus no driver installation is necessary. This is not tested.

## Values to change

| Value | In the examples | How to find it |
|---|---|---|
| `UID` | `UID` | Serial number of the probe, 16 hexadecimal digits: `pyocd list` |
| pyOCD target | `stm32f411retx` | `pyocd pack find stm32f411` |
| OpenOCD target | `target/stm32f4x.cfg` | Files in the `target` folder of the OpenOCD scripts |
| Program | `firmware.elf` | Output of your build |

With only one probe on the PC, `-u UID` (pyOCD) and `adapter serial UID` (OpenOCD) are not necessary. With more probes, always use them.

## 3a. pyOCD

Install it one time. The package of the Linux distribution can be too old, thus use a virtual environment:

```
python3 -m venv ~/pyocd-venv
~/pyocd-venv/bin/pip install pyocd
export PATH=~/pyocd-venv/bin:$PATH
pyocd pack install stm32f411retx
```

`pack install` downloads the support for the target, flash algorithm included. Without internet access, get the `.pack` file of the manufacturer and add `--pack FILE.pack` to each command.

**Do not use the generic target `cortex_m` to write the flash.** It needs no pack and it is sufficient for memory, registers, halt and step, but `load` answers `programmed` with no error and **writes nothing**.

```
# Find the probe
pyocd list
# Connect without stopping the program, and read the status and a word of memory
pyocd cmd -u UID -t stm32f411retx -c status -c "read32 0xE0042000"
# Stop, read a register, start again
pyocd cmd -u UID -t stm32f411retx -c halt -c "reg pc" -c go
# Write the flash, then reset and run
pyocd load -u UID -t stm32f411retx firmware.elf
# The same with a binary file
pyocd load -u UID -t stm32f411retx --base-address 0x08000000 firmware.bin
# Reset
pyocd reset -u UID -t stm32f411retx
# GDB server on port 3333. It stops when GDB disconnects (add --persist to keep it on)
pyocd gdbserver -u UID -t stm32f411retx
```

- **SWCLK frequency:** `-f 4000000` (in Hz). The default is 1 MHz.
- **Connect under reset:** `-M under-reset`.

## 3b. OpenOCD

The order of the options is important: interface, transport, target, then the other commands.

```
# Connect, show the target, stop OpenOCD
openocd -f interface/cmsis-dap.cfg -c "transport select swd" -f target/stm32f4x.cfg -c "adapter serial UID" -c init -c targets -c shutdown
# Write the flash, verify, reset and run
openocd -f interface/cmsis-dap.cfg -c "transport select swd" -f target/stm32f4x.cfg -c "adapter serial UID" -c "program firmware.elf verify reset exit"
# GDB server on port 3333. It stays on until you stop it
openocd -f interface/cmsis-dap.cfg -c "transport select swd" -f target/stm32f4x.cfg -c "adapter serial UID"
```

A correct connection shows `SWD DPIDR 0x2ba01477` and `Cortex-M4 r0p1 processor detected` (the values change with the target).

- **SWCLK frequency:** `-c "adapter speed 4000"` (in kHz), after the target file.
- **Connect under reset:** `-c "reset_config srst_only srst_nogate connect_assert_srst"`, after the target file.
- **Binary file:** `program firmware.bin 0x08000000 verify reset exit`.

## 4. Debug with GDB

Start one of the two servers, then:

```
arm-none-eabi-gdb firmware.elf
(gdb) target extended-remote :3333
(gdb) monitor reset halt
(gdb) load
(gdb) monitor reset halt
(gdb) break main
(gdb) continue
```

Then use the usual commands: `next`, `step`, `backtrace`, `print variable`, `info registers`. At the end, `monitor reset` (pyOCD) or `monitor reset run` (OpenOCD), then `detach` and `quit`.

Without a terminal, put the commands in a file and run `arm-none-eabi-gdb -q -batch -x commands.gdb firmware.elf`. Set a time limit: `continue` does not return if the program does not reach the breakpoint.

An IDE connects to the same port. Do not start a second server if the IDE starts its own.

## If it does not operate

| Symptom | Do this |
|---|---|
| `lsusb` does not show the probe | Use a USB cable with data wires. If a disk with the name `RPI-RP2` appears, the module waits for a firmware file: load the firmware |
| `lsusb` shows the probe, but `pyocd list` does not, or OpenOCD gives `unable to find a matching CMSIS-DAP device` | Give the user access to the USB device (step 2). Stop the other programs that use the probe. Examine the `UID` |
| `No ACK` (pyOCD) or `cannot read IDR` (OpenOCD) | The target does not answer. Examine, in this order: VTREF LED on, GND, SWDIO and SWCLK not exchanged, no other debugger on the same pins. Then decrease the frequency to 100 kHz, then connect under reset |
| It operates only sometimes, or the reset has no effect | Examine the wires, and make them shorter. Disconnect the target from its power, then connect it again |
| The program of the target turns off the SWD pins, or goes to sleep | Connect under reset. The nRESET wire is necessary |
| pyOCD does not know the target, or the flash does not change after `load` | Install the pack, and use the full name of the target, not `cortex_m` |
| The wrong board answers | More than one probe is connected: give the `UID` |
| Port 3333 is not free | Another server is on: stop it, or use `-p PORT` (pyOCD) or `-c "gdb_port PORT"` (OpenOCD) |

## Test limits

- **Speed:** RAM access has no errors up to 24 MHz requested (15.6 MHz real, calculated). The flash was written at a maximum of 4 MHz. Start at 1 MHz with long wires.
- **Not tested yet:** other targets, VTref different from 3.3 V, Windows, macOS. The other results are in [design.en.md](design.en.md), "Bench checks".
