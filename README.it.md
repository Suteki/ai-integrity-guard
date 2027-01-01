# AI Integrity Guard

[![Versione 0.23.1.1](badges/it/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) [![Test Swift 315 superati](badges/it/swift.svg)](#sicurezza-e-trasparenza) [![Saltati 5](badges/it/skips.svg)](#sicurezza-e-trasparenza) [![Sicurezza e privacy 8/8](badges/it/checks.svg)](#sicurezza-e-trasparenza) [![macOS Autenticata](badges/it/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) [![Rapporti Firmati](badges/it/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/guard-privacy-0.23.1.1.zip)

[Verifiche dello sviluppatore e cronologia delle versioni](#sicurezza-e-trasparenza)

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [한국어](README.ko.md) · **Italiano** · [Polski](README.pl.md) · [繁體中文](README.zh-Hant.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[Guida utente](https://suteki.github.io/ai-integrity-guard/0.23.1.1/it/)** · [Scarica per Mac](https://github.com/Suteki/ai-integrity-guard/releases) · [Note di rilascio · 0.23.1.1](NOTES.it.md)

**AI Integrity Guard** per macOS tiene traccia delle operazioni degli agenti di programmazione basati sull’IA e consente di annullare le modifiche indesiderate ai file.

Guard può fare una copia locale del tuo progetto prima che l'agente venga avviato. Mentre l'agente lavora, è possibile vedere i file modificati, gli strumenti avviati e i punti di connessione. Verifica le differenze da una o più sessioni e ripristina solamente i file selezionati.

Guard funziona da solo. Associatelo con [Veil](https://github.com/Suteki/veil-releases) per monitorare il lavoro su una copia nascosta del tuo codice.

![Da Kiro e cinque lavoratori a due file selezionati e un record di rollback](media/it/moonpost.gif)

*Moonpost, volo MP-07. Schermate reali di Guard con agenti e traffico inventati. Il demo modifica cinque file sul disco e li ripristina due. I valori di CPU, quota e token sono esempi.*

## Installa e verifica il livello di copertura

Per cambiare il linguaggio, apri **Impostazioni** e usa il menu con il globo nell'angolo in alto a destra.

1. Apri il DMG firmato e certificato per Apple silicon su macOS 14 o successivo. Trascina **AI Integrity Guard** nell'Applicazioni e avvialo da lì. Mantieni una copia attiva. Termina le registrazioni prima di sostituire l'app.
2. In **Impostazioni → Protezione**, collega il client. Codex Desktop e CLI, Antigravity, Gemini CLI e Claude Code possono inviare hook. Se richiesto, conferma la fiducia nel client, poi avvia una sessione nuova. Per un altro strumento, usa **Esecuzione Protetta** e scegli il comando.
3. Apri **Health Check** e esegui il **Test di Recupero** sui file temporanei. Verifica la cartella del progetto, il riserva di archiviazione e lo stato di acquisizione prima di affidarsi a un rollback. Un solo hook connesso non dimostra che un snapshot esista.

[Connessioni degli agenti](media/it/protection.png) · [Cronologia delle sessioni](media/it/history.png) · [Attività in tempo reale](media/it/activity.png)

## Modalità offline

Apri **Impostazioni → Privacy** per vedere cosa viene memorizzato sul tuo Mac, quando l'app si connette e come controllare la versione installata. Attiva il **modalità offline** per sospendere i controlli aggiornamenti, i download, le verifiche di integrità remote e il feedback. Puoi comunque verificare la firma locale. Guard sospende anche il ricaricamento della lista dei pericoli, le query IP e le nuove connessioni tramite il suo tunnel gestito.

Attivarlo separatamente in ogni app. Non isola altri agenti, browser o servizi del sistema. Disattivarlo per ricevere nuovi aggiornamenti.

## Sicurezza e trasparenza

Lo sviluppatore esegue i test Swift e indica separatamente quelli saltati. Le otto verifiche riguardano il codice Swift, i segreti nei file e nella cronologia Git, le vulnerabilità note delle dipendenze, le modifiche alle chiamate sensibili, il manifesto della privacy, il comportamento di CLI e MCP in un ambiente isolato, la firma e l’autenticazione Apple.

Le verifiche dello sviluppatore riguardano solo le build e gli scenari elencati. Non esaminano il contenuto cifrato e non escludono trasferimenti in altri flussi. Non costituiscono una certificazione indipendente.

| Versione | Build | Test Swift · superati | Saltati | Sicurezza e privacy | Rapporti |
|---|---:|---:|---:|---:|---|
| [0.23.1.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) | 83 | 315 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/guard-privacy-0.23.1.1.zip) · [PDF](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/Audit-Summary-0.23.1.1.pdf) |
| [0.23.0.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.0.1) | 79 | 309 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.0.1/guard-privacy-0.23.0.1.zip) · [PDF](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.0.1/Audit-Summary-0.23.0.1.pdf) |
| [0.22.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.22.1.0) | 77 | · | · | · | Nessun rapporto pubblicato |

Il PDF riassume entrambe le app. Lo ZIP contiene i rapporti firmati per questa app.

Per la versione 0.23.0.1 i totali Swift provengono dai registri dei test finali. Il PDF riassume entrambe le app. Lo ZIP contiene i rapporti firmati delle otto verifiche.

### Verifica l'installer

Scarica il DMG e `guard-privacy-0.23.1.1.zip` dalla stessa release. Estrai il ZIP accanto al DMG. La cartella contiene report firmati in formato PDF e JSON, un inventario del software e un verificatore autonomo. Conferma il fingerprint della chiave pubblica attraverso un canale affidabile separato. In Terminal, apri la cartella che contiene `verify.py` e esegui questo comando con Python 3.10 o successivo.

```sh
python3 -B verify.py ../AI-Integrity-Guard-0.23.1.1-arm64-DeveloperID.dmg . --trusted-key-sha256 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5
```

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

## Segui il lavoro

![Kiro, RTK, un anonimizzatore e cinque rami di lavoro in Agent Pulse](media/it/tree.png)

In **Agent Pulse**, apri un nodo per il suo padre, l'attività osservata, il tempo e i dettagli disponibili relativi al file o alla rete. Nel replay Kiro delega attraverso RTK e un anonimizzatore a Codex, Antigravity, Claude Code e a due lavoratori locali chiamati Qwen3 e Qwen4. L'esercizio scaricabile utilizza un singolo comando locale.

- Confronta [l’uso delle risorse](media/it/resources.png) per processo. La cronologia mostra quali attività si sovrappongono. La vista Destinazioni raggruppa le connessioni. Nascondi le viste inutilizzate nelle impostazioni.
- In [Statistiche](media/it/statistics.png), filtra il calendario per agente e modello. Il colore indica il leader, l'intensità mostra l'attività combinata. Confronta l'input, i token memorizzati, l'output e i quoti segnalati. I risparmi RTK sono stimati in caso di misurazioni disponibili. Un valore mancante significa che Guard non ha un'indicazione.
- Esamina l'attività [marcata](media/it/suspicious.png) e le [competenze](media/it/skills.png). Un download diretto a un interprete merita un'indagine. Verifica la sorgente, i file e il chiamante prima di rimuovere una competenza. Un avvertimento in sé non può stabilire l'intento.

## Decidi quali richieste possono procedere

![Una richiesta per un sottodominio immaginario corrisponde al dominio padre](media/it/prompt.png)

Sotto **Security → Agent Firewall**, scegli **Smart Protection**. In **Security → Risk list**, scegli **Ask**. Apri la lista [destinazione](media/it/threats.png), aggiungi `orbit.example` e seleziona la politica di prompt per le chiamate supportate. In questo esempio `data.orbit.example` corrisponde alla regola. Blocca o permetti la chiamata una volta, per questa sessione, o tramite una regola salvata. Rimuovi un'eccezione attiva quando non è più necessaria.

- Utilizza **Monitoring** per osservare le partite, **Ask First** per esaminare destinazioni sconosciute o **Lockdown** per limitare le richieste coperte a permessi espliciti. Definisci il range di una regola per l'host, il porto, l'agente e la durata desiderata. Utilizza **File** per importare o esportare una lista. Un URL contribuisce soltanto all'host. Verifica la lista opzionale HaGeZi prima di applicherla o di abilitare il rinnovo automatico.
- Per un comando protetto compatibile, abilita **Gestisci HTTPS**. Il client necessita di un proxy CONNECT autenticato. [Chiudi connessione](media/it/connection.png) termina un flusso gestito. Aggiungi una regola di blocco per impedire una nuova connessione protetta. L'immagine utilizza un flusso simulato.
- Controlla separatamente le [regole per file e cartelle](media/it/access.png). Prima di avviare un agente, verifica la [modalità di protezione attiva](media/it/firewall.png).

**Questa versione non include un filtro di rete di sistema.** Le regole si applicano agli hook supportati dal client e al tunnel gestito. Il resto del traffico può passare. Mantieni attivi gli strumenti di sicurezza aziendali, le VPN e la gestione dei dispositivi.

## Connettiti con Veil

Prepara una copia nascosta in Veil, attiva la protezione di Guard e verifica la sessione in Agent Pulse. [Esamina il handoff](media/it/handoff.png) per i comandi segnalati, gli tentativi di raggiungere la sorgente e le negazioni. L'esempio di Codex separato registra tre comandi, un tentativo di raggiungere la sorgente e una negazione segnalata. Il numero di accessi dipende dai percorsi segnalati dal client. Verifica i nomi ripristinati in Veil e salva la proposta separatamente. Decide cosa committere nel tuo repository.

## Terminal e MCP

Usa l'eseguibile che possiede il canale in esecuzione. Questi comandi verificano la registrazione, lo storage e il recupero.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

In **Impostazioni → Controllo sulla salute → Configura MCP**, scegli un client MCP e verifica la configurazione prima di connetterlo. Riavvia il client e richiedi `guard_preflight`. Abilita l'accesso al workflow solamente quando necessario. Un avvio protetto richiede l'approvazione locale e una base completa. Guard ti dà 90 secondi per decidere. Esporta un rapporto in PDF o TXT dal preview del rapporto.

## Mantieni un percorso di ripristino

In **Punti di ripristino**, salva lo stato della cartella prima di un’attività lunga. In **Impostazioni → Archiviazione**, verifica il periodo di conservazione e lo spazio disponibile o scegli un disco esterno. Per le istantanee programmate Guard deve essere in esecuzione. Un backup di Time Machine consente un ripristino separato.

Usa **Gestisci dati…** per esportare la storia criptata. Conserva la chiave separatamente e verifica l'archivio prima di eliminarne qualsiasi parte. Importa soltanto archivi che ti fidano. Per un report, scegli le sezioni da condividere piuttosto che esportare l'intera storia.

## Prima di affidarsi al rollback

- Conferma **Snapshot pronto** per il progetto esatto. Spazio insufficiente, permessi mancanti o una cartella non disponibile possono lasciare solamente un record di attività. Mantieni un backup indipendente.
- Un'immagine di cartella può includere file nascosti e credenziali. Proteggi gli archivi esportati. Leggi i report prima di condividerli. Il pulito della storia può eliminare le versioni necessarie al recupero.
- Le modifiche apportate da un altro processo nello stesso cartella possono apparire nello stesso diff. Il rollback non può recuperare i dati caricati, annullare chiamate API remote o ripristinare l'intero Mac.
- Una connessione può trasmettere molti richieste. Il traffico criptato, i processi figli e gli strumenti esterni potrebbero essere visibili solo parzialmente. Usare un sistema ospite isolato per attività che non devono raggiungere l'originale.
