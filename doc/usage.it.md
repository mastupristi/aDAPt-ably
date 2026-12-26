# Come usare la sonda: SWD con pyOCD e OpenOCD

[English](usage.en.md) | Italiano

Questo documento dà i passi per fare il debug di un target Arm Cortex-M via SWD con aDAPt-ably. È per persone e per agenti AI: ogni comando finisce da solo, a meno che il testo non dica che avvia un server.

**Provato** su Linux con una NUCLEO-F411RE (STM32F411RE, Cortex-M4, 3,3 V), pyOCD 0.46.1, OpenOCD 0.12.0 e `arm-none-eabi-gdb` 15.3. Per un target diverso, cambiare i valori di "Valori da cambiare".

## Regole

- **VTref deve essere tra 1,65 V e 3,6 V. Non collegare mai un target a 5 V:** danneggia la sonda.
- **La sonda non alimenta il target.** Il target deve avere la sua alimentazione, e la sua tensione deve arrivare a VTref (pin 1).
- **Solo SWD.** Il firmware non supporta JTAG e SWO. Sul PC la sonda mostra anche una porta seriale, ma la scheda non la collega al target.
- **La sonda non è isolata.** Per target alimentati da rete o con stadi di potenza, leggere prima "Target rumorosi e isolamento" in [design.it.md](design.it.md).
- **Un debugger alla volta** sul target, e un server alla volta sul PC: pyOCD e OpenOCD usano la stessa porta, 3333.
- I comandi `load`, `program` ed `erase` cambiano la flash del target.
- **Un halt non dura da un comando all'altro:** quando pyOCD od OpenOCD finiscono, il target riparte. Mettere tutte le operazioni sul target fermo in un solo comando, oppure usare un server GDB.

## 1. Collegare

Usare un cavo a 10 poli passo 1,27 mm da J2 al connettore Arm a 10 poli del target, oppure dei fili:

| Pin J2 | Segnale | Target | Necessario |
|---|---|---|---|
| 1 | VTref | Alimentazione dei pin di I/O | Sì |
| 2 | SWDIO | SWDIO | Sì |
| 3, 5 o 9 | GND | GND | Sì |
| 4 | SWCLK | SWCLK | Sì |
| 10 | nRESET | Pin di reset | Consigliato: serve per la connessione sotto reset |

Se la scheda del target ha un suo debugger (per esempio l'ST-LINK di una NUCLEO), scollegarlo dai pin SWD. Su una NUCLEO-64, togliere i due ponticelli di CN2.

**Controllo:** il LED VTREF è acceso. Se è spento, la sonda non vede il target e i segnali sono spenti.

## 2. Controllare il collegamento USB

```
lsusb -d 2e8a:000c
```

Il risultato deve contenere `aDAPt-ably (CMSIS-DAP)`. Se non è così, caricare il file UF2 delle [release](https://github.com/mastupristi/aDAPt-ably/releases): tenere premuto il pulsante BOOT del modulo mentre si collega il cavo USB, poi copiare il file sul disco `RPI-RP2`.

- **Linux:** l'utente deve avere accesso al dispositivo USB. Il pacchetto `openocd` di Debian e Ubuntu installa una regola per questo. Senza, scrivere questa riga in `/etc/udev/rules.d/60-adapt-ably.rules`, poi eseguire `sudo udevadm control --reload` e ricollegare la sonda:

  ```
  ATTRS{idVendor}=="2e8a", ATTRS{idProduct}=="000c", MODE="660", GROUP="plugdev", TAG+="uaccess"
  ```

- **Windows:** il firmware dice a Windows di usare il driver WinUSB, quindi non serve installare driver. Non è provato.

## Valori da cambiare

| Valore | Negli esempi | Come trovarlo |
|---|---|---|
| `UID` | `UID` | Numero di serie della sonda, 16 cifre esadecimali: `pyocd list` |
| Target di pyOCD | `stm32f411retx` | `pyocd pack find stm32f411` |
| Target di OpenOCD | `target/stm32f4x.cfg` | File nella cartella `target` degli script di OpenOCD |
| Programma | `firmware.elf` | Risultato della propria compilazione |

Con una sola sonda sul PC, `-u UID` (pyOCD) e `adapter serial UID` (OpenOCD) non servono. Con più sonde, usarli sempre.

## 3a. pyOCD

Si installa una volta sola. Il pacchetto della distribuzione Linux può essere troppo vecchio, quindi usare un ambiente virtuale:

```
python3 -m venv ~/pyocd-venv
~/pyocd-venv/bin/pip install pyocd
export PATH=~/pyocd-venv/bin:$PATH
pyocd pack install stm32f411retx
```

`pack install` scarica il supporto per il target, compreso l'algoritmo della flash. Senza accesso a internet, procurarsi il file `.pack` del costruttore e aggiungere `--pack FILE.pack` a ogni comando.

**Non usare il target generico `cortex_m` per scrivere la flash.** Non vuole un pack e va bene per memoria, registri, halt e step, ma `load` risponde `programmed` senza errori e **non scrive niente**.

```
# Trova la sonda
pyocd list
# Si collega senza fermare il programma, legge lo stato e una parola di memoria
pyocd cmd -u UID -t stm32f411retx -c status -c "read32 0xE0042000"
# Ferma, legge un registro, riparte
pyocd cmd -u UID -t stm32f411retx -c halt -c "reg pc" -c go
# Scrive la flash, poi reset e avvio
pyocd load -u UID -t stm32f411retx firmware.elf
# Lo stesso con un file binario
pyocd load -u UID -t stm32f411retx --base-address 0x08000000 firmware.bin
# Reset
pyocd reset -u UID -t stm32f411retx
# Server GDB sulla porta 3333. Finisce quando GDB si scollega (--persist per tenerlo acceso)
pyocd gdbserver -u UID -t stm32f411retx
```

- **Frequenza di SWCLK:** `-f 4000000` (in Hz). Il valore predefinito è 1 MHz.
- **Connessione sotto reset:** `-M under-reset`.

## 3b. OpenOCD

L'ordine delle opzioni è importante: interfaccia, trasporto, target, poi gli altri comandi.

```
# Si collega, mostra il target, chiude OpenOCD
openocd -f interface/cmsis-dap.cfg -c "transport select swd" -f target/stm32f4x.cfg -c "adapter serial UID" -c init -c targets -c shutdown
# Scrive la flash, verifica, reset e avvio
openocd -f interface/cmsis-dap.cfg -c "transport select swd" -f target/stm32f4x.cfg -c "adapter serial UID" -c "program firmware.elf verify reset exit"
# Server GDB sulla porta 3333. Resta acceso finché non lo si ferma
openocd -f interface/cmsis-dap.cfg -c "transport select swd" -f target/stm32f4x.cfg -c "adapter serial UID"
```

Una connessione giusta mostra `SWD DPIDR 0x2ba01477` e `Cortex-M4 r0p1 processor detected` (i valori cambiano con il target).

- **Frequenza di SWCLK:** `-c "adapter speed 4000"` (in kHz), dopo il file del target.
- **Connessione sotto reset:** `-c "reset_config srst_only srst_nogate connect_assert_srst"`, dopo il file del target.
- **File binario:** `program firmware.bin 0x08000000 verify reset exit`.

## 4. Debug con GDB

Avviare uno dei due server, poi:

```
arm-none-eabi-gdb firmware.elf
(gdb) target extended-remote :3333
(gdb) monitor reset halt
(gdb) load
(gdb) monitor reset halt
(gdb) break main
(gdb) continue
```

Poi i comandi soliti: `next`, `step`, `backtrace`, `print variabile`, `info registers`. Alla fine `monitor reset` (pyOCD) o `monitor reset run` (OpenOCD), poi `detach` e `quit`.

Senza terminale, mettere i comandi in un file ed eseguire `arm-none-eabi-gdb -q -batch -x comandi.gdb firmware.elf`. Mettere un limite di tempo: `continue` non ritorna se il programma non arriva al breakpoint.

Un IDE si collega alla stessa porta. Non avviare un secondo server se l'IDE avvia il suo.

## Se non funziona

| Sintomo | Cosa fare |
|---|---|
| `lsusb` non mostra la sonda | Usare un cavo USB con i fili dei dati. Se compare un disco con il nome `RPI-RP2`, il modulo aspetta un file di firmware: caricare il firmware |
| `lsusb` mostra la sonda, ma `pyocd list` no, o OpenOCD dà `unable to find a matching CMSIS-DAP device` | Dare all'utente l'accesso al dispositivo USB (passo 2). Fermare gli altri programmi che usano la sonda. Controllare lo `UID` |
| `No ACK` (pyOCD) o `cannot read IDR` (OpenOCD) | Il target non risponde. Controllare, in quest'ordine: LED VTREF acceso, GND, SWDIO e SWCLK non scambiati, nessun altro debugger sugli stessi pin. Poi abbassare la frequenza a 100 kHz, poi connettersi sotto reset |
| Funziona solo a volte, o il reset non ha effetto | Controllare i fili e accorciarli. Togliere e ridare l'alimentazione al target |
| Il programma del target spegne i pin SWD, o va in sleep | Connettersi sotto reset. Serve il filo di nRESET |
| pyOCD non conosce il target, o la flash non cambia dopo `load` | Installare il pack e usare il nome completo del target, non `cortex_m` |
| Risponde la scheda sbagliata | C'è più di una sonda collegata: indicare lo `UID` |
| La porta 3333 è occupata | C'è un altro server acceso: fermarlo, oppure usare `-p PORTA` (pyOCD) o `-c "gdb_port PORTA"` (OpenOCD) |

## Limiti delle prove

- **Velocità:** gli accessi alla RAM non danno errori fino a 24 MHz richiesti (15,6 MHz reali, calcolati). La flash è stata scritta al massimo a 4 MHz. Con fili lunghi, cominciare da 1 MHz.
- **Non ancora provati:** altri target, VTref diversa da 3,3 V, Windows, macOS. Gli altri risultati sono in [design.it.md](design.it.md), "Verifiche al banco".
