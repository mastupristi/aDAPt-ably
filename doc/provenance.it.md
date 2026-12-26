# Da dove viene ogni parte del progetto

[English](provenance.en.md) | Italiano

Per ogni blocco del circuito, questo documento indica la scheda o il documento da cui viene e quanta fiducia merita. Un blocco copiato da un altro progetto riduce il rischio, ma non prova l'insieme. Il primo prototipo funziona con un target a 3,3 V: [design.it.md](design.it.md), "Verifiche al banco", contiene i risultati.

[design.it.md](design.it.md) descrive il circuito. Diagramma a blocchi: [block-diagram.it.svg](block-diagram.it.svg), in inglese [block-diagram.en.svg](block-diagram.en.svg).

## Livello di fiducia

| Livello | Significato |
|---|---|
| **Copiato** | Stesso circuito di un progetto esistente |
| **Stessa topologia** | Stessa idea in un altro progetto, con componenti o valori diversi |
| **Dal firmware** | Segue il codice sorgente di `debugprobe` |
| **Dal datasheet** | Segue il datasheet, ma nessuna scheda di riferimento lo fa |
| **Originale** | Una scelta di questo progetto, senza un riferimento |

## Schede e documenti di riferimento

| Riferimento | Cosa è stato letto | Note |
|---|---|---|
| [Probe-ably](https://github.com/mastupristi/Probe-ably) | Schema, PCB, documentazione | Sonda con FT2232H dello stesso autore. Il lato target di aDAPt-ably viene da qui. Probe-ably stessa non è ancora costruita: la sua [provenienza](https://github.com/mastupristi/Probe-ably/blob/master/doc/provenance.it.md) indica da dove vengono i suoi blocchi |
| [debugprobe](https://github.com/raspberrypi/debugprobe) | `include/board_*_config.h`, `src/probe.c`, `src/probe_oen.pio`, `include/DAP_config.h` | Firmware della Raspberry Pi Debug Probe. Definisce i modi dei pin, il reset e i LED |
| [Waveshare RP2040-Zero](https://www.waveshare.com/wiki/RP2040-Zero) e [RP2350-Zero](https://www.waveshare.com/wiki/RP2350-Zero) | Pagine wiki, schemi, modello STEP del RP2040-Zero | Misure, pin, posizione dei fori, componenti sul lato sotto |
| Datasheet di RP2040 e RP2350 | Funzioni dei GPIO, resistenze interne, errata RP2350-E9 | Fonte primaria per l'assegnazione dei pin e i valori delle resistenze |
| TI SN74AVC4T245, SN74LVC1G07 | Datasheet | Fonte primaria per i traslatori e il buffer del reset |

## Blocco per blocco

| Blocco | Livello | Origine | Differenze |
|---|---|---|---|
| 74AVC4T245 con i DIR fissi | Copiato | Probe-ably | TMS usa il canale di scrittura di SWDIO (vedere "Parti originali"); canali di riserva con le uscite aperte |
| 100 Ω in serie ai segnali verso il target | Copiato | Probe-ably | Nessuna |
| ESD TPD4E02B04 su tutte le linee, VTref compresa | Copiato | Probe-ably | Nessuna |
| Resistenze da 100 kΩ sui nodi lato target | Copiato | Probe-ably | Nessuna |
| VTref: 22 Ω in serie, 100 nF, 100 kΩ a massa | Copiato | Probe-ably | Nessuna |
| Rilevamento del target con un NPN | Copiato | Probe-ably | R43 da 10 kΩ invece di 100 kΩ, per il pull-down interno di GP26; R44 da 15 kΩ |
| J2 e J3 in parallelo, pin 9 con 0 Ω | Copiato | Probe-ably | Nessuna |
| Anello di massa scoperto sul bordo, contorno, fori di fissaggio | Copiato | Probe-ably | L'anello si interrompe intorno al modulo |
| Canale di scrittura di SWDIO con il suo OE (SWDIOEN) | Dal firmware | `debugprobe`, modo `PROBE_IO_OEN`: SWDIOEN, SWCLK, SWDIO, SWDI su quattro pin consecutivi | Stessa idea di `SWDIO_OE` in Probe-ably, ora comandato dal programma PIO |
| LED su GP27-GP29 | Dal firmware | `debugprobe`: `PROBE_USB_CONNECTED_LED`, `PROBE_DAP_CONNECTED_LED`, `PROBE_DAP_RUNNING_LED` | Colori e resistenze di questo progetto |
| Reset con 74LVC1G07 e pull-up su GP8 | Dal datasheet | Il codice del reset di `debugprobe` (GPIO open-drain, non invertito) e il datasheet TI | Probe-ably usa un BSS138, che inverte |
| Pull-down da 4,7 kΩ e pull-up sui GPIO | Dal datasheet | Errata RP2350-E9; resistenze interne di RP2040 e RP2350 | Probe-ably ha pull-down da 10 kΩ per l'FT2232H |
| Impronta del modulo per due montaggi, scasso fresato | **Originale** | Posizione dei fori dal modello STEP di Waveshare | Castellato sopra lo scasso, oppure strip a passo 2,54 mm |
| nOE_MAIN dal rilevamento del target (R2) o da GP7 (R1) | **Originale** | Probe-ably lo comanda da OpenOCD | Con R2 non serve codice nel firmware |

## Parti originali

Nessuna scheda di riferimento prova questi punti. Questa è la loro situazione dopo le prove del primo prototipo, con un target a 3,3 V:

1. Il modo `PROBE_IO_OEN` di `debugprobe` con i traslatori 74AVC4T245: **funziona.**
2. TMS sul canale di scrittura di SWDIO: **funziona**, con un programma di prova JTAG a parte. Il firmware JTAG non esiste ancora.
3. nOE_MAIN dal rilevamento del target: **funziona** con VTref a 3,3 V. Il livello basso con VTref a 1,65 V è ancora da misurare.
4. Il reset con il 74LVC1G07: **funziona.** Il livello all'accensione e in BOOTSEL è ancora da controllare.
5. L'impronta del modulo: il montaggio su strip **funziona.** Il montaggio castellato sopra lo scasso è ancora da provare.
