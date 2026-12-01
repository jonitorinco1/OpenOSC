# Estensioni SCPI per client desktop

Questi comandi funzionano su USBTMC e sulla porta COM virtuale. I comandi esistenti
`WAV:PRE?` e `WAV:DATA?` mantengono la loro interfaccia per singolo canale.

## Trasferimento della forma d'onda

| Comando | Risultato |
| --- | --- |
| `WAV:FRAM?` | Recupera i canali abilitati e calibrati di una singola acquisizione. Usa le impostazioni `WAV:STAR`, `WAV:STOP`, `WAV:POIN` e `WAV:POIN:MODE` della sessione. |
| `WAV:VIEW? [buckets]` | Recupera un'anteprima min/max della finestra selezionata da `WAV:STAR` e `WAV:STOP`. Il valore predefinito è 320 bucket. L'intervallo va da 100 a 1024. |
| `WAV:POIN:MODE STR` | Invia un campione ogni stride quando `WAV:POIN` è diverso da zero. È l'impostazione predefinita. |
| `WAV:POIN:MODE PEAK` | Invia il minimo e il massimo di ciascun bucket quando `WAV:POIN` è diverso da zero. La dimensione del bucket è lo stride usato da `STR`. Un impulso stretto all'interno di un bucket contribuisce ai suoi estremi. |
| `WAV:ENV? [buckets]` | Recupera le coppie min/max per l'intera acquisizione. Il valore predefinito è 1500 bucket. L'intervallo valido va da 100 a 524288. Lascia invariate le impostazioni della forma d'onda della sessione. |

`WAV:FRAM?`, `WAV:VIEW?` e `WAV:ENV?` restituiscono un blocco IEEE 488.2 a lunghezza
definita con un campo dimensione di nove cifre. Il payload inizia con una riga ASCII
`sequence,channel_count`. La riga successiva per ciascun canale incluso è
`CHANn,<preamble>`, dove il preambolo descrive il payload di quel canale.
Tutte queste righe terminano con LF. I dati dei canali seguono nello stesso ordine
dei preamboli. Un LF finale chiude il blocco e si trova fuori dal suo payload.

Il preambolo di tipo 0 invia un byte senza segno per punto. Il tipo 1 invia due byte
per bucket, il minimo seguito dal massimo. Nel tipo 1 il numero di punti del preambolo
è il numero di bucket. I byte usano la stessa scala verticale e lo stesso offset del
formato a byte già usato da `WAV:DATA?`. L'ultimo bucket può contenere meno campioni.

In RUN, ogni query di frame o di inviluppo attende una nuova acquisizione.
Impostare il timeout di lettura dell'host a un valore superiore a un secondo più la
durata del record configurata, fino a 201 secondi nell'acquisizione più lenta. Se in
questo intervallo non arriva alcun nuovo record, la risposta è `NAN` e la coda degli
errori segnala `-230`. In HOLD o dopo una Single completata, ogni query restituisce il
record mantenuto.

`WAV:VIEW?` prepara le coppie min/max in un piccolo buffer e rilascia il record sorgente
prima che il client finisca di leggere il blocco. Questo consente all'oscilloscopio di
continuare ad acquisire su una connessione lenta. L'anteprima ha un proprio numero di
bucket e lascia invariate le altre impostazioni della forma d'onda della sessione. Il
record viene rilasciato dopo la preparazione, quindi usare `WAV:FRAM?` per leggere
misure o campioni grezzi legati al frame appena ricevuto. Un'anteprima usa l'area di
lavoro condivisa con `WAV:MEAS?`, e un'area di lavoro occupata produce `NAN` con `-200`.

`SYST:WIRE:STAT?` riporta il collegamento GPIO con il Wireless Module. I campi, separati
da virgole, sono: baud (0 quando il collegamento è spento), transazioni, risposte
accettate, risposte mancanti, transazioni interrotte, errori DMA, richieste di stream,
byte di uscita dello stream, byte di uscita dello scambio legacy, byte di ingresso SCPI,
fallback di velocità, nuovi tentativi di richiesta completa, sessioni SCPI interrotte,
richieste mancanti dalla cache delle risposte del modulo, stream salvati per un nuovo
tentativo dopo un cambio di velocità, e conferme richieste a 500 kbaud prima della ritrasmissione. I contatori si accumulano dall'avvio dello strumento.

## Query raggruppate dell'oscilloscopio

`ACQ:STAT?` e `ACQ:SETT?` restituiscono su una sola riga le risposte delle singole
query indicate di seguito, separate da `|`. Le virgole all'interno di un campo
mantengono il loro significato originale. Un campo attualmente non disponibile viene
letto come `NAN` senza aggiungere un errore alla coda.

| Query | Campi nell'ordine della risposta |
|---|---|
| `ACQ:STAT?` | `TRIG:STAT?`, `TRIG:SWE?`, `ACQ:SRAT?`, `ACQ:INT:STAT?`, `ACQ:PROG?`, `CHAN1:FCNT?`, `CHAN2:FCNT?`, `MEAS:FCNT:QUAL?`, `SYST:REM?` |
| `ACQ:SETT?` | `TIM:SCAL?`, `TIM:OFFS?`, `TRIG:EDGE:SOUR?`, `TRIG:EDGE:SLOP?`, `TRIG:EDGE:LEV?`, `TRIG:EDGE:NREJ?`, `TRIG:POS?`, `ACQ:MDEP?`, `ACQ:ROLL?`, `ACQ:INT?`, poi `DISP?`, `COUP?`, `PROB?`, `SCAL?`, `OFFS?` per CHAN1 e di nuovo per CHAN2, poi `TRIG:MODE?`, `TRIG:WHEN?`, `TRIG:TIME:LOW?`, `TRIG:TIME:UPP?`, `TRIG:LEV:LOW?`, `TRIG:LEV:HIGH?` |

Leggere le impostazioni video separatamente con `TRIG:VID:STAN?`, `TRIG:VID:SYNC?` e `TRIG:VID:LINE?`.

## Oscilloscopio, DMM e generatore insieme

`SYST:PAR ON` serve l'oscilloscopio, il DMM e il generatore in un'unica sessione. La
modalità è disattivata per impostazione predefinita e si disattiva di nuovo con
`SYST:PAR OFF`. `SYST:PAR?` restituisce `1` oppure `0`. Un dispositivo che non può accettare
la modifica risponde `-221` e mantiene il proprio stato. Disattivarla quando è già
disattivata è sempre accettato.

| Comandi | Off | On |
| --- | --- | --- |
| Comandi dell'oscilloscopio (`TIM:`, `TRIG:`, `CHAN<n>:`, `ACQ:`, `WAV:`, `RUN`, `STOP`, `SING`, ...) | Solo profilo oscilloscopio | Entrambi i profili |
| `SYST:DMM:...` | Solo profilo DMM | Entrambi i profili |
| `DMM:<command>`, ad esempio `DMM:CONF:VOLT:DC`, `DMM:MEAS?`, `DMM:READ?`, `DMM:FUNC?`, `DMM:AUTO`, `DMM:RANG 2` | Solo profilo DMM | Entrambi i profili |
| Comandi del profilo DMM senza prefisso (`CONF:...`, `MEAS?`, `READ?`, `FUNC?`, `AUTO`, `RANG`, ...) | Solo profilo DMM | Solo profilo DMM |
| Generatore, file, decoder e altri comandi `SYST:` | Entrambi i profili | Entrambi i profili |

`DMM:` accetta ogni comando del profilo DMM tranne `SYST:DMM:...`, che non richiede
prefisso. Un comando `DMM:` sconosciuto risponde `-113`. Usare `DMM:AUTO` per la
selezione automatica della portata del DMM e `AUToscale` per l'Auto Setup
dell'oscilloscopio. Nel profilo oscilloscopio `AUTO` è la forma breve di `AUToscale`.
Nel profilo DMM seleziona la portata automatica del DMM, come è sempre avvenuto.

Il profilo è quello in vigore quando si attiva la modalità parallela. `*IDN?` mantiene
quell'identità (`DS1052` o `XDM1041`) e i comandi senza prefisso continuano a seguirla.
Una nuova sessione sullo stesso dispositivo ottiene lo stesso profilo. Con la modalità
parallela attiva, `SYST:MODE` cambia solo la schermata e mantiene la sessione. Dopo
`SYST:PAR OFF` il profilo torna a seguire la misura selezionata. Se tale misura
differisce dal profilo, la sessione si riavvia come dopo `SYST:MODE`. Sullo ZT703S,
attivare la modalità parallela dal profilo DMM può anche causare una nuova
enumerazione USB mentre l'oscilloscopio si accende. Dopo la riconnessione, controllare
`SYST:PAR?` prima di inviare di nuovo il comando.

Impostare il generatore con `SOUR:FUNC` e `SOUR:FREQ`. Usare `OUTP ON` e `OUTP OFF` per
controllarne l'uscita indipendentemente dalle modalità di misura.

Un comando DMM che avvia un'operazione (una funzione, `AUTO` o una portata) trattiene il
comando successivo della sua sessione finché l'operazione non termina, fino a 8 secondi.
`*OPC?`, `*OPC` e `*WAI` attendono qualsiasi operazione in corso, un comando del
generatore e un `SING` in esecuzione. Ciascuna di queste attese trattiene solo la sessione
che l'ha emessa. L'acquisizione e l'altra sessione proseguono. Per leggere i frame mentre
il DMM cambia funzione, usare USBTMC per l'oscilloscopio e la porta COM virtuale per il
DMM e il generatore. In alternativa si può eseguire il polling invece di attendere:
`TRIG:STAT?` o `ACQ:FRAM?` per l'oscilloscopio, e il campo di sequenza di `SYST:DMM:RES?`
per il DMM.

## Misure

`WAV:MEAS? SCR` calcola le misure per la finestra di campioni selezionata da
`WAV:STAR` e `WAV:STOP`, usando l'algoritmo a risoluzione di schermo dell'oscilloscopio.
È anche l'impostazione predefinita di `WAV:MEAS?`. Impostare entrambi gli indici in modo
che corrispondano alla vista desiderata. `WAV:MEAS? REC` calcola sull'intero record. Il
canale selezionato è `WAV:SOUR`. Entrambe le modalità usano il frame in prestito (leased)
della sessione. Usare `WAV:SNAP` prima di una query di misura autonoma per richiedere una
nuova acquisizione in RUN.

La risposta contiene i seguenti campi separati da virgole, in quest'ordine.

```text
frequency_Hz,peak_to_peak_V,rms_V,period_s,mean_V,min_V,max_V,ac_rms_V,duty_pct,
rising_edges,reserved,counter_Hz,amplitude_V,top_V,bottom_V,clipped,frequency_source
```

I valori numerici non disponibili, compreso il campo riservato, sono `NAN`.
`clipped` vale 0 o 1. `frequency_source` è `NONE`, `EDGE`, `SPEC`, `CNT` o `CNT?`.
`counter_Hz` è l'ultimo valore stabilizzato del contatore hardware.

`CNT` e `CNT?` compaiono solo con **Analyze → Measurements → Short window f/T** impostato
su **From the counter**. In tal caso, una finestra di misura che contiene meno di quattro
periodi del conteggio stabilizzato ricava `frequency_Hz` e `period_s` da quel conteggio,
quando il record non ha una frequenza propria. Il conteggio deve riferirsi all'istante del
record: può terminare fino a 3 s prima del record e non deve iniziare più di 0,5 s dopo di
esso, quindi un record mantenuto di un istante precedente resta `NAN`. `CNT?` indica un
conteggio non Clean (Filtered o Unverified) oppure terminato più di 0,5 s prima del
record. `duty_pct` non deriva mai dal conteggio. Con l'impostazione Off, la risposta non
contiene mai `CNT`.

## Temperatura del multimetro

| Comando | Unità e scelte |
| --- | --- |
| `SYST:DMM:TEMP:TYPE[?]` | Tipo di termocoppia: `B`, `E`, `J`, `K`, `N`, `R`, `S` o `T` |
| `SYST:DMM:TEMP:CJUN[?]` | Giunto freddo manuale in °C, da -50 a 100 con passo 0,1, oppure `NONE` |
| `SYST:DMM:TEMP:UNIT[?]` | `C` o `F` sullo schermo; le letture via SCPI sono sempre in °C |

Questi comandi impostano gli stessi valori di **Measurement → Thermocouple type**, **Manual
junction** e **Temp units** nel menu del multimetro; un valore `CJUN` oppure
`NONE` imposta anche **Junction source** su Manual. Il tipo seleziona la curva
usata dalla lettura di temperatura, quindi un client che legge la temperatura
dovrebbe interrogarlo. `CJUN` accetta l'intero intervallo da -50 a 100 per ogni tipo. Un giunto
al di fuori della finestra del tipo selezionato (tipo K da -270 a 1372 °C, quindi qualsiasi
valore di `CJUN`; tipo B da 0 a 100 °C; gli altri da -40 a 100 °C) non produce alcuna
temperatura finché non rientra: `MEAS?`, `READ?` e `FETC?` rispondono `NAN`
e la coda degli errori segnala `-230`. Senza un giunto manuale, `CJUN?` risponde `NAN`
e la coda degli errori segnala `-230`.

Il giunto di misura ha un proprio intervallo. Il tipo B copre approssimativamente da 250 a 1820 °C,
e le curve dei tipi N e T iniziano a circa -250 °C. Gli ingressi oltre l'intervallo di tensione coperto dalla curva interpolata segnalano overload. Le versioni del firmware con il solo tipo K usano
la curva K quando caricano un file di impostazioni da una versione più recente.

## File

`MMEM:CAT? "FOLDER"[,start]` restituisce `total,count` seguito da `count`
coppie `"filename",size_in_bytes`. Iniziare dall'offset 0. Aggiungere il conteggio
della pagina all'offset per ottenere la pagina successiva. Se un nome è troppo lungo per
una risposta, la pagina restituisce zero elementi e accoda `-223`. Avanzare l'offset di
uno per saltare quella voce.

`MMEM:DATA? "FOLDER/FILENAME"` restituisce un blocco binario a lunghezza definita
terminato da LF. La lunghezza del blocco è la lunghezza del file in byte.
`MMEM:DEL "FOLDER/FILENAME"` elimina un file. Leggere `SYST:ERR?` dopo una
eliminazione per verificarne l'esito.

Le cartelle supportate sono `SCREENSHOTS`, `LOGS`, `CAPTURES`, `DECODE` e
`FRA` in `/openosc`. I file ancora in scrittura restano nascosti finché il processo di scrittura non ne conferma il salvataggio. I trasferimenti di file mantengono un lettore
fino al termine o all'annullamento del trasferimento. L'eliminazione di un file in uso
restituisce `-221`.

Le esportazioni compresse della forma d'onda usano `CAPnnnnn.CSV.GZ` e `CAPnnnnn.RAW.GZ`. Prendere il nome del file
da `MMEM:CAT? "CAPTURES"` e scaricare i byte gzip con `MMEM:DATA?`. Decomprimerli
sull'host per ottenere il file CSV o RAW originale. Salvare le forme d'onda dal menu
**Analyze** dello strumento in uno dei due formati gzip. I file `CAPnnnnn.CSV` e `CAPnnnnn.RAW`
non compressi, creati dal firmware precedente, restano elencati e scaricabili.

Mentre **Settings → Files & USB → Waveforms** è aperto sullo strumento, compresa la sua
conferma di eliminazione e **Clear waveforms**, `MMEM:DEL` di un file `CAPTURES` restituisce
`-221`. Mentre **Clear waveforms** è in esecuzione, anche `MMEM:DATA?` di un file di forma
d'onda restituisce `-221`.

Lo strumento salva gli screenshot come PNG. Usare il nome del file da
`MMEM:CAT? "SCREENSHOTS"` per scaricare un PNG memorizzato o un BMP precedente.
`DISP:DATA?` e `HCOP:DATA?` restituiscono la schermata in tempo reale come BMP 320×240.

### Aggiornamenti del firmware tramite USB

I comandi di caricamento e installazione del firmware sono disponibili su USBTMC e USB CDC. Le sessioni
SCPI Wi-Fi e Bluetooth ricevono `-203` per queste operazioni.

`MMEM:UPL:DATA "FILENAME",offset,#<block>` scrive un blocco di 1–512
byte in `/openosc/UPDATE/FILENAME.TMP`. L'updater riserva `FILENAME.TMP` e `FILENAME.OLD`
accanto a ciascuna immagine. Usare un nome `.OSC` o `.BIN` semplice di al massimo 47 caratteri. Un nome
non valido restituisce `-257`. Un blocco più lungo restituisce `-223`, e uno
malformato o interrotto `-161`, come per `SOUR:ARB:DATA` (vedere
[Limiti ed errori](AWG.it.md#limiti-ed-errori)). L'offset 0 avvia il caricamento e
sostituisce un eventuale vecchio `.TMP`. Ogni altro offset deve essere uguale ai byte
scritti finora, altrimenti il caricamento viene annullato con `-222`. Mentre il caricamento
di un'altra sessione è aperto, l'offset 0 restituisce `-221`. Un blocco che trova occupati entrambi
i buffer di trasferimento file restituisce `-200`. `MMEM:UPL:END?` chiude il file e lo verifica
come fa Recovery prima del flashing (estensione `.OSC` o `.BIN`, intestazione, scheda,
dimensione, vettori, CRC del firmware e CRC di eventuali risorse incluse). Un'immagine valida sostituisce
`FILENAME`, e la risposta è `bytes,crc32` per i dati ricevuti, con il
CRC-32 in decimale. Qualsiasi altro caso restituisce `-230`, rimuove il `.TMP` e
mantiene il vecchio `FILENAME`. Se la sostituzione stessa fallisce (`-200`), il vecchio
`FILENAME` viene ripristinato, oppure conservato come `FILENAME.OLD` se il ripristino fallisce. Finché un lettore
di file è attivo, `MMEM:UPL:END?` restituisce `-221` e lascia aperto il caricamento.
Riprovare quando il lettore ha terminato. Un caricamento viene annullato quando la sua
sessione termina o il dispositivo si spegne.

Interrogare `SYST:REC:INST?` prima di inviare il primo blocco. Restituisce due flag separati da virgola.
Il primo indica una sessione USB e il secondo indica che il Recovery installato supporta
l'installazione automatica. Entrambi devono essere `1` per un aggiornamento automatico. Il firmware privo di questi comandi
risponde `NAN`.
`SYST:REC:INST "FILENAME"` verifica il file preparato e riavvia in Recovery, che installa
`/openosc/UPDATE/FILENAME` e avvia il nuovo firmware senza pressione di tasti. Il comando
restituisce `-221` se il Recovery installato non lo supporta o lo strumento è occupato, `-256` se il
file manca e `-230` se non è un'immagine valida per questo modello. Se l'installazione fallisce,
Recovery mostra il motivo e mantiene il firmware installato in precedenza, a meno che l'errore non si sia verificato
dopo averlo cancellato. `SYST:REC` apre comunque il menu Recovery.

## Risultati del decoder seriale

Selezionare **UART (TTL)**, **RS-232**, **RS-485** o **DMX512** sullo strumento in
**Analyze → Decoder** oppure con `DEC:PROT`. [Configurazione del decoder di protocollo](#configurazione-del-decoder-di-protocollo)

`DEC:PROT?` e `DEC:RES?` riportano `UART`, `RS232`, `RS485` o `DMX512` per questi protocolli.
Il CSV restituito da `DEC:DATA?` usa i nomi di protocollo `uart`, `rs232`,
`rs485` e `dmx512`. I primi tre usano i tipi di evento UART `uart_data`,
`uart_break` e `uart_fragment`. DMX512 usa `dmx_packet`, `dmx_break` e
`dmx_fragment` in un file v3 con quattro colonne in più; vedere
[DECODER_RS485_DMX512.it.md](DECODER_RS485_DMX512.it.md). Uno stato `DEC:RES?` pari a
`ac_coupled` indica che un canale sorgente RS-485 o DMX512 era accoppiato in AC e nulla
è stato decodificato.

## Configurazione del decoder di protocollo

I comandi `DEC` configurano il decoder di protocollo su ZT703S e ZT706S. Modificano
le stesse impostazioni di **Analyze → Decoder**, e lo strumento le salva
allo stesso modo. Un menu del decoder aperto mostra subito i nuovi valori. Se in quel
momento un valore era in modifica sullo strumento, la modifica viene scartata.

**Attivazione e disattivazione del decoder**

| Comando | Risultato |
| --- | --- |
| `DEC:PROT <name>` | Seleziona un protocollo e attiva il decoder. I nomi sono `UART`, `I2C`, `SPI`, `LIN`, `CAN`, `CANFD`, `RS232`, `RS485` e `DMX512`. |
| `DEC:PROT OFF` | Disattiva il decoder. Il protocollo e tutte le sue impostazioni vengono mantenuti. |
| `DEC:STAT ON\|OFF` | Attiva il decoder con l'ultimo protocollo usato, oppure lo disattiva. Funzionano anche `1` e `0`. |
| `DEC:STAT?` | `1` mentre il decoder è attivo, `0` mentre è disattivato. |
| `DEC:PROT?` | Il nome del protocollo mentre il decoder è attivo, `OFF` mentre è disattivato. |

- `CANFD` seleziona il decoder CAN, che legge frame CAN classici e CAN FD.
  `DEC:PROT?` risponde poi `CAN`.
- Se non è mai stato selezionato alcun protocollo, `DEC:STAT ON` viene rifiutato con
  errore -221. Selezionare prima un protocollo con `DEC:PROT`.
- Il decoder parte disattivato, senza alcun protocollo selezionato.

**Impostazioni del decoder**

Ogni impostazione può essere modificata in qualsiasi momento, anche a decoder disattivato. Ogni
protocollo mantiene le proprie impostazioni, e alcune impostazioni sono condivise tra protocolli,
come sullo strumento. Una query risponde con il valore nelle unità indicate. Nomi
e parole chiave non distinguono maiuscole e minuscole, nella forma breve o lunga.

| Comando | Intervallo | Predefinito | Usato da |
| --- | --- | --- | --- |
| `DEC:UART:BAUD <n>` | da 50 a 20000000 baud | 115200 | UART, RS-232, RS-485 |
| `DEC:UART:BITS <n>` | da 5 a 9 bit di dati | 8 | UART, RS-232, RS-485 |
| `DEC:UART:PAR NONE\|EVEN\|ODD\|MARK\|SPAC` | | `NONE` | UART, RS-232, RS-485 |
| `DEC:UART:STOP 1\|1.5\|2` | bit di stop | `1` | UART, RS-232, RS-485 |
| `DEC:UART:BITO LSBF\|MSBF` | ordine dei bit | `LSBF` | UART, RS-232, RS-485 |
| `DEC:UART:POL NORM\|INV` | riposo alto, riposo basso | `NORM` | UART |
| `DEC:UART:SOUR CHAN1\|CHAN2` | canale di ingresso single-ended condiviso | `CHAN1` | UART, RS-232, LIN, RS-485 e DMX512 in modalità ricevitore |
| `DEC:RS232:THR <V>` | da −25 a 25 V | 0 V | RS-232 |
| `DEC:RS485:SOUR DIFF\|CHAN1\|CHAN2` | CH1 − CH2, oppure l'uscita RO di un ricevitore su un canale | `DIFF` | RS-485, DMX512 |
| `DEC:RS485:POL NORM\|INV` | riposo alto, riposo basso | `NORM` | RS-485, DMX512 |
| `DEC:RS485:THR <V>` | da −400 a 400 V su CH1 − CH2 | 0 V | RS-485, DMX512 |
| `DEC:I2C:SDA CHAN1\|CHAN2` | canale SDA, con SCL sull'altro canale | `CHAN1` | I2C |
| `DEC:SPI:SCLK CHAN1\|CHAN2` | canale di clock, con i dati sull'altro canale | `CHAN2` | SPI |
| `DEC:SPI:MODE <n>` | da 0 a 3 | 0 | SPI |
| `DEC:SPI:BITS <n>` | da 4 a 16 bit per parola | 8 | SPI |
| `DEC:SPI:BITO LSBF\|MSBF` | ordine dei bit | `MSBF` | SPI |
| `DEC:SPI:WORD PAUS\|MAN` | una parola inizia dopo una pausa, oppure in un punto stabilito | `PAUS` | SPI |
| `DEC:SPI:PAUS <s>` | da 1 ns a 100 ms | 10 µs | SPI, modalità `PAUS` |
| `DEC:SPI:POIN <n>` | da 0 a 2147483647, il punto del record della prima parola | 0 | SPI, modalità `MAN` |
| `DEC:LIN:BAUD <n>` | da 50 a 20000000 baud | 19200 | LIN |
| `DEC:LIN:CHEC CLAS\|ENH` | checksum | `ENH` | LIN |
| `DEC:LIN:SOUR CHAN1\|CHAN2` | canale di ingresso, la stessa impostazione di `DEC:UART:SOUR` | `CHAN1` | LIN |
| `DEC:LIN:LENG <id>,<bytes>` | ID da 0 a 63, da 0 a 8 byte di dati, 0 per sconosciuto | 8 per gli ID 60 e 61, altrimenti 0 | LIN |
| `DEC:LIN:LENG? <id>` | i byte di dati di quell'ID | | LIN |
| `DEC:CAN:SOUR CHAN1\|CHAN2\|DIFF` | l'RXD di un transceiver su un canale, oppure CANH CH1 − CANL CH2 | `CHAN1` | CAN |
| `DEC:CAN:BITR <n>` | da 5000 a 1000000 bit/s, velocità nominale | 500000 | CAN |
| `DEC:CAN:SAMP <%>` | dal 10 al 90 % con passo dello 0,1 % | 75.0 | CAN |
| `DEC:CAN:FD:BITR <n>` | dalla velocità nominale a 10000000 bit/s, fase dati CAN FD | 2000000 | CAN |
| `DEC:CAN:FD:SAMP <%>` | dal 10 al 90 % con passo dello 0,1 % | 75.0 | CAN |
| `DEC:CAN:THR <V>` | da −400 a 400 V su CANH − CANL | 0.7 V | CAN, sorgente `DIFF` |
| `DEC:THR:CHAN1 <V>`, `DEC:THR:CHAN2 <V>` | da −400 a 400 V alla punta della sonda | 1.65 V | Linee single-ended di ogni protocollo tranne RS-232 |
| `DEC:HYST:MODE AUTO\|MAN` | Auto usa l'escursione del segnale in ciascun record | `AUTO` | Tutti i protocolli |
| `DEC:HYST <V>` | da 0 a 100 V, larghezza totale della banda attorno alla soglia | 0.2 V | modalità `MAN` |

- I numeri interi accettano i suffissi `K`, `M` e `G`, ad esempio `DEC:UART:BAUD 38.4K`.
  Le tensioni accettano `V`, `MV` e `UV`, i tempi `S`, `MS`, `US` e `NS`, e
  le percentuali `%`.
- Le tensioni si impostano a passi di 1 mV, i tempi di 1 ns e i punti di campionamento dello 0,1 %.
  Un valore compreso tra due passi viene rifiutato.
- Le query rispondono con le parole chiave in forma breve, ad esempio `NORM` o `CHAN2`.
  Le tensioni sono in volt con tre decimali, i tempi in secondi con nove
  decimali, i punti di campionamento con un decimale e i bit di stop come `1`, `1.5` o `2`.
- DMX512 è fisso a 250 kbaud, 8 bit di dati, nessuna parità e 2 bit di stop. La sua
  sorgente, la polarità e la soglia differenziale usano i comandi `DEC:RS485`.
- RS-422 si decodifica con `RS485`, una direzione del collegamento alla volta.
- RS-232 si decodifica sempre con polarità invertita, come definito dallo standard.
- La vista del menu, la modalità di aggiornamento e l'impulso minimo non fanno parte di questi comandi.

**Errori**

Un comando rifiutato non modifica nulla e l'errore viene inserito nella coda degli errori.

| Errore | Causa |
| --- | --- |
| -104 | Il numero è malformato o ha un'unità non supportata. |
| -108 | È stata inviata una query con un valore. Solo `DEC:LIN:LENG?` ne accetta uno. |
| -109 | Il valore manca. |
| -113 | Il comando è sconosciuto. |
| -221 | Ogni valore è nell'intervallo ma la combinazione no, ad esempio una velocità dati CAN FD inferiore a quella nominale. Anche `DEC:STAT ON` senza alcun protocollo selezionato. |
| -222 | Il valore è fuori dal proprio intervallo oppure compreso tra due passi. |
| -224 | La parola chiave è sconosciuta. |

Per CAN, la velocità dati CAN FD non può mai essere inferiore a quella nominale. Per aumentare entrambe
le velocità, impostare prima `DEC:CAN:FD:BITR`. Per diminuirle entrambe, impostare prima `DEC:CAN:BITR`.

**Risultati dopo una modifica**

Una modifica dell'hash delle impostazioni attive scarta il risultato precedente. Su un
record mantenuto, lo stesso record viene decodificato con le nuove impostazioni. Finché il nuovo risultato
non è pronto, `DEC:RES?` e `DEC:DATA?` rispondono `NAN` con errore -230. `DEC:RES?`
riporta l'hash usato per decodificare il record.

Un'esportazione già in corso mantiene il risultato e le impostazioni originali durante
le modifiche di framing. Disattivare il decoder annulla le esportazioni attive. Un
`DEC:DATA?` in corso completa la lunghezza del blocco annunciata con byte a zero e accoda -230.

Controllo di un deck RS-422 a 38400 baud, 8 bit di dati, parità dispari e 1 bit di stop

```text
DEC:PROT RS485
DEC:RS485:SOUR DIFF;POL NORM;THR 0
DEC:UART:BAUD 38400;BITS 8;PAR ODD;STOP 1
DEC:RES?
```

## Forma d'onda arbitraria

`SOUR:ARB:DATA` carica codici da 0 a 4095 come blocco binario di valori int16 little-endian: da 2 a 1024 su ZT703S, da 20 a 255 su ZT706S. `SOUR:ARB:DATA?` li rilegge come caricati. Su ZT706S, i comandi che inviano un frame al modulo generatore terminano quando il modulo lo conferma. [Generatore di forme d'onda arbitrarie](AWG.it.md) elenca i comandi, i limiti e gli errori.

## Impostazioni di inattività

| Comando | Unità e scelte |
| --- | --- |
| `SYST:POW:TIM[?]` | Minuti, 0 (disattivato), 15, 30 o 60 |
| `SYST:DISP:TIM[?]` | Secondi, 0 (disattivato), 30, 60 o 120 |
| `SYST:DISP:DIM[?]` | Percentuale della luminosità massima, 0, 5, 10, 15, 20 o 25 |

Questi comandi impostano gli stessi valori del menu delle impostazioni sullo strumento. Un host USB mantiene
sospesi l'attenuazione per inattività e lo spegnimento automatico.
