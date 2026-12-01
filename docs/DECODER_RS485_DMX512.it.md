# Decodifica RS-485 e DMX512

OpenOSC decodifica una coppia RS-485 dai due canali dell'oscilloscopio come **CH1 − CH2**. **RS-485**
legge caratteri seriali asincroni con le impostazioni UART. **DMX512** legge i pacchetti di
illuminazione come definiti da ANSI E1.11-2024 (USITT DMX512-A). Entrambi si trovano in
**Analyze → Decoder → Protocol**. [ANSI E1.11-2024](https://tsp.esta.org/tsp/documents/docs/ANSI%20E1.11%20-%202024.pdf)

## Connessione sicura

Le due punte delle sonde misurano la coppia. Le pinze di massa delle sonde stabiliscono il riferimento
per entrambi i canali e sono collegate tra loro all'interno dello strumento.

1. Collegate la **punta di CH1 a Data+** e la **punta di CH2 a Data−**.
2. Collegate **entrambe le pinze di massa a un unico riferimento di segnale comune verificato** del
   bus. È il comune di segnale del transceiver presso cui misurate, oppure il comune del collegamento
   dati DMX512. Verificatelo con un multimetro prima di agganciare le pinze. Non agganciate mai un
   puntale di massa a Data+ o Data−: la pinza metterebbe in corto quella linea con la massa dello
   strumento.
3. Controllate che la tensione di ciascuna linea rispetto a quel riferimento resti entro l'intervallo
   di ingresso nominale dello strumento per la sonda e il V/div in uso. EIA-485 ammette da −7 V a +12 V
   di modo comune, quindi misurate prima Data+ e Data− rispetto al riferimento.
4. Misurate solo circuiti a bassa tensione. Se non esiste un riferimento comune sicuro, oppure
   l'apparecchiatura è alimentata dalla rete e il suo comune può essere flottante, usate un
   **ricevitore RS-485 isolato**. Misurate la sua uscita logica con **Source → Receiver RO** su un
   canale.

Una connessione USB collega la massa dello strumento a quella del computer. Verificate il
riferimento con la connessione USB prevista già inserita, prima di collegare le sonde.

## Impostazioni

| Riga | Scelte | Significato |
| --- | --- | --- |
| Source | `Data+ CH1 - Data- CH2` (predefinito), `Receiver RO on CH1/CH2` | La coppia differenziale, oppure l'uscita logica di un ricevitore esterno |
| RO line | CH1, CH2 | Solo sorgente ricevitore |
| Baud, Data bits, Parity, Stop bits, Bit order | come per UART | Solo RS-485; DMX512 è fisso a 250 kbaud 8N2, LSB first |
| Detect baud | in HOLD | Solo RS-485; funziona anche su CH1 − CH2 |
| Polarity | `Normal (idle high)`, `Inverted (idle low)` | Normal: la linea è a riposo (MARK) dove CH1 − CH2, o RO, è alto |
| CH1-CH2 thr | predefinito 0 V | Il centro della banda di decisione per CH1 − CH2 |
| Hysteresis | Auto, Manual | La larghezza totale della banda attorno alla soglia |

**Polarità.** I costruttori etichettano le linee RS-485 come A/B in entrambi i sensi, quindi non
decidete in base alle sole etichette. Osservate la linea a riposo. Con **Normal**, una linea a riposo
(MARK) deve mostrare CH1 sopra CH2. Se la differenza a riposo è negativa, impostate
**Polarity → Inverted** invece di scambiare le sonde.

**Soglia e isteresi.** La coppia ha una propria soglia, 0 V per impostazione predefinita. Le soglie di
CH1 e CH2 degli altri protocolli non si applicano a essa. Un livello cambia solo quando CH1 − CH2 esce
dalla banda: sopra *soglia + isteresi / 2* viene letto come MARK, sotto *soglia − isteresi / 2* come
SPACE.
- **Auto** imposta la banda al 10 % dell'escursione di CH1 − CH2 misurata in ogni registrazione. Con
  un'escursione di 4 V la banda è di 400 mV (±200 mV attorno alla soglia).
- **Manual** usa la larghezza inserita in mV.
- La sorgente ricevitore usa la normale soglia di quel canale (1,65 V per impostazione predefinita).

Ogni canale viene convertito tramite la propria calibrazione, il proprio V/div e il proprio fattore
della sonda prima della sottrazione, quindi i due canali possono usare V/div o sonde diversi.

## RS-422

RS-422 usa la stessa segnalazione differenziale, quindi **RS-485** lo decodifica con le stesse
impostazioni. Un collegamento RS-422 ha un driver per coppia e di solito due coppie, una per ogni
direzione. Un esempio è il controllo deck RS-422 (Sony 9-pin) a 38400 baud, 8 bit di dati, parità
dispari e 1 bit di stop. I due canali dell'oscilloscopio coprono una coppia, quindi una registrazione
mostra una sola direzione:

1. Collegate CH1 e CH2 alle due linee della coppia che volete leggere e le pinze di massa come in
   [Connessione sicura](#connessione-sicura).
2. Impostate **Polarity** in base alla linea a riposo, come per RS-485.
3. Per leggere l'altra direzione, spostate entrambe le sonde sull'altra coppia.

## Requisiti della registrazione

Controllate la riga di stato del decoder se l'acquisizione non mostra i pacchetti attesi.

| Requisito | In caso contrario |
| --- | --- |
| I canali sorgente sono abilitati e, in modalità differenziale, registrati insieme | `SOURCE OFF` |
| Ogni canale sorgente è calibrato | `NO SCALE` |
| Ogni canale sorgente è in accoppiamento **DC** | `AC: USE DC` (stato SCPI `ac_coupled`) |
| Entrambe le tracce sono sullo schermo, non ai limiti dell'ADC | Conteggiato come `CLIP` |
| Almeno 1,25 MS/s per DMX512 (5 punti per un bit da 4 µs); si raccomandano 10 MS/s | `FsLOW` |
| Una registrazione di almeno 23 ms per un pacchetto DMX512 completo di 513 slot | Il pacchetto è `CUT` alla fine della registrazione |

Per RS-485 usate almeno 5 punti per bit alla velocità in baud scelta.

## Temporizzazione DMX512

Il decoder applica i limiti del ricevitore della tabella 7 di ANSI E1.11-2024. La tabella 6 fornisce i
limiti del trasmettitore, che i trasmettitori in prova dovrebbero rispettare.

| | Minimo del ricevitore (tabella 7) | Minimo del trasmettitore (tabella 6) |
| --- | --- | --- |
| BREAK | 88 µs | 92 µs |
| Mark after BREAK (MAB) | 8 µs | 12 µs |
| BREAK to BREAK | 1196 µs | 1204 µs |
| Bit rate | 245–255 kbit/s (4 µs per bit) | lo stesso |

- Uno space di almeno 88 µs è un BREAK e avvia un pacchetto. Lo slot 0 dopo il MAB è il codice
  START; 0x00 è il codice START NULL per i dati dimmer. Seguono fino a 512 slot di dati, ciascuno
  8N2, LSB first.
- I pacchetti con meno di 512 slot sono normali e vengono decodificati come tali.
- Uno slot con il bit di stop a SPACE termina il pacchetto con `FE`, e quello slot e il resto del
  pacchetto vengono scartati (clausola 9.1). Lo stesso vale per uno space che mantiene la linea per
  tutta la durata dei bit di stop ma è più breve di un BREAK. La decodifica riprende al successivo
  BREAK valido.
- Un MAB più breve di 8 µs, o un tempo BREAK to BREAK inferiore a 1196 µs, contrassegna il pacchetto
  con `TIM`. Gli slot vengono comunque mostrati.
- I codici START vengono identificati ma non interpretati: i pacchetti RDM, di testo e di altri
  codici START alternativi mostrano i loro slot grezzi.

## Risultati

**Tabella e strip.** Un pacchetto DMX512 mostra il proprio codice START come ID e i propri slot di dati
come DATA. I pacchetti con più di 255 slot proseguono in righe `CONT` (255 + 255 + 2 per 512 slot).
L'etichetta della strip è il codice START e il numero di slot, ad esempio `SC00 512`.

**Detail** mostra:
- `SC 00 slots 256-510 of 512`: il codice START, gli slot in questa riga e il totale del pacchetto;
- `BREAK 92.0us MAB 12.0us`; `>=` prima del BREAK quando è iniziato prima della registrazione;
- righe di dati numerate per slot DMX.

| Codice | Significato DMX512 |
| --- | --- |
| `ok` | Nessun errore di temporizzazione o di framing rilevato. Vedere `OPEN` in Detail se la registrazione è terminata tra due slot |
| `FE` | Bit di stop a SPACE, oppure uno space più breve di un BREAK durante i bit di stop |
| `TIM` | MAB inferiore a 8 µs, o BREAK to BREAK inferiore a 1196 µs |
| `LEN` | Più di 512 slot di dati; i primi 512 vengono conservati |
| `BRK` | Un BREAK non seguito da un codice START |
| `CUT` | La registrazione termina all'interno di uno slot, o inizia all'interno di un pacchetto (`fragment`) |
| `EVT>` | La memoria dei risultati è piena (512 righe o 4096 byte di dati) |

RS-485 mostra i risultati UART: `PE`, `FE`, `BRK`, `?` e così via.

## CSV e SCPI

- `DEC:PROT?` restituisce `RS485` o `DMX512`. I nomi di protocollo nel CSV sono `rs485` e `dmx512`.
- Le righe sorgente nei metadati del CSV sono `DATA+` (CH1) e `DATA-` (CH2) con la soglia e
  l'isteresi di CH1 − CH2, oppure `RO` con il suo canale.
- I file RS-485 sono in formato v2 con i tipi di evento UART.
- I file DMX512 sono in formato **v3**: le 50 colonne della v2, più altre quattro.
  - `dmx_first_slot`: il numero di slot del primo slot di dati della riga, vuoto quando la riga non ha slot.
  - `dmx_slots`: il numero di slot di dati del pacchetto, nell'ultima riga.
  - `break_s` e `mab_s`: il BREAK e il MAB in secondi.
  - `id_hex` è il codice START; `group` e `cont` collegano le righe di uno stesso pacchetto.
