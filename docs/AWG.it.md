# Generatore di forme d'onda arbitrarie

Lo ZT703S e lo ZT706S possono riprodurre in ripetizione una forma d'onda caricata da un file CSV o tramite SCPI/VISA. Ogni punto è un codice da 0 a 4095, su entrambi i modelli. I codici determinano il livello di uscita. I livelli predefiniti, l'impostazione di ampiezza dello ZT706S e il controllo del duty cycle dell'onda quadra si applicano alle forme d'onda integrate.

> [!WARNING]
> OpenOSC è in sviluppo attivo. L'uscita di forma d'onda arbitraria dello ZT706S non è ancora stata provata su hardware. I suoi frame seguono il protocollo del firmware originale, e le frequenze di campionamento e i livelli sono nominali.

| | ZT703S | ZT706S |
| --- | --- | --- |
| Uscita | DAC, un codice per aggiornamento | Modulo generatore esterno, un byte per campione |
| Punti | da 2 a 1024 | da 20 a 255 |
| Codici | da 0 a 4095, usati direttamente | da 0 a 4095, ciascuno inviato come il byte più vicino da 0 a 255 |
| Frequenza di campionamento | da 1 S/s a 6,25 MS/s a 200 MHz, 10 MS/s a 280 o 360 MHz | da 1 S/s a 200 MS/s, nominale |
| Frequenza applicata | La frequenza più vicina ottenibile dal timer del DAC | 200 MHz ÷ divisore, nominale |

La frequenza di campionamento stabilisce la velocità con cui l'uscita avanza nella tabella. Dividete la frequenza applicata per il numero di punti per ottenere la frequenza di ripetizione della forma d'onda. La schermata del generatore mostra la frequenza applicata e la frequenza di ripetizione.

## Riprodurre un file CSV sullo strumento

1. Aprite una volta **Generator → Wave (F1) → AWG file** per creare `/openosc/AWG`.
2. Copiate un file `.csv` in quella cartella usando il disco USB di Recovery. Espellete il disco e avviate l'applicazione.
3. Selezionate **Arbitrary** nel menu **Wave**. Aprite **AWG file**, selezionate il file e premete **MENU** per caricarlo.
4. Impostate **Sample rate (F2)** e premete **Output (F4)** nella schermata del generatore per avviare la riproduzione.

Usate un codice decimale per riga. La prima riga che non sia un commento può essere un'intestazione di colonna. Sono ammesse righe vuote e righe che iniziano con `#`. Funzionano sia i fine riga LF sia CRLF.

```csv
code
500
1000
1500
2000
```

Sullo ZT703S questa tabella di quattro punti si ripete a 10 Hz a 40 S/s. Lo ZT706S richiede almeno 20 codici per file. La tabella caricata resta in RAM finché non viene sostituita o lo strumento viene riavviato. Dopo un riavvio caricate di nuovo il file per usarla.

## Caricare una forma d'onda tramite SCPI/VISA

`SOUR:ARB:DATA` accetta un blocco a lunghezza definita IEEE 488.2 di interi con segno a 16 bit little-endian. L'intestazione del blocco dichiara la lunghezza del carico utile in byte. Ogni intero deve essere un codice da 0 a 4095. Terminate il messaggio SCPI con LF oppure usate EOM di USBTMC. Un trasferimento interrotto o un codice non valido lasciano al suo posto la tabella precedente.

Questo esempio carica una rampa di 20 punti e la riproduce a 1 kHz su entrambi i modelli.

```python
import pyvisa

codes = [round(i * 4095 / 19) for i in range(20)]
manager = pyvisa.ResourceManager()
with manager.open_resource("USB0::...::INSTR") as instrument:
    instrument.write_termination = "\n"
    instrument.read_termination = "\n"
    instrument.timeout = 10000
    instrument.write("OUTP OFF")
    instrument.write_binary_values("SOUR:ARB:DATA ", codes, datatype="h", is_big_endian=False)
    instrument.write("SOUR:FUNC ARB")
    instrument.write("SOUR:ARB:SRAT 20000")
    instrument.write("OUTP ON")
    print(instrument.query("*OPC?"), instrument.query("SYST:ERR?"))
manager.close()
```

Sostituite `USB0::...::INSTR` con il nome della risorsa VISA dello strumento. Dopo aver verificato la forma d'onda, inviate `OUTP OFF` per fermarla.

| Comando | Scopo |
| --- | --- |
| `SOUR:FUNC ARB` | Seleziona la forma d'onda caricata. |
| `SOUR:ARB:DATA?` | Restituisce la tabella come blocco binario, con i codici così come sono stati caricati. Una tabella vuota restituisce `#10`. |
| `SOUR:ARB:POIN?` | Restituisce il numero di punti caricati. |
| `SOUR:ARB:SOUR?` | Restituisce `NONE`, `FILE` o `REM`. |
| `SOUR:ARB:SRAT <S/s>` o `SOUR:ARB:SRAT?` | Imposta o interroga la frequenza di campionamento richiesta. |
| `SOUR:FREQ <Hz>` o `SOUR:FREQ?` | Imposta o interroga la frequenza di ripetizione quando è selezionato AWG. |
| `OUTP ON` o `OUTP OFF` | Avvia o ferma l'uscita. |

Sullo ZT703S il generatore usa due buffer DAC già esistenti. Se è in riproduzione una forma d'onda DAC integrata ed è già caricata una forma d'onda arbitraria, fermate l'uscita o selezionate AWG prima di sostituire la tabella caricata.

## Modulo generatore dello ZT706S

Lo ZT706S invia la forma d'onda al proprio modulo generatore come frame da 512 byte, lo stesso che il firmware originale usa per le forme d'onda integrate. Il frame contiene tutti i punti della tabella, un divisore e un checksum. Il modulo mantiene ogni campione per `divisor` periodi di un clock che il firmware originale assume a 200 MHz.

- **Livelli.** Il modulo riceve `round(code × 255 / 4095)`. I codici 0, 2048 e 4095 diventano i byte 0, 128 e 255. `SOUR:ARB:DATA?` restituisce i codici originali, usati anche dall'anteprima. **Amplitude** si applica alle forme d'onda integrate. La tensione di uscita corrispondente a ciascun byte non è stata misurata.
- **Frequenza.** Lo strumento sceglie il divisore la cui frequenza, 200 MHz ÷ divisore, è più vicina a quella richiesta. Se due divisori sono ugualmente vicini, sceglie la frequenza più alta. Il divisore 1 dà la frequenza nominale più alta, 200 MS/s. Il firmware originale usa questo divisore per il suo seno a 20 punti a 10 MHz. Una richiesta di 150 MS/s seleziona 200 MS/s, e una richiesta di 120 MS/s seleziona 100 MS/s. Lo schermo mostra la frequenza risultante. Tutte le frequenze di campionamento e di ripetizione dello ZT706S sono nominali in attesa di prove su hardware.
- **Conferma.** Una nuova tabella o una nuova frequenza con l'uscita attiva inviano un nuovo frame. Lo schermo mostra **SENDING** finché il modulo non restituisce il byte di checksum del frame. I comandi SCPI che inviano un frame, tra cui `SOUR:ARB:DATA`, `SOUR:ARB:SRAT`, `SOUR:FREQ` in modalità AWG e `OUTP ON`, si completano con quella risposta. `*OPC?` la attende. Se il modulo non risponde, il comando segnala `-240` e lo strumento riprova come fa per le forme d'onda integrate.
- **Spento.** **Output OFF** invia al modulo la forma d'onda nulla, come per ogni altra forma d'onda. La tabella caricata resta in RAM.

## Limiti ed errori

| Voce | Limite |
| --- | --- |
| Punti | ZT703S: da 2 a 1024, in un buffer DAC da 2 KiB nella SRAM4. ZT706S: da 20 a 255, nella SRAM4. La tabella viene riprodotta alla sua lunghezza esatta. |
| Codici | Numeri interi da 0 a 4095. |
| Frequenza di campionamento | S/s interi a partire da 1 S/s. ZT703S: fino a 6,25 MS/s a 200 MHz e 10 MS/s a 280 o 360 MHz. ZT706S: fino a 200 MS/s, nominale. |
| Frequenza | Frequenza di campionamento applicata ÷ punti. Ad esempio, 1024 punti a 1,024 MS/s si ripetono a 1 kHz sullo ZT703S, e 20 punti a 200 MS/s si ripetono a 10 MHz sullo ZT706S. |
| File CSV | `/openosc/AWG/*.csv`, fino a 64 KiB, righe fino a 64 caratteri. |

Lo strumento controlla l'intero file o blocco prima di sostituire la tabella caricata. Se il controllo fallisce, la tabella precedente e l'uscita restano invariate. La schermata del generatore mostra il numero di riga per gli errori nelle singole righe del CSV.

- Un byte NUL, un carattere di controllo non supportato, un byte superiore a 0x7E o un CR senza LF causano un errore di file. Un byte order mark UTF-8 è ammesso all'inizio.
- È accettata solo una singola colonna di numeri interi da 0 a 4095.
- Il file deve contenere il numero di punti del modello e rispettare i limiti di dimensione di riga e di file.

Leggete gli errori di `SOUR:ARB:DATA` con `SYST:ERR?`.

| Errore | Causa |
| --- | --- |
| `-223` | La lunghezza del blocco è dispari, oppure contiene meno o più codici di quanti il modello ne consenta. |
| `-222` | Un codice è inferiore a 0 o superiore a 4095, oppure la frequenza di campionamento è fuori dall'intervallo del modello. |
| `-161` | Il blocco ha `#0` (lunghezza indefinita), una lunghezza malformata, byte in più prima del terminatore, oppure termina in anticipo. Anche un reset, un abort USBTMC o 3 s senza ingresso lo terminano. |
| `-168` | Un blocco è stato inviato a un altro comando. |
| `-200` | L'altra sessione USB o il caricatore CSV sta sostituendo la tabella. |
| `-221` | Una scansione Bode o la calibrazione dello zero occupa il generatore, oppure la nuova tabella non può essere riprodotta mentre l'uscita è attiva. Sullo ZT703S anche quando non c'è nessun buffer DAC libero o la tabella non può essere riprodotta alla frequenza di campionamento corrente. |
| `-240` | ZT706S: il modulo generatore non ha confermato il frame. |
| `-104` | `SOUR:ARB:DATA` ha ricevuto un argomento diverso da un blocco. |

Tutti i byte del blocco sono dati, inclusi LF, CR e NUL. Dopo `#0` o una lunghezza malformata, lo strumento non riesce a trovare la fine dei dati, quindi ignora l'ingresso fino alla fine del messaggio USBTMC. Sulla porta seriale ignora l'ingresso finché non passano 3 s senza ingresso. `SOUR:FREQ` con AWG selezionato richiede una tabella caricata e restituisce `-221` in sua assenza. Un blocco attende i comandi che lo precedono nello stesso messaggio, quindi `OUTP OFF;:SOUR:ARB:DATA #...` ferma l'uscita prima di caricare la tabella.

## Durata e avvio

La tabella caricata è conservata solo in RAM. Selezionando un'altra forma d'onda la tabella viene mantenuta, e selezionando di nuovo AWG viene riprodotta. Anche le altre forme d'onda mantengono le impostazioni di frequenza, livello, ampiezza e duty cycle mentre è selezionato AWG, perché AWG usa una propria impostazione di frequenza di campionamento.

Dopo un riavvio o un ciclo di alimentazione la tabella è vuota. Lo strumento ripristina la forma d'onda e la frequenza di campionamento salvate. In modalità AWG l'uscita resta spenta anche quando **Settings → Device → Power → Generator at startup** è impostato per ripristinare l'ultimo stato. Caricate di nuovo il file o il blocco, quindi attivate l'uscita.
