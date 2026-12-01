🇬🇧 [English](README.md)

# OpenOSC

[![Total release downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbve%2FOpenOSC%2Fdownload-badges%2Fdownloads.json&query=%24.total&label=downloads&color=brightgreen&style=plastic)](https://github.com/bve/OpenOSC/releases)
[![ZT703S firmware downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbve%2FOpenOSC%2Fdownload-badges%2Fdownloads.json&query=%24.ZT703S&label=ZT703S%20downloads&color=brightgreen&style=plastic)](https://github.com/bve/OpenOSC/releases)
[![ZT706S firmware downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbve%2FOpenOSC%2Fdownload-badges%2Fdownloads.json&query=%24.ZT706S&label=ZT706S%20downloads&color=brightgreen&style=plastic)](https://github.com/bve/OpenOSC/releases)
[![Latest release](https://img.shields.io/github/v/release/bve/OpenOSC?style=plastic)](https://github.com/bve/OpenOSC/releases/latest)
[![GitHub stars](https://img.shields.io/github/stars/bve/OpenOSC?style=plastic)](https://github.com/bve/OpenOSC/stargazers)
<a href="https://upstar.dev/r/bve/OpenOSC"><picture><source media="(prefers-color-scheme: dark)" srcset="https://upstar.dev/badge/bve/OpenOSC/rank-card-dark.svg"><img alt="Upstar" src="https://upstar.dev/badge/bve/OpenOSC/rank-card.svg" width="250" height="55"></picture></a>
<a href="https://upstar.dev/t/embedded/week/2026-11-23"><picture><source media="(prefers-color-scheme: dark)" srcset="https://upstar.dev/badge/bve/OpenOSC/award/embedded-dark.svg"><img alt="Upstar: n. 3 tra i progetti in maggiore crescita della settimana nella categoria Embedded, 23–29 novembre 2026" src="https://upstar.dev/badge/bve/OpenOSC/award/embedded.svg" width="250" height="55"></picture></a>

Firmware open source per gli oscilloscopi-multimetri portatili **ZT703S** e **ZT706S**.

OpenOSC sostituisce l'applicazione originale con un proprio firmware di oscilloscopio, multimetro e
generatore di segnali. Aggiunge inoltre un piccolo bootloader Recovery che aggiorna il firmware da
una chiavetta USB.

**Documentazione:** la [wiki](https://github.com/bve/OpenOSC/wiki) contiene una guida utente per ogni
strumento, il riferimento SCPI, la risoluzione dei problemi e pagine per i contributori.

> **Stato:** lavori in corso. Lo ZT703S è il principale dispositivo di sviluppo e collaudo.
> **ZT706S:** non ne ho uno. Alcuni utenti lo usano, ma molte funzioni non sono state provate su questo modello.
> **Cloni di ZT703S e ZT706S:** dovrebbero funzionare anch'essi: installare i file del modello su cui si basano.
> Se qualcosa non funziona su un clone, [aprire una issue](https://github.com/bve/OpenOSC/issues/new/choose).

> [!WARNING]
> **OpenOSC è in sviluppo attivo.** Se serve il funzionamento consolidato del firmware originale, usare quello.
>
> **Non mi assumo alcuna responsabilità per dispositivi resi inutilizzabili o danneggiati.** Questo firmware
> viene installato interamente a proprio rischio.

> [!NOTE]
> **Si può sempre tornare al firmware originale.** OpenOSC non modifica mai il bootloader di fabbrica,
> la calibrazione né le impostazioni di fabbrica. Il bootloader di fabbrica accetta ancora gli
> aggiornamenti ufficiali, quindi installare il firmware ufficiale sostituisce completamente OpenOSC.
> Vedere [Tornare al firmware originale](#tornare-al-firmware-originale).

## Schermate

Acquisite su uno ZT703S con OpenOSC. Le schermate Bode riproducono una scansione registrata di un filtro twin-T nell'interfaccia attuale.

<table>
  <tr>
    <td><img src=".github/images/scope.png" width="320" alt="Oscilloscopio: onde quadre su CH1 e CH2 a circa 20 kHz e 40 kHz, con letture di frequenza e picco-picco e l'etichetta della memoria di registrazione"></td>
    <td><img src=".github/images/multimeter-charge.png" width="320" alt="Multimetro: milliampere in continua, carica con segno in mAh accanto alla portata e statistiche MIN/MAX/AVG"></td>
  </tr>
  <tr>
    <td align="center">Oscilloscopio, due canali</td>
    <td align="center">Multimetro con contatore di carica</td>
  </tr>
  <tr>
    <td><img src=".github/images/bode.png" width="320" alt="Analizzatore Bode: scansione registrata di un twin-T con le frequenze di taglio f1 e f2 e il marcatore del notch f0"></td>
    <td><img src=".github/images/multimeter-range.png" width="320" alt="Multimetro: tensione continua sulla portata 2,5 V con le tacche del grafico a barre allineate alla scala di 0,5 V"></td>
  </tr>
  <tr>
    <td align="center">Diagramma di Bode (riproduzione di una scansione registrata)</td>
    <td align="center">Grafico a barre del multimetro sulla portata 2,5 V</td>
  </tr>
  <tr>
    <td><img src=".github/images/scope-record-memory.png" width="320" alt="Oscilloscopio: memoria di registrazione da 512K a 140 MS/s, con un segno di minore per il margine di acquisizione"></td>
    <td><img src=".github/images/multimeter-capacitance.png" width="320" alt="Vista analogica della capacità del multimetro: portata 9,999 nF con un quadrante nominale da 10 nF"></td>
  </tr>
  <tr>
    <td align="center">Memoria di registrazione da 512K a 140 MS/s</td>
    <td align="center">Scala analogica della capacità del multimetro</td>
  </tr>
  <tr>
    <td><img src=".github/images/scope-readouts.png" width="320" alt="Oscilloscopio: due letture per canale, cursori temporali e la parola di stato STOP"></td>
    <td><img src=".github/images/multimeter-large.png" width="320" alt="Multimetro: lettura grande da 80 px sotto il quadrante analogico"></td>
  </tr>
  <tr>
    <td align="center">Due letture per canale, cursori temporali</td>
    <td align="center">Multimetro, lettura grande</td>
  </tr>
  <tr>
    <td><img src=".github/images/interleave-703.png" width="320" alt="Impostazioni delle prestazioni: Interleave CH1 attivo, 200 MS/s"></td>
    <td><img src=".github/images/interleave-offset.png" width="320" alt="Calibrazione dell'oscilloscopio: offset di interleave di +9,8 codici salvato per 200 MHz"></td>
  </tr>
  <tr>
    <td align="center">Interleave di CH1 sullo ZT703S (sperimentale)</td>
    <td align="center">Calibrazione dell'offset di interleave</td>
  </tr>
  <tr>
    <td><img src=".github/images/bode-notch-table.png" width="320" alt="Tabella Bode: la riga del notch è contrassegnata f0 e CH2 basso, con la fase mostrata come trattini"></td>
    <td><img src=".github/images/multimeter-type-k.png" width="320" alt="Multimetro: lettura di una termocoppia 22,5 °C"></td>
  </tr>
  <tr>
    <td align="center">Tabella Bode (riproduzione di una scansione registrata)</td>
    <td align="center">Temperatura con termocoppia</td>
  </tr>
  <tr>
    <td><img src=".github/images/decoder-split.png" width="320" alt="Decodificatore di protocollo, vista divisa: forma d'onda SPI in alto, tabella decodificata in basso"></td>
    <td><img src=".github/images/decoder-can.png" width="320" alt="Decodificatore di protocollo: tabella dei frame CAN con ID, dati e stato"></td>
  </tr>
  <tr>
    <td align="center">Decodificatore di protocollo: vista divisa (SPI)</td>
    <td align="center">Decodificatore di protocollo: tabella CAN</td>
  </tr>
  <tr>
    <td><img src=".github/images/decoder-i2c.png" width="320" alt="Decodificatore di protocollo: tabella delle transazioni I2C con indirizzi e dati"></td>
    <td><img src=".github/images/decoder-canfd-detail.png" width="320" alt="Decodificatore di protocollo: dettaglio di un frame CAN FD con il suo payload di 64 byte"></td>
  </tr>
  <tr>
    <td align="center">Decodificatore di protocollo: tabella I²C</td>
    <td align="center">Dettaglio di un frame CAN FD</td>
  </tr>
  <tr>
    <td><img src=".github/images/decoder-uart.png" width="320" alt="Decodificatore di protocollo: tabella dei frame UART"></td>
    <td><img src=".github/images/decoder-uart-autobaud.png" width="320" alt="Impostazioni del decodificatore: baud rate UART rilevato automaticamente"></td>
  </tr>
  <tr>
    <td align="center">Decodificatore di protocollo: tabella UART</td>
    <td align="center">Rilevamento del baud rate UART</td>
  </tr>
  <tr>
    <td><img src=".github/images/decoder-dmx512-detail.png" width="320" alt="Dettaglio di un pacchetto DMX512 con lo start code, gli slot numerati e le temporizzazioni di BREAK e mark-after-break"></td>
    <td><img src=".github/images/menu-high-contrast.png" width="320" alt="Impostazioni del display con testo dei menu bianco su nero e contorno di selezione ciano"></td>
  </tr>
  <tr>
    <td align="center">Dettaglio di un pacchetto DMX512</td>
    <td align="center">Menu ad alto contrasto</td>
  </tr>
  <tr>
    <td><img src=".github/images/multimeter-analog.png" width="320" alt="Vista analogica del multimetro: portata 1 kV in continua con le divisioni del quadrante da 0 a 1000 V"></td>
    <td><img src=".github/images/generator.png" width="320" alt="Generatore di segnali: sinusoide a 1 kHz con frequenza, anteprima della forma d'onda e tasti funzione in basso"></td>
  </tr>
  <tr>
    <td align="center">Vista analogica del multimetro, portata 1 kV in continua</td>
    <td align="center">Generatore di segnali</td>
  </tr>
  <tr>
    <td><img src=".github/images/multimeter-hold-modes.png" width="320" alt="Impostazioni HOLD del multimetro: modalità Manual, Delayed, Stable e Auto"></td>
    <td><img src=".github/images/multimeter-auto-hold.png" width="320" alt="Multimetro in Auto HOLD: una lettura stabile mantenuta automaticamente"></td>
  </tr>
  <tr>
    <td align="center">Modalità HOLD del multimetro</td>
    <td align="center">Auto HOLD</td>
  </tr>
  <tr>
    <td><img src=".github/images/scheme-daylight.png" width="320" alt="Oscilloscopio con la combinazione di colori Daylight"></td>
    <td><img src=".github/images/scheme-amber.png" width="320" alt="Oscilloscopio con la combinazione di colori Amber"></td>
  </tr>
  <tr>
    <td align="center">Combinazione di colori Daylight</td>
    <td align="center">Combinazione di colori Amber</td>
  </tr>
  <tr>
    <td><img src=".github/images/settings-uptime.png" width="320" alt="Menu Settings con il tempo trascorso dall'avvio nell'intestazione"></td>
    <td><img src=".github/images/generator-layout.png" width="320" alt="Editor del layout del generatore: scelta della posizione dei blocchi di frequenza, anteprima e pulsanti"></td>
  </tr>
  <tr>
    <td align="center">Settings con il tempo di attività</td>
    <td align="center">Layout del generatore</td>
  </tr>
  <tr>
    <td><img src=".github/images/fft.png" width="320" alt="FFT, finestra di Blackman, 2048 punti, con cursori di frequenza"></td>
    <td><img src=".github/images/xy.png" width="320" alt="Modalità XY: due onde quadre in quadratura"></td>
  </tr>
  <tr>
    <td align="center">FFT con cursori</td>
    <td align="center">Modalità XY</td>
  </tr>
</table>

## Funzionalità

**Oscilloscopio**

- Due canali, da 20 mV/div a 10 V/div, base dei tempi da 10 ns/div a 20 s/div
- Modalità di trigger Auto, Normal e Single, con posizione di pre/post-trigger regolabile e trigger centrato.
  Toccare **F3** per selezionare Trigger e usare Sinistra/Destra per regolare il pretrigger. Toccare di nuovo **F3** per scorrere le modalità.
  Il menu Trigger supporta Edge, Pulse width, Runt, Rise/fall time e Video (sincronismo PAL/SECAM e NTSC). [Impostazione del trigger](docs/SCOPE_TRIGGERS.it.md)
  Tenere premuto **F3** per portare il livello di trigger al punto medio del segnale e il pretrigger al 50%. Panoramica con **F2**
- Modalità Roll continua per le basi dei tempi lente (200 ms/div e più lente)
- Abilitare la somma o la sottrazione in **Analyze → Display → View → MATH**. Con entrambi gli ingressi abilitati,
  toccare **F1** o **F2** per scorrere CH1, CH2 e MATH. Su F1, Su/Giù percorre gli stessi valori predefiniti di
  V/div dei canali di ingresso, con passi aggiuntivi per lo zoom digitale. La scala usa il rapporto della sonda del
  primo ingresso nell'espressione MATH. Su F2, Su/Giù sposta verticalmente la traccia. L'impostazione
  **MATH coupling** può rimuovere il valore medio della traccia visibile.
  **Home view** ripristina la scala e il centro predefiniti.
- Memoria di registrazione da 64K a 512K punti sui canali abilitati. La panoramica della registrazione mostra il
  budget usato per l'acquisizione visualizzata. Un'etichetta come `<512K` indica che il piano di acquisizione riserva una parte
  di quel budget, ad esempio come margine DMA alle frequenze di campionamento più alte. Il prefisso dipende solo
  dal piano, quindi resta stabile finché le impostazioni non cambiano. **Analyze → Acquisition → Captured**
  mostra il numero esatto di punti per canale nella registrazione visualizzata.
- Nel profilo predefinito **Quick**, toccare **AUTO** per avviare l'Auto Setup o annullarlo mentre è in corso.
  Tenere premuto **AUTO** per 2 s in Y-T per aprire **Zoom & Pan**. Su/Giù eseguono lo zoom della vista, Sinistra/Destra la panoramica e
  **F4** torna alla scheda precedente. Il profilo **Classic** usa un tocco per azzerare la panoramica e una pressione prolungata per
  avviare l'Auto Setup. Scegliere il profilo e le azioni di pressione prolungata di **F2**/**F4** in **Settings → Display → Scope shortcuts**.
  L'Auto Setup può centrare un segnale con offset in continua e usare la sua escursione picco-picco per scegliere V/div.
  Abilitare lì **Keep zoom** per conservare lo zoom orizzontale dopo un Auto Setup o una variazione di time/div in HOLD.
  L'Auto Setup centra comunque la panoramica, e tenendo premuto **F2** si azzerano esplicitamente zoom e panoramica.
- Tenere premuto **F1** per scegliere il rapporto della sonda del canale selezionato, inclusi 20:1, 200:1 e 10000:1 (**X10K** nella scheda Position).
  Tenere premuto **F2** per Home view o Reset zoom & pan. Tenere premuto **F4** per aprire l'editor assegnato.
  Tornando dalla scorciatoia delle impostazioni del cursore si seleziona il primo cursore abilitato per il controllo con i tasti freccia
- Misure su schermo configurabili, due per canale nel piè di pagina, cursori di tempo e di livello
- **Settings → Display → Swap CH1/CH2** scambia le etichette, i colori e le colonne di misura dei canali
  sullo schermo. Il valore predefinito è Off. I menu Channel e Trigger mostrano entrambi i numeri quando i canali sono scambiati.
  Acquisizione, SCPI, calibrazione e cablaggio del decodificatore usano i numeri fisici degli ingressi.
- Contatore di frequenza hardware con sovrapposizione mediata sullo schermo. In **Analyze → Display →
  Frequency counter**, **Decimals** seleziona Auto (predefinito) oppure da 2 a 6 cifre decimali per i conteggi stabilizzati nella sovrapposizione
  e nella misura FC. Il piè di pagina mostra l'ultimo conteggio e usa meno cifre se lo spazio è scarso. La
  modalità di conteggio determina la risoluzione della misura.
  **Timed edges** migliora la risoluzione dei segnali lenti su CH1 e
  **Trace f (~)** può mostrare una stima ricavata dalla forma d'onda quando il comparatore conta zero fronti.
  In **Analyze → Measurements**, **Short window f/T** può usare un conteggio hardware recente quando la
  finestra di misura è troppo breve per risolvere frequenza e periodo. Queste opzioni sono disattivate per impostazione predefinita.
- Forme d'onda XY, MATH e di riferimento; interpolazione sin(x)/x e spline, persistenza con dissolvenza o infinita, Glow
- Densità della forma d'onda per canale (**Channel → Density**) in Y-T e Y-T+FFT. Scegliere **Colors** per mostrare
  i percorsi rari con colori più freddi e quelli frequenti con colori più caldi, oppure **Mono** con un colore selezionabile.
  Il valore predefinito di Density è **Off**. La sua cronologia segue **Analyze → Display → History → Persistence**.
  Density usa una cronologia di 1 s con Persistence Off. **Infinite** conserva ogni percorso osservato e
  **Clear history and reference** avvia un nuovo accumulo
- Luminosità della griglia (**Analyze → Display → View → Grid brightness**, 0–100 %) e luminosità separata della traccia
  per CH1 e CH2 (**Channel → Trace brightness**, 10–100 %). Entrambe si attenuano verso lo sfondo del
  grafico sugli schemi scuri e chiari. La luminosità della traccia si applica anche a Peak Hold, Persistence, Glow,
  X-Y (CH1) e Density. Colori, etichette e marcatori dei canali mantengono il contrasto pieno
- **Analyze → Display → View → Square grid** adatta 10 × 5 divisioni quadrate in ogni vista.
  Y-T mostra dieci divisioni temporali e un'escursione verticale pari a cinque volte il V/div selezionato. Il valore
  predefinito è la griglia 10 × 8.
- FFT fino a 2048 punti con quattro funzioni finestra, scala in dBFS o lineare. In **Analyze → Display → FFT**,
  selezionare un canale disponibile in **FFT source** per mostrarne lo spettro, oppure **Off** per tornare a Y-T.
  Usare **Analyze → Display → View** per selezionare **Y-T+FFT** per una sovrapposizione. Abilitare **FFT full rate**
  in **Analyze → Display → FFT** per analizzare 2048 campioni consecutivi alla frequenza propria della registrazione
  e mostrare le frequenze fino a metà di tale frequenza. La finestra segue il trigger o il marcatore della posizione
  di trigger della registrazione, ripiega sul centro e in Roll prende i campioni più recenti. La mappa della registrazione
  evidenzia l'intervallo analizzato. Full rate è disattivato per impostazione predefinita, il che mantiene la spaziatura
  più fine dei bin della FFT decimata dell'intera registrazione. La lettura **Pk** mostra la componente più forte che si distingue
  chiaramente dal rumore e dall'allargamento della finestra attorno alla continua. Mostra -- quando il contenuto più forte è inferiore
  alla risoluzione (sotto circa due bin, tre con Blackman), anche accanto a una componente più debole ma risolta:
  scegliere una base dei tempi più lunga.
- Decodificatori di protocollo (**Analyze → Decoder**): UART (TTL), RS-232 e RS-485 con autobaud, DMX512, I²C, SPI, LIN, CAN e ISO CAN FD.
  Forma d'onda con annotazioni, vista divisa o tabellare e dettaglio degli eventi. **Decoder → Save CSV** esporta la
  decodifica completata in `/openosc/DECODE`.

  Selezionare il canale RX e usare l'accoppiamento in continua (DC). **UART (TTL)** ha come valori predefiniti riposo alto con soglia
  di 1,65 V e funziona anche sul lato logico di un transceiver RS-232. **RS-232** usa il riposo
  negativo e una soglia separata che per impostazione predefinita è 0 V. A tale soglia, l'isteresi Auto è
  larga almeno 3 V (±1,5 V), il che respinge il rumore vicino a 0 V su un ingresso a riposo o scollegato. Entrambe le modalità
  condividono baud rate, bit di dati, parità, bit di stop e ordine dei bit.

  **RS-485** e **DMX512** decodificano la coppia come CH1 − CH2 (Data+ su CH1, Data− su CH2, entrambi in
  accoppiamento DC) rispetto a una soglia propria, 0 V per impostazione predefinita, con una scelta di Polarity per una coppia cablata
  al contrario. Funziona anche l'uscita logica di un ricevitore su un solo canale. RS-485 usa le impostazioni di
  framing UART; DMX512 verifica BREAK e MAB secondo ANSI E1.11 e mostra lo START code e
  ogni slot. Vedere [Decodifica RS-485 e DMX512](docs/DECODER_RS485_DMX512.it.md) per il collegamento sicuro della sonda
  e i requisiti della registrazione.
- Analizzatore Bode (**Analyze → Bode (FRA)**): guadagno e fase di un circuito in funzione della frequenza con il
  generatore integrato, cursori, frequenza d'angolo a −3 dB `fc` per le risposte passa-basso e passa-alto,
  frequenze di taglio `f1` e `f2` con frequenza centrale misurata `f0` per le risposte passa-banda e notch,
  larghezza di banda, margini di guadagno e di fase, esportazione CSV
- Calibrazione di zero e guadagno di entrambi i canali, memorizzata su file e mai scritta nella calibrazione di fabbrica
- Profili di prestazioni selezionabili: 200/100, 280/140 e 360/90 (MHz di core / MS/s per canale),
  commutati istantaneamente senza riavvio
- Interleave di CH1 sui due ADC, fino a 280 MS/s sul solo CH1. Entrambi i modelli offrono Off, On e Auto.
  Sullo ZT703S l'interleave è sperimentale, con calibrazione su dispositivo dell'offset e del guadagno/temporizzazione.
  La sua modalità Auto segue la regola MKR: CH1 da solo a 10 o 25 ns/div sui profili 200 e 280 MHz,
  tranne in Roll o mentre il generatore trasmette dal DAC. On usa l'interleave su CH1 da solo a ogni base dei tempi
  e profilo. Lo ZT703S ha come valore predefinito Off e lo ZT706S Auto (la regola originale)
- Salvataggio delle forme d'onda in `/openosc/CAPTURES` da **Analyze** con **Save waveform CSV.gz** oppure
  **Save waveform RAW.gz**. Entrambi usano la compressione gzip in streaming. Decomprimere il file su un
  computer per recuperare i dati CSV o RAW. OpenOSC controlla lo spazio libero mentre scrive i byte
  compressi e rimuove il file temporaneo se il salvataggio esaurisce lo spazio.
- **Settings → Files & USB → Waveforms** elenca le forme d'onda salvate con le rispettive dimensioni. F3 elimina
  il file selezionato dopo una conferma. **Clear waveforms** elimina tutte le forme d'onda dopo una
  conferma, e F4 lo interrompe a metà. Entrambi riguardano i file in `/openosc/CAPTURES` con estensione
  `.CSV`, `.RAW`, `.CSV.GZ` o `.RAW.GZ` in qualsiasi combinazione di maiuscole e minuscole, comprese le esportazioni non compresse
  del firmware precedente. Terminare ogni salvataggio di forme d'onda o download USB prima di eliminare le forme d'onda.

**Multimetro**

- Tensione continua/alternata, millivolt, corrente continua/alternata e milliampere, resistenza, continuità, diodo, capacità
- Temperatura con termocoppia in °C o °F per i tipi B, E, J, K, N, R, S e T. Scegliere il tipo in **Measurement → Thermocouple type** (K per impostazione predefinita). In **Measurement → Junction source**, scegliere **Manual** (25 °C per impostazione predefinita), **MCU at startup** oppure **MCU live**. L'opzione all'avvio mantiene la temperatura del die rilevata all'avvio del firmware. L'opzione live la aggiorna circa una volta al secondo. Man mano che lo strumento si riscalda, la temperatura del die può discostarsi dalla temperatura ai morsetti della termocoppia.
- Portate automatiche e manuali (il tasto AUTO/RANGE funziona come nel firmware originale) e REL
- Modalità HOLD (**MENU → Measurement → Hold**): Manual, Delayed (dopo un conto alla rovescia), Stable (attende
  una lettura stabile) e Auto (mantiene ogni nuova lettura stabile)
- Statistiche, grafico di andamento e registrazione CSV. MIN, MAX e AVG restano visibili durante OL. L'accumulo
  riprende con la successiva lettura valida nello stesso contesto di misura, anche dopo una
  variazione di portata AUTO. Un cambio di funzione, REL e **Reset statistics** avviano un nuovo periodo.
  Una lettura OL interrompe la curva di andamento in tempo reale.
  **MENU → Display → Statistics** mostra la lettura corrente a cifre grandi con MIN/MAX/AVG sotto.
  È offerto solo quando l'impostazione **Statistics** è disattivata; se è attiva, Primary le mostra già.
- Resistenza e capacità usano Ω, kΩ, MΩ e pF, nF, µF sul display, anche per REL
  e MIN/MAX/AVG. La precisione visualizzata segue la risoluzione del multimetro. Ad esempio,
  0,6700 MΩ appare come 670,0 kΩ, 0,090 nF come 90 pF e 22,00 mF come 22000 µF. **Range** mostra
  il limite di portata del multimetro nella sua unità, quindi una lettura di 90 pF sulla portata 9,999 nF mostra
  `Range 9.999 nF` con la lettura in pF.
- **Settings → Display → Reading digits size** imposta il layout della lettura digitale. **Normal** pone
  l'unità a destra sulla stessa riga. **Large** (predefinito) la pone sopra le cifre sul bordo destro,
  lasciando tutta la larghezza alla lettura. MIN, MAX e AVG omettono l'unità quando tutti e tre usano
  l'unità della lettura principale. OL appare centrato senza unità.
- **Settings → Display → DMM: remember function** (predefinito Off) fa sì che F1–F4 tornino all'ultima funzione
  usata nel gruppo di quel tasto. Ad esempio, dopo Diode su F2 e poi V su F1, F2 seleziona di nuovo Diode
  invece di Resistance. Una volta visualizzata la nuova funzione, premere lo stesso tasto scorre il suo gruppo.
  Le funzioni vengono ricordate dall'accensione. Sullo ZT706S, AC V.F.C. ritorna come V AC.
- Registrazione di sessione senza PC (**MENU → Measurement → Session log**): righe a intervalli (conteggio, minimo, massimo
  e media delle letture in ogni intervallo) oppure registrazioni a evento (un nuovo record ogni volta che la lettura
  esce da una banda percentuale), interrotta manualmente, a una durata impostata o quando si esce dal multimetro.
  Le sessioni salvate si aprono sul dispositivo come andamento con cursore, zoom e panoramica e restano file CSV in
  `/openosc/LOGS`. Vedere [Registrazione di sessione del DMM](docs/DMM_SESSION_LOGGING.it.md)
- Contatore di amperora in corrente continua (A e mA): la carica con segno dalla selezione della funzione,
  mostrata come mAh o Ah accanto alla portata. Conta finché le letture sono valide e arrivano a distanza di al massimo 2 s
  (un sovraccarico, l'HOLD o il REL del multimetro, una lettura persa o corrotta, o un intervallo più lungo lo mettono
  in pausa, senza stimare nulla per il tempo mancante). HOLD manuale e REL modificano solo il display. Una
  commutazione confermata a un'altra funzione o l'ingresso nella schermata del multimetro lo azzera; un cambio di portata o
  una nuova selezione della stessa funzione lo conserva.
- Lettura grande da 72/80 px quando grafico a barre e statistiche sono disattivati
- Le etichette del grafico a barre seguono la portata attiva in unità di misura. La portata 2,5 V va da 0 a 2,5 V
  a passi di 0,5 V. Ogni tacca si estende sotto la barra e si allinea al relativo valore di scala. Il quadrante analogico
  riporta la propria scala nell'unità della lettura. Sia sulla barra sia sul quadrante, le portate che terminano al di sotto dei
  conteggi del multimetro, come 1000 V DC, 750 V AC e 10 A, raggiungono il fondo scala alla fine della portata.
  **MENU → Bar scale unit** mostra o nasconde l'unità dopo l'ultimo numero della barra. È attivo per impostazione predefinita.

**Generatore di segnali**

- Sei forme d'onda: sinusoidale, quadra, triangolare, semisinusoidale, sinusoidale positiva e a dente di sega
- Immissione della frequenza cifra per cifra; duty cycle per l'onda quadra
- Continua a funzionare in background mentre si usa l'oscilloscopio o il multimetro
- L'uscita è OFF dopo l'accensione per impostazione predefinita, oppure ripristina l'ultimo stato
  (**Settings → Device → Power → Generator at startup**)
- Schermata riorganizzabile (**Settings → Display → Generator layout**)
- ZT703S: uscita quadra come nel firmware originale (DAC sotto 1 kHz, PWM da 1 kHz) oppure PWM
  sempre; preimpostazione Reference 1 kHz
- [Riproduzione di forme d'onda arbitrarie](docs/AWG.it.md) da CSV o SCPI/VISA binario, da 2 a 1024 punti sullo
  ZT703S e da 20 a 255 punti sullo ZT706S. La copertura dei test per lo ZT706S è limitata ai controlli sull'host.
- ZT706S: il suo modulo generatore esterno, fino a 10 MHz

**USB e controllo remoto**

- USBTMC e CDC (porta COM virtuale) con comandi SCPI, in parallelo all'interfaccia locale
- [Estensioni SCPI per client desktop](docs/SCPI_DESKTOP.it.md) per frame, picchi, misure e trasferimenti di file, e impostazione del decodificatore di protocollo
- [Modulo complementare ESP32-C3 per ZT703S](src/esp32c3/README.it.md) facoltativo con SCPI via Wi-Fi e Bluetooth LE
- Aggiornamenti del firmware via SCPI su USB con [USB CDC o USBTMC](docs/SCPI_DESKTOP.it.md)
- Profili di comandi compatibili con gli oscilloscopi Rigol DS e con il multimetro OWON XDM1041, così
  il software per PC esistente, come ngscopeclient, può comunicare con il dispositivo
- [Fyfar](https://github.com/Fyfar) ha realizzato un'applicazione web per oscilloscopio, multimetro, generatore di segnali
  e analizzatore Bode.
  Si collega via USB tramite Web Serial. [OpenOSC Panel](https://github.com/Fyfar/openosc-panel)
- [Flavio Morsoletto (fletto2)](https://github.com/fletto2) ha realizzato un'applicazione desktop per Windows, macOS e
  Linux con vista oscilloscopio in tempo reale e pannelli per multimetro e generatore. Usa le estensioni SCPI
  desktop di OpenOSC via USB. [zoyi_gui](https://github.com/fletto2/zoyi_gui)
- `SYSTem:KEY <name>[,<ms>]` preme un tasto del pannello attraverso il vero percorso di ingresso: `F1`..`F4`, `MENU`, `UP`,
  `DOWN`, `LEFT`, `RIGHT`, `MODE`, `HOLD`, `AUTO`, `REL`, tenuto premuto per `<ms>` (predefinito 100, da 30 a 10000);
  `*OPC?` risponde quando il tasto viene rilasciato e la sua pressione è stata gestita. La pressione prolungata (1 s; 2 s
  per `AUTO` e `REL`) viene conteggiata dalla pressione filtrata dal debounce, a circa 26 ms, quindi `F1,1000` è comunque
  una pressione breve. `AUTO` nella schermata del multimetro agisce a partire da 52 ms di pressione. Come sul pannello, `REL` tenuto premuto più a lungo di
  **Settings → Device → Power → Power-off hold**, conteggiato dall'inizio della pressione, spegne il dispositivo
  e `MODE` che cambia la modalità dello strumento ricollega l'USB, quindi la risposta va persa
- Modalità USB Remote: il PC controlla il dispositivo mentre lo schermo continua a mostrare i dati in tempo reale
- I dati USB funzionano solo nel profilo di prestazioni 200/100. Collegarsi direttamente a una porta del PC:
  sono note disconnessioni, soprattutto attraverso hub USB.
- **Settings → Files & USB → USB controller** offre Enabled (predefinito), Disabled e Auto.
  Auto prova all'avvio o quando il segnale di alimentazione USB sale. Senza un computer, spegne il
  controller dopo 5 s sul bus. Un collegamento che richiede di sospendere l'acquisizione può attendere fino a
  30 s. Finché il segnale di alimentazione resta alto, Auto riprova dopo 30 s, 60 s e poi ogni 2 min.
  Scegliere Auto con il controller già spento avvia quella pianificazione da 30 s. Un
  computer rilevato mantiene acceso il controller finché il segnale di alimentazione è alto, anche durante la sospensione.
  Il controller si spegne quando sia il segnale di alimentazione sia l'host sono assenti da 5 s.
  USB Remote è disponibile mentre il controller è collegato e lo mantiene acceso per tutta la sessione.
- Il firmware rilasciato prima di USB Auto considera `"controller": "auto"` non valido e carica i valori predefiniti
  o una copia precedente delle impostazioni. Per conservare le impostazioni tornando a una versione precedente, selezionare Enabled o Disabled
  e salvare con un normale riavvio prima di installare il firmware più vecchio.

**Interfaccia e file**

- Interfaccia utente basata su LVGL in inglese, cinese semplificato, russo, spagnolo e italiano. Sceglierla in
  **Settings → Language**; si applica subito e viene salvata con le impostazioni. Recovery resta
  in inglese. [Traduzione di OpenOSC](docs/TRANSLATING.it.md)
- L'inglese è integrato nel firmware, insieme al nome proprio di ogni lingua in
  **Settings → Language**. Gli altri glifi di cinese semplificato, russo, spagnolo e italiano (cirillico,
  lettere accentate, ideogrammi) formano un pacchetto di font nel `.OSC` del firmware. Recovery lo installa in
  `/openosc/FONTS/LNG-XXXXXXXX.FNT` sull'unità di archiviazione. Se è selezionata una di queste lingue e il
  pacchetto non è disponibile, il firmware usa l'inglese e mostra un avviso. Reinstallare il `.OSC` del firmware
  in Recovery ripristina il pacchetto.
- L'intestazione di Settings mostra il tempo trascorso dall'avvio del firmware (ore, minuti e secondi)
- Schermate riorganizzabili: sull'oscilloscopio, scegliere l'ordine di forma d'onda, misure
  e tasti funzione (**Analyze → Layout**); sul multimetro, l'ordine di lettura,
  statistiche/barra/andamento, quadrante e tasti funzione (**MENU → Layout**). I tasti funzione sono in
  basso per impostazione predefinita, nello stesso ordine dei tasti fisici F1–F4
- Le etichette sopra F1–F4 mostrano sempre che cosa fa ciascun tasto in quel momento; nei menu restano
  in basso, subito sopra i tasti
- **Settings → Display → Left key in menus** ha come valore predefinito Back. Step seleziona la scelta precedente
  oppure disattiva un interruttore. In un elenco di scelte aperto, Sinistra e Destra spostano di una voce, senza ricominciare dall'inizio o dalla fine dell'elenco.
  F4 torna indietro o annulla una modifica.
- **Settings → Display → Menu contrast** ha come valore predefinito Theme. High contrast dà ai menu sfondi neri,
  testo bianco e un'evidenziazione della selezione distinta su tutti gli strumenti.
- Combinazioni di colori dell'oscilloscopio (**Analyze → Colors**): Current, High contrast, Daylight e Amber,
  più colori RGB personalizzati per i singoli elementi. Aspetti del multimetro: Custom e Hybrid
- Schermate PNG senza perdita con un visualizzatore integrato che apre anche le schermate BMP precedenti
- Le impostazioni e il tema dei colori sono memorizzati come file JSON nella Flash SPI esterna e salvati quando
  si spegne il dispositivo, lo si riavvia o si entra in Recovery. La Flash interna del microcontrollore
  contiene solo il firmware. È possibile modificare i file da un computer; un file di impostazioni danneggiato
  viene ripristinato dalla versione precedente o da una copia in `/openosc/SETCOPY/`.
- Spegnimento a pressione prolungata con barra di avanzamento
- **Settings → Device → Power → Wake on measurement** offre Off (predefinito), DMM, Scope e Both.
  Un evento idoneo ripristina la retroilluminazione e riavvia il timer di spegnimento per inattività. Il DMM
  risponde a una variazione di almeno il 10% del fondo scala entro la stessa portata. Un cambio di portata imposta un
  nuovo riferimento e le modalità dedicate ai millivolt sono escluse. L'oscilloscopio risponde a una nuova registrazione
  in tempo reale con un vero trigger in Auto, Normal o Single.
- Watchdog hardware sia nel firmware sia in Recovery: un blocco o un crash riavvia il dispositivo

**Bootloader Recovery**

- Mostra l'archiviazione del dispositivo come unità USB e installa il firmware da `/openosc/UPDATE/`
- Accetta pacchetti `.OSC` e immagini `.bin` grezze; verifica il modello della scheda e il CRC prima di cancellare
- Copia il pacchetto di font di un `.OSC` sull'unità di archiviazione e lo verifica prima che il firmware venga cancellato
- Mostra i dati di calibrazione di fabbrica e il loro formato (lungo o compatto) e può salvare una copia del
  blocco Flash di fabbrica
- Controlla e ripara il file system FAT e può formattare l'unità di archiviazione
- Si apre automaticamente se il firmware principale manca o non è valido

## Come funziona

Il bootloader di fabbrica del dispositivo occupa i primi 128 KiB della Flash interna. OpenOSC non lo
modifica mai. OpenOSC viene installato sopra di esso in due parti:

| Parte | Indirizzo | Scopo |
| --- | --- | --- |
| Bootloader di fabbrica | `0x08000000` | Intatto, insieme alla calibrazione e alle impostazioni di fabbrica memorizzate nello stesso blocco. Accetta i contenitori di aggiornamento `.ZTK` originali. |
| OpenOSC Recovery | `0x08020000` | Bootloader di secondo stadio (128 KiB). Espone un'unità USB e installa il firmware principale. |
| Firmware OpenOSC | `0x08040400` | L'applicazione principale. |

## Installazione

L'installazione si compone di due passi. Prima si installa il bootloader Recovery tramite il meccanismo
standard di aggiornamento del firmware del dispositivo. Poi Recovery installa il firmware OpenOSC.
Gli stessi passi, con più dettagli, sono nella wiki: [Installation](https://github.com/bve/OpenOSC/wiki/Installation)
e [Updating](https://github.com/bve/OpenOSC/wiki/Updating).

### Passo 1: installare il bootloader Recovery (aggiornamento standard)

Recovery è impacchettato come un normale contenitore di aggiornamento di fabbrica (`.ZTK`):

- ZT703S: `OpenOSC-Recovery-ZT703S-vX.Y.Z.ZTK`
- ZT706S: `OpenOSC-Recovery-ZT706S-vX.Y.Z.ZTK`

Le versioni precedenti e le build PlatformIO locali usano gli stessi nomi senza il suffisso della versione.
Il bootloader legge il modello di destinazione dall'intestazione del file. Sulla maggior parte delle unità il nome del file può essere
modificato, purché mantenga l'estensione `.ZTK` in maiuscolo.

> [!IMPORTANT]
> **Se Recovery non si installa** (il file scompare dall'unità, ma l'applicazione originale
> si avvia ancora), rinominare il file in `ZOYI-703S-FW-V143.ZTK` e copiarlo di nuovo. Alcune unità ZT703S
> (Boot v1.0.15) installano solo file con questo tipo di nome
> ([#16](https://github.com/bve/OpenOSC/issues/16)). Le unità con versioni di boot successive lo installano comunque,
> quindi si può usare questo nome fin dall'inizio se non si conosce la versione di boot della propria unità.
>
> Se un `.ZTK` grande non entra nell'unità («not enough free space»), liberare la memoria del dispositivo
> o formattarla dall'applicazione originale: **Scope → MENU → Apps → Image Viewer → F1 → Format (F3)**.

Installarlo come un normale aggiornamento ufficiale del firmware:

1. Mettere il dispositivo in modalità di aggiornamento USB di fabbrica: spegnerlo, tenere premuto **F1** e accenderlo.
   Rilasciare **F1** quando lo schermo mostra **USB: Disk Driver**. Questi tasti sono stati verificati sullo ZT703S.
2. Collegare il dispositivo a un computer. Compare un'unità USB (sullo ZT703S si chiama `FLASH`).
3. Copiare il file `.ZTK` per il proprio modello nella cartella `firmware` di quell'unità.
4. Attendere che il bootloader termini. Installa il file e lo elimina dall'unità.
5. Il dispositivo si riavvia in OpenOSC Recovery; riavviarlo manualmente se non lo fa.
   L'applicazione originale è stata sostituita, quindi Recovery apre il proprio menu.

### Facoltativo: backup del blocco di fabbrica

**Questo passo è facoltativo.** Si può saltare e passare direttamente al passo 2.

OpenOSC non scrive mai nel blocco di fabbrica. L'unico codice di scrittura Flash di OpenOSC accetta indirizzi
da `0x08040000` in su, l'area del firmware, quindi né Recovery né il firmware possono cancellare o
modificare il blocco di fabbrica, nemmeno per errore. Installare, aggiornare ed eseguire OpenOSC lo lasciano
esattamente com'era.

Il backup è una precauzione per rari eventi esterni a OpenOSC, come un guasto hardware. Se se ne vuole
uno:

1. In Recovery, selezionare **BACKUP FACTORY BOOT** e confermare con **F3**.
2. Recovery copia l'intero blocco di fabbrica (`0x08000000`–`0x0801FFFF`, 128 KiB) sull'unità USB
   e verifica la copia:
   - `/openosc/BACKUP/FACTORY_BOOT_08000000.bin`: il backup vero e proprio;
   - `/openosc/BACKUP/FACTORY_BOOT_08000000.txt`: indirizzo, dimensione e CRC32.
3. Premere **MENU** per tornare al menu di Recovery. L'unità USB compare di nuovo sul computer
   nel menu.
4. Copiare entrambi i file dalla cartella `openosc/BACKUP/` dell'unità sul proprio computer e conservarli
   in un luogo sicuro.

Il blocco contiene il bootloader di fabbrica e **la calibrazione e le impostazioni proprie di questa unità**.
Conservare un backup separato per ogni dispositivo e non scrivere mai il backup di un dispositivo su un altro.
Per riscrivere un backup serve un programmatore SWD.

### Passo 2: installare il firmware OpenOSC (tramite Recovery)

1. Avviare Recovery. Si apre automaticamente quando non è installato alcun firmware valido.
   In seguito, si può aprire tenendo premuto **F2** all'avvio del dispositivo.
2. Collegare il dispositivo a un computer. Recovery mostra l'archiviazione del dispositivo come unità USB.
3. Copiare il file `.OSC` del firmware per il proprio modello in `/openosc/UPDATE/`. Gli asset delle release includono la
   versione nel nome, ad esempio `OpenOSC-Firmware-ZT703S-vX.Y.Z.OSC`.
4. Terminare la copia. Facoltativamente, espellere l'unità sul computer.
5. Sul dispositivo, selezionare **UPDATE FIRMWARE**, scegliere il file e confermare con **F3**.
6. Al termine dell'aggiornamento, Recovery propone di avviare l'applicazione con **CONFIRM** selezionato:
   premere **MENU** o **F3**.

Comandi di Recovery: **MENU** = OK, **F4** = indietro/annulla, tasti freccia = navigazione.
In una conferma, **F3** conferma e **F2** annulla subito. Parte su **CANCEL** (eccetto la
proposta di avvio dopo un aggiornamento): sinistra/destra selezionano **CONFIRM**, **MENU** preme quello selezionato.
Se il computer ha ancora montata l'unità USB, Recovery chiede prima **DISCONNECT USB DISK?**.
Confermando, Recovery scollega l'unità da sé; il cavo può restare collegato. L'unità
si ricollega quando si torna al menu di Recovery.

Usare `python3 scripts/scpi_flash.py <CDC port> <file.OSC>` con pyserial per aggiornare un dispositivo OpenOSC
in esecuzione via USB. Lo script verifica la presenza di firmware e Recovery compatibili prima di trasferire il pacchetto,
poi verifica dimensione e CRC-32 di quanto caricato. Recovery installa il pacchetto e avvia il firmware
senza pressione di tasti. Lo script verifica che si ripresenti lo stesso dispositivo e che indichi la versione contenuta nel
pacchetto. Recovery mostra un errore sullo strumento se l'installazione fallisce. Eseguire una volta il passo 1 per aggiornare
Recovery se lo script lo richiede.

Recovery verifica il modello della scheda, il CRC e la tabella dei vettori dell'immagine prima di cancellare qualsiasi cosa.
Un'immagine per un altro modello viene rifiutata. Gli aggiornamenti successivi del firmware principale usano solo il passo 2.

Il file `.OSC` contiene anche il pacchetto di font di cinese, russo, spagnolo e italiano. Recovery verifica entrambe le parti, copia il pacchetto in
`/openosc/FONTS/` e lo verifica lì prima di cancellare il firmware. Dopo un'installazione riuscita,
Recovery rimuove il pacchetto del firmware precedente. La copia richiede circa 220 KiB di spazio libero
sull'unità. Se tale spazio è suddiviso in molti piccoli frammenti, Recovery si ferma con
**DISK TOO FRAGMENTED FOR FONTS** prima di cancellare. Eliminare file dall'unità e riprovare.
Se un aggiornamento si interrompe, riavviarlo. Recovery riusa una copia verificata.

> **Aggiornamento di Recovery una tantum.** Un `.OSC` con il pacchetto di font di cinese, russo e spagnolo richiede
> il Recovery della stessa release. Un Recovery compilato prima del formato di pacchetto 2 lo rifiuta con
> **INVALID OPENOSC IMAGE HEADER**. Un Recovery che installa il precedente pacchetto di font solo cinese non
> legge questo pacchetto e lo rifiuta con **FONT PACK IS INVALID**. Entrambi lasciano il firmware installato
> così com'è. Installare una volta il `.ZTK` di Recovery della stessa release, come nel
> [passo 1](#passo-1-installare-il-bootloader-recovery-aggiornamento-standard), poi installare il `.OSC` del
> firmware nel passo 2. Questo Recovery installa anche i vecchi file `.OSC`, compresi quelli con il
> pacchetto solo cinese, e le immagini `.bin` grezze.

Dopo **FORMAT EXTERNAL DISK** in Recovery (o la formattazione dell'unità su un computer), il pacchetto di font
sparisce insieme agli altri file. Il firmware parte in inglese e mostra un avviso quando era selezionato cinese, russo,
spagnolo o italiano. Reinstallare il `.OSC` del firmware in Recovery per ripristinare il pacchetto.

### Tornare al firmware originale

Si può tornare al firmware originale in qualsiasi momento. OpenOSC sostituisce solo l'area dell'applicazione. Il
bootloader di fabbrica non viene mai modificato e parte prima di OpenOSC a ogni accensione del
dispositivo.

1. Ottenere dal produttore l'aggiornamento ufficiale del firmware (`.ZTK`) per il proprio modello. È consigliabile
   scaricarlo prima di installare OpenOSC.
2. Installarlo esattamente come il [passo 1](#passo-1-installare-il-bootloader-recovery-aggiornamento-standard):
   mettere il dispositivo in modalità di aggiornamento USB di fabbrica (tenere premuto **F1** durante l'accensione) e copiare il
   file nella cartella `firmware`.
3. Il bootloader di fabbrica sostituisce OpenOSC Recovery e il firmware OpenOSC con l'applicazione
   originale.

La calibrazione e le impostazioni di fabbrica sono memorizzate nel blocco di fabbrica, che OpenOSC non
scrive mai, quindi il firmware originale le usa come prima. I file propri di OpenOSC nella cartella `/openosc/`
dell'unità di archiviazione non servono al firmware originale e possono essere eliminati.

Il [backup del blocco di fabbrica](#facoltativo-backup-del-blocco-di-fabbrica) non serve a questo scopo. È una
copia di sicurezza per l'improbabile caso in cui il blocco stesso venga danneggiato.

## Compilazione

Requisiti: [PlatformIO](https://platformio.org/). La piattaforma ST e la toolchain ARM sono
fissate in `platformio.ini` e installate automaticamente.

```sh
pio run
```

Questo compila entrambi gli strumenti STM32. Usare `python3 scripts/build_firmware.py` per compilare gli strumenti
e il modulo wireless ESP32-C3 facoltativo insieme. Colloca gli asset di release con versione in
`build/releases/vX.Y.Z/assets/` e scrive `SHA256SUMS` accanto a quella directory. L'installer USB
per ESP32-C3 si chiama `esp32c3-addon-vX.Y.Z.bin`. [Installazione del modulo wireless](https://github.com/bve/OpenOSC/wiki/Mod-ESP32-C3-Wireless-Module)

GitHub Actions esegue questa build a ogni push e pull request. Scaricare i pacchetti installabili e
i checksum dall'artefatto **OpenOSC-firmware** dell'esecuzione del workflow.

File di output STM32:

| Dispositivo | Recovery (passo 1) | Firmware (passo 2) |
| --- | --- | --- |
| ZT703S | `.pio/build/recovery/OpenOSC-Recovery-ZT703S.ZTK` | `.pio/build/firmware/OpenOSC-Firmware-ZT703S.OSC` |
| ZT706S | `.pio/build/zt706s_recovery/OpenOSC-Recovery-ZT706S.ZTK` | `.pio/build/zt706s_firmware/OpenOSC-Firmware-ZT706S.OSC` |

Ogni cartella di build contiene anche `firmware.bin`. Per gli ambienti firmware, questo `.bin`
ha un marcatore della scheda e Recovery accetta anche quello. Dopo un'installazione da `.bin`, cinese, russo, spagnolo e italiano
usano il pacchetto di font corrispondente già presente sull'unità.

La build del firmware mantiene nel firmware le metriche dei font localizzati (`src/ui/fonts/`) e le bitmap necessarie
all'inglese, e inserisce le altre bitmap nel pacchetto di font del `.OSC`
([`scripts/font_pack.py`](scripts/font_pack.py)).
I test sull'host disegnano i font inclusi nel repository così come sono.
Per compilare un solo dispositivo, eseguire, ad esempio, `pio run -e recovery -e firmware` per ZT703S.

La versione del firmware è ricavata da [`VERSION`](VERSION).

## Componenti di terze parti

Le dipendenze STM32 sono incluse in [`vendor/`](vendor):

- STM32CubeH7: CMSIS, HAL e libreria USB Device (ST)
- CMSIS-DSP (Arm, Apache-2.0)
- zlib (licenza zlib)
- FatFs (ChaN)
- LVGL 9.6.0 (MIT)
- ArduinoJson 6.21.5 (MIT)
- Font IBM Plex Sans, Noto Sans Mono e Noto Sans SC (SIL OFL 1.1)

Ogni componente conserva il proprio file di licenza. Il modulo complementare ESP32-C3 facoltativo include [Arm CMSIS-DAP](src/esp32c3/main/swd/arm) e viene compilato con ESP-IDF.

## Contribuire

Segnalazioni di bug, risultati di prova sullo ZT706S e pull request sono i benvenuti. Vedere [CONTRIBUTING.it.md](CONTRIBUTING.it.md)
e il [Codice di condotta](CODE_OF_CONDUCT.it.md). Le domande vanno nelle
[Discussions](https://github.com/bve/OpenOSC/discussions); i problemi di sicurezza si segnalano come descritto
in [SECURITY.it.md](SECURITY.it.md).

Per il codice sorgente, vedere le pagine per i contributori nella wiki:
[Building](https://github.com/bve/OpenOSC/wiki/Building),
[Architecture Overview](https://github.com/bve/OpenOSC/wiki/Architecture-Overview),
[Source Layout](https://github.com/bve/OpenOSC/wiki/Source-Layout) e
[Memory and Flash Layout](https://github.com/bve/OpenOSC/wiki/Memory-and-Flash-Layout).

## Licenza

OpenOSC è distribuito con la licenza [GNU General Public License v3.0](LICENSE).

Tutti i nomi di prodotto e i marchi appartengono ai rispettivi proprietari. Questo progetto non è
affiliato al produttore del dispositivo né da esso approvato.

## Sostieni il progetto

Se OpenOSC ti è utile, puoi sostenerne lo sviluppo:

- [Ko-fi](https://ko-fi.com/val23)
- [Liberapay](https://liberapay.com/Val23)

## Release

Le release escono spesso e non serve installarle tutte: vedere
[Why are there so many releases?](https://github.com/bve/OpenOSC/wiki/FAQ) nelle FAQ.

## Retro gaming

Se vuoi trasformare il tuo scopemeter in una console portatile per il retro gaming, dai un'occhiata alle
mie build dual-boot fatte per divertimento su [OpenOSC-RetroGo](https://github.com/bve/OpenOSC-RetroGo).

## Altri dispositivi

OpenOSC attualmente supporta lo ZT703S e lo ZT706S, e posso portarlo su altri dispositivi. Un porting richiede
il dispositivo sul mio banco: occorre ricostruire il circuito della scheda, identificarne le periferiche e collaudare ogni funzione
su hardware reale. Se vuoi OpenOSC su un altro oscilloscopio o multimetro, ti sarei
grato se potessi inviarmi un esemplare da studiare. Per favore, contattami prima nelle
[Discussions](https://github.com/bve/OpenOSC/discussions), così possiamo valutare il dispositivo e
concordare la spedizione.
