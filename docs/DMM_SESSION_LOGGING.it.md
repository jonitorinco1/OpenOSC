# Registrazione di sessione del DMM

La registrazione di sessione registra il multimetro sullo strumento stesso, senza PC. Una sessione viene eseguita
in background mentre la schermata DMM è attiva, scrive un file CSV in `/openosc/LOGS` e può essere aperta in seguito
sul dispositivo come andamento nel tempo, con cursore, zoom e scorrimento.

Lo strumento non ha un orologio che sopravviva a un ciclo di alimentazione, quindi ogni tempo di una sessione è il tempo trascorso
dall'inizio della sessione, a partire da `0`. Per collocare una sessione su un calendario, aggiungete il suo istante di inizio alle colonne
`start_s` e `end_s` su un PC (ad esempio in un foglio di calcolo).

## Avvio e arresto

Aprite **MENU → Measurement → Session log**:

| Riga | Cosa fa |
| --- | --- |
| **Start session / Stop session** | Avvia una sessione a partire dalla lettura corrente, oppure ferma quella in corso. Mentre una sessione è in corso, il valore mostra `REC` e il tempo trascorso. |
| **Mode** | **Interval** o **Event** (vedi sotto). |
| **Interval** | 1, 2, 5, 10 o 30 s, 1, 2, 5 o 10 min. Solo modalità Interval. |
| **Duration** | 1, 5, 10 o 30 min, 1, 2, 4, 8 o 12 h, 1, 2 o 7 giorni. La sessione si ferma da sola al raggiungimento della durata. |
| **Event band** | 0,1, 0,2, 0,5, 1, 2, 5, 10, 20 o 50 %. Solo modalità Event. |
| **Estimate** | Righe e dimensione del file del piano a intervalli, oppure il massimo che una sessione a eventi può scrivere. |
| **Saved sessions** | L'elenco delle sessioni, vedi [Visualizzazione di una sessione](#visualizzazione-di-una-sessione). |

I valori predefiniti sono Interval, 1 s, 1 h e 5,0 %. Le impostazioni vengono salvate insieme alle altre impostazioni. Una
sessione in corso mantiene le impostazioni con cui è iniziata, quindi una modifica si applica alla sessione successiva.

Una sessione richiede una lettura di una funzione nota: avviatela una volta che il DMM mostra un valore (o OL). Mentre
è in corso, l'indicatore di stato della schermata DMM mostra `REC` e lo strumento non si spegne da solo per inattività.

Una sessione termina e il suo file viene completato quando si verifica una delle seguenti condizioni:

- viene selezionato **Stop session** (`end=manual` nel file);
- viene raggiunta la durata (`duration`);
- viene selezionato un altro strumento con MODE (`mode_change`);
- lo strumento viene spento o riavviato (`shutdown`);
- il file raggiunge il limite di dimensione di 4 MiB (`storage_full`);
- la memoria segnala un errore (`error`; quanto scritto fino a quel punto resta nel file `.TMP`).

Il file viene scritto come `SESnnnnn.TMP`, sincronizzato sulla memoria una volta al minuto e rinominato in
`SESnnnnn.CSV` dopo che il suo contenuto è stato riletto e verificato, come per le altre registrazioni di OpenOSC. Se
manca l'alimentazione, oppure lo spegnimento esaurisce il tempo prima che la verifica termini, il file `.TMP` resta con
tutto ciò che è stato sincronizzato fino a quel momento. L'elenco delle sessioni lo mostra come non terminato e lo apre come qualsiasi altro.

La funzione **CSV logging** per singolo pacchetto del menu Measurement (`DMMnnnnn.CSV`) è invariata e indipendente:
le due possono essere eseguite contemporaneamente.

## Modalità a intervalli

La sessione è suddivisa in intervalli a partire dal suo inizio: l'intervallo *k* copre `[k × I, (k + 1) × I)`, e
l'ultimo termina alla durata. Ogni intervallo che ha ricevuto almeno un pacchetto diventa una riga con il numero
di letture valide al suo interno e i loro valori primo, ultimo, minimo, massimo e medio. Il DMM invia una
lettura circa ogni 330 ms, quindi un intervallo di 1 s contiene circa tre letture. Il minimo e il massimo conservano un
picco o un calo durato una sola lettura, a qualsiasi intervallo.

Non viene interpolato nulla. Un intervallo senza alcuna lettura valida non ha valore: il suo stato indica che cosa ha ricevuto
invece (vedi [Stati](#stati)). Intervalli consecutivi senza alcun pacchetto formano un'unica riga
`no_data` che li copre tutti. Quando una sessione viene fermata a metà di un intervallo, quell'ultimo
intervallo viene scritto fino all'arresto se ha ricevuto qualcosa.

Le righe pianificate devono rientrare nel limite di dimensione del file: circa 52 000 righe. Ad esempio, un intervallo di 1 s consente
fino a 12 h, e un intervallo di 2 s consente 1 giorno. Un piano più lungo viene rifiutato all'avvio, e **Estimate** lo segnala.

## Modalità a eventi

La modalità Event scrive un record ogni volta che la lettura varia oltre la banda, e nulla finché resta
al suo interno. Ogni record ha il proprio istante di inizio e di fine, la prima lettura e il minimo, il massimo e la media
delle sue letture.

- **Apertura.** La prima lettura apre il primo record (trigger `start`). Il suo valore è il riferimento
  del record.
- **Banda.** Una lettura valida successiva resta nel record finché la sua distanza dal riferimento è al massimo
  pari alla banda: il maggiore tra *Event band* × |riferimento| e 5 unità dell'ultima cifra della lettura di riferimento.
  Il confronto conta in unità di quell'ultima cifra, quindi valori come 1,234 e 1,229 V differiscono di
  esattamente 5 conteggi.
- **Chiusura e riarmo.** Una lettura valida fuori dalla banda chiude il record e apre il successivo
  con sé stessa come riferimento (trigger `deviation`). Un record termina dove inizia il successivo. Un picco appare come un breve record a sé stante,
  seguito da un altro record `deviation` quando la lettura ritorna.
- **A zero e vicino a zero.** Una percentuale di una lettura vicina a zero sarebbe più stretta di una cifra, quindi lì si
  applica il minimo di 5 conteggi. Con ultima cifra di 1 mV e un riferimento di 0,000 V, le letture da −0,005 a
  0,005 V restano nel record e 0,006 V apre il successivo.
- **Letture senza valore.** OL, una lettura vuota, l'HOLD del multimetro stesso o un'altra funzione chiudono un
  record di valore e aprono un record di quello stato (trigger `state`). Le letture con lo stesso stato vi si aggiungono.
  La prima lettura valida successiva apre di nuovo un record di valore (trigger `resume`).
- **Assenza di dati.** Quando non arriva alcun pacchetto per 2 s, un record `no_data` inizia 2 s dopo l'ultimo pacchetto e
  dura finché i pacchetti non ritornano.

Il valore predefinito del 5 % è adatto a un'alimentazione stabile o all'uscita di un sensore: rumore e piccole derive restano in un solo record, e
un'interruzione, un gradino o un contatto intermittente ne apre uno nuovo. Valori più bassi registrano la deriva in maggiore dettaglio e
scrivono più record.

Il caso peggiore è un record per lettura. Il limite di dimensione vincola allora una sessione a eventi a circa 38 000
record, e **Estimate** mostra il massimo che la durata scelta può scrivere.

## Cosa misura una sessione

Una sessione misura la funzione mostrata all'avvio. V e mV con lo stesso accoppiamento (DC o AC) contano
come la stessa misura, così come A e mA, perché i loro valori sono registrati in unità SI. Un cambio di portata
mantiene la sessione.

- Le funzioni locali **HOLD** e **REL** modificano solo lo schermo. La sessione continua a registrare le letture dal vivo,
  senza l'offset REL.
- L'HOLD e il REL del multimetro stesso (le letture che il multimetro stesso congela o a cui applica un offset) vengono registrati
  come `held`, oppure come `other_function` quando il suo REL cambia rispetto a quello all'inizio.
- Un'altra funzione, o una lettura di un'altra grandezza, viene registrata come `other_function` senza valore.
  Tornate alla funzione originale per proseguire la sessione, oppure fermatela e avviatene una nuova.
- Una sessione di temperatura mantiene il tipo di termocoppia con cui è iniziata. Se il tipo cambia durante la
  sessione, dal menu o con `SYST:DMM:TEMP:TYPE`, le letture successive al cambio vengono registrate come
  `other_function` senza valore, perché seguono un'altra curva. Reimpostate il tipo precedente per proseguire la
  sessione, oppure fermatela e avviatene una nuova.

## Stati

| Stato | Significato |
| --- | --- |
| `ok` | Almeno una lettura valida. Solo le righe `ok` hanno valori. |
| `overload` | Solo letture OL (le righe con valori contano le proprie letture OL in `overloads`). |
| `no_reading` | Display vuoto, con trattini o illeggibile. |
| `held` | L'HOLD del multimetro stesso ha congelato la lettura. |
| `other_function` | Un'altra funzione o grandezza, un altro tipo di termocoppia, oppure il REL del multimetro stesso è cambiato. |
| `no_data` | Nessun pacchetto. |

Quando una riga senza valori ha ricevuto diversi tipi di letture, il suo stato è il primo, tra `overload`,
`held`, `no_reading` e `other_function`, che vi si è verificato.

## Formato del file

`/openosc/LOGS/SESnnnnn.CSV` è testo semplice con fine riga CRLF. Può essere copiato via USB in Recovery oppure
letto con i comandi SCPI `MMEM`. Le righe che iniziano con `#` descrivono la sessione:

```text
# OpenOSC DMM session 1
# mode=interval,interval_s=1,duration_s=3600,threshold_pct=5.0,floor_counts=5
# function=voltage_dc,quantity=voltage,unit=V,dmm_relative=0,board=ZT703S
# time=seconds since the session start (no real-time clock),values=SI units
index,start_s,end_s,status,trigger,readings,first,last,min,max,avg,overloads
0,0,1,ok,,3,1.2345e+0,1.2346e+0,1.2344e+0,1.2346e+0,1.2345e+0,0
1,1,2,ok,,3,1.2346e+0,9.876e+0,1.2345e+0,9.876e+0,4.11223333333e+0,0
2,2,5,no_data,,0,,,,,,0
...
# end=manual,elapsed_s=125.4,records=126,readings=371,deviations=0,overloads=0,min=1.2344e+0,max=9.876e+0,avg=1.30144e+0
```

Una sessione di temperatura aggiunge alla riga `function` il tipo di termocoppia con cui è iniziata, una lettera tra `B`, `E`, `J`, `K`, `N`,
`R`, `S` e `T`, e la riga diventa quindi
`# function=temperature_k,quantity=temperature,unit=degC,dmm_relative=0,board=ZT703S,thermocouple=J`.
La chiave `function` resta `temperature_k` per ogni tipo; la curva è in `thermocouple=`. Le altre
funzioni, e una temperatura che il multimetro riporta da sé, non hanno la chiave `thermocouple=`. Nemmeno un file di un
firmware precedente l'ha: è stato registrato con il tipo K.

| Colonna | Significato |
| --- | --- |
| `index` | Modalità Interval: il numero dell'intervallo (per una sequenza `no_data`: il primo). Modalità Event: il numero del record. |
| `start_s`, `end_s` | Secondi trascorsi dall'inizio della sessione, con fino a sei decimali. |
| `status` | Vedi [Stati](#stati). |
| `trigger` | Modalità Event: `start`, `deviation`, `resume` o `state`. Vuoto in modalità Interval. |
| `readings` | Letture valide nella riga. |
| `first`, `last`, `min`, `max`, `avg` | In unità SI (V, A, Ohm, F, Hz, degC) con fino a 12 cifre significative. Vuoti senza letture. |
| `overloads` | Letture OL nella riga. |

L'ultima riga, `# end=...`, è il riepilogo della sessione: come è terminata, il tempo trascorso, il numero di righe,
di letture valide, di record `deviation` e di letture OL, e il minimo, il massimo e la media di tutte le sue
letture. Un file che ne è privo non è terminato.

## Visualizzazione di una sessione

**MENU → Measurement → Session log → Saved sessions** elenca le sessioni, dalla più recente, con la loro modalità
e durata, oppure `unfinished`.

| Tasto | Elenco | Andamento |
| --- | --- | --- |
| Up / Down | Seleziona una sessione | Zoom avanti / indietro attorno al cursore |
| MENU, Right o F1 | Apre la sessione | — |
| Left / Right | — | Sposta il cursore. Tenere premuto per muoverlo più in fretta. Oltre il bordo la vista scorre. |
| F1 / F2 | — | Zoom avanti / indietro |
| F3 | Elimina la sessione (chiede conferma) | Mostra l'intera sessione |
| F4 | Torna a Session log | Torna all'elenco |
| MODE | Lo strumento successivo | Lo strumento successivo |

L'andamento mostra:

- la modalità, la funzione, la durata e il numero di record sopra il grafico (e il numero di righe scartate
  perché corrotte, se presenti);
- il grafico, una colonna di pixel alla volta dal minimo al massimo della colonna, così un picco o un calo
  di una sola lettura resta visibile a qualsiasi zoom;
- le interruzioni dove la sessione non ha valore: un segno sulla linea di base per un vuoto, in alto per OL;
- gli istanti di inizio e fine della finestra, il fattore di zoom e una barra che mostra dove si colloca la finestra nella
  sessione;
- il tempo del cursore, e il minimo, il massimo e la media delle letture nella sua colonna.

Il file viene letto in porzioni limitate tra un aggiornamento dello schermo e l'altro, prima per indicizzarlo e poi per ogni vista
di esso. Una riga che non può essere interpretata viene saltata e
conteggiata. Un file che non è una sessione, o è vuoto, lo segnala e può comunque essere eliminato.

L'andamento dal vivo della schermata DMM (**Display → Trend**) è invariato.

## File delle impostazioni

`settings.json` conserva le impostazioni di sessione in `multimeter.log` come quattro numeri:
`[mode, interval_s, duration_s, threshold_permille]`. La modalità `0` è Interval e `1` è Event, e
`threshold_permille` è la banda degli eventi in decimi di punto percentuale (`50` = 5,0 %). I valori predefiniti sono:

```json
"log": [0, 1, 3600, 50]
```

I file senza `log` usano i valori predefiniti. Un valore fuori dal proprio elenco, di un altro tipo o mancante
ritorna al valore predefinito senza influire sugli altri valori.
