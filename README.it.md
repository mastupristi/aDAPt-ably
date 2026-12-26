# aDAPt-ably

[English](README.md) | Italiano

**Sonda CMSIS-DAP open hardware: una scheda carrier per il modulo Waveshare RP2040-Zero (o RP2350-Zero), con il firmware `debugprobe` di Raspberry Pi. Tensione del target da 1,65 V a 3,6 V, presa automaticamente da VTref.**

![Rendering di aDAPt-ably, lato sopra](img/rendering-castellated_front.png)

## Stato

Il progetto hardware è completo e **il primo prototipo funziona**. Ha un clone del RP2040-Zero montato su strip e il target della prova era una scheda NUCLEO-F411RE (STM32F411) a 3,3 V.

- **SWD:** provato con pyOCD e OpenOCD: debug, RAM, flash e reset del target.
- **JTAG:** un programma di prova ha confermato i segnali della scheda. Il firmware `debugprobe` non supporta ancora il JTAG.
- **Non ancora provati:** altre tensioni del target, il montaggio castellato, il RP2350-Zero, lo SWO e il contenitore.

[doc/design.it.md](doc/design.it.md), "Verifiche al banco", contiene i risultati e i punti aperti.

## Motivazione

aDAPt-ably è la sorella di [Probe-ably](https://github.com/mastupristi/Probe-ably), una sonda JTAG/SWD con FTDI FT2232H per il driver `ftdi` di OpenOCD. aDAPt-ably tiene la parte di Probe-ably verso il target e sostituisce l'FT2232H con un piccolo modulo RP2040:

- **CMSIS-DAP** è il protocollo standard di Arm per le sonde. OpenOCD, pyOCD, probe-rs e molti IDE lo supportano senza driver particolari.
- **Il modulo ha le parti difficili:** USB-C, microcontrollore, flash, quarzo, regolatore a 3,3 V. La carrier ha solo traslatori di livello, protezioni e connettori, quindi bastano due strati.
- **Il firmware è aperto:** [`debugprobe`](https://github.com/raspberrypi/debugprobe) è il firmware della Raspberry Pi Debug Probe. Ha già un modo dei pin per i traslatori di livello.

## Caratteristiche principali

- **Modulo RP2040-Zero o RP2350-Zero**, o un clone. La carrier usa solo i 23 pin castellati sui bordi, che sono uguali nei due moduli.
- **Due modi di montare il modulo:** castellato, appoggiato sopra uno scasso fresato (il modulo ha componenti sul lato sotto), oppure su strip a passo 2,54 mm.
- **Target da 1,65 V a 3,6 V.** Due traslatori a doppia alimentazione **SN74AVC4T245** prendono l'alimentazione del lato target da VTref. **Niente ponticelli né commutatori.** Il modulo non è mai collegato direttamente al target.
- **La sonda non alimenta il target.** VTref è solo un riferimento di tensione.
- **SWD** con il modo `PROBE_IO_OEN` di `debugprobe`: un canale del traslatore per ogni verso di SWDIO, e il firmware accende quello di scrittura.
- **JTAG e SWO sono pronti nell'hardware** (TDI con il suo OE, TDO/SWO su un pin RX di una UART). Il firmware non li supporta ancora.
- **Protezioni** su tutti i segnali verso il target: resistenze da 100 Ω in serie e array ESD **TPD4E02B04**, VTref compresa.
- **Reset del target** (nRESET) open-drain, con un buffer **74LVC1G07** che funziona con il codice di serie di `debugprobe`.
- **Rilevamento del target:** un transistor legge VTref. Il firmware può leggerne il risultato e un LED verde lo mostra. Lo stesso segnale accende i traslatori.
- **LED:** 3,3 V, USB collegata, target in esecuzione, debugger collegato, VTref presente.
- **Due connettori del target, passo 1,27 mm, in parallelo:** Arm a 10 poli (J2) e Arm Cortex Debug+ETM a 20 poli (J3).
- **UART di debug** del firmware su due test point (TP9 TX, TP10 RX).
- Contenitore **Hammond 1551K**: il PCB è 74 × 34 mm, con lo stesso contorno di Probe-ably.
- Ogni simbolo ha i campi per il **montaggio JLCPCB** (codice LCSC, codice del costruttore).

## Diagramma a blocchi

![Diagramma a blocchi](doc/block-diagram.it.svg)

## Connettori del target

J2 (10 poli) e J3 (20 poli) sono in parallelo. **Collegare un target alla volta.**

| Pin | Segnale | Pin | Segnale |
|---|---|---|---|
| 1 | VTref | 2 | TMS / SWDIO |
| 3 | GND | 4 | TCK / SWCLK |
| 5 | GND | 6 | TDO / SWO |
| 7 | chiave, non collegato | 8 | TDI |
| 9 | GND tramite R31 (0 Ω) | 10 | nRESET |

- **J3:** i pin 1-10 sono uguali a J2. I pin 11 e 13 non sono collegati. I pin di trace (12, 14, 16, 18, 20) non sono usati. I pin 15, 17 e 19 sono GND.
- **Pin 9:** togliere R31 per la compatibilità con J-Link, che usa questo pin come GNDDetect.
- **Orientamento:** la tacca del connettore è sul lato dei pin dispari, il lato del triangolo del pin 1 sulla serigrafia.
- **Non collegare target a 5 V.** I traslatori hanno un massimo assoluto di 4,6 V.

## Firmware

Il firmware è un fork di `debugprobe`, nel submodule [`firmware/debugprobe`](https://github.com/mastupristi/debugprobe). Clonare questo repository con `git clone --recursive`, oppure scaricare i submodule dopo:

```
git submodule update --init --recursive
```

**Pronto da caricare:** il file UF2 per il RP2040-Zero è nelle [release](https://github.com/mastupristi/aDAPt-ably/releases).

Il branch `adapt-ably` del fork ha la configurazione della scheda per aDAPt-ably, con lo SWD nel modo `PROBE_IO_OEN`. Per compilarla servono pico-sdk 2.3 e la toolchain Arm GNU (`arm-none-eabi`):

```
cmake -S firmware/debugprobe -B firmware/build -DPICO_BOARD=waveshare_rp2040_zero -DPICO_SDK_PATH=/path/to/pico-sdk
cmake --build firmware/build
```

Il risultato è `firmware/build/debugprobe_on_waveshare_rp2040_zero.uf2`.

- **Non caricare i build di serie di `debugprobe`:** i loro pin non corrispondono alla carrier. Il build `debug_probe` pilota GP12, che qui è l'uscita di un traslatore.
- **RP2350-Zero:** la configurazione non c'è ancora.
- **Poi:** JTAG, come modifica adatta al progetto upstream (discussione nella [issue #44 di debugprobe](https://github.com/raspberrypi/debugprobe/issues/44)). Lo SWO più avanti.
- Per caricare il firmware, tenere premuto il pulsante BOOT del modulo mentre si collega il cavo USB, poi copiare il file UF2 sul disco che compare. La porta SWD del modulo non è sulla carrier.

**Per usare la sonda** con pyOCD od OpenOCD, leggere [doc/usage.it.md](doc/usage.it.md).

## Montaggio del modulo

- **Castellato (previsto):** appoggiare il modulo sulla carrier, con il lato USB sul bordo della scheda. Saldare a mano ogni mezzo foro sulla sua piazzola: le piazzole sporgono 1,2 mm oltre il modulo. I componenti sul lato sotto del modulo entrano nello scasso fresato.
- **Strip:** saldare strip a passo 2,54 mm (1 × 9, 1 × 9, 1 × 5) nei fori metallizzati. Con strip femmina il modulo si può cambiare, per esempio da RP2040-Zero a RP2350-Zero.
- **Cloni:** prima di saldare, confrontare misure e pin con il modulo Waveshare.

## Produzione (JLCPCB)

I file per JLCPCB sono in [`aDAPt-ably/production/`](aDAPt-ably/production/):

- [`aDAPt-ably_RP2040-Zero_CMSIS-DAP_probe_carrier_1.0.zip`](aDAPt-ably/production/aDAPt-ably_RP2040-Zero_CMSIS-DAP_probe_carrier_1.0.zip): Gerber e forature, pronti da caricare;
- [`bom.csv`](aDAPt-ably/production/bom.csv): distinta con i codici LCSC;
- [`positions.csv`](aDAPt-ably/production/positions.csv): posizioni dei componenti per il montaggio (solo lato sopra).

Due strati, con uno scasso fresato sotto il modulo (un contorno interno, aperto sul lato USB). JLCPCB monta tutti i componenti SMD, connettori compresi. **Il modulo (A1) non è nella BOM:** va comprato a parte e saldato a mano. È in `positions.csv`, senza una riga nella BOM: JLCPCB non lo monta. **Non montati:** R1, R26 e C24 (vedere [doc/component-selection.it.md](doc/component-selection.it.md)).

Disegno di montaggio: [`aDAPt-ably/aDAPt-ably-assembly.pdf`](aDAPt-ably/aDAPt-ably-assembly.pdf).

## Modello 3D del modulo

Waveshare pubblica il modello STEP del RP2040-Zero senza una licenza, quindi non è in questo repository. Per vedere il modulo nel visualizzatore 3D di KiCad, scaricarlo come indica [`aDAPt-ably/3dModels/README.md`](aDAPt-ably/3dModels/README.md). I rendering di questa pagina lo comprendono.

![Rendering di aDAPt-ably, lato sotto](img/rendering-castellated_rear.png)

## Documentazione

| Documento | Contenuto |
|---|---|
| [doc/usage.it.md](doc/usage.it.md) | Come fare il debug di un Cortex-M via SWD con pyOCD e OpenOCD: collegamenti, comandi, problemi |
| [doc/design.it.md](doc/design.it.md) | Il circuito, il motivo di ogni scelta, assegnazione dei pin, firmware, verifiche al banco |
| [doc/component-selection.it.md](doc/component-selection.it.md) | Componenti, motivi e alternative con codici LCSC, contenitore |
| [doc/provenance.it.md](doc/provenance.it.md) | Il progetto o il documento di riferimento di ogni blocco, e il livello di fiducia |
| [doc/datasheets.it.md](doc/datasheets.it.md) | Datasheet usati, con i link alle fonti ufficiali |

Ogni documento è disponibile anche in inglese (`.en.md`).

## Contenuto del repository

- [`aDAPt-ably/`](aDAPt-ably/): progetto KiCad 10 (schema, PCB, librerie locali), schema in PDF [`aDAPt-ably.pdf`](aDAPt-ably/aDAPt-ably.pdf), disegno di montaggio [`aDAPt-ably-assembly.pdf`](aDAPt-ably/aDAPt-ably-assembly.pdf);
- [`aDAPt-ably/production/`](aDAPt-ably/production/): file per JLCPCB;
- [`aDAPt-ably/3dModels/`](aDAPt-ably/3dModels/): modelli 3D dei connettori, con fonti e licenze;
- [`doc/`](doc/): documentazione e diagramma a blocchi;
- [`firmware/debugprobe`](https://github.com/mastupristi/debugprobe): il firmware, un submodule.

## Strumenti di progetto

KiCad 10.0. pico-sdk 2.3 per il firmware.

## Licenza

L'hardware è distribuito con la **CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S v2)**. Vedere il file [LICENSE](LICENSE). Il firmware in `firmware/debugprobe` mantiene la licenza MIT di `debugprobe`. I modelli 3D di terzi in `aDAPt-ably/3dModels/` hanno le loro licenze: vedere [il loro README](aDAPt-ably/3dModels/README.md).

## Ringraziamenti

- [debugprobe](https://github.com/raspberrypi/debugprobe) di Raspberry Pi: il firmware, con il suo modo `PROBE_IO_OEN` per i traslatori di livello;
- [Arm CMSIS-DAP](https://github.com/ARM-software/CMSIS-DAP): il protocollo e il suo codice di riferimento;
- [Waveshare RP2040-Zero](https://www.waveshare.com/wiki/RP2040-Zero): il modulo, il suo schema e il suo modello STEP;
- [Probe-ably](https://github.com/mastupristi/Probe-ably): il progetto del lato target ([doc/provenance.it.md](doc/provenance.it.md) dà i dettagli).

## Contributi

Aprire una issue o una pull request per errori, suggerimenti e risultati di prove. I risultati di prove su una scheda vera sono particolarmente utili.
