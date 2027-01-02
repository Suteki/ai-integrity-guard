# AI Integrity Guard · 0.25.1

[Guida utente](https://suteki.github.io/ai-integrity-guard/0.25.1/it/) · [Scarica per Mac](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)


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
- [Obiettivo segnalato dall'agente](#g-goal)
- [Riepilogo del comando · Connessione di rete](#g-command)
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

Guard funziona da solo. Associatelo con [Veil](https://suteki.github.io/veil/0.25.1/it/) per monitorare il lavoro su una copia nascosta del tuo codice.

[GateCheck](https://github.com/Suteki/gatecheck) verifica le impostazioni di sicurezza di macOS, il DNS e i repository Git senza apportare modifiche.

![Da Kiro e cinque lavoratori a due file selezionati e un record di rollback](../media/it/moonpost.gif)

*Moonpost, volo MP-07. Schermate reali di Guard con agenti e traffico inventati. Il demo modifica cinque file sul disco e li ripristina due. I valori di CPU, quota e token sono esempi.* I dati di Moonpost sono fittizi, inclusi gli identificativi di sessioni e schede.

<a id="install"></a>

## Installa e verifica il livello di copertura

[Scarica per Mac · 0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)

Un nuovo avvio riporta alla finestra attiva dello stesso account macOS. CLI e MCP possono funzionare in parallelo.

Per cambiare il linguaggio, apri **Impostazioni** e usa il menu con il globo nell'angolo in alto a destra.

1. Apri il DMG firmato e certificato per Apple silicon su macOS 14 o successivo. Trascina **AI Integrity Guard** nell'Applicazioni e avvialo da lì. Mantieni una copia attiva. Termina le registrazioni prima di sostituire l'app.
2. In **Impostazioni → Protezione**, collega il client. Codex Desktop e CLI, Antigravity, Gemini CLI e Claude Code possono inviare hook. Se richiesto, conferma la fiducia nel client, poi avvia una sessione nuova. Per un altro strumento, usa **Esecuzione Protetta** e scegli il comando.
3. Apri **Health Check** e esegui il **Test di Recupero** sui file temporanei. Verifica la cartella del progetto, il riserva di archiviazione e lo stato di acquisizione prima di affidarsi a un rollback. Un solo hook connesso non dimostra che un snapshot esista.

[Connessioni degli agenti](../media/it/protection.png) · [Cronologia delle sessioni](../media/it/history.png) · [Attività in tempo reale](../media/it/activity.png)

![Installa e verifica il livello di copertura](../media/it/protection.png)

<a id="cases"></a>

## Lavorare con gli agenti

**Vedo Codex sulla mappa. Potrò annullare la prossima modifica?** Verifica la [connessione dell’agente](../media/it/protection.png) e apri una nuova chat nella cartella del progetto. Attendi che l’istantanea di quella cartella sia pronta. Se manca spazio, rimanda il lavoro. Liberarlo dopo le modifiche non ripristina gli originali.

**Due agenti e io abbiamo modificato lo stesso progetto.** Seleziona entrambe le esecuzioni nella [cronologia delle sessioni](../media/it/history.png). Lascia `config.json` deselezionato per conservare le tue modifiche. Verifica che l’anteprima del ripristino includa solo i file generati.

**Una nuova skill chiede di contattare un dominio sconosciuto.** Se Guard chiede il permesso, rifiuta la richiesta. Controlla [l’origine della skill e chi l’ha invocata](../media/it/skills.png). Confronta il dominio con il servizio previsto. Un IP condiviso non basta a identificare il chiamante.

**Il consumo di token è salito durante la notte.** Seleziona il giorno nelle [statistiche](../media/it/statistics.png) e confronta agenti e modelli. Se l’aumento riguarda i token di input nella cache, verifica il costo effettivo sulla fattura del fornitore.

![Flusso attività](../media/it/suspicious.png)

<a id="limits"></a>

## Prima di affidarsi al rollback

- Conferma **Snapshot pronto** per il progetto esatto. Spazio insufficiente, permessi mancanti o una cartella non disponibile possono lasciare solamente un record di attività. Mantieni un backup indipendente.
- Un'immagine di cartella può includere file nascosti e credenziali. Proteggi gli archivi esportati. Leggi i report prima di condividerli. Il pulito della storia può eliminare le versioni necessarie al recupero.
- Le modifiche apportate da un altro processo nello stesso cartella possono apparire nello stesso diff. Il rollback non può recuperare i dati caricati, annullare chiamate API remote o ripristinare l'intero Mac.
- Una connessione può trasmettere molti richieste. Il traffico criptato, i processi figli e gli strumenti esterni potrebbero essere visibili solo parzialmente. Usare un sistema ospite isolato per attività che non devono raggiungere l'originale.

![Prima di affidarsi al rollback](../media/it/space.png)

<a id="moonpost"></a>

## Mantieni il percorso, annulla il cambio del carburante

Nel demo di Moonpost, un agente ottimizza un percorso di consegna, ma riduce anche la riserva di carburante e lascia un file di debug. Mantieni il nuovo percorso e annulla i due cambiamenti indesiderati.

[Scarica Moonpost](../examples/moonpost-guard.zip) e estrai il file in una nuova cartella. È possibile eseguire questo esercizio senza un account modello. Il file README included spiega il comando copia.

1. Premi **⌘N**, seleziona solo `Moonpost/Before`, scegli **Command personalizzato** e inserisci la seguente riga.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. Seleziona **Prepare Run**. Verifica il percorso e lo snapshot iniziale, poi scegli **Run**. Apri la [sessione](../media/it/session.png) e esamina la [differenza di file](../media/it/files.png). Ci sono 48 parcel e tre fermate, ma solo il 5% di carburante riservato.
3. Seleziona solo `flight.json` e `debug.trace`. Clicca su **Anteprima Ripristino… → Sicuro**. Aspetta un'operazione di sostituzione e una cancellazione. Annulla se vedi percorsi diversi.
4. Seleziona **Roll Back · 2**. Verifica [il record di rollback](../media/it/result.png). Il riser è tornato al 20%. Il tracciato è scomparso. La rotta, il percorso e il test rimangono invariati.

![Previsione sicura con un'aggiunta e una cancellazione](../media/it/rollback.png)

Puoi anche esaminare [un batch in esecuzione in Agent Pulse](../media/it/batch.png). Per diversi run, selezionali in **Storico Sessione** e visualizza il preview combinato. Il modo sicuro salta conflitti, gap e possibili questioni di proprietà. Verifica le modifiche sovrapposte prima di scegliere una politica diversa. Crea un punto di ripristino prima di iniziare un lavoro che coinvolge più agenti.

<a id="g-connect"></a>

## Protezione automatica degli agenti

**Configura agenti** · Guard salverà una copia dei file di configurazione esistenti prima di modificarli. Dopo l’aggiornamento, riavvia il client o riconnetti MCP.

**Sospendi monitoraggio** → **Riprendi monitoraggio**

Completa le attività protette prima di mettere in pausa. Gli agenti continuano a funzionare senza monitoraggio, nuovi snapshot o controlli. Il monitoraggio resta in pausa dopo il riavvio.

**Impostazioni → Protezione → Protezione automatica degli agenti** · Attivo per impostazione predefinita per gli agenti collegati. Deseleziona la casella per sospendere la registrazione automatica e il controllo degli indirizzi. La scelta rimane alla riconnessione.

Prova il collegamento in un progetto temporaneo. Chiedi all’agente di creare solo `check.txt` e apri la voce corrispondente in Guard.

1. **Impostazioni → Protezione → Protezione automatica degli agenti → Connetti** (⌘,). Collega i client che usi e avvia una nuova sessione.
2. **Verifica canale**. Il test conferma solo la comunicazione. Non crea istantanee.
3. Prima di affidargli il progetto reale, cerca lo stato **Istantanea pronta**.

### Cliente

- **Codex Desktop / CLI** · Approva i comandi di Guard in Hooks. La registrazione va dalla richiesta alla conferma di completamento.
- **Antigravity** · Diverse chiamate al modello possono rientrare in un’unica registrazione. Attendi la fine della richiesta principale.
- **Gemini CLI** · Verifica l’inizio e la fine del turno dell’agente o la chiusura della sessione.
- **Claude Code** · Cerca la richiesta e il relativo evento di arresto, errore o fine sessione.

**Log solo · Nessun momento**. Verifica lo spazio libero riservato o prova una cartella più piccola. Il solo registro non consente il ripristino.

**Disconnetti**. Prima di scollegare il client attendi la fine dell’attività.

![Protezione automatica degli agenti](../media/it/protection.png)

![Protezione automatica degli agenti](../media/it/integrations.png)

<a id="g-run"></a>

## Avvio protetto

Scegli una cartella vuota esterna al repository. Esegui `touch check.txt` una sola volta. Dovrebbe comparire un unico nuovo file.

1. **⌘N → Seleziona cartella → Comando personalizzato**. Scegli un comando non interattivo senza password né chiavi.
2. **Proteggi un'altra cartella**. Controlla i file nascosti e le cartelle aggiuntive.
3. **Preparare l'esecuzione → Esegui** → File → Differenza

**Impostazioni → Integrazioni → Aggiungi agente personalizzato**. Scegli l’eseguibile dell’agente. Un interprete condiviso come Node.js può includere anche processi estranei.

**Cursor / GitHub Copilot** · **Integrazioni → Copiare Impostazioni Evento**. Controlla il frammento e integra le voci pertinenti nelle impostazioni del client. La copia da sola non cambia nulla. I soli eventi non forniscono un’istantanea.

**Impostazioni → Monitoraggio → Rileva agenti in esecuzione in background**. Gli eventi di cartella non possono identificare chi ha modificato un file. Crea un punto di ripristino prima di apportare cambiamenti.

![Avvio protetto](../media/it/launch.png)

![Cronologia sessioni](../media/it/batch.png)

<a id="g-activity"></a>

## Flusso attività

Se un processo legge un file mentre un altro invia dati, verifica chi li ha avviati prima di collegare i due eventi.

1. **⇧⌘L → Agent Pulse → Albero**. Cerca il PID e apri il nodo figlio. Controlla il processo padre e il tempo trascorso.
2. **Risorse**. I totali degli agenti includono i processi figli. I grafici sono rispetto al valore massimo in ogni colonna.
3. **Destinazioni**. Le frecce indicano la direzione del traffico. Un indirizzo condiviso non stabilisce una comunicazione tra gli agenti.
4. **⇧⌘A → Flusso attività → 15 min → Pausa**. Si ferma solo la visualizzazione. La registrazione continua.
5. **Mostra solo voci segnalate** · Percorso, agente o indirizzo

**Rete → Diagnostica per questa esecuzione** · Ricevuto / Invio / Connessioni / Richieste di integrazione

![Flusso attività](../media/it/activity.png)

![Avvio protetto](../media/it/session.png)

<a id="pulse"></a>

## Segui il lavoro

In **Tutti i gruppi**, attiva **Attivo solo** per vedere i rami attivi e i nodi superiori. Sposta la finestra sul monitor desiderato e apri una scheda a schermo intero. Esc torna alla vista precedente. **Riduci nella barra** mantiene attivo il monitoraggio. Fai clic sul gruppo ridotto o scegli **Ripristina tutto**.

![Kiro, RTK, un anonimizzatore e cinque rami di lavoro in Agent Pulse](../media/it/tree.png)

In **Agent Pulse**, apri un nodo per il suo padre, l'attività osservata, il tempo e i dettagli disponibili relativi al file o alla rete. Nel replay Kiro delega attraverso RTK e un anonimizzatore a Codex, Antigravity, Claude Code e a due lavoratori locali chiamati Qwen3 e Qwen4. L'esercizio scaricabile utilizza un singolo comando locale.

- Confronta [l’uso delle risorse](../media/it/resources.png) per processo. La cronologia mostra quali attività si sovrappongono. La vista Destinazioni raggruppa le connessioni. Nascondi le viste inutilizzate nelle impostazioni.
- In [Statistiche](../media/it/statistics.png), filtra il calendario per agente e modello. Il colore indica il leader, l'intensità mostra l'attività combinata. Confronta l'input, i token memorizzati, l'output e i quoti segnalati. I risparmi RTK sono stimati in caso di misurazioni disponibili. Un valore mancante significa che Guard non ha un'indicazione.
- Esamina l'attività [marcata](../media/it/suspicious.png) e le [competenze](../media/it/skills.png). Un download diretto a un interprete merita un'indagine. Verifica la sorgente, i file e il chiamante prima di rimuovere una competenza. Un avvertimento in sé non può stabilire l'intento.

[Obiettivo segnalato dall'agente](#g-goal) · [Riepilogo del comando · Connessione di rete](#g-command) · [Replay](#replay)

<a id="g-goal"></a>

## Obiettivo segnalato dall'agente

[`guard_set_goal`](#mcp-tools) · `--workflow`

Aggiorna la stessa scheda a ogni passo. Indica il suo ID di 24 caratteri o un tipo univoco nel gruppo. Riutilizza l’ID restituito. Ometti `target` per il server MCP stesso. Il campo facoltativo `subject` ammette al massimo 96 caratteri e 240 byte UTF-8. Escludi prompt, segreti, percorsi e dati personali. L’etichetta sparisce dopo cinque minuti o con `clear` senza oggetto.

**Obiettivo segnalato dall'agente** · `landingReserve`

**Evento** · `RouteTests.testReserve`

![Obiettivo segnalato dall'agente · landingReserve](../media/it/goal.png)

**Monitoraggio → Mostra i dettagli delle attività in Agent Pulse**

![Mostra i dettagli delle attività in Agent Pulse](../media/it/monitoring.png)

I dati di Moonpost sono fittizi, inclusi gli identificativi di sessioni e schede.

<a id="g-command"></a>

## Riepilogo del comando · Connessione di rete

La porta 443 viene spesso usata per HTTPS. Indirizzo e porta da soli non rivelano lo scopo preciso.

Apri la scheda RTK o bash per vedere il comando sintetizzato e il nome del test, se disponibile. I puntini indicano argomenti nascosti. Verifica PID e protocollo della connessione. Una corrispondenza di indirizzo e porta o una richiesta simultanea al modello è solo un indizio sul motivo del traffico. Disattiva **Mostra i dettagli delle attività in Agent Pulse** prima di condividere lo schermo.

![Riepilogo del comando · RouteTests.testReserve](../media/it/command.png)

![Connessione di rete · 192.0.2.5:443](../media/it/destination.png)

ID scheda MCP · [`guard_set_goal`](#mcp-tools)

I dati di Moonpost sono fittizi, inclusi gli identificativi di sessioni e schede.

<a id="replay"></a>

## Replay

[Guarda la demo](../media/it/review.gif)

**Tutti i gruppi → Per app** · Confronta tutti i gruppi o raggruppa i processi per app. Due PID possono appartenere alla stessa chat.

**⌥⌘L** · **Osserva a tutto schermo** · Sposta prima la finestra sullo schermo desiderato. Premi Esc per tornare.

### Agent Pulse → Mappa → Replay

Scegli agente, progetto e canali. Fai clic sulla sequenza temporale o usa ← e → quando è attiva. La barra spaziatrice avvia o sospende la riproduzione. La posizione resta invariata cambiando vista.

**Pausa sui rischi** · Sospende la riproduzione in corrispondenza degli eventi segnalati. La registrazione continua.

**Aggiungi segnalibro → Segnalibri** · Salva l’evento corrente e ritrovalo nel menu accanto. Cancellare la cronologia elimina i segnalibri.

### Intervallo selezionato

**Confrontare → Eventi** · Imposta A e B o trascina tenendo premuto Maiuscole. I filtri degli eventi limitano l’elenco. Confronta la prima e l’ultima istantanea disponibili nell’intervallo. La differenza non prova chi ha modificato il file né quando.

**Confrontare → Istantanee → Anteprima annullamento** · Nella finestra principale scegli sessioni complete con entrambe le istantanee. I filtri degli eventi non limitano i file. Controlla i percorsi e deseleziona le modifiche da conservare prima di confermare. Guard ignora i conflitti.

**Report** · Esporta l’intervallo selezionato o visibile in PDF o TXT.

Imposta A e B dai segnalibri. In **Confrontare → File**, fai clic su un evento di file per raggiungerlo anche senza istantanea. Il conteggio dei rischi e il rapporto seguono l’intervallo. Per confrontare i contenuti servono istantanee. I filtri non limitano il ripristino ai file visibili.

![Replay](../media/it/replay.png)

![Replay · Confrontare](../media/it/interval.png)

![Replay · File](../media/it/interval-files.png)

<a id="g-history"></a>

## Cronologia sessioni

Se due agenti hanno modificato `route.json`, sospendili entrambi e salva a parte le tue modifiche.

1. **⌘2 → ⌘F** · Progetto, file, agente o PID. Le sessioni senza snapshot sono registrate nel log. Non possono verificare che i file siano rimasti invariati.
2. **Cambia mappa** → `route.json`
3. **File → Prima / Dopo / Differenza**. Verifica se la versione più recente contiene modifiche da conservare.
4. **Seleziona sessioni → Visualizza modifiche → Anteprima annullamento** (⇧⌘R). Seleziona entrambe le esecuzioni. Azzera i filtri e controlla tutti i percorsi selezionati, comprese le eliminazioni, prima di confermare.

### Anteprima annullamento

- **Sicuro**. Salta conflitti, lacune e modifiche di autore incerto.
- **Unisci modifiche**. Mantiene le modifiche di testo compatibili. Salta i file con conflitti irrisolti.
- **Ripristino completo**. Riporta i percorsi di ogni progetto all’inizio della prima sessione selezionata. Potresti sovrascrivere modifiche successive.

**Ripeti modifiche**. Per annullare il ripristino, apri la nuova voce, esamina il piano inverso e confermalo. Con più progetti, verifica ogni voce separatamente.

![Cronologia sessioni](../media/it/files.png)

![Cronologia sessioni](../media/it/history.png)

<a id="g-points"></a>

## Punti di ripristino

Salva lo stato iniziale prima della migrazione. Includi la data nel nome.

1. **⇧⌘S → Nome punto di ripristino → Salvare punto di ripristino**. Attendi il completamento delle scritture. Controlla la cartella e gli elementi saltati.
2. **Punti di ripristino → Confronta con Mac**. Dopo la migrazione, confronta le differenze e seleziona solo i percorsi da ripristinare.
3. **Impostazioni → Archiviazione → Programma durante l'esecuzione di Guard → Seleziona la cartella per il programma**. Scegli un intervallo e lascia Guard in esecuzione.
4. **Seleziona una memoria esterna**. Usa un disco compatibile con capacità almeno pari a quella del disco interno. Tienilo collegato per leggere le versioni.

**Avvia backup Time Machine**. Configura prima un disco Time Machine nelle Impostazioni del sistema. I punti di ripristino di Guard funzionano in modo indipendente.

![Punti di ripristino](../media/it/point.png)

![Mantieni il percorso, annulla il cambio del carburante](../media/it/result.png)

<a id="g-storage"></a>

## Storico di Guard

Prima di cambiare Mac, termina le registrazioni e collega i dischi che contengono versioni salvate.

1. **Impostazioni → Archiviazione → Gestisci dati** · Storico di Guard
2. **Esporta → Ho salvato la chiave → Seleziona la cartella e esporta**. Salva l’archivio fuori dal progetto.
3. **Importa → Seleziona un archivio → Chiave archivio → Verifica l'archivio**. Conserva la chiave separatamente. Verifica l’archivio prima di cancellare la cronologia.
4. **Importa**. Importa solo i tuoi archivi. I progetti rimangono invariati.

**Pulisci tutto**. La cancellazione include i punti fissati e le versioni associate sui dischi collegati.

![Storico di Guard](../media/it/archive.png)

![Mantieni un percorso di ripristino](../media/it/storage.png)

<a id="g-rules"></a>

## Firewall degli agenti

Prova un dominio fittizio prima di decidere per quanto tempo autorizzare un servizio reale.

1. **Sicurezza → Firewall degli agenti → Protezione intelligente**. La protezione copre solo le chiamate agli strumenti supportate e il tunnel gestito.
2. **Elenco rischi → Chiedi**. Aggiungi `orbit.example`. La regola copre anche `data.orbit.example`.
3. **Consenti una volta / Sessione corrente**. Una singola chiamata o connessione, oppure fino alla fine del turno o dell’esecuzione protetta.
4. **Eccezioni → Revoca**. I blocchi espliciti hanno la precedenza.

**Aggiungi regola → Destinazione → Porta → Durata** · Per 1 ora / Per 24 ore

**Elenco rischi → File** · Importa / Esporta la lista personale / Esporta elenco completo

**HaGeZi TIF Mini** · Download → Applica → Aggiornamento ogni 8 ore

**Gestisci HTTPS → Chiudi connessione**. Per un comando protetto usa un client compatibile con un proxy CONNECT autenticato. Questo potrebbe interrompere una trasmissione. L'agente può riconnettersi

**Elenco blocchi degli agenti → Blocca cartella**. La cartella e il suo contenuto saranno bloccati dalla prossima esecuzione protetta. Le regole si applicano a tutti gli agenti nei lanci protetti. I permessi per altre app rimangono invariati.

![Firewall degli agenti](../media/it/access.png)

![Connessione di rete](../media/it/connection.png)

<a id="firewall"></a>

## Decidi quali richieste possono procedere

![Una richiesta per un sottodominio immaginario corrisponde al dominio padre](../media/it/prompt.png)

Sotto **Security → Agent Firewall**, scegli **Smart Protection**. In **Security → Risk list**, scegli **Ask**. Apri la lista [destinazione](../media/it/threats.png), aggiungi `orbit.example` e seleziona la politica di prompt per le chiamate supportate. In questo esempio `data.orbit.example` corrisponde alla regola. Blocca o permetti la chiamata una volta, per questa sessione, o tramite una regola salvata. Rimuovi un'eccezione attiva quando non è più necessaria.

- Utilizza **Monitoring** per osservare le partite, **Ask First** per esaminare destinazioni sconosciute o **Lockdown** per limitare le richieste coperte a permessi espliciti. Definisci il range di una regola per l'host, il porto, l'agente e la durata desiderata. Utilizza **File** per importare o esportare una lista. Un URL contribuisce soltanto all'host. Verifica la lista opzionale HaGeZi prima di applicherla o di abilitare il rinnovo automatico.
- Per un comando protetto compatibile, abilita **Gestisci HTTPS**. Il client necessita di un proxy CONNECT autenticato. [Chiudi connessione](../media/it/connection.png) termina un flusso gestito. Aggiungi una regola di blocco per impedire una nuova connessione protetta. L'immagine utilizza un flusso simulato.
- Controlla separatamente le [regole per file e cartelle](../media/it/access.png). Prima di avviare un agente, verifica la [modalità di protezione attiva](../media/it/firewall.png).

**Questa versione non include un filtro di rete di sistema.** Le regole si applicano agli hook supportati dal client e al tunnel gestito. Il resto del traffico può passare. Mantieni attivi gli strumenti di sicurezza aziendali, le VPN e la gestione dei dispositivi.

<a id="g-skills"></a>

## Competenze

Se parte uno script sconosciuto, confronta il percorso della competenza nell’evento con le copie installate.

1. **⇧⌘K → Competenze → Biblioteca** · Cerca competenze
2. **Sicurezza → Competenze → Verifica ora**. Guard verifica istruzioni e script localmente senza eseguirli. Esamina i segnali nel contesto. Una scansione senza corrispondenze non può garantire la sicurezza.
3. **Scansione all'avvio**. Espandi un avviso. Leggi la riga nel suo contesto e controlla i file saltati.
4. **Biblioteca → Sposta nel Recycle Bin**. Attendi che la competenza sia inattiva. La rimozione riguarda l’intera cartella e tutti gli agenti che la condividono. Se necessario, recuperala dal Cestino.

**Sicurezza → Attività** · Download diretto a un interprete / Cambiamenti di avvio o hook / Indirizzo nell’elenco rischi

![Competenze](../media/it/skills.png)

<a id="g-reports"></a>

## Statistiche

In caso di picco, confronta lo stesso giorno con e senza gli input nella cache.

1. **⇧⌘U → Agenti e modelli → Esclusione del cache**. Seleziona le Sessioni nel calendario per le fonti senza conteggio token.
2. **Calendario attività → Quotidiano / Settimanale / Cumulativo** · Mostra classifica
3. **Fonti dati e quote**. Le quote sono indipendenti dal periodo selezionato.
4. **Report → Dettagli del contenuto → Mostra i grafici → PDF / TXT**

**Panoramica → Report → Report completo**. Seleziona le sezioni necessarie o il rapporto completo. Controlla l’anteprima prima di condividerlo.

![Statistiche](../media/it/statistics.png)

<a id="g-isolation"></a>

## Isolamento

Prevedi spazio per un disco virtuale da 64 GiB e la sua copia di lavoro. Usa un progetto di prova senza segreti.

1. **Isolamento → Creare da IPSW → Cartella vuota → Impostazione del sistema base**. Installa gli strumenti e spegni il sistema ospite.
2. **Seleziona progetto → Esegui una copia separata**. Verifica i file nascosti in `Input`. Esegui l’agente nel sistema ospite. Salva i risultati in `Export/Project` o `Export/Other` e spegni il sistema ospite.
3. **Verifica selezione → Solo file del progetto**. Controlla i percorsi relativi e il piano d’importazione prima di confermare.
4. **Tutti i cambiamenti → Seleziona il destinazione per gli altri risultati**. Scegli una cartella separata per gli altri risultati.

![Isolamento](../media/it/isolation.png)

![Avvio protetto](../media/it/launch.png)

<a id="g-recovery"></a>

## Diagnostica

Se un agente compare senza un’istantanea utilizzabile, controlla la protezione prima della prossima richiesta.

1. **Impostazioni → Diagnostica → Punteggio di Protezione · 24 ore**. Percentuale delle registrazioni automatiche concluse con un’istantanea completa.
2. **Test di ripristino**. Il test usa un progetto temporaneo. Il superamento del test non verifica le istantanee precedenti.
3. **Storico e Keychain**. Verifica l'accesso alla chiave e al diario.
4. **Esportazione di diagnosi**. Verifica solo risultati e conti. Nessun percorso, contenuti dei file o chiavi.

**Impostazioni → Diagnostica → Esporta aspetto / Importa l'aspetto**

![Diagnostica](../media/it/health.png)

![Punti di ripristino](../media/it/point.png)

<a id="connected"></a>

## Connettiti con Veil

Veil → **Verifica della privacy → Esclusioni progetto → Usa le regole di .gitignore**

Le regole valgono anche nelle sottocartelle e per i file tracciati da Git. Deseleziona l’opzione per controllare anche questi file.

Prepara una copia nascosta in Veil, attiva la protezione di Guard e verifica la sessione in Agent Pulse. [Esamina il handoff](../media/it/handoff.png) per i comandi segnalati, gli tentativi di raggiungere la sorgente e le negazioni. L'esempio di Codex separato registra tre comandi, un tentativo di raggiungere la sorgente e una negazione segnalata. Il numero di accessi dipende dai percorsi segnalati dal client. Verifica i nomi ripristinati in Veil e salva la proposta separatamente. Decide cosa committere nel tuo repository.

![Connettiti con Veil](../media/it/handoff.png)

<a id="recovery"></a>

## Mantieni un percorso di ripristino

In **Punti di ripristino**, salva lo stato della cartella prima di un’attività lunga. In **Impostazioni → Archiviazione**, verifica il periodo di conservazione e lo spazio disponibile o scegli un disco esterno. Per le istantanee programmate Guard deve essere in esecuzione. Un backup di Time Machine consente un ripristino separato.

Usa **Gestisci dati…** per esportare la storia criptata. Conserva la chiave separatamente e verifica l'archivio prima di eliminarne qualsiasi parte. Importa soltanto archivi che ti fidano. Per un report, scegli le sezioni da condividere piuttosto che esportare l'intera storia.

![Mantieni un percorso di ripristino](../media/it/storage.png)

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

### Impostazioni → Aspetto

Sistema · Chiaro · Scuro · MIL

### AI Integrity Guard → Controlla aggiornamenti…

Termina le attività e salva il lavoro prima di aggiornare. Riapri l’app da Applicazioni e verifica la versione.

### AI Integrity Guard → Invia Feedback…

Indica versione, passaggi e risultato previsto. Rimuovi percorsi privati, chiavi e testo del progetto prima dell’invio.

![Scorciatoie e preferenze](../media/it/views.png)

<a id="accessibility"></a>

## Accessibilità

**Impostazioni → Aspetto → Accessibilità** · Scegli un profilo per la visione dei colori o la modalità monocromatica. Attiva le forme e aumenta il contrasto. Ogni app ha impostazioni proprie.

**Tavolozza colori**

- Protanopia · rosso

- Deuteranopia · verde

- Tritanopia · blu

- Monocromatico

- Usa forme e motivi

- Aumenta contrasto

![Accessibilità](../media/it/appearance.png)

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

Apri **Impostazioni → Diagnostica → Configura MCP**, scegli il client e verifica la configurazione. Riavvia il client e richiama `guard_status`. Per usare `guard_preflight`, attiva **Compiti protetti con approvazione** e riavvia il client. L’avvio protetto richiede un’istantanea completa e la tua approvazione entro 90 secondi. Dall’anteprima del rapporto puoi esportare in PDF o TXT.

![Diagnostica](../media/it/health.png)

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

![GuardApp --help](../media/cli.png)

<a id="mcp-tools"></a>

## Strumenti MCP

Mostra la configurazione del client. Riavvialo dopo le modifiche.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --mcp-config
```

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

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | Risultato |
| --- | --- |
| `guard_preflight` | Controlla la disponibilità prima delle modifiche. |
| `guard_start` | Scegli e conferma la cartella. Attendi `"snapshot": "complete"`. |
| `guard_finish` | Concludi sullo stesso server e controlla le modifiche in Guard. Nessuna modifica viene annullata. |
| `guard_set_goal` | ID scheda MCP · [`subject`](#g-goal) |

### guard_set_goal

[Obiettivo segnalato dall'agente](#g-goal) · `target` · `subject`

ID scheda MCP · `0123456789abcdef01234567` · Moonpost

```jsonl
{"goal":"search","subject":"landingReserve","target":"session"}
{"goal":"test","subject":"landingReserve","target":"0123456789abcdef01234567"}
{"goal":"clear","target":"0123456789abcdef01234567"}
```

Se compare `"ready": false`, verifica l’app Guard firmata, lo spazio e le registrazioni attive prima di riprovare. Dopo una disconnessione, verifica l’istantanea iniziale in Guard. Per Veil è sufficiente `veil_start`.

I client possono inoltrare i risultati. Non includere segreti negli argomenti.

Le impostazioni valgono solo per questo server. Controlla separatamente gli altri permessi del client per i file e la shell.

### Se manca uno strumento

Cambia gli argomenti nella voce esistente senza aggiungere altri server. Riavvia il client e verifica gli strumenti. Controlla il percorso dell’eseguibile dopo gli aggiornamenti. Per disconnetterti, elimina la voce e riavvia il client.

![Riepilogo del comando](../media/it/command.png)

<a id="offline"></a>

## Modalità offline

Apri **Impostazioni → Privacy** per vedere cosa viene memorizzato sul tuo Mac, quando l'app si connette e come controllare la versione installata. Attiva il **modalità offline** per sospendere i controlli aggiornamenti, i download, le verifiche di integrità remote e il feedback. Puoi comunque verificare la firma locale. Guard sospende anche il ricaricamento della lista dei pericoli, le query IP e le nuove connessioni tramite il suo tunnel gestito.

Attivarlo separatamente in ogni app. Non isola altri agenti, browser o servizi del sistema. Disattivarlo per ricevere nuovi aggiornamenti.

![Modalità offline](../media/it/privacy.png)

<a id="cancel"></a>

## Controlla un compito in esecuzione

- L'elaborazione e il ripristino del punto di snapshot mostrano lo step attuale e il tempo trascorso. È possibile annullare l'operazione o premere Esc prima che il ripristino inizi. Guard conclude il commit del diario o il ripristino di un file appena avviato.
- Un avvio protetto del CLI o dell'MCP richiede una base completa e una decisione locale entro 90 secondi. Un chiamante disconnesso perde la richiesta in sospeso.
- L'annullamento di un'attesa di Time Machine restituisce il controllo a Guard. Il backup può proseguire in macOS. Gli altri agenti mantengono le proprie registrazioni.

Controlla le attività in corso prima di uscire. Riapri Guard a mano per riprendere la protezione. Autorizza l’accesso al portachiavi nella finestra principale prima di richiedere riepiloghi del registro.

![Storico di Guard](../media/it/archive.png)

<a id="release"></a>

## Note di rilascio

[Note di rilascio · v0.25.1.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)

[Segui il lavoro](#pulse) · In **Tutti i gruppi**, attiva **Attivo solo** per vedere i rami attivi e i nodi superiori. Sposta la finestra sul monitor desiderato e apri una scheda a schermo intero. Esc torna alla vista precedente. **Riduci nella barra** mantiene attivo il monitoraggio. Fai clic sul gruppo ridotto o scegli **Ripristina tutto**.

[Riepilogo del comando · Connessione di rete](#g-command) · Apri la scheda RTK o bash per vedere il comando sintetizzato e il nome del test, se disponibile. I puntini indicano argomenti nascosti. Verifica PID e protocollo della connessione. Una corrispondenza di indirizzo e porta o una richiesta simultanea al modello è solo un indizio sul motivo del traffico. Disattiva **Mostra i dettagli delle attività in Agent Pulse** prima di condividere lo schermo.

[Replay](#replay) · Imposta A e B dai segnalibri. In **Confrontare → File**, fai clic su un evento di file per raggiungerlo anche senza istantanea. Il conteggio dei rischi e il rapporto seguono l’intervallo. Per confrontare i contenuti servono istantanee. I filtri non limitano il ripristino ai file visibili.

[Strumenti MCP](#mcp-tools) · `guard_set_goal` · `subject` · `target`

### Installa


Usa l'ID Developer DMG su Apple Silicon con macOS 14 o successivo. Termina prima le registrazioni. L'app mostra 0.25.1. Il download utilizza la versione a quattro parti 0.25.1.0 per aggiornamenti automatici. Verifica l'immagine nella cartella di download con il file di checksum accanto.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.1.0-arm64-DeveloperID.dmg.sha256
```

Verifica lo spazio libero e l'ampiezza della copia di sicurezza dopo l'installazione. Un log di attività non può ripristinare un file.

![Replay · Confrontare](../media/it/interval.png)
