# AI Integrity Guard

[![Versione 0.25.1](badges/it/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Test 457/457](badges/it/total.svg)](#sicurezza-e-trasparenza) [![Test separati 5/5](badges/it/separate.svg)](#sicurezza-e-trasparenza) [![Sicurezza e privacy 8/8](badges/it/checks.svg)](#sicurezza-e-trasparenza) [![macOS Autenticata](badges/it/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Rapporti Firmati](badges/it/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip)

[Verifiche dello sviluppatore e cronologia delle versioni](#sicurezza-e-trasparenza)

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [한국어](README.ko.md) · **Italiano** · [Polski](README.pl.md) · [繁體中文](README.zh-Hant.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[Guida utente](https://suteki.github.io/ai-integrity-guard/0.25.1/it/)** · [Scarica per Mac](https://github.com/Suteki/ai-integrity-guard/releases) · [Note di rilascio · 0.25.1](NOTES.it.md)

**AI Integrity Guard** per macOS tiene traccia delle operazioni degli agenti di programmazione basati sull’IA e consente di annullare le modifiche indesiderate ai file.

Guard può fare una copia locale del tuo progetto prima che l'agente venga avviato. Mentre l'agente lavora, è possibile vedere i file modificati, gli strumenti avviati e i punti di connessione. Verifica le differenze da una o più sessioni e ripristina solamente i file selezionati.

Guard funziona da solo. Associatelo con [Veil](https://github.com/Suteki/veil) per monitorare il lavoro su una copia nascosta del tuo codice.

[GateCheck](https://github.com/Suteki/gatecheck) verifica le impostazioni di sicurezza di macOS, il DNS e i repository Git senza apportare modifiche.

[Primo avvio](#installa-e-verifica-il-livello-di-copertura) · [Casi pratici](#lavorare-con-gli-agenti) · [Prova Moonpost](#mantieni-il-percorso-annulla-il-cambio-del-carburante) · [Veil + Guard](#connettiti-con-veil) · [CLI / MCP](#terminal-e-mcp)

![Da Kiro e cinque lavoratori a due file selezionati e un record di rollback](media/it/moonpost.gif)

*Moonpost, volo MP-07. Schermate reali di Guard con agenti e traffico inventati. Il demo modifica cinque file sul disco e li ripristina due. I valori di CPU, quota e token sono esempi.*

I dati di Moonpost sono fittizi, inclusi gli identificativi di sessioni e schede.

## Installa e verifica il livello di copertura

Per cambiare il linguaggio, apri **Impostazioni** e usa il menu con il globo nell'angolo in alto a destra.

1. Apri il DMG firmato e certificato per Apple silicon su macOS 14 o successivo. Trascina **AI Integrity Guard** nell'Applicazioni e avvialo da lì. Mantieni una copia attiva. Termina le registrazioni prima di sostituire l'app.
2. In **Impostazioni → Protezione**, collega il client. Codex Desktop e CLI, Antigravity, Gemini CLI e Claude Code possono inviare hook. Se richiesto, conferma la fiducia nel client, poi avvia una sessione nuova. Per un altro strumento, usa **Esecuzione Protetta** e scegli il comando.
3. Apri **Health Check** e esegui il **Test di Recupero** sui file temporanei. Verifica la cartella del progetto, il riserva di archiviazione e lo stato di acquisizione prima di affidarsi a un rollback. Un solo hook connesso non dimostra che un snapshot esista.

[Connessioni degli agenti](media/it/protection.png) · [Cronologia delle sessioni](media/it/history.png) · [Attività in tempo reale](media/it/activity.png)

**Impostazioni → Protezione → Protezione automatica degli agenti**

Alla prima installazione la casella è selezionata. Collega ogni client separatamente. Deselezionala per sospendere le istantanee automatiche e i controlli degli indirizzi di questi client. Guard chiede conferma prima di terminare le registrazioni attive. Quando chiudi la finestra, scegli **Mantieni in background** per mantenere attiva la protezione. Se esci da Guard, riaprilo manualmente per riattivare l’avvio automatico.

![Installa e verifica il livello di copertura](media/it/protection.png)

[Protezione automatica degli agenti](media/it/integrations.png) · [Monitoraggio](media/it/monitoring.png)

## Lavorare con gli agenti

**Vedo Codex sulla mappa. Potrò annullare la prossima modifica?** Verifica la [connessione dell’agente](media/it/protection.png) e apri una nuova chat nella cartella del progetto. Attendi che l’istantanea di quella cartella sia pronta. Se manca spazio, rimanda il lavoro. Liberarlo dopo le modifiche non ripristina gli originali.

**Due agenti e io abbiamo modificato lo stesso progetto.** Seleziona entrambe le esecuzioni nella [cronologia delle sessioni](media/it/history.png). Lascia `config.json` deselezionato per conservare le tue modifiche. Verifica che l’anteprima del ripristino includa solo i file generati.

**Una nuova skill chiede di contattare un dominio sconosciuto.** Se Guard chiede il permesso, rifiuta la richiesta. Controlla [l’origine della skill e chi l’ha invocata](media/it/skills.png). Confronta il dominio con il servizio previsto. Un IP condiviso non basta a identificare il chiamante.

**Il consumo di token è salito durante la notte.** Seleziona il giorno nelle [statistiche](media/it/statistics.png) e confronta agenti e modelli. Se l’aumento riguarda i token di input nella cache, verifica il costo effettivo sulla fattura del fornitore.

![Flusso attività](media/it/suspicious.png)

## Sicurezza e trasparenza

**0.25.1 · 2027-01-02** · Tutti i 457 test sono stati superati. I 5 test saltati inizialmente sono stati eseguiti e superati separatamente. La tabella riporta i risultati originali dei rapporti firmati.

Lo sviluppatore firma un riepilogo dei test, delle prove di carico e dei controlli di sicurezza e privacy di questo programma di installazione. I test saltati vengono conteggiati a parte.

Le verifiche dello sviluppatore riguardano solo le build e gli scenari elencati. Non esaminano il contenuto cifrato e non escludono trasferimenti in altri flussi. Non costituiscono una certificazione indipendente.

| Versione | Build | Test · superati | Saltati | Sicurezza e privacy | Rapporti |
|---|---:|---:|---:|---:|---|
| [0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) | 115 | 452 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip) |
| [0.25.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.0.0) | 114 | 451 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.0.0/guard-privacy-0.25.0.zip) |
| [0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1) | 102 | 393 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.24.2.1/guard-privacy-0.24.2.1.zip) |

### Modalità offline

Apri **Impostazioni → Privacy** per vedere cosa viene memorizzato sul tuo Mac, quando l'app si connette e come controllare la versione installata. Attiva il **modalità offline** per sospendere i controlli aggiornamenti, i download, le verifiche di integrità remote e il feedback. Puoi comunque verificare la firma locale. Guard sospende anche il ricaricamento della lista dei pericoli, le query IP e le nuove connessioni tramite il suo tunnel gestito.

Attivarlo separatamente in ogni app. Non isola altri agenti, browser o servizi del sistema. Disattivarlo per ricevere nuovi aggiornamenti.

![Modalità offline](media/it/privacy.png)

### Verifica l'installer

Scarica il DMG e lo `guard-privacy-0.25.1.zip` della stessa versione. Estrai lo ZIP in una cartella vuota e copia il DMG nella stessa cartella. Verifica l’impronta della chiave pubblica tramite un altro canale affidabile. Esegui i comandi in questa cartella dal Terminale. Interrompi la procedura se un controllo fallisce.

```sh
printf '%s  public.pem\n' 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5 | shasum -a 256 -c - &&
openssl dgst -sha256 -verify public.pem -signature SHA256SUMS.sig SHA256SUMS &&
shasum -a 256 -c SHA256SUMS
```

[Accessibilità](media/it/appearance.png)

## Mantieni il percorso, annulla il cambio del carburante

Nel demo di Moonpost, un agente ottimizza un percorso di consegna, ma riduce anche la riserva di carburante e lascia un file di debug. Mantieni il nuovo percorso e annulla i due cambiamenti indesiderati.

[Scarica Moonpost](examples/moonpost-guard.zip) e estrai il file in una nuova cartella. È possibile eseguire questo esercizio senza un account modello. Il file README included spiega il comando copia.

1. Premi **⌘N**, seleziona solo `Moonpost/Before`, scegli **Command personalizzato** e inserisci la seguente riga.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. Seleziona **Prepare Run**. Verifica il percorso e lo snapshot iniziale, poi scegli **Run**. Apri la [sessione](media/it/session.png) e esamina la [differenza di file](media/it/files.png). Ci sono 48 parcel e tre fermate, ma solo il 5% di carburante riservato.
3. Seleziona solo `flight.json` e `debug.trace`. Clicca su **Anteprima Ripristino… → Sicuro**. Aspetta un'operazione di sostituzione e una cancellazione. Annulla se vedi percorsi diversi.
4. Seleziona **Roll Back · 2**. Verifica [il record di rollback](media/it/result.png). Il riser è tornato al 20%. Il tracciato è scomparso. La rotta, il percorso e il test rimangono invariati.

![Previsione sicura con un'aggiunta e una cancellazione](media/it/rollback.png)

Puoi anche esaminare [un batch in esecuzione in Agent Pulse](media/it/batch.png). Per diversi run, selezionali in **Storico Sessione** e visualizza il preview combinato. Il modo sicuro salta conflitti, gap e possibili questioni di proprietà. Verifica le modifiche sovrapposte prima di scegliere una politica diversa. Crea un punto di ripristino prima di iniziare un lavoro che coinvolge più agenti.

[Avvio protetto](media/it/launch.png)

## Segui il lavoro

![Kiro, RTK, un anonimizzatore e cinque rami di lavoro in Agent Pulse](media/it/tree.png)

In **Agent Pulse**, apri un nodo per il suo padre, l'attività osservata, il tempo e i dettagli disponibili relativi al file o alla rete. Nel replay Kiro delega attraverso RTK e un anonimizzatore a Codex, Antigravity, Claude Code e a due lavoratori locali chiamati Qwen3 e Qwen4. L'esercizio scaricabile utilizza un singolo comando locale.

- Confronta [l’uso delle risorse](media/it/resources.png) per processo. La cronologia mostra quali attività si sovrappongono. La vista Destinazioni raggruppa le connessioni. Nascondi le viste inutilizzate nelle impostazioni.
- In [Statistiche](media/it/statistics.png), filtra il calendario per agente e modello. Il colore indica il leader, l'intensità mostra l'attività combinata. Confronta l'input, i token memorizzati, l'output e i quoti segnalati. I risparmi RTK sono stimati in caso di misurazioni disponibili. Un valore mancante significa che Guard non ha un'indicazione.
- Esamina l'attività [marcata](media/it/suspicious.png) e le [competenze](media/it/skills.png). Un download diretto a un interprete merita un'indagine. Verifica la sorgente, i file e il chiamante prima di rimuovere una competenza. Un avvertimento in sé non può stabilire l'intento.

Nell’albero in tempo reale scegli **Tutti i gruppi** o **Per app**. Premi ⌥⌘L, sposta la panoramica sul monitor desiderato e scegli **Osserva a tutto schermo**. Premi Esc per tornare.

Nel confronto del testo usa **Solo modifiche** e **Mostra spazi bianchi** per trovare modifiche invisibili. In **Aspetto → Accessibilità** scegli un profilo di percezione dei colori o attiva forme e motivi.

In **Tutti i gruppi**, attiva **Attivo solo** per vedere i rami attivi e i nodi superiori. Sposta la finestra sul monitor desiderato e apri una scheda a schermo intero. Esc torna alla vista precedente. **Riduci nella barra** mantiene attivo il monitoraggio. Fai clic sul gruppo ridotto o scegli **Ripristina tutto**.

Apri la scheda RTK o bash per vedere il comando sintetizzato e il nome del test, se disponibile. I puntini indicano argomenti nascosti. Verifica PID e protocollo della connessione. Una corrispondenza di indirizzo e porta o una richiesta simultanea al modello è solo un indizio sul motivo del traffico. Disattiva **Mostra i dettagli delle attività in Agent Pulse** prima di condividere lo schermo.

![Riepilogo del comando](media/it/command.png)

![Connessione di rete](media/it/destination.png)

### Verificare una modifica tra due eventi

**Agent Pulse → Mappa → Replay**

Scegli un agente o progetto. Trascina il cursore sulla modifica di un file e cambia vista per controllare l’attività di rete nello stesso momento. Aggiungi un segnalibro all’evento. **Pausa sui rischi** interrompe la riproduzione mentre la registrazione continua.

**Confrontare → Istantanee**

Tieni premuto Maiuscole e trascina per segnare A e B. Confronta gli eventi o usa **Report** per esportare i totali in PDF o TXT. Nella finestra principale, scegli sessioni complete e verifica l’anteprima del ripristino. Le istantanee coprono sessioni intere. I filtri degli eventi non limitano la selezione dei file.

Imposta A e B dai segnalibri. In **Confrontare → File**, fai clic su un evento di file per raggiungerlo anche senza istantanea. Il conteggio dei rischi e il rapporto seguono l’intervallo. Per confrontare i contenuti servono istantanee. I filtri non limitano il ripristino ai file visibili.

![Replay](media/it/review.gif)

[Panoramica](media/it/replay.png) · [Replay · Confrontare](media/it/interval.png) · [Replay · File](media/it/interval-files.png) · [Scorciatoie e preferenze](media/it/views.png)

## Decidi quali richieste possono procedere

![Una richiesta per un sottodominio immaginario corrisponde al dominio padre](media/it/prompt.png)

Sotto **Security → Agent Firewall**, scegli **Smart Protection**. In **Security → Risk list**, scegli **Ask**. Apri la lista [destinazione](media/it/threats.png), aggiungi `orbit.example` e seleziona la politica di prompt per le chiamate supportate. In questo esempio `data.orbit.example` corrisponde alla regola. Blocca o permetti la chiamata una volta, per questa sessione, o tramite una regola salvata. Rimuovi un'eccezione attiva quando non è più necessaria.

- Utilizza **Monitoring** per osservare le partite, **Ask First** per esaminare destinazioni sconosciute o **Lockdown** per limitare le richieste coperte a permessi espliciti. Definisci il range di una regola per l'host, il porto, l'agente e la durata desiderata. Utilizza **File** per importare o esportare una lista. Un URL contribuisce soltanto all'host. Verifica la lista opzionale HaGeZi prima di applicherla o di abilitare il rinnovo automatico.
- Per un comando protetto compatibile, abilita **Gestisci HTTPS**. Il client necessita di un proxy CONNECT autenticato. [Chiudi connessione](media/it/connection.png) termina un flusso gestito. Aggiungi una regola di blocco per impedire una nuova connessione protetta. L'immagine utilizza un flusso simulato.
- Controlla separatamente le [regole per file e cartelle](media/it/access.png). Prima di avviare un agente, verifica la [modalità di protezione attiva](media/it/firewall.png).

**Questa versione non include un filtro di rete di sistema.** Le regole si applicano agli hook supportati dal client e al tunnel gestito. Il resto del traffico può passare. Mantieni attivi gli strumenti di sicurezza aziendali, le VPN e la gestione dei dispositivi.

## Connettiti con Veil

Veil → **Verifica della privacy → Esclusioni progetto → Usa le regole di .gitignore**

Le regole valgono anche nelle sottocartelle e per i file tracciati da Git. Deseleziona l’opzione per controllare anche questi file.

Prepara una copia nascosta in Veil, attiva la protezione di Guard e verifica la sessione in Agent Pulse. [Esamina il handoff](media/it/handoff.png) per i comandi segnalati, gli tentativi di raggiungere la sorgente e le negazioni. L'esempio di Codex separato registra tre comandi, un tentativo di raggiungere la sorgente e una negazione segnalata. Il numero di accessi dipende dai percorsi segnalati dal client. Verifica i nomi ripristinati in Veil e salva la proposta separatamente. Decide cosa committere nel tuo repository.

![Connettiti con Veil](media/it/handoff.png)

## Terminal e MCP

Usa l'eseguibile che possiede il canale in esecuzione. Questi comandi verificano la registrazione, lo storage e il recupero.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

Apri **Impostazioni → Diagnostica → Configura MCP**, scegli il client e verifica la configurazione. Riavvia il client e richiama `guard_status`. Per usare `guard_preflight`, attiva **Compiti protetti con approvazione** e riavvia il client. L’avvio protetto richiede un’istantanea completa e la tua approvazione entro 90 secondi. Dall’anteprima del rapporto puoi esportare in PDF o TXT.

![Diagnostica](media/it/health.png)

![GuardApp --help](media/cli.png)

`--workflow` · `guard_set_goal`

Aggiorna la stessa scheda a ogni passo. Indica il suo ID di 24 caratteri o un tipo univoco nel gruppo. Riutilizza l’ID restituito. Ometti `target` per il server MCP stesso. Il campo facoltativo `subject` ammette al massimo 96 caratteri e 240 byte UTF-8. Escludi prompt, segreti, percorsi e dati personali. L’etichetta sparisce dopo cinque minuti o con `clear` senza oggetto.

![Obiettivo segnalato dall'agente](media/it/goal.png)

[Isolamento](media/it/isolation.png)

## Mantieni un percorso di ripristino

In **Punti di ripristino**, salva lo stato della cartella prima di un’attività lunga. In **Impostazioni → Archiviazione**, verifica il periodo di conservazione e lo spazio disponibile o scegli un disco esterno. Per le istantanee programmate Guard deve essere in esecuzione. Un backup di Time Machine consente un ripristino separato.

Usa **Gestisci dati…** per esportare la storia criptata. Conserva la chiave separatamente e verifica l'archivio prima di eliminarne qualsiasi parte. Importa soltanto archivi che ti fidano. Per un report, scegli le sezioni da condividere piuttosto che esportare l'intera storia.

![Mantieni un percorso di ripristino](media/it/storage.png)

[Storico di Guard](media/it/archive.png) · [Punti di ripristino](media/it/point.png)

## Prima di affidarsi al rollback

- Conferma **Snapshot pronto** per il progetto esatto. Spazio insufficiente, permessi mancanti o una cartella non disponibile possono lasciare solamente un record di attività. Mantieni un backup indipendente.
- Un'immagine di cartella può includere file nascosti e credenziali. Proteggi gli archivi esportati. Leggi i report prima di condividerli. Il pulito della storia può eliminare le versioni necessarie al recupero.
- Le modifiche apportate da un altro processo nello stesso cartella possono apparire nello stesso diff. Il rollback non può recuperare i dati caricati, annullare chiamate API remote o ripristinare l'intero Mac.
- Una connessione può trasmettere molti richieste. Il traffico criptato, i processi figli e gli strumenti esterni potrebbero essere visibili solo parzialmente. Usare un sistema ospite isolato per attività che non devono raggiungere l'originale.

![Prima di affidarsi al rollback](media/it/space.png)
