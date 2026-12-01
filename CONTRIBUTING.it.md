# Contribuire a OpenOSC

Grazie per l'interesse verso OpenOSC. Segnalazioni di bug, risultati di test sull'hardware, correzioni
alla documentazione e codice sono tutti benvenuti.

Questo progetto segue il [Codice di condotta](CODE_OF_CONDUCT.it.md). Partecipando, lo accetti.

## A chi rivolgersi

| Vuoi | Usa |
| --- | --- |
| Fare una domanda o ricevere aiuto con l'installazione | [Discussions](https://github.com/bve/OpenOSC/discussions) |
| Segnalare un bug | [New issue → Bug report](https://github.com/bve/OpenOSC/issues/new/choose) |
| Proporre una funzionalità | [New issue → Feature request](https://github.com/bve/OpenOSC/issues/new/choose) |
| Segnalare un problema di sicurezza | In privato, come descritto nella [Politica di sicurezza](SECURITY.it.md) |

Prima di aprire una issue, cerca tra le issue e le discussioni esistenti.

## Segnalare bug

Una buona segnalazione permette a un'altra persona di riprodurre lo stesso problema. Includi:

- il modello del dispositivo (ZT703S o ZT706S);
- la versione del firmware da **Settings → About**, oppure la release che hai installato;
- il profilo di prestazioni (200/100, 280/140 o 360/90);
- cosa hai fatto, cosa ti aspettavi e cosa è successo invece;
- uno screenshot se il problema è visibile sullo schermo (gli screenshot PNG vengono salvati sul
  dispositivo in `/openosc/SCREENSHOTS/`);
- per i problemi USB: il sistema operativo, il software per PC e se viene usato un hub USB.

Non allegare il backup del blocco di fabbrica (`FACTORY_BOOT_08000000.bin`). Contiene la calibrazione
del tuo esemplare e non serve per le segnalazioni di bug.

## Test su ZT706S

La build per ZT706S gira sui dispositivi degli utenti, ma il manutentore non ne possiede uno e molte
funzionalità non sono state provate su quel modello. Se possiedi uno ZT706S, i resoconti dei test sono
particolarmente preziosi. Puoi prima eseguire il backup del blocco di fabbrica (facoltativo, vedi il
[README](README.it.md#facoltativo-backup-del-blocco-di-fabbrica)) e aprire una issue con i tuoi risultati,
anche se tutto funziona.

## Compilazione

Installa [PlatformIO](https://platformio.org/), poi esegui:

```sh
pio run
```

Questo compila Recovery e il firmware per entrambi i dispositivi. Per i file di output vedi
[Compilazione](README.it.md#compilazione). Per compilare un solo dispositivo, esegui
`pio run -e recovery -e firmware` (ZT703S).

Le definizioni delle schede si trovano in `config/boards/*.json`. Dopo aver modificato una di esse,
rigenera i file derivati:

```sh
python3 scripts/generate_board_config.py
```

La build si interrompe con un errore se i file generati non sono aggiornati.

## Eseguire i test

I test unitari su host per il codice indipendente dall'hardware (decodificatori di protocollo, pacchetti
e portate del DMM) si trovano in `test/`, una cartella per ogni suite. Usano
[Unity](https://github.com/ThrowTheSwitch/Unity) e girano sul tuo computer, senza dispositivo:

```sh
pio test -e native
```

Serve un compilatore C++ per host (GCC o Clang). `pio run` non compila i test. Per aggiungere una
suite, crea `test/test_<name>/` e aggiungi i sorgenti necessari a `build_src_filter` in `[env:native]`
dentro `platformio.ini`.

## Pull request

1. Per qualsiasi cosa più grande di una piccola correzione, apri prima una issue così da concordare
   l'approccio.
2. Mantieni ogni pull request focalizzata su una sola modifica.
3. Assicurati che `pio run` compili tutti e quattro gli ambienti senza nuovi avvisi.
4. Prova su hardware quando la modifica riguarda il comportamento del dispositivo e indica quale
   modello hai usato. Se non hai potuto provare, dillo.
5. Segui lo stile del codice circostante: C++17, niente eccezioni, niente RTTI e nessuna allocazione
   dinamica al di fuori di LVGL.
6. Non modificare il codice in `vendor/`, salvo per aggiornare un componente di terze parti nel suo
   insieme.
7. Non aggiungere codice che scrive nel blocco di fabbrica (`0x08000000`–`0x0801FFFF`).

## Licenza

OpenOSC è distribuito con la [GNU General Public License v3.0](LICENSE). Inviando un contributo,
accetti che venga distribuito con la stessa licenza.
