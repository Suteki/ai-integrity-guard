# AI Integrity Guard 0.24.2.1

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · **Italiano** · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[Guida utente](https://suteki.github.io/ai-integrity-guard/0.24.2.1/it/)** · [README](README.it.md)

AI Integrity Guard per macOS tiene traccia delle operazioni degli agenti di programmazione basati sull’IA e consente di annullare le modifiche indesiderate ai file.

## Novità di 0.24.2.1

- Riproduci un intervallo registrato, aggiungi un segnalibro a un avviso e confronta le versioni disponibili dei file. Un nuovo resoconto riepiloga il periodo.
- Osserva più agenti sullo stesso schermo, raggruppa i processi per app e sposta la panoramica su un secondo monitor. Nuove palette, motivi e opzioni di contrasto rendono la mappa più leggibile.
- Riaprendo Guard torni alla finestra esistente. Puoi annullare l’aggiornamento della cronologia e controllare le registrazioni attive prima di uscire. Ricollegando Codex mantieni la scelta di protezione automatica.

## Controlli di sicurezza e privacy

**Test** · 393 superati · 5 saltati

**Sicurezza e privacy** · 8/8 · `guard-privacy-0.24.2.1.zip`

## Segui una sessione

- Connettiti a Codex, Antigravity, Gemini CLI o Claude Code. Usa Protected Run per un comando personalizzato.
- In Agent Pulse, segui i processi, gli strumenti e le connessioni. Verifica competenze segnalate e attività sospette. Confronta l'uso dei token segnalato e le stime RTK.
- Chiedi prima di effettuare una chiamata a una rete supportata o blocca un destinatario. Le regole riguardano gli hook supportati e il tunnel HTTPS gestito. Questa versione non include un filtro di rete del sistema.
- Prevedi un rollback su una o più sessioni, esporta un rapporto in formato PDF o TXT, o integra con Veil per monitorare una copia nascosta.

## Controlla un compito in esecuzione

- L'elaborazione e il ripristino del punto di snapshot mostrano lo step attuale e il tempo trascorso. È possibile annullare l'operazione o premere Esc prima che il ripristino inizi. Guard conclude il commit del diario o il ripristino di un file appena avviato.
- Un avvio protetto del CLI o dell'MCP richiede una base completa e una decisione locale entro 90 secondi. Un chiamante disconnesso perde la richiesta in sospeso.
- L'annullamento di un'attesa di Time Machine restituisce il controllo a Guard. Il backup può proseguire in macOS. Gli altri agenti mantengono le proprie registrazioni.

## Provalo

Con [Moonpost](examples/moonpost-guard.zip) puoi seguire cinque modifiche ai file e annullarne solo due. La guida spiega anche le regole per le destinazioni, le abilità segnalate e il passaggio a Veil.

## Lingue

L'interfaccia, gli avvisi, i report, le guide e i demo di Moonpost sono disponibili in tutti i 15 linguaggi. Usa i collegamenti nella parte superiore di questa pagina per cambiare lingua.

## Installa

Usa l'ID Developer DMG su Apple Silicon con macOS 14 o successivo. Termina prima le registrazioni. L'app mostra 0.24.2.1. Il download utilizza la versione a quattro parti 0.24.2.1 per aggiornamenti automatici. Verifica l'immagine nella cartella di download con il file di checksum accanto.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

Verifica lo spazio libero e l'ampiezza della copia di sicurezza dopo l'installazione. Un log di attività non può ripristinare un file.
