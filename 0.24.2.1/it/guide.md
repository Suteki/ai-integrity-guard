# AI Integrity Guard · 0.24.2.1

[Guida utente](https://suteki.github.io/ai-integrity-guard/0.24.2.1/it/) · [Scarica per Mac](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)


### Primi passi

- [Panoramica](#overview)
- [Installa e verifica il livello di copertura](#install)
- [Lavorare con gli agenti](#cases)
- [Prima di affidarsi al rollback](#limits)

### Progetto di esempio

- [Mantieni il percorso, annulla il cambio del carburante](#moonpost)

### Guide pratiche

- [Protezione automatica degli agenti](#g-connect)
- [Avvio protetto](#g-run)
- [Flusso attività](#g-activity)
- [Segui il lavoro](#pulse)
- [Replay](#replay)
- [Cronologia sessioni](#g-history)
- [Punti di ripristino](#g-points)
- [Storico di Guard](#g-storage)
- [Firewall degli agenti](#g-rules)
- [Decidi quali richieste possono procedere](#firewall)
- [Competenze](#g-skills)
- [Statistiche](#g-reports)
- [Isolamento](#g-isolation)
- [Diagnostica](#g-recovery)
- [Connettiti con Veil](#connected)
- [Mantieni un percorso di ripristino](#recovery)

### Riferimenti

- [Scorciatoie e preferenze](#shortcuts)
- [Accessibilità](#accessibility)
- [Terminal e MCP](#terminal)
- [Guida alla CLI](#cli-reference)
- [Strumenti MCP](#mcp-tools)
- [Modalità offline](#offline)
- [Controlla un compito in esecuzione](#cancel)
- [Note di rilascio](#release)

<a id="overview"></a>

## Panoramica

**AI Integrity Guard** per macOS tiene traccia delle operazioni degli agenti di programmazione basati sull’IA e consente di annullare le modifiche indesiderate ai file.

Guard può fare una copia locale del tuo progetto prima che l'agente venga avviato. Mentre l'agente lavora, è possibile vedere i file modificati, gli strumenti avviati e i punti di connessione. Verifica le differenze da una o più sessioni e ripristina solamente i file selezionati.

Guard funziona da solo. Associatelo con [Veil](https://suteki.github.io/veil/0.24.2.1/it/) per monitorare il lavoro su una copia nascosta del tuo codice.

[GateCheck](https://github.com/Suteki/gatecheck) verifica le impostazioni di sicurezza di macOS, il DNS e i repository Git senza apportare modifiche.

![Da Kiro e cinque lavoratori a due file selezionati e un record di rollback](../media/it/moonpost.gif)

*Moonpost, volo MP-07. Schermate reali di Guard con agenti e traffico inventati. Il demo modifica cinque file sul disco e li ripristina due. I valori di CPU, quota e token sono esempi.*

<a id="install"></a>

## Installa e verifica il livello di copertura

[Scarica per Mac · 0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

Un nuovo avvio riporta alla finestra attiva dello stesso account macOS. CLI e MCP possono funzionare in parallelo.

Per cambiare il linguaggio, apri **Impostazioni** e usa il menu con il globo nell'angolo in alto a destra.

![Impostazioni](../media/it/appearance.png)

1. Apri il DMG firmato e certificato per Apple silicon su macOS 14 o successivo. Trascina **AI Integrity Guard** nell'Applicazioni e avvialo da lì. Mantieni una copia attiva. Termina le registrazioni prima di sostituire l'app.

   ![1 · AI Integrity Guard](../media/it/welcome.png)

2. In **Impostazioni → Protezione**, collega il client. Codex Desktop e CLI, Antigravity, Gemini CLI e Claude Code possono inviare hook. Se richiesto, conferma la fiducia nel client, poi avvia una sessione nuova. Per un altro strumento, usa **Esecuzione Protetta** e scegli il comando.

   ![2 · Protezione automatica degli agenti](../media/it/protection.png)

3. Apri **Health Check** e esegui il **Test di Recupero** sui file temporanei. Verifica la cartella del progetto, il riserva di archiviazione e lo stato di acquisizione prima di affidarsi a un rollback. Un solo hook connesso non dimostra che un snapshot esista.

   ![3 · Diagnostica](../media/it/health.png)

[Connessioni degli agenti](../media/it/protection.png) · [Cronologia delle sessioni](../media/it/history.png) · [Attività in tempo reale](../media/it/activity.png)

<a id="cases"></a>

## Lavorare con gli agenti

**Vedo Codex sulla mappa. Potrò annullare la prossima modifica?** Verifica la [connessione dell’agente](../media/it/protection.png) e apri una nuova chat nella cartella del progetto. Attendi che l’istantanea di quella cartella sia pronta. Se manca spazio, rimanda il lavoro. Liberarlo dopo le modifiche non ripristina gli originali.

![Protezione automatica degli agenti](../media/it/protection.png)

**Due agenti e io abbiamo modificato lo stesso progetto.** Seleziona entrambe le esecuzioni nella [cronologia delle sessioni](../media/it/history.png). Lascia `config.json` deselezionato per conservare le tue modifiche. Verifica che l’anteprima del ripristino includa solo i file generati.

![Cronologia sessioni](../media/it/history.png)

**Una nuova skill chiede di contattare un dominio sconosciuto.** Se Guard chiede il permesso, rifiuta la richiesta. Controlla [l’origine della skill e chi l’ha invocata](../media/it/skills.png). Confronta il dominio con il servizio previsto. Un IP condiviso non basta a identificare il chiamante.

![Competenze](../media/it/skills.png)

**Il consumo di token è salito durante la notte.** Seleziona il giorno nelle [statistiche](../media/it/statistics.png) e confronta agenti e modelli. Se l’aumento riguarda i token di input nella cache, verifica il costo effettivo sulla fattura del fornitore.

![Statistiche](../media/it/statistics.png)

<a id="limits"></a>

## Prima di affidarsi al rollback

- Conferma **Snapshot pronto** per il progetto esatto. Spazio insufficiente, permessi mancanti o una cartella non disponibile possono lasciare solamente un record di attività. Mantieni un backup indipendente.
- Un'immagine di cartella può includere file nascosti e credenziali. Proteggi gli archivi esportati. Leggi i report prima di condividerli. Il pulito della storia può eliminare le versioni necessarie al recupero.
- Le modifiche apportate da un altro processo nello stesso cartella possono apparire nello stesso diff. Il rollback non può recuperare i dati caricati, annullare chiamate API remote o ripristinare l'intero Mac.
- Una connessione può trasmettere molti richieste. Il traffico criptato, i processi figli e gli strumenti esterni potrebbero essere visibili solo parzialmente. Usare un sistema ospite isolato per attività che non devono raggiungere l'originale.

![Log solo · Nessun momento](../media/it/space.png)

<a id="moonpost"></a>

## Mantieni il percorso, annulla il cambio del carburante

Nel demo di Moonpost, un agente ottimizza un percorso di consegna, ma riduce anche la riserva di carburante e lascia un file di debug. Mantieni il nuovo percorso e annulla i due cambiamenti indesiderati.

[Scarica Moonpost](../examples/moonpost-guard.zip) e estrai il file in una nuova cartella. È possibile eseguire questo esercizio senza un account modello. Il file README included spiega il comando copia.

1. Premi **⌘N**, seleziona solo `Moonpost/Before`, scegli **Command personalizzato** e inserisci la seguente riga.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

![1 · Avvio protetto](../media/it/launch.png)

2. Seleziona **Prepare Run**. Verifica il percorso e lo snapshot iniziale, poi scegli **Run**. Apri la [sessione](../media/it/session.png) e esamina la [differenza di file](../media/it/files.png). Ci sono 48 parcel e tre fermate, ma solo il 5% di carburante riservato.

   ![2 · Cronologia sessioni · Moonpost](../media/it/session.png) ![2 · File → Prima / Dopo / Differenza](../media/it/files.png)

3. Seleziona solo `flight.json` e `debug.trace`. Clicca su **Anteprima Ripristino… → Sicuro**. Aspetta un'operazione di sostituzione e una cancellazione. Annulla se vedi percorsi diversi.

   ![3 · Previsione sicura con un'aggiunta e una cancellazione](../media/it/rollback.png)

4. Seleziona **Roll Back · 2**. Verifica [il record di rollback](../media/it/result.png). Il riser è tornato al 20%. Il tracciato è scomparso. La rotta, il percorso e il test rimangono invariati.

   ![4 · Cronologia sessioni · Moonpost](../media/it/result.png)

Puoi anche esaminare [un batch in esecuzione in Agent Pulse](../media/it/batch.png). Per diversi run, selezionali in **Storico Sessione** e visualizza il preview combinato. Il modo sicuro salta conflitti, gap e possibili questioni di proprietà. Verifica le modifiche sovrapposte prima di scegliere una politica diversa. Crea un punto di ripristino prima di iniziare un lavoro che coinvolge più agenti.

![Seleziona sessioni → Visualizza modifiche → Anteprima annullamento](../media/it/batch.png)

<a id="g-connect"></a>

## Protezione automatica degli agenti

**Impostazioni → Protezione → Protezione automatica degli agenti** · Attivo per impostazione predefinita per gli agenti collegati. Deseleziona la casella per sospendere la registrazione automatica e il controllo degli indirizzi. La scelta rimane alla riconnessione.

![Impostazioni → Protezione → Protezione automatica degli agenti](../media/it/paused.png)

Prova il collegamento in un progetto temporaneo. Chiedi all’agente di creare solo `check.txt` e apri la voce corrispondente in Guard.

1. **Impostazioni → Protezione → Protezione automatica degli agenti → Connetti** (⌘,). Collega i client che usi e avvia una nuova sessione.

2. **Verifica canale**. Il test conferma solo la comunicazione. Non crea istantanee.

   ![1–2 · Protezione automatica degli agenti](../media/it/protection.png)

3. Prima di affidargli il progetto reale, cerca lo stato **Istantanea pronta**.

   ![3 · Istantanea pronta](../media/it/session.png)

### Cliente

- **Codex Desktop / CLI** · Approva i comandi di Guard in Hooks. La registrazione va dalla richiesta alla conferma di completamento.
- **Antigravity** · Diverse chiamate al modello possono rientrare in un’unica registrazione. Attendi la fine della richiesta principale.
- **Gemini CLI** · Verifica l’inizio e la fine del turno dell’agente o la chiusura della sessione.
- **Claude Code** · Cerca la richiesta e il relativo evento di arresto, errore o fine sessione.

**Log solo · Nessun momento**. Verifica lo spazio libero riservato o prova una cartella più piccola. Il solo registro non consente il ripristino.

![Log solo · Nessun momento](../media/it/space.png)

**Disconnetti**. Prima di scollegare il client attendi la fine dell’attività.

<a id="g-run"></a>

## Avvio protetto

Scegli una cartella vuota esterna al repository. Esegui `touch check.txt` una sola volta. Dovrebbe comparire un unico nuovo file.

1. **⌘N → Seleziona cartella → Comando personalizzato**. Scegli un comando non interattivo senza password né chiavi.

   ![1 · Avvio protetto](../media/it/launch.png)

2. **Proteggi un'altra cartella**. Controlla i file nascosti e le cartelle aggiuntive.

   ![2 · Proteggi un'altra cartella](../media/it/folders.png)

3. **Preparare l'esecuzione → Esegui** → File → Differenza

   ![3 · File → Prima / Dopo / Differenza](../media/it/files.png)

**Impostazioni → Integrazioni → Aggiungi agente personalizzato**. Scegli l’eseguibile dell’agente. Un interprete condiviso come Node.js può includere anche processi estranei.

**Cursor / GitHub Copilot** · **Integrazioni → Copiare Impostazioni Evento**. Controlla il frammento e integra le voci pertinenti nelle impostazioni del client. La copia da sola non cambia nulla. I soli eventi non forniscono un’istantanea.

![Impostazioni → Integrazioni → Aggiungi agente personalizzato](../media/it/integrations.png)

**Impostazioni → Monitoraggio → Rileva agenti in esecuzione in background**. Gli eventi di cartella non possono identificare chi ha modificato un file. Crea un punto di ripristino prima di apportare cambiamenti.

![Impostazioni → Monitoraggio → Rileva agenti in esecuzione in background](../media/it/monitoring.png)

<a id="g-activity"></a>

## Flusso attività

Se un processo legge un file mentre un altro invia dati, verifica chi li ha avviati prima di collegare i due eventi.

1. **⇧⌘L → Agent Pulse → Albero**. Cerca il PID e apri il nodo figlio. Controlla il processo padre e il tempo trascorso.

   ![1 · Agent Pulse](../media/it/tree.png)

2. **Risorse**. I totali degli agenti includono i processi figli. I grafici sono rispetto al valore massimo in ogni colonna.

   ![2 · Risorse](../media/it/resources.png)

3. **Destinazioni**. Le frecce indicano la direzione del traffico. Un indirizzo condiviso non stabilisce una comunicazione tra gli agenti.

   ![3 · Destinazioni](../media/it/destinations.png)

4. **⇧⌘A → Flusso attività → 15 min → Pausa**. Si ferma solo la visualizzazione. La registrazione continua.

5. **Mostra solo voci segnalate** · Percorso, agente o indirizzo

   ![4–5 · Flusso attività](../media/it/activity.png)

**Rete → Diagnostica per questa esecuzione** · Ricevuto / Invio / Connessioni / Richieste di integrazione

![Rete → Diagnostica per questa esecuzione](../media/it/session.png)

<a id="pulse"></a>

## Segui il lavoro

![Agent Pulse](../media/it/tree.png)

In **Agent Pulse**, apri un nodo per il suo padre, l'attività osservata, il tempo e i dettagli disponibili relativi al file o alla rete. Nel replay Kiro delega attraverso RTK e un anonimizzatore a Codex, Antigravity, Claude Code e a due lavoratori locali chiamati Qwen3 e Qwen4. L'esercizio scaricabile utilizza un singolo comando locale.

![Agent Pulse · PID](../media/it/processes.png) ![Agent Pulse · Segui il lavoro](../media/it/board.png)


- Confronta [l’uso delle risorse](../media/it/resources.png) per processo. La cronologia mostra quali attività si sovrappongono. La vista Destinazioni raggruppa le connessioni. Nascondi le viste inutilizzate nelle impostazioni.

![Risorse](../media/it/resources.png) ![Agent Pulse · Flusso attività](../media/it/timeline.png) ![Destinazioni](../media/it/destinations.png) ![Scorciatoie e preferenze](../media/it/views.png)

- In [Statistiche](../media/it/statistics.png), filtra il calendario per agente e modello. Il colore indica il leader, l'intensità mostra l'attività combinata. Confronta l'input, i token memorizzati, l'output e i quoti segnalati. I risparmi RTK sono stimati in caso di misurazioni disponibili. Un valore mancante significa che Guard non ha un'indicazione.

![Statistiche](../media/it/statistics.png)

- Esamina l'attività [marcata](../media/it/suspicious.png) e le [competenze](../media/it/skills.png). Un download diretto a un interprete merita un'indagine. Verifica la sorgente, i file e il chiamante prima di rimuovere una competenza. Un avvertimento in sé non può stabilire l'intento.

![Sicurezza → Attività](../media/it/suspicious.png) ![Competenze](../media/it/skills.png)

<a id="replay"></a>

## Replay

**Tutti i gruppi → Per app** · Confronta tutti i gruppi o raggruppa i processi per app. Due PID possono appartenere alla stessa chat.

![Agent Pulse · Segui il lavoro](../media/it/board.png)

**⌥⌘L** · **Osserva a tutto schermo** · Sposta prima la finestra sullo schermo desiderato. Premi Esc per tornare.

### Agent Pulse → Mappa → Replay

Scegli agente, progetto e canali. Fai clic sulla sequenza temporale o usa ← e → quando è attiva. La barra spaziatrice avvia o sospende la riproduzione. La posizione resta invariata cambiando vista.

![Replay](../media/it/replay.png)

**Pausa sui rischi** · Sospende la riproduzione in corrispondenza degli eventi segnalati. La registrazione continua.

**Aggiungi segnalibro → Segnalibri** · Salva l’evento corrente e ritrovalo nel menu accanto. Cancellare la cronologia elimina i segnalibri.

![Replay](../media/it/clock.png)

### Intervallo selezionato

**Confrontare → Eventi** · Imposta A e B o trascina tenendo premuto Maiuscole. I filtri degli eventi limitano l’elenco. Confronta la prima e l’ultima istantanea disponibili nell’intervallo. La differenza non prova chi ha modificato il file né quando.

**Confrontare → Istantanee → Anteprima annullamento** · Nella finestra principale scegli sessioni complete con entrambe le istantanee. I filtri degli eventi non limitano i file. Controlla i percorsi e deseleziona le modifiche da conservare prima di confermare. Guard ignora i conflitti.

![Confrontare → Eventi](../media/it/interval.png)

**Report** · Esporta l’intervallo selezionato o visibile in PDF o TXT.

![Statistiche · PDF](../media/it/summary.png)

<a id="g-history"></a>

## Cronologia sessioni

Se due agenti hanno modificato `route.json`, sospendili entrambi e salva a parte le tue modifiche.

1. **⌘2 → ⌘F** · Progetto, file, agente o PID. Le sessioni senza snapshot sono registrate nel log. Non possono verificare che i file siano rimasti invariati.

   ![1 · Cronologia sessioni](../media/it/history.png)

2. **Cambia mappa** → `route.json`

   ![2 · Cambia mappa](../media/it/session.png)

3. **File → Prima / Dopo / Differenza**. Verifica se la versione più recente contiene modifiche da conservare.

   ![3 · File → Prima / Dopo / Differenza](../media/it/files.png)

4. **Seleziona sessioni → Visualizza modifiche → Anteprima annullamento** (⇧⌘R). Seleziona entrambe le esecuzioni. Azzera i filtri e controlla tutti i percorsi selezionati, comprese le eliminazioni, prima di confermare.

   ![4 · Seleziona sessioni → Visualizza modifiche → Anteprima annullamento](../media/it/batch.png)

### Anteprima annullamento

- **Sicuro**. Salta conflitti, lacune e modifiche di autore incerto.
- **Unisci modifiche**. Mantiene le modifiche di testo compatibili. Salta i file con conflitti irrisolti.
- **Ripristino completo**. Riporta i percorsi di ogni progetto all’inizio della prima sessione selezionata. Potresti sovrascrivere modifiche successive.

![Cronologia sessioni](../media/it/rollback.png)

**Ripeti modifiche**. Per annullare il ripristino, apri la nuova voce, esamina il piano inverso e confermalo. Con più progetti, verifica ogni voce separatamente.

![Cronologia sessioni · Moonpost](../media/it/result.png)

<a id="g-points"></a>

## Punti di ripristino

Salva lo stato iniziale prima della migrazione. Includi la data nel nome.

1. **⇧⌘S → Nome punto di ripristino → Salvare punto di ripristino**. Attendi il completamento delle scritture. Controlla la cartella e gli elementi saltati.

   ![1 · Punti di ripristino](../media/it/point.png)

2. **Punti di ripristino → Confronta con Mac**. Dopo la migrazione, confronta le differenze e seleziona solo i percorsi da ripristinare.

   ![2 · File → Prima / Dopo / Differenza](../media/it/files.png)

3. **Impostazioni → Archiviazione → Programma durante l'esecuzione di Guard → Seleziona la cartella per il programma**. Scegli un intervallo e lascia Guard in esecuzione.

   ![3 · Impostazioni → Archiviazione → Gestisci dati](../media/it/storage.png)

4. **Seleziona una memoria esterna**. Usa un disco compatibile con capacità almeno pari a quella del disco interno. Tienilo collegato per leggere le versioni.

   ![4 · Seleziona una memoria esterna](../media/it/drives.png)

**Avvia backup Time Machine**. Configura prima un disco Time Machine nelle Impostazioni del sistema. I punti di ripristino di Guard funzionano in modo indipendente.

<a id="g-storage"></a>

## Storico di Guard

Prima di cambiare Mac, termina le registrazioni e collega i dischi che contengono versioni salvate.

1. **Impostazioni → Archiviazione → Gestisci dati** · Storico di Guard

   ![1 · Impostazioni → Archiviazione → Gestisci dati](../media/it/storage.png) ![1 · Storico di Guard](../media/it/archive.png)

2. **Esporta → Ho salvato la chiave → Seleziona la cartella e esporta**. Salva l’archivio fuori dal progetto.

   ![2 · Esporta → Ho salvato la chiave → Seleziona la cartella e esporta](../media/it/export.png)

3. **Importa → Seleziona un archivio → Chiave archivio → Verifica l'archivio**. Conserva la chiave separatamente. Verifica l’archivio prima di cancellare la cronologia.

4. **Importa**. Importa solo i tuoi archivi. I progetti rimangono invariati.

   ![3–4 · Importa → Seleziona un archivio → Chiave archivio → Verifica l'archivio](../media/it/import.png)

**Pulisci tutto**. La cancellazione include i punti fissati e le versioni associate sui dischi collegati.

![Pulisci tutto](../media/it/clear.png)

<a id="g-rules"></a>

## Firewall degli agenti

Prova un dominio fittizio prima di decidere per quanto tempo autorizzare un servizio reale.

1. **Sicurezza → Firewall degli agenti → Protezione intelligente**. La protezione copre solo le chiamate agli strumenti supportate e il tunnel gestito.

   ![1 · Firewall degli agenti](../media/it/firewall.png)

2. **Elenco rischi → Chiedi**. Aggiungi `orbit.example`. La regola copre anche `data.orbit.example`.

   ![2 · Elenco rischi → Chiedi](../media/it/threats.png)

3. **Consenti una volta / Sessione corrente**. Una singola chiamata o connessione, oppure fino alla fine del turno o dell’esecuzione protetta.

   ![3 · Consenti una volta / Sessione corrente](../media/it/prompt.png)

4. **Eccezioni → Revoca**. I blocchi espliciti hanno la precedenza.

   ![4 · Eccezioni → Revoca](../media/it/access.png)

**Aggiungi regola → Destinazione → Porta → Durata** · Per 1 ora / Per 24 ore

![Aggiungi regola → Destinazione → Porta → Durata](../media/it/firewall.png)

**Elenco rischi → File** · Importa / Esporta la lista personale / Esporta elenco completo

**HaGeZi TIF Mini** · Download → Applica → Aggiornamento ogni 8 ore

![HaGeZi TIF Mini](../media/it/threats.png)

**Gestisci HTTPS → Chiudi connessione**. Per un comando protetto usa un client compatibile con un proxy CONNECT autenticato. Questo potrebbe interrompere una trasmissione. L'agente può riconnettersi

![Gestisci HTTPS → Chiudi connessione](../media/it/connection.png)

**Elenco blocchi degli agenti → Blocca cartella**. La cartella e il suo contenuto saranno bloccati dalla prossima esecuzione protetta. Le regole si applicano a tutti gli agenti nei lanci protetti. I permessi per altre app rimangono invariati.

![Elenco blocchi degli agenti → Blocca cartella](../media/it/blocks.png)

<a id="firewall"></a>

## Decidi quali richieste possono procedere

![Una richiesta per un sottodominio immaginario corrisponde al dominio padre](../media/it/prompt.png)

Sotto **Security → Agent Firewall**, scegli **Smart Protection**. In **Security → Risk list**, scegli **Ask**. Apri la lista [destinazione](../media/it/threats.png), aggiungi `orbit.example` e seleziona la politica di prompt per le chiamate supportate. In questo esempio `data.orbit.example` corrisponde alla regola. Blocca o permetti la chiamata una volta, per questa sessione, o tramite una regola salvata. Rimuovi un'eccezione attiva quando non è più necessaria.

![Firewall degli agenti](../media/it/firewall.png) ![Elenco rischi → Chiedi](../media/it/threats.png)

- Utilizza **Monitoring** per osservare le partite, **Ask First** per esaminare destinazioni sconosciute o **Lockdown** per limitare le richieste coperte a permessi espliciti. Definisci il range di una regola per l'host, il porto, l'agente e la durata desiderata. Utilizza **File** per importare o esportare una lista. Un URL contribuisce soltanto all'host. Verifica la lista opzionale HaGeZi prima di applicherla o di abilitare il rinnovo automatico.
- Per un comando protetto compatibile, abilita **Gestisci HTTPS**. Il client necessita di un proxy CONNECT autenticato. [Chiudi connessione](../media/it/connection.png) termina un flusso gestito. Aggiungi una regola di blocco per impedire una nuova connessione protetta. L'immagine utilizza un flusso simulato.
- Controlla separatamente le [regole per file e cartelle](../media/it/access.png). Prima di avviare un agente, verifica la [modalità di protezione attiva](../media/it/firewall.png).

![Gestisci HTTPS → Chiudi connessione](../media/it/connection.png) ![Eccezioni → Revoca](../media/it/access.png)

**Questa versione non include un filtro di rete di sistema.** Le regole si applicano agli hook supportati dal client e al tunnel gestito. Il resto del traffico può passare. Mantieni attivi gli strumenti di sicurezza aziendali, le VPN e la gestione dei dispositivi.

<a id="g-skills"></a>

## Competenze

Se parte uno script sconosciuto, confronta il percorso della competenza nell’evento con le copie installate.

![Competenze](../media/it/groups.png)

1. **⇧⌘K → Competenze → Biblioteca** · Cerca competenze

   ![1 · ⇧⌘K → Competenze → Biblioteca](../media/it/library.png)

2. **Sicurezza → Competenze → Verifica ora**. Guard verifica istruzioni e script localmente senza eseguirli. Esamina i segnali nel contesto. Una scansione senza corrispondenze non può garantire la sicurezza.

3. **Scansione all'avvio**. Espandi un avviso. Leggi la riga nel suo contesto e controlla i file saltati.

   ![2–3 · Competenze](../media/it/skills.png)

4. **Biblioteca → Sposta nel Recycle Bin**. Attendi che la competenza sia inattiva. La rimozione riguarda l’intera cartella e tutti gli agenti che la condividono. Se necessario, recuperala dal Cestino.

   ![4 · ⇧⌘K → Competenze → Biblioteca](../media/it/library.png)

**Sicurezza → Attività** · Download diretto a un interprete / Cambiamenti di avvio o hook / Indirizzo nell’elenco rischi

![Sicurezza → Attività](../media/it/suspicious.png)

<a id="g-reports"></a>

## Statistiche

In caso di picco, confronta lo stesso giorno con e senza gli input nella cache.

1. **⇧⌘U → Agenti e modelli → Esclusione del cache**. Seleziona le Sessioni nel calendario per le fonti senza conteggio token.

2. **Calendario attività → Quotidiano / Settimanale / Cumulativo** · Mostra classifica

3. **Fonti dati e quote**. Le quote sono indipendenti dal periodo selezionato.

   ![1–3 · Statistiche](../media/it/statistics.png)

4. **Report → Dettagli del contenuto → Mostra i grafici → PDF / TXT**

   ![4 · Statistiche · PDF](../media/it/summary.png)

**Panoramica → Report → Report completo**. Seleziona le sezioni necessarie o il rapporto completo. Controlla l’anteprima prima di condividerlo.

![Statistiche · TXT](../media/it/text.png)

<a id="g-isolation"></a>

## Isolamento

Prevedi spazio per un disco virtuale da 64 GiB e la sua copia di lavoro. Usa un progetto di prova senza segreti.

1. **Isolamento → Creare da IPSW → Cartella vuota → Impostazione del sistema base**. Installa gli strumenti e spegni il sistema ospite.

2. **Seleziona progetto → Esegui una copia separata**. Verifica i file nascosti in `Input`. Esegui l’agente nel sistema ospite. Salva i risultati in `Export/Project` o `Export/Other` e spegni il sistema ospite.

   ![1–2 · Isolamento → Creare da IPSW → Cartella vuota → Impostazione del sistema base](../media/it/isolation.png)

3. **Verifica selezione → Solo file del progetto**. Controlla i percorsi relativi e il piano d’importazione prima di confermare.

4. **Tutti i cambiamenti → Seleziona il destinazione per gli altri risultati**. Scegli una cartella separata per gli altri risultati.

   ![3–4 · Verifica selezione → Solo file del progetto](../media/it/guest-import.png)

<a id="g-recovery"></a>

## Diagnostica

Se un agente compare senza un’istantanea utilizzabile, controlla la protezione prima della prossima richiesta.

1. **Impostazioni → Diagnostica → Punteggio di Protezione · 24 ore**. Percentuale delle registrazioni automatiche concluse con un’istantanea completa.

2. **Test di ripristino**. Il test usa un progetto temporaneo. Il superamento del test non verifica le istantanee precedenti.

3. **Storico e Keychain**. Verifica l'accesso alla chiave e al diario.

   ![1–3 · Diagnostica](../media/it/health.png)

4. **Esportazione di diagnosi**. Verifica solo risultati e conti. Nessun percorso, contenuti dei file o chiavi.

   ![4 · JSON · Diagnostica](../media/it/diagnostics.png)

**Impostazioni → Diagnostica → Esporta aspetto / Importa l'aspetto**

<a id="connected"></a>

## Connettiti con Veil

Prepara una copia nascosta in Veil, attiva la protezione di Guard e verifica la sessione in Agent Pulse. [Esamina il handoff](../media/it/handoff.png) per i comandi segnalati, gli tentativi di raggiungere la sorgente e le negazioni. L'esempio di Codex separato registra tre comandi, un tentativo di raggiungere la sorgente e una negazione segnalata. Il numero di accessi dipende dai percorsi segnalati dal client. Verifica i nomi ripristinati in Veil e salva la proposta separatamente. Decide cosa committere nel tuo repository.

![AI Integrity Guard · Agent Pulse](../media/it/handoff.png)

<a id="recovery"></a>

## Mantieni un percorso di ripristino

In **Punti di ripristino**, salva lo stato della cartella prima di un’attività lunga. In **Impostazioni → Archiviazione**, verifica il periodo di conservazione e lo spazio disponibile o scegli un disco esterno. Per le istantanee programmate Guard deve essere in esecuzione. Un backup di Time Machine consente un ripristino separato.

![Punti di ripristino](../media/it/point.png) ![Impostazioni → Archiviazione → Gestisci dati](../media/it/storage.png)

Usa **Gestisci dati…** per esportare la storia criptata. Conserva la chiave separatamente e verifica l'archivio prima di eliminarne qualsiasi parte. Importa soltanto archivi che ti fidano. Per un report, scegli le sezioni da condividere piuttosto che esportare l'intera storia.

![Storico di Guard](../media/it/archive.png) ![Gestisci dati…](../media/it/export.png)

<a id="shortcuts"></a>

## Scorciatoie e preferenze

Usa queste scorciatoie nell’app. Prima chiudi le finestre di dialogo. La ricerca riguarda l’elenco attuale.

- `⌘,` · Impostazioni
- `⌘1` · Panoramica
- `⌘2` · Cronologia sessioni
- `⌘N` · Avvio protetto
- `⇧⌘S` · Crea punto di ripristino
- `⌥⌘G` · Centro protezione
- `⌥⌘L` · Apri l'Overview dell'Agente in una finestra separata
- `⇧⌘L` · Mappa agente
- `⇧⌘A` · Flusso attività
- `⇧⌘U` · Statistiche
- `⇧⌘K` · Competenze

![Scorciatoie e preferenze](../media/it/views.png)

### Impostazioni → Aspetto

Sistema · Chiaro · Scuro · MIL

![Impostazioni → Aspetto](../media/it/appearance.png)

### AI Integrity Guard → Controlla aggiornamenti…

Termina le attività e salva il lavoro prima di aggiornare. Riapri l’app da Applicazioni e verifica la versione.

![AI Integrity Guard → Controlla aggiornamenti…](../media/it/updates.png)

### AI Integrity Guard → Invia Feedback…

Indica versione, passaggi e risultato previsto. Rimuovi percorsi privati, chiavi e testo del progetto prima dell’invio.

![AI Integrity Guard → Invia Feedback…](../media/it/feedback.png)

<a id="accessibility"></a>

## Accessibilità

**Impostazioni → Aspetto → Accessibilità** · Scegli un profilo per la visione dei colori o la modalità monocromatica. Attiva le forme e aumenta il contrasto. Ogni app ha impostazioni proprie.

![Accessibilità](../media/it/appearance.png)

**Tavolozza colori**

- Protanopia · rosso

- Deuteranopia · verde

- Tritanopia · blu

- Monocromatico

- Usa forme e motivi

- Aumenta contrasto

<a id="terminal"></a>

## Terminal e MCP

Usa l'eseguibile che possiede il canale in esecuzione. Questi comandi verificano la registrazione, lo storage e il recupero.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

![CLI · --help](../media/cli.png)

Apri **Impostazioni → Diagnostica → Configura MCP**, scegli il client e verifica la configurazione. Riavvia il client e richiama `guard_status`. Per usare `guard_preflight`, attiva **Compiti protetti con approvazione** e riavvia il client. L’avvio protetto richiede un’istantanea completa e la tua approvazione entro 90 secondi. Dall’anteprima del rapporto puoi esportare in PDF o TXT.

![Diagnostica](../media/it/health.png) ![AI Integrity Guard · MCP](../media/it/mcp.png)

<a id="cli-reference"></a>

## Guida alla CLI

Esegui gli esempi nel Terminale. Sostituisci i segnaposto in maiuscolo con i tuoi valori. Racchiudi tra virgolette i percorsi con spazi.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --version
"$guard" --help
"$guard" --activity "Claude Code"
"$guard" --usage
```

![CLI · --help](../media/cli.png)

| Comando | Risultato |
| --- | --- |
| `--version` · `--help` | Controlla la versione installata e gli argomenti accettati. |
| `--status` | Canale, hook e spazio su disco. Se compare `mismatch`, usa la copia in esecuzione. |
| `--health-json` | Registrazioni attive e copertura delle istantanee. Il registro può richiedere l’accesso al portachiavi. |
| `--activity [AGENT]` | Registrazioni automatiche concluse e avviate nelle ultime 24 ore. Se mancano i byte, la misurazione non è disponibile. |
| `--usage` | Token di oggi, sessioni attive e quote in cache. |
| `--recovery-test` | Prova il ripristino con file temporanei. |
| `--report pdf NEW_FILE` · `--report txt NEW_FILE` | Salva un riepilogo in un nuovo file. |
| `--mcp-config [--with-journal] [--workflow]` | Mostra la configurazione del client. Riavvialo dopo le modifiche. |
| `--mcp [--with-journal] [--workflow]` | Server locale con ingresso e uscita standard. Control-D conclude una prova manuale. |

**AGENT** · Codex, Antigravity, Gemini CLI, Claude Code, Kiro, Ollama, OpenCode, Cursor, GitHub Copilot, LM Studio, Windsurf, Aider, Cline, Continue.

Un file modificato in due esecuzioni viene contato due volte. Senza un’istantanea iniziale alcune modifiche possono sfuggire. Verifica la copertura prima di interpretare uno zero.

### --mcp-monitor

`--mcp-monitor NAME -- /absolute/server [ARGS...]`

Per monitorare un server locale attendibile, salva la configurazione attuale. Sostituisci solo il comando e gli argomenti, riavvia il client e controlla Agent Pulse. Per scollegare il server, ripristina la voce originale.

```json
{
  "command": "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp",
  "args": ["--mcp-monitor", "catalog", "--", "/absolute/path/to/catalog", "--stdio"]
}
```

I client possono inoltrare i risultati. Non includere segreti negli argomenti.

<a id="mcp-tools"></a>

## Strumenti MCP

Mostra la configurazione del client. Riavvialo dopo le modifiche.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --mcp-config
```

![AI Integrity Guard · MCP](../media/it/mcp.png)

### Codex · TOML

```toml
[mcp_servers.guard]
command = "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
args = ["--mcp"]
```

| Accesso | Risultato |
| --- | --- |
| `guard_status` | Canale, hook e spazio su disco. Se compare `mismatch`, usa la copia in esecuzione. |

### --with-journal

```toml
args = ["--mcp", "--with-journal"]
```

| MCP | Risultato |
| --- | --- |
| `guard_coverage` | Registrazioni attive e copertura delle istantanee. Il registro può richiedere l’accesso al portachiavi. |
| `guard_activity {"agent":"Codex"}` | Registrazioni automatiche concluse e avviate nelle ultime 24 ore. Se mancano i byte, la misurazione non è disponibile. |
| `guard_usage` | Token di oggi, sessioni attive e quote in cache. |
| `guard_report {"format":"txt"}` · `guard_report {"format":"pdf"}` | Testo o PDF in base64. |

![Statistiche · TXT](../media/it/text.png)

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | Risultato |
| --- | --- |
| `guard_preflight` | Controlla la disponibilità prima delle modifiche. |
| `guard_start` | Scegli e conferma la cartella. Attendi `"snapshot": "complete"`. |
| `guard_finish` | Concludi sullo stesso server e controlla le modifiche in Guard. Nessuna modifica viene annullata. |

![Cronologia sessioni](../media/it/session.png)

Se compare `"ready": false`, verifica l’app Guard firmata, lo spazio e le registrazioni attive prima di riprovare. Dopo una disconnessione, verifica l’istantanea iniziale in Guard. Per Veil è sufficiente `veil_start`.

I client possono inoltrare i risultati. Non includere segreti negli argomenti.

Le impostazioni valgono solo per questo server. Controlla separatamente gli altri permessi del client per i file e la shell.

### Se manca uno strumento

Cambia gli argomenti nella voce esistente senza aggiungere altri server. Riavvia il client e verifica gli strumenti. Controlla il percorso dell’eseguibile dopo gli aggiornamenti. Per disconnetterti, elimina la voce e riavvia il client.

<a id="offline"></a>

## Modalità offline

Apri **Impostazioni → Privacy** per vedere cosa viene memorizzato sul tuo Mac, quando l'app si connette e come controllare la versione installata. Attiva il **modalità offline** per sospendere i controlli aggiornamenti, i download, le verifiche di integrità remote e il feedback. Puoi comunque verificare la firma locale. Guard sospende anche il ricaricamento della lista dei pericoli, le query IP e le nuove connessioni tramite il suo tunnel gestito.

![Modalità offline](../media/it/privacy.png)

Attivarlo separatamente in ogni app. Non isola altri agenti, browser o servizi del sistema. Disattivarlo per ricevere nuovi aggiornamenti.

<a id="cancel"></a>

## Controlla un compito in esecuzione

- L'elaborazione e il ripristino del punto di snapshot mostrano lo step attuale e il tempo trascorso. È possibile annullare l'operazione o premere Esc prima che il ripristino inizi. Guard conclude il commit del diario o il ripristino di un file appena avviato.
- Un avvio protetto del CLI o dell'MCP richiede una base completa e una decisione locale entro 90 secondi. Un chiamante disconnesso perde la richiesta in sospeso.
- L'annullamento di un'attesa di Time Machine restituisce il controllo a Guard. Il backup può proseguire in macOS. Gli altri agenti mantengono le proprie registrazioni.

![Controlla un compito in esecuzione](../media/it/cancel.png)

Controlla le attività in corso prima di uscire. Riapri Guard a mano per riprendere la protezione. Autorizza l’accesso al portachiavi nella finestra principale prima di richiedere riepiloghi del registro.

<a id="release"></a>

## Note di rilascio

[Note di rilascio · v0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

[Protezione automatica degli agenti](#g-connect) · Attivo per impostazione predefinita per gli agenti collegati. Deseleziona la casella per sospendere la registrazione automatica e il controllo degli indirizzi. La scelta rimane alla riconnessione.

![Protezione automatica degli agenti](../media/it/protection.png)

[Replay](#replay) · Confronta tutti i gruppi o raggruppa i processi per app. Due PID possono appartenere alla stessa chat.

![Replay](../media/it/replay.png)

[Accessibilità](#accessibility) · Scegli un profilo per la visione dei colori o la modalità monocromatica. Attiva le forme e aumenta il contrasto. Ogni app ha impostazioni proprie.

![Accessibilità](../media/it/appearance.png)

### Installa


Usa l'ID Developer DMG su Apple Silicon con macOS 14 o successivo. Termina prima le registrazioni. L'app mostra 0.24.2.1. Il download utilizza la versione a quattro parti 0.24.2.1 per aggiornamenti automatici. Verifica l'immagine nella cartella di download con il file di checksum accanto.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

Verifica lo spazio libero e l'ampiezza della copia di sicurezza dopo l'installazione. Un log di attività non può ripristinare un file.

![AI Integrity Guard → Controlla aggiornamenti…](../media/it/updates.png)
