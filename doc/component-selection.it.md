# Componenti

[English](component-selection.en.md) | Italiano

Questo documento elenca i componenti della scheda, il motivo di ogni scelta e le alternative valutate. Come funziona il circuito è in [design.it.md](design.it.md). La distinta completa per JLCPCB è in [`aDAPt-ably/production/bom.csv`](../aDAPt-ably/production/bom.csv). [datasheets.it.md](datasheets.it.md) elenca i datasheet usati, con i link alle fonti.

Quasi tutti i componenti del lato target sono gli stessi di [Probe-ably](https://github.com/mastupristi/Probe-ably), dove lo stesso blocco è stato progettato per primo.

## Criteri

- **Montaggio:** JLCPCB monta tutti i componenti SMD, connettori compresi. Quindi ogni componente ha un codice LCSC, nei campi `LCSC`, `JLC` e `MFR.Part #` dei simboli. Il modulo è l'unico pezzo da comprare e saldare a parte.
- **Impronte:** impronte IPC standard (non `_HandSolder`) per resistenze, condensatori e LED, perché li monta una macchina.
- **Passivi:** 0402 e classe Basic di JLCPCB dove possibile.
- **Alternative:** ogni componente attivo ha 2-3 alternative con il codice LCSC. "Stessa impronta" dice se un'alternativa si monta senza cambiare il PCB.
- **Prezzi e giacenze** non sono in questo documento perché cambiano. Controllarli su LCSC e JLCPCB prima di ogni ordine.

## Modulo

| Modulo | Chip | Note |
|---|---|---|
| **Waveshare RP2040-Zero** | RP2040 | Riferimento per l'impronta. LDO RT9013-33 |
| Waveshare RP2350-Zero | RP2350A | Stesse misure e stessi pin sui bordi. LDO ME6217C33. Lo stepping A2 ha l'errata E9 sugli ingressi con pull-down debole: la carrier ne tiene conto |
| Cloni del RP2040-Zero | RP2040 | Di solito venduti con le strip. Controllare misure e pin prima di saldare: il regolatore può essere diverso |

- Il modulo **non è nella BOM** (`A1`, escluso dalla distinta): non ha un codice LCSC. Va comprato a parte.
- La carrier usa **solo i 23 pin sui bordi**. Le piazzole sotto il modulo sono diverse nei due moduli e la carrier non le usa.
- L'impronta (`aDAPt-ably:RP2xxx-Zero_Castellated_THT`) ha le posizioni dei fori del modello STEP di Waveshare. Accetta il montaggio castellato sopra lo scasso fresato oppure le strip a passo 2,54 mm.

## Traslatori di livello

| Componente | LCSC | Package | Stessa impronta |
|---|---|---|---|
| **2 × TI SN74AVC4T245PWR (usato)** | C81461 | TSSOP-16 | - |
| 2 × Nexperia 74AVC4T245PW,118 | C80082 | TSSOP-16 | Sì, confermare la piedinatura sul datasheet AVC |
| 2 × Nexperia 74AVCH4T245PW,118 | C426697 | TSSOP-16 | Sì |
| 2 × Diodes 74AVC4T245T16-13 | non su LCSC (Mouser) | TSSOP-16 | Sì, stessa piedinatura di TI |

- Piedinatura TI: VCCA 1, 1DIR 2, 2DIR 3, 1A1 4, 1A2 5, 2A1 6, 2A2 7, GND 8 e 9, 2B2 10, 2B1 11, 1B2 12, 1B1 13, 2OE 14, 1OE 15, VCCB 16.
- **Nexperia AVCH:** ha il bus-hold sugli ingressi, che tiene l'ultimo livello. Le resistenze da 100 kΩ non servirebbero più, ma va valutato l'effetto del bus-hold su TDO e SWDIO.
- **Scartati:** TXU (servono solo per target a 5 V), 74LVC1T45 e 74LVC2T45 (senza OE), TXS e TXB (direzione automatica, non adatta a JTAG/SWD).

## Nessun selettore del ritorno dati

Probe-ably ha un commutatore analogico (SN74LVC1G3157) che manda TDO o SWDIO all'unico ingresso dati dell'FT2232H. Qui SWDI e TDO vanno a due GPIO diversi, quindi il commutatore non serve.

## ESD lato target

| Componente | LCSC | Package | Stessa impronta |
|---|---|---|---|
| **2 × TI TPD4E02B04DQAR (usato)** | C106794 | USON-10 | - |
| 2 × Tech Public TPD4E02B04DQAR-TP | C2841426 | USON-10 | Sì, da verificare |
| 2 × TI TPD4E1U06DBVR | C124691 | SOT-23-6 | No |

Standoff 3,6 V, 0,25 pF, clamp 8,8 V a 5 A TLP. Il clamp è sopra il massimo assoluto di 4,6 V dei traslatori, ma è un valore impulsivo e le resistenze da 100 Ω in serie (22 Ω su VTref) limitano la corrente. Il TPD4E1U06 ha standoff 5,5 V e clamp 11 V a 1 A, quindi protegge meno i traslatori. Il package USON è molto piccolo: difficile da riparare a mano.

## Reset del target

| Componente | LCSC | Package | Stessa impronta |
|---|---|---|---|
| **TI SN74LVC1G07DBVR (usato)** | C7829 | SOT-23-5 | - |
| TECH PUBLIC 74LVC1G07W5-TP | C52098148 | SOT-23-5 | Sì, confermare la piedinatura |
| Nexperia 74LVC1G07GW,125 | C282345 | SOT-353 (TSSOP-5) | No |

- Buffer open-drain non invertente, uscita tollerante a 5,5 V, alimentazione 1,65-5,5 V. Funziona con il codice di serie del reset di `debugprobe` (vedere [design.it.md](design.it.md)).
- **Scartato:** il BSS138 di Probe-ably. Inverte, quindi servirebbe una modifica al firmware.

## Rilevamento del target

| Componente | LCSC | Note |
|---|---|---|
| **hongjiacheng MMBT3904 (usato)** | C7420353 | SOT-23: 1 B, 2 E, 3 C |
| JSMSEMI MMBT3904 | C916374 | Stessa impronta |
| GOODWORK MMBT3904 | C909754 | Stessa impronta |

Non usare un MOSFET per il rilevamento del target. La soglia del BSS138 arriva a 1,6 V, troppo vicina al minimo di 1,65 V di VTref.

## Connettori del target

**J2, 10 poli, 1,27 mm:**

| Componente | LCSC | Note |
|---|---|---|
| **hanxia HX JN1.27-2x5 TP H4.9 (usato)** | C42372555 | Connettore schermato con tacca, corpo 12,65 × 5,0 mm, alto 5,2 mm, senza pioli |
| Samtec SHF-105-01-L-D-SM | C5188550 | Oro, senza pioli: va sulla stessa impronta |

**J3, 20 poli, 1,27 mm:** hanxia HX JN1.27-2x10 TP H4.9, `C42455947`, della stessa serie del 10 poli: corpo 19,0 × 5,0 mm, alto 5,2 mm, senza pioli.

- Le impronte `aDAPt-ably:BoxHeader_2x05_P1.27mm_SMD` e `aDAPt-ably:BoxHeader_2x10_P1.27mm_SMD` vengono da Probe-ably. **Non hanno fori**: vanno bene per i connettori senza pioli. Le piazzole hanno una distanza di isolamento locale di 0,17 mm.
- Un triangolo pieno sulla serigrafia, sopra l'angolo esterno della piazzola 1, indica il pin 1. **La tacca del connettore va da quel lato**, il lato dei pin dispari. Il disegno hanxia non numera i pin, quindi controllare la rotazione nell'anteprima JLCPCB.
- Modelli 3D: hanxia da EasyEDA, in `aDAPt-ably/3dModels/`.

## Passivi e LED

Per i passivi basta un codice, perché ci sono molti componenti equivalenti.

| Valore | Dove | LCSC |
|---|---|---|
| 100 Ω 0402 | In serie ai segnali verso il target (R15-R17, R19, R20) e al reset (R30) | C25076 |
| 22 Ω 0402 | In serie a VTref (R27) | C25092 |
| 1,2 kΩ 0402 | LED giallo D3 (R35) | C25862 |
| 4,7 kΩ 0402 | Pull-down del lato A (R37-R39); LED rossi D2, D4 (R4, R40) | C25900 |
| 10 kΩ 0402 | Pull-up: OE (R32-R34), GP8 (R5), GP1 (R6), lato A di TDO e della lettura di SWDIO (R12, R13), collettore di Q2 (R43) | C25744 |
| 15 kΩ 0402 | LED verdi D1, D5 (R3, R44) | C25756 |
| 22 kΩ 0402 | Pull-up di nRESET verso VTREF (R36) | C25768 |
| 47 kΩ 0402 | Base del rilevamento del target (R41) | C25792 |
| 100 kΩ 0402 | Nodi lato target (R21-R23, R25), VTREF (R28), base di Q2 (R42). R26 non montata | C25741 |
| 0 Ω 0402 | nOE_MAIN dal rilevamento del target (R2), pin 9 del connettore a massa (R31). R1 non montata | C17168 |
| 100 nF 0402 | Bypass (C19, C21, C23), VTREF (C20, C22) | C1525 |
| 1 µF 0402 | VTREF (C24), **non montato** | C52923 |
| LED 0805 verde | 3V3 (D1), VTREF (D5): KENTO KT-0805G | C2297 |
| LED 0603 rosso | RUN (D2), DBG (D4): KENTO KT-0603R | C2286 |
| LED 0603 giallo | USB (D3): NationStar NCD0603Y2 | C89811 |

- **Non montati (DNP):** R1 (nOE_MAIN da GP7, alternativa a R2), R26 (secondo pull-up sul pin 2) e C24 (VTREF).
- **LED:** le resistenze danno circa la stessa luminosità. Il giallo rende meno del rosso, quindi ha la resistenza più bassa. La luminosità cambia molto da un LED all'altro.

## Contenitore

Il PCB ha il contorno di Probe-ably: **74 × 34 mm, con due angoli opposti scantonati**. È la misura massima del PCB per il contenitore in plastica **Hammond 1551K** (80 × 40 × 20 mm). Le pareti di testa del contenitore tengono anche la scheda in posizione.

- **Fori:** H1-H4, Ø2,7 mm, non metallizzati. Viti #2 nelle colonnine del 1551K, distanziali M2,5 negli altri casi.
- **USB-C:** il connettore è sul modulo, sul lato corto a sinistra. Il suo fronte è circa sul bordo del PCB (stima da una foto del modulo, non misurata). Fare il foro nella parete largo quanto la parte stampata della spina.
- **J2 e J3 sono verticali:** il cavo entra dall'alto. Un contenitore chiuso ha bisogno di una feritoia nel coperchio sopra i connettori.
- **LED:** si vedono da fori o guide di luce nel coperchio.
- Non esiste un contenitore già forato per USB-C e connettori a passo 1,27 mm. Le alternative sono un contenitore stampato in 3D o un coperchio fatto come PCB.
