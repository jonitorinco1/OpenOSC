# Tipi di trigger dell'oscilloscopio

Nella schermata Scope, selezionate **Trigger** con F3 e aprite il relativo menu con MENU. Scegliete **Type**, quindi impostate
la sorgente, la polarità o la pendenza, i livelli e la condizione temporale. Lo stesso menu imposta Auto, Normal o Single
e la posizione del pretrigger. Dopo aver selezionato la scheda Trigger, una breve pressione di F3 scorre le modalità di acquisizione.

| Tipo | Evento | Punto di trigger |
| --- | --- | --- |
| Edge | Un attraversamento in salita o in discesa di un livello | L'attraversamento |
| Pulse width | Un impulso positivo o negativo completo la cui larghezza soddisfa la condizione temporale | L'attraversamento sul fronte finale |
| Runt | Un impulso positivo che torna sotto il livello basso prima di attraversare il livello alto, oppure un impulso negativo che torna sopra il livello alto prima di attraversare il livello basso | L'attraversamento di ritorno |
| Rise/fall time | Una salita attraverso entrambi i livelli o una discesa attraverso entrambi i livelli il cui tempo di transizione soddisfa la condizione temporale | L'attraversamento del secondo livello |
| Video | Un evento di sincronismo video composito: un campo, il campo 1 o 2, una linea qualsiasi o una linea numerata (PAL/SECAM o NTSC) | Il fronte finale dell'impulso di sincronismo |

Pulse width e Rise/fall time possono confrontare il tempo con un limite inferiore o superiore, oppure verificare se
il tempo cade tra due limiti o al di fuori di essi. I confronti sono stretti. Runt offre anche **Any** per
accettare qualsiasi larghezza osservata. I due livelli di tensione dovrebbero essere distinti. Con Noise reject attivo, il
segnale deve allontanarsi abbastanza dalla soglia di partenza per armare il candidato successivo. Una sequenza che
è già iniziata prima dei campioni acquisiti, o prosegue oltre di essi, non può qualificarsi.

La scheda F3 indica il tipo qualificato selezionato. Il marcatore orizzontale e il valore nella barra superiore mostrano il livello
al quale viene deciso il trigger. Su e Giù sulla scheda Trigger regolano questo livello. Per Runt è il livello basso per un impulso positivo e il livello
alto per un impulso negativo. Per Rise/fall time è il livello alto per una salita e il livello basso per una
discesa. Entrambi i livelli restano modificabili nel menu. La direzione delle frecce segue la traccia visualizzata se questa è
invertita.

## Video

Applicate a un canale il video composito (o il suo sincronismo), scegliete **Video**, impostate **Polarity** sulla direzione degli
impulsi di sincronismo (negativa per il video standard) e portate il livello a metà tra le punte di sincronismo e il
livello di blanking. **Standard** è PAL/SECAM (625 linee) o NTSC (525 linee). **Sync on** seleziona:

- **Any field**: il primo impulso largo di ogni intervallo verticale.
- **Field 1** o **Field 2**: lo stesso, ma per un solo campo. Gli impulsi larghi del campo 1 iniziano un numero intero
  di linee dopo l'ultimo sincronismo di linea, quelli del campo 2 mezza linea più tardi.
- **Any line**: ogni impulso di sincronismo di linea.
- **Line**: l'inizio di una linea numerata (la linea 1 PAL inizia al primo impulso largo del campo 1, la linea 4 NTSC
  fa lo stesso).

Gli impulsi si distinguono per larghezza. Tutti gli eventi video richiedono una frequenza di campionamento di almeno 1 MS/s.
Per **Any field**, **Field 1**, **Field 2** e **Line**, l'oscilloscopio cerca in una finestra temporizzata che comprende
il sincronismo verticale e abbastanza storia da identificare l'evento richiesto. Con basi dei tempi veloci l'oscilloscopio
riduce la frequenza di campionamento per far stare questa finestra nella memoria di acquisizione. Alla massima profondità di memoria può anche
riservare parte della registrazione alla ricerca. La frequenza di campionamento effettiva e la lunghezza della registrazione sono mostrate
sullo strumento e disponibili tramite `ACQ:SRAT?` e `ACQ:MDEP?`. **Any line** usa la consueta acquisizione
basata su comparatore. Auto attende almeno 120 ms un evento video prima di mostrare una registrazione non triggerata. Le linee
dell'intervallo verticale precedenti agli impulsi larghi si contano a partire dal campo precedente
(per NTSC, le linee da 1 a 3, dal quadro precedente).

## Comportamento di acquisizione

Normal e Single si riarmano dopo un candidato scartato. Single mantiene la prima registrazione qualificata o una
acquisizione forzata esplicitamente. Auto può comunque mostrare una registrazione non triggerata dopo il proprio tempo di attesa, che
segue la durata della registrazione con un minimo di 20 ms e un massimo di 1 s. Con basi dei tempi lente, i tipi
qualificati usano registrazioni finite. Roll è disponibile con Edge.

OpenOSC qualifica questi eventi nei campioni dell'ADC attorno a un attraversamento del comparatore o in una finestra video temporizzata. L'intero impulso o
la transizione, insieme ai campioni necessari per la reiezione del rumore, devono stare nella registrazione in buffer. Una base dei tempi
più lunga, più storia di pretrigger o una registrazione più profonda possono aiutare con eventi più lunghi. Eventi brevi o isolati
possono cadere tra due campioni o durante l'intervallo di riarmo. Un evento qualificato lontano
dall'attraversamento del comparatore può collocare il trigger fuori dalla posizione di pretrigger richiesta quando la registrazione
non riesce a stare in quella posizione.

L'intervallo di tempo configurabile va da 1 ns a 1 s. La qualificazione temporale conta campioni interi alla frequenza di
campionamento effettiva (`ACQ:SRAT?`). Il più piccolo intervallo utilizzabile dipende dalla base dei tempi e dalla frequenza di campionamento correnti.

- Il conteggio di campioni interi introduce fino a un periodo di campionamento di incertezza temporale. Un limite che è un
  numero esatto di campioni viene confrontato in modo stretto: un impulso di esattamente quel numero di campioni non è né più breve
  né più lungo.
- Un periodo di campionamento è circa 7,1 ns a 140 MS/s e 3,6 ns a 280 MS/s. La qualificazione richiede inoltre
  che il segnale attraversi i livelli configurati nei campioni osservati.
- Il più lungo è la storia che l'acquisizione conserva prima del punto di trigger: almeno la parte di pretrigger
  della registrazione, di più quando il buffer circolare ha memoria libera o l'acquisizione ha atteso l'attraversamento.
- Dopo un candidato scartato lo strumento è cieco fino all'armamento dell'acquisizione successiva: la fine della
  parte di post-trigger, la ricerca nella registrazione, il riavvio e il riempimento del pretrigger. Un runt raro tra
  impulsi normali frequenti viene catturato quando cade all'interno della registrazione di un'acquisizione attorno a un attraversamento
  del comparatore. Eventi più frequenti e una finestra di acquisizione più lunga aumentano la probabilità di osservarne uno.

## SCPI

Ciascuna impostazione qui sotto accetta anche un'interrogazione. Le impostazioni di tensione e di tempo accettano valori SI con unità opzionali.

| Comando | Valori |
| --- | --- |
| `TRIG:MODE` | `EDGE`, `PULS`, `RUNT`, `SLOP`, `VID` |
| `TRIG:SWE` | `AUTO`, `NORM`, `SING` |
| `TRIG:EDGE:SOUR` | `CHAN1`, `CHAN2` |
| `TRIG:POL` | `POS`, `NEG` |
| `TRIG:WHEN` | `ANY`, `LESS`, `GRE`, `INS`, `OUTS` |
| `TRIG:TIME:LOW`, `TRIG:TIME:UPP` | Limite inferiore e superiore, ad esempio `50us` |
| `TRIG:EDGE:LEV` | Soglia a livello singolo per Edge e Pulse width |
| `TRIG:LEV:LOW`, `TRIG:LEV:HIGH` | Estremi della banda per Runt e Rise/fall time |
| `TRIG:EDGE:NREJ` | Noise reject `ON`, `OFF` |
| `TRIG:VID:STAN` | `PAL` (anche `SECAM`), `NTSC` |
| `TRIG:VID:SYNC` | `FIEL` (qualsiasi campo), `ODD` (campo 1), `EVEN` (campo 2), `ALIN` (qualsiasi linea), `LINE` |
| `TRIG:VID:LINE` | La linea per `LINE`: da 1 a 625 (PAL), da 1 a 525 (NTSC) |

Per catturare, ad esempio, impulsi positivi più brevi di 50 µs su CH1:

```text
TRIG:MODE PULS
TRIG:EDGE:SOUR CHAN1
TRIG:POL POS
TRIG:EDGE:LEV 1.65V
TRIG:WHEN LESS
TRIG:TIME:UPP 50us
SING
```
