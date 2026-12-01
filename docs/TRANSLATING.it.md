# Tradurre OpenOSC

L'interfaccia dello strumento è disponibile in inglese (predefinito e fallback), cinese semplificato,
russo, spagnolo e italiano. Scegli la lingua in **Settings → Language**. L'elenco mostra ogni lingua con
il proprio nome, la modifica si applica subito senza riavvio e la scelta viene salvata insieme alle
altre impostazioni.

Questa guida tratta i file delle localizzazioni, le versioni più brevi di un testo, i font e i
controlli eseguiti prima di una build.

## File

| Percorso | Scopo |
| --- | --- |
| `locales/languages.json` | Le lingue nell'ordine del menu. L'inglese è la prima. `complete: true` rende un testo mancante un errore. |
| `locales/en.json` | Ogni identificatore di testo e il suo testo inglese: il riferimento per i segnaposto. |
| `locales/<code>.json` | Una lingua (`zh-CN`, `ru`, `es`, `it`). Il nome del file è il codice della lingua. |
| `scripts/i18n.py` | Convalida le localizzazioni e genera le tabelle del firmware. |
| `include/openosc/i18n/text_id.hpp`, `src/i18n/catalog.cpp` | Tabelle generate (versionate nel repository, mai modificate a mano). |
| `config/fonts.json`, `scripts/build_fonts.py` | Sorgenti dei font, i caratteri che ciascun font contiene e il controllo di copertura. |

Un file di localizzazione:

```json
{
    "schema": 1,
    "language": {"code": "ru", "name": "Русский", "english": "Russian"},
    "strings": {
        "measure_over": {"full": "Измерять по", "short": "Изм. по"},
        "uptime": {"full": "Работа {time}", "compact": "{time}"},
        "page_display": "ЭКРАН"
    }
}
```

- `language.name` è il nome della lingua nella lingua stessa, come lo mostra l'elenco Language.
- Una stringa è un testo, oppure un oggetto con `full` e, facoltativamente, `short`, `compact` e `note`.
  Una `note` spiega il contesto ai traduttori e non è inclusa nel firmware.
- Gli identificatori sono in `lower_snake_case`. I testi sono UTF-8 in forma Unicode NFC, senza byte
  order mark, senza spazi iniziali o finali e senza caratteri di controllo, tranne `\n` per una seconda
  riga in un avviso.
- I segnaposto hanno un nome: `{value}`, `{time}`. Una traduzione usa gli stessi nomi dell'inglese, in
  qualsiasi ordine. Scrivi `{{` e `}}` per le parentesi graffe letterali. Un testo ha al massimo
  quattro segnaposto.
- In `en.json`, un testo con due o più segnaposto li elenca sotto `args` nell'ordine in cui il firmware
  li passa, ad esempio `{"full": "Channel {channel}: {level}", "args": ["channel", "level"]}`.
  Riformulare il testo inglese mantiene quell'ordine; modifica `args` solo insieme al codice che lo
  richiama.

## Versioni più brevi

I componenti misurano il testo nel proprio font e riquadro e scelgono cosa mostrare in quest'ordine:

1. `full` nel font nominale del componente;
2. `short`, poi `compact`, nel font nominale;
3. le stesse versioni in un font più piccolo o condensato che il componente consente;
4. più di una riga, dove il riquadro del componente lo permette;
5. i puntini di sospensione, solo come ultima risorsa e solo per nomi e titoli.

Letture, numeri, unità, avvisi e valori delle impostazioni non vengono mai tagliati. Quando nessuna
delle loro versioni entra, la diagnostica su host li segnala come overflow. Fornisci `short` (e
`compact` se serve) ovunque il testo completo sia lungo: non esiste un limite fisso di caratteri,
perché la larghezza dipende dalle lettere e dal font. Un `short` mancante usa `full`, e un `compact`
mancante usa `short`. Ogni versione non deve essere più larga della precedente (lo verifica un test).

La pseudo-localizzazione `en-XA` (build su host con `OPENOSC_I18N_PSEUDO`) rende ogni testo inglese
più lungo di circa il 40 % con lettere multibyte. Serve a trovare i componenti che non sanno ancora
adattarsi.

## Cosa resta in inglese

Alcuni testi sono uguali in ogni lingua, perché corrispondono ai tasti dello strumento, alle
interfacce esterne o agli elenchi a larghezza fissa:

- i nomi dei tasti fisici (MENU, MODE, HOLD, AUTO, REL, F1–F4), i nomi dei canali (CH1, CH2), le unità
  e i prefissi SI, i nomi dei protocolli e dei campi. Scrivi i simboli delle unità come fa `en.json` (V,
  mV, mA, Hz, kHz, MHz, ns, us, ms, s, dB, dBm, dBFS, KiB): il firmware stampa ogni valore con essi,
  quindi un'etichetta tradotta accanto a un valore usa lo stesso simbolo. Le opzioni di accoppiamento
  dello Scope si leggono DC e AC in ogni lingua, perciò un messaggio le nomina in questo modo;
- lo stato di acquisizione nella barra di stato (RUN, STOP, WAIT, TRIG'D, AUTO, SGL WAIT, ROLL, SINGLE,
  RAW) e gli annunciatori del DMM (HOLD, A-HOLD, WAIT, DELAY, OL, REC, REL);
- le etichette delle misure sullo Scope (Vpp, f, RMS, ...) e la tabella, la striscia e le righe di
  dettaglio del decodificatore;
- i comandi e le risposte SCPI, i descrittori USB, le chiavi di impostazioni e file, i formati CSV e
  JSON;
- il bootloader Recovery, che è un'immagine separata con un proprio font 5×7.

## Aggiungere una lingua

1. Copia `locales/en.json` in `locales/<code>.json`, imposta `language` e traduci le stringhe.
2. Aggiungi `{"code": "<code>", "complete": false}` a `locales/languages.json`. I testi non tradotti
   compaiono in inglese. Imposta `complete` su `true` quando ogni testo è tradotto.
3. Esegui `python3 scripts/i18n.py generate`. `python3 scripts/i18n.py report` elenca i testi mancanti
   e quelli identici all'inglese.
4. Esegui `python3 scripts/build_fonts.py` per aggiungere ai font i caratteri della lingua. Richiede
   l'accesso alla rete una sola volta (i sorgenti sono fissati da URL e SHA-256 e messi in cache in
   `build/fonts/`), Python `fontTools` e Node.js per `lv_font_conv`. Le scritture oltre latino,
   cirillico e CJK richiedono in `config/fonts.json` un font sorgente con quei glifi.
5. Compila entrambi i modelli e controlla l'uso della flash (`pio run`). Il firmware conserva i testi di
   ogni lingua. Le bitmap dei glifi che una lingua aggiunge oltre all'inglese vanno nel pacchetto font
   del `.OSC` (vedi [Font](#font)), quindi contano nello spazio dell'unità di archiviazione.

## Controlli

| Comando | Cosa verifica |
| --- | --- |
| `python3 scripts/i18n.py check` | File di localizzazione validi (schema, UTF-8, duplicati, identificatori, segnaposto, lingue complete) e tabelle generate aggiornate. Lo esegue anche la build del firmware. |
| `python3 scripts/build_fonts.py --check` | Ogni carattere di ogni localizzazione è presente in ciascun font localizzato o nella sua catena di fallback. |
| `python3 -m unittest discover -s scripts/tests` | La convalida del generatore, i fallback, l'ordine dei segnaposto, l'output riproducibile e la pseudo-localizzazione. |
| `pio test -e native` | Selezione della lingua, fallback all'inglese, gestione UTF-8, espansione dei modelli in piccoli buffer. |
| `pio test -e native_ui` | Glifi tramite LVGL per ogni testo, misura UTF-8, scelta di versione e font, ogni pagina Settings in ogni lingua attraverso le viste reali (nessuna impostazione o valore tagliato), l'impostazione della lingua salvata. |
| `python3 scripts/test_ui_screens.py` | Le schermate principali di ogni lingua attraverso le viste reali (Scope con una registrazione, la sua FFT e il pannello Trigger, il DMM digitale e analogico, il generatore e il suo pannello Wave, il grafico di Bode, risultati e tabella, il pannello, la tabella e la striscia del decodificatore con eventi decodificati, un avviso lungo) con AddressSanitizer e UndefinedBehaviorSanitizer: nessuna impostazione, valore, lettura o stato tagliato, nessuna etichetta fuori dal proprio riquadro o dallo schermo, nessun testo accorciato dal proprio buffer. Lo esegue anche la CI pubblica. |

`OPENOSC_SCREENSHOTS=<directory> pio test -e native_ui -f test_ui_settings_pages` scrive anche ogni
pagina Settings in ogni lingua come BMP per la revisione.

`python3 scripts/test_ui_screens.py` scrive ogni risultato in `build/tests/ui_screens/report.tsv`.
Con `--screenshots` scrive anche ogni schermata in ogni lingua come
`build/tests/ui_screens/<code>-<screen>.bmp`.

## Layout

Il contratto di layout che i componenti seguono (`ui::TextFit` in
`include/openosc/ui/components/text_fit.hpp`):

- Il testo viene misurato con il layout di LVGL stesso (`lv_text_get_size`), così font di fallback,
  UTF-8 multibyte e a capo contano esattamente come vengono disegnati.
- Un componente adatta il proprio testo quando cambiano il testo, il font, il riquadro o la lingua,
  mai a ogni fotogramma.
- Le righe dei menu danno più spazio a un nome lungo e mantengono il valore intero. Le schede dei tasti
  funzione mantengono quattro zone uguali. Un breadcrumb di Settings mantiene la pagina corrente e
  sostituisce le pagine esterne con "…". Gli avvisi occupano due righe, nel font condensato se
  necessario; uno più lungo cresce verso l'alto fino alla barra di stato. L'avviso di un pannello
  occupa fino a tre righe e le sue righe scendono.
- I grafici, la vista di Bode e la tabella del decodificatore mantengono la propria geometria. Le loro
  etichette usano versioni più brevi.

Le build su host con `OPENOSC_TEXT_DIAGNOSTICS` registrano ogni testo che ha richiesto i puntini di
sospensione o non è entrato, con la lingua, la schermata, il componente, l'identificatore del testo, la
versione, la dimensione del font, il riquadro, la dimensione misurata e l'esito. Vengono contati anche
i buffer che hanno dovuto accorciare un testo formattato.

## Font

| Font | Uso | Caratteri |
| --- | --- | --- |
| `ui_11c`, `ui_12`, `ui_14`, `ui_24` (IBM Plex Sans) | Testo dell'interfaccia | ASCII, simboli, lettere latine e cirilliche delle localizzazioni |
| `mono_12`, `mono_14`, `mono_24` (Noto Sans Mono) | Valori e tabelle | Lo stesso insieme |
| `cjk_12`, `cjk_14`, `cjk_24` (Noto Sans SC) | Fallback dei caratteri sopra | Gli ideogrammi e la punteggiatura CJK delle localizzazioni |
| `arrows_12` | Freccia in giù del menu prima di `cjk_12` | U+2193 |

Ogni carattere mantiene l'altezza di riga e la linea di base del proprio set ASCII, così i layout
inglesi non si spostano. Tutti i font sono a 4 bit per pixel. `cjk_24` è compresso con RLE
(`LV_USE_FONT_COMPRESSED`). I sottoinsiemi da 12 e 14 px restano non compressi perché ogni menu li
disegna. Le licenze dei font (SIL Open Font License 1.1) si trovano accanto ai font in
`src/ui/fonts/`.

La build del firmware divide i caratteri localizzati (`ui_*`, `mono_*` e `cjk_*`) con
`scripts/font_pack.py`. Il firmware conserva le metriche di ogni glifo, le mappe dei caratteri e le
metriche di riga, e le bitmap di ASCII, dei simboli predefiniti, di ogni carattere dei testi inglesi e
del nome di ciascuna lingua, così l'inglese e **Settings → Language** non dipendono mai dal pacchetto.
Le altre bitmap, invariate, formano il pacchetto font del file `.OSC`. Recovery lo pubblica come
`/openosc/FONTS/LNG-XXXXXXXX.FNT`, con il nome dato dal suo CRC-32, e il firmware usa il pacchetto con
cui è stato compilato. Un aggiornamento dello schermo legge quei glifi tramite una piccola cache. Una
lingua i cui testi ne usano qualcuno (ora cinese, russo, spagnolo e italiano) richiede il pacchetto; finché non è
disponibile, il firmware usa l'inglese. I test su host (`pio test -e native_ui`) esercitano i font
versionati nel repository e la cache dei glifi.
