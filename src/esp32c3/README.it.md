# Wireless Module OpenOSC

Questo progetto ESP-IDF gira su ESP32-C3 SuperMini. Sia lo ZT703S sia lo ZT706S usano la stessa immagine add-on ed espongono **Settings → Wireless Module**. Installare il firmware OpenOSC per il proprio modello di strumento. I test hardware sono stati eseguiti sullo ZT703S.

## Cablaggio

| ESP32-C3 SuperMini | ZT703S / ZT706S | Direzione |
| --- | --- | --- |
| GPIO4 | SWCLK / PA14 | TX dello strumento e segnale di wake |
| GPIO3 | SWDIO / PA13 | TX del companion |
| 3V3 (indicato come 3.3 su alcune schede) | VDD (circa 3,0 V) | Alimentazione dallo strumento |
| GND | GND | Massa di segnale comune |

Usare logica a 3,3 V. Collegare il pin 3V3 del SuperMini direttamente al pad VDD dello strumento e collegare le masse. Lo spegnimento dello strumento toglie l'alimentazione al SuperMini.

Scollegare la sonda di debug SWD prima di abilitare il companion. Riavviare lo strumento con la sonda scollegata se il menu segnala ancora un debugger collegato. Lo strumento riporta i pin in modalità SWD quando il collegamento si chiude. Il companion lascia il proprio pin TX come ingresso prima dell'handshake e durante la sospensione (sleep). Scollegare il companion dai pin SWD quando si esegue il debug o la programmazione dell'STM32 tramite SWD.

PA13 e PA14 non hanno funzione alternata USART sull'STM32H7B0. Lo strumento usa GPIO con LPTIM2/3 e BDMA2. L'ESP usa UART1. Il collegamento parte a 500000 baud, 8N2, dopo ogni wake. Entrambi i lati possono poi negoziare fino a 4000000 baud e ridurre la velocità quando le risposte vengono perse. Le build precedenti senza negoziazione della velocità funzionano a 500000 baud. Aggiornare entrambi i firmware per abilitare trasferimenti più veloci. Il filo PA14/GPIO4 è a riposo basso e un impulso alto sveglia l'ESP32-C3. [Datasheet STM32H7B0](https://www.st.com/resource/en/datasheet/stm32h7b0vb.pdf)

Il limite predefinito della potenza di trasmissione Wi-Fi è 8,5 dBm. La riga **Wi-Fi TX power** e le impostazioni web offrono limiti da 2 a 20 dBm. Lo stesso limite salvato si applica nelle modalità Access point e Station. Recovery lo usa durante un aggiornamento dal browser. Un Recovery avviato dal pin fisico usa il limite predefinito.

Solo lo strumento apre una finestra di risposta. Le acquisizioni Roll e altre a bassa frequenza possono proseguire durante gli scambi wireless. A frequenze di acquisizione più alte lo strumento pianifica gli scambi tra un record e l'altro per proteggere la temporizzazione dell'acquisizione. Un'acquisizione ad alta frequenza in attesa di un trigger può ritardare i comandi wireless fino al suo completamento. **HOLD** libera il bus. Con **Power** impostato su **Off**, il collegamento non consuma tempo di acquisizione. Le normali funzioni del companion usano GPIO e supportano RDP1. La voce di menu **Wireless SWD** compare solo sulle unità di sviluppo RDP0.

## Compilazione e installazione

Compilare l'applicazione companion, Recovery e l'immagine USB iniziale dal checkout di OpenOSC usando PlatformIO:

```sh
python3 scripts/build_firmware.py --esp32-only
```

La build ESP-IDF 5.5 usa 4 MiB di flash disponibile. La directory di output di sviluppo è
`build/esp32c3/`. Eseguendo `python3 scripts/build_firmware.py` senza `--esp32-only` vengono
preparati anche gli asset di rilascio in `build/releases/vX.Y.Z/assets/`.

| Asset di rilascio | Immagine di sviluppo | Uso |
| --- | --- | --- |
| `esp32c3-addon-vX.Y.Z.bin` | `OpenOSC-Companion-ESP32-C3-USB.bin` | Installazione USB iniziale o migrazione al layout di partizioni con Recovery |
| `esp32c3-addon-app-vX.Y.Z.bin` | `OpenOSC-Companion-ESP32-C3.bin` | **Update module app** nella pagina di amministrazione web |
| `esp32c3-addon-recovery-vX.Y.Z.bin` | `OpenOSC-Companion-ESP32-C3-Recovery.bin` | **Update Recovery** nella pagina di amministrazione web |

Per l'installazione USB iniziale, scollegare il SuperMini dallo strumento prima di collegare il suo cavo USB. Entrare nel bootloader ROM dell'ESP32-C3 e scrivere l'immagine USB all'offset zero. Questo inizializza il layout della flash dell'ESP e la sua area delle impostazioni. Con esptool 4.x installato:

```sh
esptool.py --chip esp32c3 --port <esp32-c3-usb-port> write_flash 0x0 build/esp32c3/OpenOSC-Companion-ESP32-C3-USB.bin
```

Compilare il firmware STM32 corrispondente con `pio run -e firmware` per lo ZT703S o `pio run -e zt706s_firmware` per lo ZT706S. Installare il file `.OSC` del modello tramite OpenOSC Recovery.

## Uso dallo strumento

1. Aprire il menu Settings principale tenendo premuto **MENU**. Aprire **Wireless Module** e selezionare **Power** per svegliare la scheda.
2. Selezionare **Wi-Fi mode → Access point** per avviare la rete protetta `OpenOSC-xxxxxx`. Il suffisso corrisponde alle ultime sei cifre esadecimali dell'indirizzo MAC Wi-Fi dell'ESP32-C3. Le righe **Network**, **IPv4 address** e **AP password** mostrano i dettagli della connessione. Su una nuova installazione, collegarsi con la password `12345678`. Le installazioni esistenti mantengono la propria password AP durante l'aggiornamento. Aprire `http://openosc.local/` se il captive portal non si apre automaticamente. L'amministrazione web si apre senza login.
3. Per collegarsi a una rete esistente a 2,4 GHz, usare **Find Wi-Fi networks**, selezionare la rete, inserire la password e selezionare **Connect**. Nell'editor della password, selezionare **Character**, scorrere i caratteri ASCII e confermare. **Add character** lo aggiunge. **Delete last** rimuove l'ultimo. La stessa configurazione STA è disponibile nella pagina di amministrazione web. **Wi-Fi mode → Station** si riconnette alla rete salvata.
4. Usare **Sync time** quando il companion dispone dell'ora di rete. In modalità AP, la pagina di amministrazione può impostare l'orologio del companion da un browser. Lo strumento visualizza l'ora UTC e la usa per i timestamp dei nuovi file FAT per l'avvio corrente.
5. **Sleep when idle** offre Never, 1, 5, 15 o 30 minuti. Il valore predefinito è 15 minuti, e il modulo mantiene qualsiasi scelta salvata in precedenza. Il conto alla rovescia riparte dopo la disconnessione dell'ultimo client o dopo un'azione nel menu Wireless Module. I dispositivi collegati all'access point, i collegamenti Bluetooth LE e le connessioni SCPI e di amministrazione web aperte mantengono il modulo sveglio. In modalità Station, il router fornisce l'accesso alla rete e il timer segue le connessioni verso lo strumento. Selezionare di nuovo **Power** per disconnettere i client, spegnere entrambe le radio ed entrare in deep sleep. Lo strumento riporta **No reply** se non riesce a confermare la richiesta di sleep. Con Development Mode disattivata, l'ESP attende in deep sleep lo strumento all'accensione.

L'indirizzo `openosc.local` usa multicast DNS e funziona sia in modalità AP sia Station dalla stessa rete locale. Se il client non riesce a risolvere i nomi `.local` o un altro strumento sta usando quel nome, aprire `http://192.168.4.1/` in modalità AP oppure usare l'**IPv4 address** mostrato sullo strumento in modalità Station.

Usare **Save AP password** nell'amministrazione web per scegliere una password WPA2 di 8–63 caratteri. Un Access point attivo si riavvia con la nuova password. Aggiornare ESP Recovery prima di cambiare la password per mantenere gli aggiornamenti dal browser sulla stessa rete. La password AP, il limite di potenza di trasmissione Wi-Fi, le credenziali della station, la preferenza SCPI Wi-Fi e il timeout di inattività sono memorizzati sull'ESP. Con Development Mode disattivata, Wi-Fi e Bluetooth si avviano con le radio spente dopo che l'STM32 ha svegliato il companion.

### Development Mode

Su uno strumento RDP0, attivare **Development Mode** in **Settings → Wireless Module** o in **Services** nell'amministrazione web. Entrambi i firmware devono supportare l'impostazione e il controllo web richiede una conferma RDP0 aggiornata dallo strumento.

Development Mode avvia il Wi-Fi quando il modulo si accende. Il modulo si collega alla rete station salvata, oppure avvia il proprio access point se non è salvata alcuna rete station. Salta lo sleep per inattività, ignora Power Off nel menu Wireless Module e mantiene disponibile l'amministrazione web durante i riavvii dell'STM32. Il collegamento con l'STM32 fornisce comunque l'accesso SCPI e ai file. Usare **Power** per riconnettere quel collegamento dopo un riavvio dello strumento. Disattivare **Development Mode** per ripristinare lo sleep manuale e per inattività. Questa impostazione è disattivata per impostazione predefinita ed è memorizzata sul modulo.

Con Development Mode attiva, usare **Services → Start Wireless SWD** nell'amministrazione web quando lo strumento è in Recovery o il collegamento GPIO è disconnesso. Il companion controlla la protezione in lettura dell'STM32 prima di aprire la porta TCP 4441. Se il collegamento GPIO è attivo, usare **Wireless SWD** nel menu dello strumento per cedere i pin.

## Esplorare i file dello strumento

Aprire **Files** nell'amministrazione web per esplorare la flash SPI esterna dell'STM32 in `/openosc`.
Espandere le cartelle nell'albero e selezionarne una per vederne il contenuto. Usare il percorso sopra l'elenco per risalire.
Il browser può scaricare, caricare, creare, rinominare ed eliminare file. Può anche creare, rinominare
ed eliminare cartelle vuote. Un caricamento usa un file temporaneo fino al completamento. Il caricamento su un nome
già esistente viene rifiutato. Premere **HOLD** prima di caricamenti di grandi dimensioni o se **Files** si blocca mentre
l'oscilloscopio è in roll o in attesa di un trigger. Alle frequenze di campionamento elevate, i trasferimenti di file vengono eseguiti tra
un'acquisizione e l'altra.

## OpenOSC Panel integrato

Abilitare **Wi-Fi SCPI** e aprire **OpenOSC Panel** nell'amministrazione web. Gira localmente in modalità Access point
o Station. Usare **Wireless Module → Power** sullo strumento se il collegamento deve riconnettersi
dopo l'aggiornamento. Per Bluetooth LE, abilitare quel servizio, scaricare il pannello e aprire il file HTML
in un browser con supporto Web Bluetooth. Eseguire l'abbinamento con il PIN mostrato sullo strumento. Il
pannello scaricato può collegarsi via Bluetooth con il Wi-Fi spento.

L'installer USB dell'ESP32-C3 e l'aggiornamento dell'applicazione includono il bundle a partire da v0.22.8.
Per una build locale, collocare un checkout compatibile di [OpenOSC Panel](https://github.com/Fyfar/openosc-panel)
con lo script `build:bundle` in `private/openosc-panel`. Eseguire
`python3 scripts/build_firmware.py --esp32-only --panel` con Node.js 22.18 o successivo. Le
immagini ESP32-C3 vengono scritte in `build/esp32c3/panel/`. Omettere `--esp32-only` per preparare un rilascio completo.

## SCPI su Wi-Fi e Bluetooth LE

- Abilitare **Wi-Fi SCPI**, poi collegarsi all'indirizzo IPv4 mostrato sulla porta TCP **5025**. Usare un socket raw (risorsa VISA `TCPIP0::<address>::5025::SOCKET`) e comandi terminati da newline come `*IDN?\n`. Le modalità AP e STA supportano entrambe questo socket. Usarlo su una rete attendibile. Il socket SCPI raw usa TCP in chiaro.
- Abilitare **Bluetooth LE** e usare il **BLE PIN** sullo strumento per l'abbinamento. Il servizio usa gli UUID del Nordic UART Service. Il bridge per PC descritto di seguito lo espone agli stessi client SCPI raw sul PC locale. L'ESP32-C3 fornisce Bluetooth LE. [Guida BLE di Espressif](https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32c3/api-guides/ble/overview.html)

```sh
python -m pip install 'bleak>=1.0'
python src/esp32c3/ble_scpi.py OpenOSC-xxxxxx
```

Collegare il client SCPI a `127.0.0.1:5025` mentre il bridge è in esecuzione. Usare `--port` se quella porta locale è occupata. La prima connessione può richiedere il PIN a sei cifre. TCP, WebSocket e BLE condividono un'unica sessione SCPI wireless. USB CDC ha priorità sul parser SCPI seriale condiviso. USBTMC ha un proprio parser.

Comandi e risposte usano la stessa gestione SCPI di OpenOSC valida per USB, compresi i blocchi binari a lunghezza definita. L'UART invia frame COBS delimitati da zero con CRC, ritenta una risposta persa senza ripetere il relativo comando e applica backpressure all'SCPI. I trasferimenti di forme d'onda di grandi dimensioni richiedono più tempo tramite il companion che tramite USB. In RUN, usare `WAV:FRAM?` per record successivi, oppure inviare `WAV:SNAP` prima di ciascuna coppia `WAV:SEQ?` e `WAV:DATA?`. Un record in prestito (leased) può limitare temporaneamente l'aggiornamento locale fino allo snapshot successivo.

### Trasporto WebSocket per client browser

Abilitare **Wi-Fi SCPI** e collegarsi a `ws://openosc.local:5026/scpi` oppure usare l'indirizzo IPv4 dello strumento. Usare una rete attendibile per questa connessione in chiaro. L'endpoint accetta le origini web del Wireless Module, `https://fyfar.github.io` e i client nativi che omettono l'intestazione Origin. Una sessione wireless occupata restituisce HTTP 409 durante l'handshake.

- Aprire il socket senza sottoprotocollo WebSocket e impostare `binaryType = "arraybuffer"`.
- Inviare i comandi SCPI terminati da newline come testo o binario. Mantenere i messaggi del client entro 1.024 byte.
- Accodare ciascuna risposta binaria al buffer di ricezione SCPI esistente. Una risposta può estendersi su più messaggi e un messaggio può contenere parti di più risposte. Analizzare i terminatori di riga e le lunghezze dei blocchi binari IEEE 488.2 dai byte accumulati.
- Per le forme d'onda in tempo reale, provare `WAV:POIN:MODE PEAK`, `WAV:POIN 300` e `WAV:FRAM?`. Aumentare il numero di punti per ottenere più dettaglio. Attendere la risposta completa prima di inviare la query successiva.
- Dopo il cambio dei profili dello strumento, eseguire il polling di `*IDN?` sulla stessa connessione finché non compare l'identità attesa. Riconnettersi se il socket si chiude.

Quando una pagina ospitata si collega al modulo, il browser può richiedere l'accesso alla rete locale. Inserire l'indirizzo IPv4 del modulo e consentire la richiesta se richiesto. [Guida Chrome all'accesso alla rete locale](https://developer.chrome.com/docs/modern-web-guidance/guides/security/local-network-access)

## Programmatore Wireless SWD

OpenOCD e GDB possono arrestare la CPU e riprenderne l'esecuzione, leggere e scrivere memoria e registri, impostare breakpoint, eseguire il reset dell'STM32 tramite SWD e programmare e verificare la flash. Scollegare qualsiasi sonda di debug cablata separata prima di abilitare il companion.

1. Premere **HOLD** se è in corso un'acquisizione dell'oscilloscopio. Svegliare il companion in **Settings → Wireless Module**, attivare il Wi-Fi o abilitare **Bluetooth LE**, poi selezionare **Wireless SWD**. Lo strumento cede GPIO4/SWCLK e GPIO3/SWDIO alla sonda. In Development Mode, l'amministrazione web può anche avviare la sonda quando il collegamento GPIO è disconnesso. SCPI e amministrazione web sono sospesi finché SWD possiede i pin.
2. Usare OpenOCD con il backend **CMSIS-DAP TCP**. OpenOCD 0.12.0 standard è precedente a questo backend. Per un controllo della connessione in sola lettura via Wi-Fi, usare l'indirizzo mostrato sullo strumento:

   ```sh
   OPENOSC_DAP_HOST=192.168.4.1 openocd -f src/esp32c3/zt703s-swd.cfg -c 'init; targets; shutdown'
   ```

   Il Wi-Fi resta in ascolto sulla porta TCP 4441 solo mentre SWD è abilitato. Il listener accetta qualsiasi host in grado di raggiungerlo sulla rete attiva. La modalità AP usa la password WPA2 già esistente del companion per collegarsi alla rete.

3. Per il Bluetooth, usare il nome annunciato o l'indirizzo e la dipendenza Bleak indicata sopra. Completare il normale abbinamento Bluetooth se richiesto. Dopo che il bridge segnala di essere pronto, eseguire OpenOCD in un altro terminale.

   ```sh
   python src/esp32c3/swd_probe.py --ble OpenOSC-xxxxxx
   openocd -f src/esp32c3/zt703s-swd.cfg -c 'init; targets; shutdown'
   ```

   Il bridge BLE termina quando OpenOCD si disconnette. Riavviarlo per un'altra sessione. Per eseguire un server GDB, omettere l'argomento `-c` e collegare GDB a `127.0.0.1:3333`.

4. Al termine, eseguire `python src/esp32c3/swd_probe.py --wifi <address> --close` oppure lo stesso comando con `--ble <device>`. La sonda annulla l'halting debug e rilascia i pin. Si scollega inoltre cinque secondi dopo la normale disconnessione di OpenOCD. Se la connessione cade inaspettatamente, la sonda attende fino a un minuto per una riconnessione, in modo che una scrittura flash interrotta possa essere ritentata. L'amministrazione web e le radio selezionate ritornano dopo una sessione avviata dallo strumento o dall'amministrazione web. Selezionare **Power** in **Wireless Module** per riconnettere il collegamento con l'STM32. Se il distacco fallisce, la sonda resta raggiungibile così da poter ritentare. Una sonda in attesa della prima connessione scade dopo il periodo di inattività configurato, oppure dopo cinque minuti quando è selezionato **Never**. Un debugger collegato può rimanere in pausa.

### Recuperare uno strumento che non riesce ad avviare OpenOSC

Mantenere l'STM32 alimentato e resettarlo per rilasciare i suoi pin SWD. Collegare temporaneamente **GPIO5 a GND** sul SuperMini e resettare il **SuperMini**. GPIO5 viene campionato all'avvio. Il companion avvia il proprio AP WPA2 e la sonda BLE indipendentemente dall'STM32. La console seriale USB del SuperMini stampa il nome dell'AP, la password Wi-Fi e il PIN di abbinamento. Rimuovere il jumper per il normale funzionamento del companion.

Dopo il distacco di una sonda standalone, l'ESP torna in deep sleep finché lo strumento non lo sveglia.

Il collegamento a due fili supporta il reset software tramite SWD. Per il reset hardware o il connect-under-reset, collegare **GPIO6** sul SuperMini a **NRST** sul target. GPIO6 è open drain. Con il filo installato, aggiungere `-c 'reset_config srst_only srst_nogate connect_assert_srst'` al comando OpenOCD.

[Comandi Arm CMSIS-DAP](https://arm-software.github.io/CMSIS-DAP/latest/group__DAP__Commands__gr.html) · [Configurazione dell'adattatore di debug OpenOCD](https://openocd.org/doc/html/Debug-Adapter-Configuration.html)

## Aggiornare l'ESP32-C3 via Wi-Fi

1. Aprire la pagina di amministrazione web del companion sul suo access point o al suo indirizzo station e selezionare **ESP32-C3 Update**. Per aggiornare lo strumento, usare OpenOSC Recovery sullo strumento.
2. Per gli aggiornamenti dell'applicazione, selezionare l'immagine applicativa dalla tabella precedente e premere **Update module app**. Mantenere aperta la scheda. L'ESP si riavvia in Recovery e la pagina prosegue il caricamento sulla stessa rete. In modalità AP, SSID, password e indirizzo restano invariati. In modalità Station, Recovery si ricollega al Wi-Fi salvato e usa l'indirizzo corrente per il caricamento. Una breve interruzione del Wi-Fi è normale durante il riavvio.
3. Per gli aggiornamenti di Recovery, selezionare l'immagine Recovery dalla tabella precedente e premere **Update Recovery**. Il companion in esecuzione verifica il nuovo Recovery lasciando al loro posto l'applicazione e le impostazioni. Se il trasferimento viene interrotto, riprovare dalla stessa pagina di amministrazione prima di avviare un aggiornamento del firmware.

Recovery gira da una partizione factory di 768 KiB e scrive uno slot applicativo da 1,5 MiB. Se un caricamento dell'applicazione viene interrotto, ripetere il caricamento dalla pagina di amministrazione. Recovery può tornare a un'applicazione installata valida dopo due minuti senza un caricamento attivo. Per entrare in Recovery senza un'applicazione companion funzionante, tenere **GPIO7 a GND** durante il reset del SuperMini e rilasciarlo dopo l'avvio di Recovery. Espone il consueto access point `OpenOSC-xxxxxx`. Usare **Start module application** se l'applicazione è ancora valida.

Lo strumento può mostrare **Companion link timed out** mentre ESP Recovery sta scrivendo. Una volta tornata la pagina di amministrazione dell'ESP32-C3, selezionare **Power** in **Wireless Module** se il collegamento dello strumento deve riconnettersi.

Dopo un aggiornamento dell'app o una sessione Wireless SWD, l'amministrazione web resta raggiungibile fino a due minuti mentre lo strumento si riconnette. Il modulo poi va in sleep se il collegamento è ancora disconnesso. Un aggiornamento web attivo può terminare prima che il modulo vada in sleep.

Le build di Recovery più vecchie devono essere aggiornate prima che il browser possa proseguire un caricamento dell'applicazione sulla stessa rete. Su un'installazione più vecchia con un Recovery raggiungibile, usare una volta la sua pagina di caricamento esistente per installare l'attuale firmware companion, quindi aggiornare Recovery dalla nuova pagina di amministrazione.

Usare l'indirizzo IPv4 per aggiornare un modulo il cui Recovery installato non annuncia ancora `openosc.local`. Dopo l'aggiornamento di entrambe le immagini, il nome host funziona anche durante il passaggio da applicazione a Recovery.

Il watchdog del bootloader ESP-IDF copre l'avvio. Un watchdog di task di otto secondi copre il ciclo principale, il servizio di debug e i caricamenti del firmware. Se un'immagine appena installata si resetta prima di completare il proprio controllo di avvio, il bootloader torna a Recovery.

[Documentazione OTA di Espressif](https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32c3/api-reference/system/ota.html)
