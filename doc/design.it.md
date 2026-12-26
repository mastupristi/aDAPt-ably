# Descrizione del circuito

[English](design.en.md) | Italiano

aDAPt-ably è una sonda CMSIS-DAP: una scheda carrier per il modulo Waveshare **RP2040-Zero** (o **RP2350-Zero**, o un clone), con il firmware [`debugprobe`](https://github.com/raspberrypi/debugprobe) di Raspberry Pi. Questo documento descrive come è fatto il circuito e perché. Componenti e alternative sono in [component-selection.it.md](component-selection.it.md); da dove viene ogni blocco è in [provenance.it.md](provenance.it.md).

Schema: [`aDAPt-ably/aDAPt-ably.pdf`](../aDAPt-ably/aDAPt-ably.pdf). Diagramma a blocchi: [block-diagram.it.svg](block-diagram.it.svg), in inglese [block-diagram.en.svg](block-diagram.en.svg).

**Stato:** progetto hardware completo. Il primo prototipo funziona in SWD con un target a 3,3 V. "Verifiche al banco" contiene i risultati e i punti ancora aperti.

## Campo d'uso

- **Target da 1,65 V a 3,6 V** (VTref), SWD. **JTAG e SWO** ci sono nell'hardware, ma il firmware non li supporta ancora. I target a 5 V non sono supportati: i traslatori hanno un massimo assoluto di 4,6 V e a 5 V si danneggiano.
- **La sonda non alimenta il target.** VTref è solo un riferimento di tensione per il lato target dei traslatori.
- **Un target alla volta:** J2 (10 poli) e J3 (20 poli) sono in parallelo.
- **La sonda non è isolata:** la massa del target è collegata alla massa del PC (vedere "Target rumorosi e isolamento").

## Struttura

```
USB-C ── modulo RP2040-Zero ── traslatori 74AVC4T245 ── 100 Ω ── ESD ── J2 (10 poli) / J3 (20 poli)
          │ RP2040 o RP2350, flash,        ▲
          │ quarzo, LDO 3,3 V              └─ VTref dal target
          └─ +3V3 alla carrier
```

Il modulo ha il connettore USB-C, il microcontrollore, la flash, il quarzo, il regolatore a 3,3 V e i pulsanti BOOT e RESET. La carrier ha solo la parte verso il target. Questa parte viene da [Probe-ably](https://github.com/mastupristi/Probe-ably), la sonda con FT2232H dello stesso autore: traslatori di livello a verso fisso, resistenze in serie, protezione ESD, reset, rilevamento del target e i due connettori.

Il lato A dei traslatori è a 3,3 V. VTref alimenta il lato B, quindi i livelli verso il target seguono la tensione del target. Il modulo non è mai collegato direttamente al target.

## Modulo e montaggio

- **Si usano solo i 23 pin castellati sui bordi.** RP2040-Zero e RP2350-Zero hanno le stesse misure (18 × 23,5 mm) e gli stessi pin sui bordi. Le piazzole sotto il modulo sono diverse e la carrier non le usa. Quindi vanno bene tutti e due. Il firmware si compila a parte per ciascun chip.
- **GP16** comanda il LED WS2812 sul modulo. La carrier non lo usa.
- **Il modulo ha componenti sul lato sotto.** Per questo la carrier ha uno **scasso fresato** sotto il modulo, aperto sul lato USB. Il bordo della scheda da quel lato è a filo con il bordo USB del modulo.
- **Due modi di montare il modulo** (con la stessa impronta):
  1. **Castellato, appoggiato sopra lo scasso.** Il modulo sta sulla carrier e ogni mezzo foro si salda a mano sulla sua piazzola. Le piazzole sporgono 1,2 mm oltre il bordo del modulo per il saldatore.
  2. **Su strip a passo 2,54 mm.** Sotto ogni foro del modulo la carrier ha un foro metallizzato. Con strip femmina il modulo si può cambiare.
- La porta SWD del RP2040 non è sui pin dei bordi: dalla carrier non si può fare il debug della sonda stessa. Il firmware si carica via USB (file UF2, pulsante BOOT).

## Assegnazione dei pin

| GPIO | Segnale | Funzione | Resistenza sulla carrier |
|---|---|---|---|
| GP0 | DBG_TX | TX di `uart0`: log del firmware, test point TP9 | - |
| GP1 | DBG_RX | RX di `uart0`, test point TP10 | R6, pull-up 10 kΩ |
| GP2, GP3, GP6 | - | Non usati | - |
| GP4, GP5 | - | Non collegati: bridge UART di `debugprobe` (`uart1`), non disponibile in questa revisione | - |
| GP7 | nOE_GP7 | Comando opzionale di nOE_MAIN, tramite R1 (non montata) | R32, pull-up 10 kΩ |
| GP8 | NRST_OUT | Reset del target, tramite U10 | R5, pull-up 10 kΩ |
| GP9 | SWDIOEN | OE del canale di scrittura di SWDIO (U6, gruppo 1), attivo basso | R34, pull-up 10 kΩ |
| GP10 | TCK_A | SWCLK / TCK | R37, pull-down 4,7 kΩ |
| GP11 | SWDIO_WR_A | Scrittura di SWDIO / TMS | R39, pull-down 4,7 kΩ |
| GP12 | SWDIO_RD_A | SWDI: lettura di SWDIO | R13, pull-up 10 kΩ |
| GP13 | TDO_A | TDO / SWO (anche RX di `uart0`) | R12, pull-up 10 kΩ |
| GP14 | TDI_A | TDI | R38, pull-down 4,7 kΩ |
| GP15 | NOE_JTAG | OE del canale di TDI (U6, gruppo 2), attivo basso | R33, pull-up 10 kΩ |
| GP26 | TGT_SENSE | Rilevamento del target, basso = target presente | R43, pull-up 10 kΩ |
| GP27 | - | LED D3, USB collegata | R35, 1,2 kΩ |
| GP28 | - | LED D4, debugger collegato | R40, 4,7 kΩ |
| GP29 | - | LED D2, target in esecuzione | R4, 4,7 kΩ |

- **GP9-GP12 sono consecutivi, in quest'ordine:** SWDIOEN, SWCLK, SWDIO, SWDI. È il modo `PROBE_IO_OEN` di `debugprobe` (`PROBE_PIN_OFFSET 9`). Il programma PIO pilota SWDIOEN e SWCLK con il side-set, quindi l'ordine non è una scelta libera.
- **GP13 per TDO/SWO:** può essere l'ingresso RX di `uart0` su tutti e due i chip. Lo SWO in modo UART può così usare la UART hardware.
- I segnali verso il target sono sul lato corto del modulo, opposto al connettore USB-C, verso i connettori del target.

## Traslatori e percorsi dei segnali

Ci sono due SN74AVC4T245 (U5, U6). **Ogni verso ha il suo canale e i pin DIR sono collegati in modo fisso.** Quindi non c'è logica di direzione né contesa sul lato del modulo.

| Chip | Canale | Segnale | Pin J2 | Verso | OE |
|---|---|---|---|---|---|
| U5 | 1A1 → 1B1 | TCK/SWCLK | 4 | verso il target | nOE_MAIN |
| U5 | 1A2 → 1B2 | riserva: ingresso a massa, uscita aperta | - | - | nOE_MAIN |
| U5 | 2B1 → 2A1 | lettura di SWDIO (SWDI) | 2 | verso la sonda | nOE_MAIN |
| U5 | 2B2 → 2A2 | TDO/SWO | 6 | verso la sonda | nOE_MAIN |
| U6 | 1A1 → 1B1 | scrittura di SWDIO, TMS in JTAG | 2 | verso il target | SWDIOEN (GP9) |
| U6 | 1A2 → 1B2 | riserva: ingresso a massa, uscita aperta | - | - | SWDIOEN (GP9) |
| U6 | 2A1 → 2B1 | riserva: ingresso a massa, uscita aperta | - | - | nOE_JTAG (GP15) |
| U6 | 2A2 → 2B2 | TDI | 8 | verso il target | nOE_JTAG (GP15) |

- **SWDIO bidirezionale:** SWDIO usa due canali, uno per verso. Il canale di lettura (U5) è acceso quando c'è un target. Il canale di scrittura (U6) è acceso solo con SWDIOEN basso: lo comanda `debugprobe` nel modo `PROBE_IO_OEN`. Nessun chip cambia verso: la sonda spegne soltanto un'uscita.
- **Pin 2 del connettore (TMS/SWDIO):** due canali arrivano su questo pin, ognuno con la sua resistenza da 100 Ω (R20 scrittura, R17 lettura). In JTAG il canale di scrittura porta TMS.
- **Nessun selettore del ritorno dati:** Probe-ably ha bisogno di un commutatore analogico perché l'FT2232H ha un solo ingresso dati (TDO). Qui SWDI (GP12) e TDO (GP13) sono due GPIO separati.
- **TDI ha un OE suo (nOE_JTAG):** in SWD il pin 8 resta in alta impedenza. Un target che usa JTDI come GPIO non vede un pin pilotato.
- **Canali di riserva:** gli ingressi inutilizzati sono a massa e le uscite inutilizzate restano aperte, come raccomanda il datasheet TI.
- **Senza target:** R28 (100 kΩ) tiene VTref a 0 V. Quando un'alimentazione è a 0 V, il 74AVC4T245 mette in alta impedenza entrambe le porte.
- **Resistenze da 100 Ω in serie** su tutti i segnali verso il target (R15-R17, R19, R20, e R30 su nRESET). Con un pin in corto verso 3,6 V la corrente resta sotto 36 mA, dentro il massimo assoluto di ±50 mA delle uscite.
- **ESD:** due TPD4E02B04 (U8, U9) sul lato connettore di tutte le linee, VTref compresa. Standoff 3,6 V, 0,25 pF.

### nOE_MAIN

nOE_MAIN accende U5: TCK verso il target, TDO e lettura di SWDIO verso la sonda. Due resistenze da 0 Ω scelgono da dove arriva. Se ne monta una sola:

- **R2 (montata):** dal collettore del rilevamento del target (TGT_SENSE). U5 si accende quando c'è un target, senza codice nel firmware. TCK resta quindi pilotato basso (R37) anche quando la sonda non è in uso.
- **R1 (non montata):** da GP7. Il firmware può accendere U5 solo durante una sessione di debug e tenere le linee in alta impedenza negli altri momenti, come raccomanda CMSIS-DAP. Serve codice nella configurazione della scheda del firmware.

### Resistenze sui nodi verso il target

Gli ingressi del 74AVC4T245 sono sempre attivi, anche sul lato spento. Non vanno lasciati flottanti. Ogni nodo B ha una resistenza da 100 kΩ, e ogni nodo A ha una resistenza verso un livello definito:

| Nodo | Resistenza | Verso | Motivo |
|---|---|---|---|
| TCK, TDO, lato B | R21, R22, 100 kΩ | GND | Livello di riposo basso |
| Lettura di SWDIO, TDI, lato B | R23, R25, 100 kΩ | VTREF | IEEE 1149.1 e SWD vogliono questi segnali a 1 quando nessuno li pilota. Un pull-down lotterebbe con il pull-up del target |
| Scrittura di SWDIO, lato B | R26 | - | **Non montata:** il pin 2 unisce i due nodi, quindi basta R23 |
| TCK, scrittura di SWDIO, TDI, lato A | R37-R39, 4,7 kΩ | GND | Prima che parta il firmware i GPIO sono ingressi. Le resistenze evitano ingressi flottanti sui traslatori |
| TDO, lettura di SWDIO, lato A | R12, R13, 10 kΩ | +3V3 | Con U5 spento, gli ingressi dei GPIO non restano flottanti |
| nOE_GP7, SWDIOEN, nOE_JTAG | R32-R34, 10 kΩ | +3V3 | I traslatori restano spenti finché non parte il firmware |

- **Valori per il RP2350 (errata E9):** sul RP2350 stepping A2 un ingresso con un pull-down debole può restare a circa 2,2 V. Un pull-down deve essere da 8,2 kΩ o meno, mentre un pull-up funziona normalmente. Per questo i pull-down sui GPIO sono da 4,7 kΩ e gli ingressi che possono restare flottanti hanno un pull-up.
- **All'accensione** i GPIO hanno il pull-down interno attivo (RP2040: 50-80 kΩ; RP2350: 36-113 kΩ). Contro il minimo di 36 kΩ, un pull-up da 10 kΩ dà 2,58 V, sopra il livello alto di 2 V degli ingressi OE.
- Il lato B non ha mai un pull-up verso +3V3. Senza target, un pull-up così alimenterebbe il target attraverso i suoi pin. Una resistenza da 100 kΩ è abbastanza debole da non disturbare il target. Le prove con un target a 3,3 V non hanno trovato problemi.

## Reset del target

nRESET (pin 10) è open-drain. GP8 comanda un **74LVC1G07** (U10), un buffer open-drain non invertente alimentato a +3V3. L'uscita va al connettore attraverso R30 (100 Ω) e l'ESD. R36 (22 kΩ verso VTREF) è il pull-up. La sonda non pilota mai alta la linea di reset.

- **Perché un buffer non invertente:** il codice di serie di `debugprobe` usa il GPIO del reset come pin open-drain: uscita bassa per attivarlo, ingresso per rilasciarlo. Il BSS138 di Probe-ably inverte, quindi servirebbe una modifica al firmware. Con il 74LVC1G07 funziona il codice di serie.
- **R5 (pull-up da 10 kΩ su GP8):** all'accensione e in BOOTSEL il pull-down interno di GP8 è attivo. Senza R5 il target resterebbe in reset. Con R5 l'ingresso di U10 è ad almeno 2,58 V (livello alto) e il reset resta rilasciato.
- L'uscita del 74LVC1G07 non ha un diodo verso la sua alimentazione. Un target alimentato e una sonda spenta non si scambiano corrente su questa linea.
- Il firmware rilegge il livello di GP8, non la vera linea di reset del target.

## Rilevamento del target

Un transistor NPN (Q2, MMBT3904) legge VTref. R41 (47 kΩ) collega VTREF alla base, R42 (100 kΩ) la base a massa, R43 (10 kΩ) il collettore a +3V3. Il collettore va a GP26 (`TGT_SENSE`): **basso = target presente**. Con R2 montata comanda anche nOE_MAIN.

- **R43 è da 10 kΩ, non da 100 kΩ come in Probe-ably:** il pull-down interno di GP26 è attivo all'accensione (RP2350: fino a 36 kΩ). Con 100 kΩ, senza target, TGT_SENSE resterebbe a 0,9-1,75 V. Con 10 kΩ è ad almeno 2,58 V.
- Con VTref a 1,65 V la corrente di base basta per la saturazione con un beta forzato di circa 28. Il livello basso è 0,09 V con VTref a 3,3 V. A 1,65 V non è ancora misurato.
- Il LED verde D5 (con R44, 15 kΩ) va da +3V3 al collettore di Q2. Si accende quando c'è VTref.
- GP26 è anche l'ingresso ADC0. Il firmware potrebbe leggerne il livello, ma non è una misura di VTref.

## VTref

- **R27 (22 Ω)** in serie, con C20 e C22 (100 nF) su VTREF: un filtro per il rumore che arriva dal target. L'impronta di C24 (1 µF) è sulla scheda, ma il componente non è montato.
- **R28 (100 kΩ)** verso massa tiene VTREF a 0 V senza target.

## LED

| LED | Serigrafia | Colore | Comando | Resistenza |
|---|---|---|---|---|
| D1 | 3V3 | verde | +3V3 presente | R3, 15 kΩ |
| D3 | USB | giallo | GP27, USB collegata | R35, 1,2 kΩ |
| D2 | RUN | rosso | GP29, target in esecuzione | R4, 4,7 kΩ |
| D4 | DBG | rosso | GP28, debugger collegato | R40, 4,7 kΩ |
| D5 | VTREF | verde | VTref presente (collettore di Q2) | R44, 15 kΩ |

- I tre GPIO sono i segnali dei LED che `debugprobe` ha già: `PROBE_USB_CONNECTED_LED`, `PROBE_DAP_CONNECTED_LED`, `PROBE_DAP_RUNNING_LED`. Funzionano quando la configurazione della scheda li definisce.
- Le resistenze danno circa la stessa luminosità a tutti i LED: il giallo rende meno del rosso, quindi ha una resistenza più bassa. La luminosità cambia molto da un LED all'altro. Da guardare al banco.

## Alimentazione

- **+3V3 viene dal modulo** (pin 3, uscita del suo LDO). La carrier non ha regolatori. Il RP2040-Zero ha un RT9013-33 (500 mA), il RP2350-Zero un ME6217C33. Il regolatore di un clone può essere diverso.
- **Carichi su +3V3:** lato A di U5 e U6, U10, i pull-up, i LED e il collettore di Q2. Stima per tutta la sonda, modulo compreso: circa 60 mA. Il valore non è misurato.
- **Il 5V del modulo (pin 1)** non è usato sulla carrier.
- **Bypass:** C19 (U5), C21 (U6) e C23 (U10), 100 nF ciascuno, vicino ai pin di alimentazione.

## Connettori del target

- **J2, 10 poli, 1,27 mm** (Arm 10 poli): 1 VTref, 2 TMS/SWDIO, 3 e 5 GND, 4 TCK/SWCLK, 6 TDO/SWO, 7 chiave, 8 TDI, 9 GND tramite R31, 10 nRESET.
- **Pin 9:** è a massa tramite R31 (0 Ω). Togliere R31 per la compatibilità con J-Link, che usa questo pin come GNDDetect.
- **J3, 20 poli, 1,27 mm** (Arm Cortex Debug+ETM): i pin 1-10 sono in parallelo con J2. I pin 11 e 13 non sono collegati. I pin pari da 12 a 20 (trace) non sono usati. I pin 15, 17 e 19 sono GND.
- **Orientamento:** la tacca del connettore va sul lato dei pin dispari. È il lato del triangolo del pin 1 sulla serigrafia.

## Firmware

Il firmware è `debugprobe` di Raspberry Pi (licenza MIT), in un fork: il submodule [`firmware/debugprobe`](https://github.com/mastupristi/debugprobe).

- **SWD:** `debugprobe` ha già il modo `PROBE_IO_OEN`, fatto per i traslatori di livello: SWDIOEN, SWCLK, SWDIO e SWDI su quattro GPIO consecutivi. La carrier usa questo modo senza modifiche al codice, e le prove lo confermano.
- **Configurazione della scheda:** `include/board_adapt_ably_config.h`, nel branch `adapt-ably` del fork, con i pin di questo documento. La sceglie `PICO_BOARD=waveshare_rp2040_zero` (comandi nel [README](../README.it.md)). I build di serie di `debugprobe` non corrispondono ai pin della carrier. **Non caricare il build `debug_probe`:** pilota GP12, che con un target presente è pilotato anche da U5.
- **RP2350:** la configurazione non c'è ancora. Dal codice sorgente, nel modo `PROBE_IO_OEN` `debugprobe` non accende l'ingresso del pin SWDI, e sul RP2350 dopo un reset questo ingresso è spento. Prima va corretto questo. Non è provato.
- **JTAG:** non disponibile nel firmware: `debugprobe` ha `DAP_JTAG 0`. Un programma di prova a parte ha confermato i segnali della scheda (vedere "Verifiche al banco"). L'hardware ha TDI (GP14) con il suo OE (GP15), TDO (GP13) e TMS sul canale di scrittura di SWDIO. Il piano è una modifica adatta al progetto upstream, dopo una discussione nella [issue #44](https://github.com/raspberrypi/debugprobe/issues/44).
- **SWO:** l'hardware è pronto (pin 6 verso GP13, un pin RX di `uart0`), ma il firmware non supporta lo SWO.
- **Bridge UART verso il target:** `debugprobe` ne ha uno (CDC USB su GP4/GP5). Questa revisione non lo collega, perché il connettore a 10 poli non ha pin liberi.

## Scheda

- **Due strati.** La parte complessa del circuito è sul modulo e la carrier non ha coppie USB a impedenza controllata.
- **Contorno:** 74 × 34 mm con due angoli opposti scantonati, come Probe-ably: entra nel contenitore Hammond 1551K. Quattro fori H1-H4, Ø2,7 mm, non metallizzati.
- **Scasso fresato** sotto il modulo: il rame resta ad almeno 0,2 mm dal bordo fresato, il minimo di JLCPCB.
- **Massa:** un anello di rame scoperto lungo il bordo, sui due lati, con via di cucitura; si interrompe intorno al modulo. Un piano di massa sul lato sotto.
- Tutti i componenti sono sul lato sopra. Il lato sotto ha solo loghi.

## Target rumorosi e isolamento

**aDAPt-ably non è isolata:** la massa del target è collegata alla massa del PC attraverso la sonda e il cavo USB.

- **Quando serve un isolatore:** per target alimentati da rete, con stadi di potenza (motori, inverter, alimentatori switching) o con una massa a un potenziale diverso da quella del PC. In queste condizioni l'anello di massa PC - sonda - target porta correnti di modo comune. Solo l'isolamento le ferma. Se il target lavora a tensioni pericolose non riferite a terra, l'isolamento è una funzione di sicurezza. Scegliere un isolatore con la tensione di isolamento giusta.
- **Come:** mettere un isolatore USB tra il PC e la sonda. RP2040 e RP2350 lavorano a USB full speed, quindi un isolatore full speed (ADuM3160/4160 e simili) non riduce la velocità.
- **Rumore su VTref:** R27 con C20 e C22 lo filtra già. Per questo non serve un isolatore.

## Verifiche al banco

### Risultati

Primo prototipo, dicembre 2026: un clone del RP2040-Zero montato su strip, una scheda NUCLEO-F411RE (STM32F411) come target, VTref a 3,3 V. Il collegamento da J2 era un cavo piatto da 10 cm, una scheda adattatore e fili volanti da 20 cm.

| Voce | Risultato |
|---|---|
| Saldature del modulo, resistenze sui GPIO | Giuste, nessun corto (programma di autotest) |
| Rilevamento del target | TGT_SENSE a 2,7 V senza target, con il pull-down interno di GP26 attivo, e a 0,09 V con VTref a 3,3 V |
| Traslatori con DIR fissi | Da scrittura a lettura di SWDIO: 0 errori su 20000 cambi. SWDIOEN e nOE_JTAG spengono i loro canali |
| SWD, pyOCD 0.46.1 | Identificazione, halt, step, resume, RAM. I 512 KB di flash letti correttamente |
| SWD, OpenOCD 0.12.0 | Identificazione, lettura, cancellazione e scrittura della flash: 128 KB di dati casuali riletti correttamente a 1 MHz e a 4 MHz |
| Frequenza di SWCLK | RAM con dati casuali, nessun errore a tutte le frequenze richieste da 500 kHz a 24 MHz. Il massimo reale è 15,6 MHz (calcolato dal clock del programma PIO, non misurato) |
| Reset | Il target ha visto 150 impulsi su 150 (da 20 ms e da 1 ms) e nessun altro reset. Prima, 6 impulsi non avevano avuto effetto finché la scheda NUCLEO non è stata scollegata e ricollegata. La causa non è nota: forse un filo volante, o l'ST-LINK della scheda NUCLEO |
| Segnali JTAG | Provati con un programma a parte, non con `debugprobe`. IDCODE `0x4BA00477` e `0x06431041`. In BYPASS, 0 errori su 128000 bit casuali a ogni frequenza di TCK da 100 kHz a 5,3 MHz, il massimo del programma. TDO è valido sul RP2040 40-48 ns dopo il fronte di discesa di TCK, cavi e target compresi |

### Punti aperti

1. Il rilevamento del target e i traslatori con VTref a 1,65 V e a 3,6 V: livello basso di TGT_SENSE e di nOE_MAIN.
2. I fronti e la frequenza reale di SWCLK e SWDIO, con un oscilloscopio.
3. Il reset all'accensione e in BOOTSEL: deve restare rilasciato.
4. La tensione e la corrente su +3V3 e la temperatura del regolatore del modulo.
5. La luminosità dei LED.
6. Il connettore USB-C sul bordo della scheda e il suo foro nel contenitore.
7. Il montaggio castellato del modulo sopra lo scasso: l'appoggio e la saldatura a mano. Il modulo Waveshare originale.
8. Il modulo RP2350-Zero.
