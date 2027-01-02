# AI Integrity Guard · 0.24.2.1

[Benutzerhandbuch](https://suteki.github.io/ai-integrity-guard/0.24.2.1/de/) · [Für Mac laden](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)


### Erste Schritte

- [Überblick](#overview)
- [Installiere Guard und prüfe den Schutz](#install)
- [Arbeiten mit Coding-Agenten](#cases)
- [Grenzen der Wiederherstellung](#limits)

### Beispielprojekt

- [Behalte die Route und stelle die Treibstoffreserve wieder her](#moonpost)

### Anleitungen

- [Automatischer Agentenschutz](#g-connect)
- [Geschützter Start](#g-run)
- [Aktivitätsverlauf](#g-activity)
- [Verfolge die Arbeit der Agenten](#pulse)
- [Wiedergabe](#replay)
- [Sitzungsverlauf](#g-history)
- [Wiederherstellungspunkte](#g-points)
- [Guard-Verlauf](#g-storage)
- [Agent Firewall](#g-rules)
- [Entscheide, welche Anfragen du zulässt](#firewall)
- [Skills](#g-skills)
- [Statistik](#g-reports)
- [Isolation](#g-isolation)
- [Systemprüfung](#g-recovery)
- [Verbinde Guard mit Veil](#connected)
- [Bereite die Wiederherstellung vor](#recovery)

### Referenz

- [Tastenkürzel und Einstellungen](#shortcuts)
- [Bedienungshilfen](#accessibility)
- [Terminal und MCP](#terminal)
- [CLI-Referenz](#cli-reference)
- [MCP-Werkzeuge](#mcp-tools)
- [Offlinemodus](#offline)
- [Steuere laufende Aufgaben](#cancel)
- [Versionshinweise](#release)

<a id="overview"></a>

## Überblick

**AI Integrity Guard** ist eine macOS-App, die dir zeigt, was KI-Agenten beim Programmieren tun. Unerwünschte Änderungen an Dateien kannst du gezielt rückgängig machen.

Vor dem Start eines Agenten kann Guard einen lokalen Schnappschuss deines Projekts erstellen. Während der Sitzung siehst du, welche Dateien der Agent ändert, welche Werkzeuge er aufruft und wohin er Verbindungen aufbaut. Vergleiche die Änderungen aus einer oder mehreren Sitzungen und stelle nur die ausgewählten Dateien wieder her.

Guard funktioniert eigenständig. Zusammen mit [Veil](https://suteki.github.io/veil/0.24.2.1/de/) kannst du auch die Arbeit an einer maskierten Kopie deines Codes überwachen.

[GateCheck](https://github.com/Suteki/gatecheck) prüft die Sicherheitseinstellungen von macOS, DNS und Git-Repositories, ohne Änderungen vorzunehmen.

![Von Kiro und fünf Agenten bis zur Auswahl von zwei Dateien und dem Wiederherstellungsprotokoll](../media/de/moonpost.gif)

*Moonpost, Flug MP-07. Die Aufnahmen zeigen die echte Oberfläche von Guard mit fiktiven Agenten und simuliertem Netzwerkverkehr. Die Demo ändert fünf Dateien auf der Festplatte und setzt zwei davon zurück. CPU-Auslastung, Kontingente und Tokenzahlen sind Beispielwerte.*

<a id="install"></a>

## Installiere Guard und prüfe den Schutz

[Für Mac laden · 0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

Ein erneuter Start führt zum aktiven Fenster desselben macOS-Kontos. CLI und MCP können parallel laufen.

Öffne zum Ändern der Sprache die **Einstellungen** und wähle oben rechts das Menü mit dem Globus.

![Einstellungen](../media/de/appearance.png)

1. Öffne das signierte und notarisierte DMG auf einem Mac mit Apple-Chip und macOS 14 oder neuer. Ziehe **AI Integrity Guard** in den Ordner „Programme“ und starte die App von dort. Verwende nur eine aktive Kopie. Beende laufende Aufzeichnungen, bevor du die App ersetzt.

   ![1 · AI Integrity Guard](../media/de/welcome.png)

2. Verbinde deinen Client unter **Einstellungen → Schutz**. Codex Desktop und CLI, Antigravity, Gemini CLI und Claude Code unterstützen Hooks. Prüfe und bestätige bei Bedarf die Hooks im Client und starte anschließend eine neue Sitzung. Für andere Werkzeuge wähle **Geschützter Start** und gib den Befehl an.

   ![2 · Automatischer Agentenschutz](../media/de/protection.png)

3. Öffne **Systemprüfung** und starte mit entbehrlichen Dateien den **Wiederherstellungstest**. Prüfe Projektordner, Speicherreserve und Aufzeichnungsstatus. Ein eingerichteter Hook allein belegt noch keinen Schnappschuss.

   ![3 · Systemprüfung](../media/de/health.png)

[Verbundene Agenten](../media/de/protection.png) · [Sitzungsverlauf](../media/de/history.png) · [Live-Aktivität](../media/de/activity.png)

<a id="cases"></a>

## Arbeiten mit Coding-Agenten

**Codex ist sichtbar. Kann ich die nächste Änderung rückgängig machen?** Prüfe die [Verbindung zum Agenten](../media/de/protection.png) und beginne einen neuen Chat im Projektordner. Warte auf den fertigen Schnappschuss dieses Ordners. Fehlt Platz, verschiebe die Aufgabe. Später freigegebener Speicher bringt den Ausgangszustand nicht zurück.

![Automatischer Agentenschutz](../media/de/protection.png)

**Zwei Agenten und ich haben dasselbe Projekt bearbeitet.** Wähle beide Läufe im [Sitzungsverlauf](../media/de/history.png). Lass `config.json` abgewählt, um deine Änderungen zu behalten. Prüfe in der Vorschau, ob nur die generierten Dateien zurückgesetzt werden.

![Sitzungsverlauf](../media/de/history.png)

**Ein neuer Skill kontaktiert einen unbekannten Host.** Lehne die Anfrage ab, falls Guard nachfragt. Prüfe [Quelle und Aufrufer des Skills](../media/de/skills.png) und vergleiche den Host mit dem erwarteten Dienst. Eine gemeinsam genutzte IP verrät nicht, wer die Anfrage ausgelöst hat.

![Skills](../media/de/skills.png)

**Über Nacht ist der Tokenverbrauch gestiegen.** Wähle den Tag in der [Statistik](../media/de/statistics.png) und vergleiche Agenten und Modelle. Entfällt der Anstieg auf Eingaben aus dem Cache, prüfe die tatsächlichen Kosten beim Anbieter.

![Statistik](../media/de/statistics.png)

<a id="limits"></a>

## Grenzen der Wiederherstellung

- Prüfe für das richtige Projekt die Meldung **Schnappschuss bereit**. Bei Platzmangel, fehlenden Rechten oder einem nicht erreichbaren Ordner kann nur ein Aktivitätsprotokoll vorliegen. Bewahre ein unabhängiges Backup auf.
- Ein Schnappschuss kann versteckte Dateien und Zugangsdaten enthalten. Schütze exportierte Archive. Lies Berichte vor der Weitergabe. Beim Löschen des Verlaufs können benötigte Dateiversionen verloren gehen.
- Änderungen anderer Prozesse im selben Ordner können im Vergleich erscheinen. Das Zurücksetzen kann keine hochgeladenen Daten zurückholen, entfernte API-Aufrufe rückgängig machen oder den gesamten Mac wiederherstellen.
- Eine Verbindung kann viele Anfragen übertragen. Verschlüsselter Verkehr, Unterprozesse und Werkzeuge außerhalb unterstützter Hooks sind unter Umständen nur teilweise sichtbar. Nutze ein isoliertes Gastsystem, wenn der Zugriff auf das Original ausgeschlossen sein muss.

![Nur Protokoll · Kein Schnappschuss](../media/de/space.png)

<a id="moonpost"></a>

## Behalte die Route und stelle die Treibstoffreserve wieder her

In der Moonpost-Demo verbessert ein Agent die Lieferroute. Gleichzeitig senkt er die Treibstoffreserve und lässt eine Debug-Datei zurück. Behalte die neue Route und mache die beiden unerwünschten Änderungen rückgängig.

[Lade Moonpost](../examples/moonpost-guard.zip) und entpacke das Archiv in einen neuen Ordner. Du brauchst kein Konto bei einem KI-Anbieter. Die beiliegende README erklärt den Kopierbefehl.

1. Drücke **⌘N**, wähle nur `Moonpost/Before`, dann **Eigener Befehl** und gib die folgende Zeile ein.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

![1 · Geschützter Start](../media/de/launch.png)

2. Klicke auf **Start vorbereiten**. Prüfe den Pfad und den ersten Schnappschuss. Klicke auf **Ausführen**. Öffne die [Sitzung](../media/de/session.png) und prüfe den [Dateivergleich](../media/de/files.png). Es gibt 48 Pakete und drei Stopps, aber nur noch 5 % Reserve.

   ![2 · Sitzungsverlauf · Moonpost](../media/de/session.png) ![2 · Dateien → Vorher / Nachher / Unterschiede](../media/de/files.png)

3. Markiere nur `flight.json` und `debug.trace`. Wähle **Vorschau vor dem Zurücksetzen… → Sicher**. Eine Datei sollte ersetzt und eine gelöscht werden. Brich ab, falls andere Pfade erscheinen.

   ![3 · Vorschau im sicheren Modus mit einem Austausch und einer Löschung](../media/de/rollback.png)

4. Klicke auf **Zurücksetzen · 2**. Prüfe das [Protokoll](../media/de/result.png). Die Reserve liegt wieder bei 20 %, die Debug-Datei ist entfernt. Route, Karte und Test bleiben erhalten.

   ![4 · Sitzungsverlauf · Moonpost](../media/de/result.png)

Auch in [Agent Pulse](../media/de/batch.png) kannst du zusammengehörige Änderungen während der Arbeit prüfen. Wähle im **Sitzungsverlauf** mehrere Sitzungen für eine gemeinsame Vorschau aus. Der sichere Modus überspringt Konflikte, Lücken und Änderungen mit unklarer Zuordnung. Prüfe Überschneidungen, bevor du eine andere Richtlinie wählst. Lege vor der Arbeit mit mehreren Agenten einen Wiederherstellungspunkt an.

![Sitzungen auswählen → Änderungen anzeigen → Wiederherstellungsvorschau](../media/de/batch.png)

<a id="g-connect"></a>

## Automatischer Agentenschutz

**Einstellungen → Schutz → Automatischer Agentenschutz** · Für verbundene Agenten standardmäßig aktiv. Entferne das Häkchen, um automatische Aufzeichnung und Adressprüfung zu pausieren. Die Auswahl bleibt beim erneuten Verbinden erhalten.

![Einstellungen → Schutz → Automatischer Agentenschutz](../media/de/paused.png)

Teste die Verbindung zuerst in einem Wegwerfprojekt. Bitte den Agenten, nur `check.txt` zu erstellen, und öffne den passenden Eintrag in Guard.

1. **Einstellungen → Schutz → Automatischer Agentenschutz → Verbinden** (⌘,). Verbinde die gewünschten Clients und beginne eine neue Sitzung.

2. **Kanal prüfen**. Dieser Test prüft nur die Verbindung und erstellt keinen Schnappschuss.

   ![1–2 · Automatischer Agentenschutz](../media/de/protection.png)

3. Prüfe vor der Arbeit am echten Projekt den Status **Schnappschuss bereit**.

   ![3 · Schnappschuss bereit](../media/de/session.png)

### Client

- **Codex Desktop / CLI** · Bestätige die Guard-Befehle unter Hooks. Die Aufzeichnung reicht von der Eingabe bis zur gemeldeten Fertigstellung.
- **Antigravity** · Mehrere Modellaufrufe können zu derselben Aufzeichnung gehören. Warte auf das Ende der Hauptanfrage.
- **Gemini CLI** · Kontrolliere Anfang und Ende des Agentenschritts oder das Sitzungsende.
- **Claude Code** · Prüfe die Eingabe und das Ereignis für Stopp, Fehler oder Sitzungsende.

**Nur Protokoll · Kein Schnappschuss**. Prüfe die Speicherreserve oder wähle einen kleineren Ordner. Ein Protokoll allein reicht für die Wiederherstellung nicht aus.

![Nur Protokoll · Kein Schnappschuss](../media/de/space.png)

**Trennen**. Trenne den Client erst, wenn die laufende Aufgabe beendet ist.

<a id="g-run"></a>

## Geschützter Start

Wähle einen leeren Ordner außerhalb des Repositorys. Führe `touch check.txt` einmal aus. Genau eine neue Datei sollte erscheinen.

1. **⌘N → Ordner wählen → Eigener Befehl**. Wähle einen nichtinteraktiven Befehl ohne Kennwörter und Schlüssel.

   ![1 · Geschützter Start](../media/de/launch.png)

2. **Weiteren Ordner schützen**. Prüfe versteckte Dateien und zusätzliche Ordner.

   ![2 · Weiteren Ordner schützen](../media/de/folders.png)

3. **Start vorbereiten → Ausführen** → Dateien → Unterschiede

   ![3 · Dateien → Vorher / Nachher / Unterschiede](../media/de/files.png)

**Einstellungen → Integrationen → Eigenen Agenten hinzufügen**. Wähle die ausführbare Datei des Agenten. Ein gemeinsamer Interpreter wie Node.js kann auch fremde Prozesse erfassen.

**Cursor / GitHub Copilot** · **Integrationen → Ereigniseinstellungen kopieren**. Prüfe den Ausschnitt und übernimm die passenden Einträge in die Clienteinstellungen. Kopieren allein ändert nichts. Ereignisse allein liefern keinen Schnappschuss.

![Einstellungen → Integrationen → Eigenen Agenten hinzufügen](../media/de/integrations.png)

**Einstellungen → Überwachung → Agentenprozesse im Hintergrund erkennen**. Ordnerereignisse zeigen nicht, wer eine Datei geändert hat. Erstelle vor Änderungen einen Wiederherstellungspunkt.

![Einstellungen → Überwachung → Agentenprozesse im Hintergrund erkennen](../media/de/monitoring.png)

<a id="g-activity"></a>

## Aktivitätsverlauf

Ein Prozess liest eine Datei, während ein anderer Daten sendet. Prüfe zuerst, wer die beiden Prozesse gestartet hat.

1. **⇧⌘L → Agent Pulse → Baum**. Suche nach der PID und öffne den untergeordneten Knoten. Prüfe Elternprozess und Laufzeit.

   ![1 · Agent Pulse](../media/de/tree.png)

2. **Ressourcen**. Die Summen pro Agent enthalten untergeordnete Prozesse. Die Balken beziehen sich auf den höchsten Wert der jeweiligen Spalte.

   ![2 · Ressourcen](../media/de/resources.png)

3. **Ziele**. Pfeile zeigen die Richtung des Datenverkehrs. Eine gemeinsame Adresse belegt keine Kommunikation zwischen Agenten.

   ![3 · Ziele](../media/de/destinations.png)

4. **⇧⌘A → Aktivitätsverlauf → 15 Min. → Pausieren**. Nur die Anzeige pausiert. Die Aufzeichnung läuft weiter.

5. **Nur markierte Einträge anzeigen** · Pfad, Agent oder Adresse

   ![4–5 · Aktivitätsverlauf](../media/de/activity.png)

**Netzwerk → Diagnose für diesen Lauf** · Empfangen / Gesendet / Verbindungen / Integrationsanfragen

![Netzwerk → Diagnose für diesen Lauf](../media/de/session.png)

<a id="pulse"></a>

## Verfolge die Arbeit der Agenten

![Agent Pulse](../media/de/tree.png)

Öffne in **Agent Pulse** einen Knoten. Dort siehst du den übergeordneten Prozess, die beobachteten Aktivitäten, die Dauer und verfügbare Datei- oder Netzwerkdetails. In der Demo delegiert Kiro über RTK und einen Anonymisierungsdienst an Codex, Antigravity, Claude Code und zwei lokale Agenten namens Qwen3 und Qwen4. Die Übung zum Herunterladen führt einen einzelnen lokalen Befehl aus.

![Agent Pulse · PID](../media/de/processes.png) ![Agent Pulse · Verfolge die Arbeit der Agenten](../media/de/board.png)


- Vergleiche den [Ressourcenverbrauch](../media/de/resources.png) der Prozesse. Die Zeitachse zeigt parallele Aufgaben. Unter „Ziele“ kannst du Verbindungen gruppieren. Blende ungenutzte Ansichten in den Einstellungen aus.

![Ressourcen](../media/de/resources.png) ![Agent Pulse · Aktivitätsverlauf](../media/de/timeline.png) ![Ziele](../media/de/destinations.png) ![Tastenkürzel und Einstellungen](../media/de/views.png)

- Filtere den Kalender in der [Statistik](../media/de/statistics.png) nach Agent und Modell. Die Farbe zeigt den aktivsten Agenten, die Intensität die gemeinsame Aktivität. Vergleiche Eingabe-, Cache- und Ausgabetokens sowie die gemeldeten Kontingente. Guard schätzt die RTK-Einsparung anhand verfügbarer Messungen. Fehlt ein Wert, liegt keine Messung vor.

![Statistik](../media/de/statistics.png)

- Prüfe [auffällige Aktivitäten](../media/de/suspicious.png) und [Skills](../media/de/skills.png). Sieh genauer hin, wenn ein Download direkt an einen Interpreter geht. Prüfe vor dem Entfernen eines Skills die Quelle, die Dateien und den Aufrufer. Eine Warnung allein belegt keine böse Absicht.

![Sicherheit → Aktivität](../media/de/suspicious.png) ![Skills](../media/de/skills.png)

<a id="replay"></a>

## Wiedergabe

**Alle Gruppen → Nach App** · Vergleiche alle Gruppen oder fasse Prozesse nach App zusammen. Zwei PIDs können zum selben Chat gehören.

![Agent Pulse · Verfolge die Arbeit der Agenten](../media/de/board.png)

**⌥⌘L** · **Im Vollbild beobachten** · Verschiebe das Fenster zuerst auf den gewünschten Bildschirm. Mit Esc kehrst du zurück.

### Agent Pulse → Karte → Wiedergabe

Wähle Agent, Projekt und Kanäle. Klicke in die Zeitleiste oder drücke bei fokussierter Zeitleiste ← und →. Die Leertaste startet oder pausiert die Wiedergabe. Die Position bleibt beim Ansichtswechsel erhalten.

![Wiedergabe](../media/de/replay.png)

**Bei Risiken pausieren** · Pausiert die Wiedergabe bei einem markierten Ereignis. Die Aufzeichnung läuft weiter.

**Lesezeichen hinzufügen → Lesezeichen** · Speichere das aktuelle Ereignis und rufe es über das benachbarte Menü auf. Beim Löschen des Verlaufs gehen Lesezeichen verloren.

![Wiedergabe](../media/de/clock.png)

### Ausgewähltes Intervall

**Vergleichen → Ereignisse** · Setze A und B oder ziehe mit gedrückter Umschalttaste. Ereignisfilter begrenzen die Liste. Vergleiche den ersten und letzten verfügbaren Snapshot im Zeitraum. Die Differenz belegt weder Urheber noch Zeitpunkt der Änderung.

**Vergleichen → Schnappschüsse → Wiederherstellungsvorschau** · Wähle im Hauptfenster vollständige Sitzungen mit beiden Snapshots. Ereignisfilter begrenzen die Dateien nicht. Prüfe die Pfade und entferne unerwünschte Häkchen vor der Bestätigung. Guard überspringt Konflikte.

![Vergleichen → Ereignisse](../media/de/interval.png)

**Bericht** · Exportiere den gewählten oder sichtbaren Zeitraum als PDF oder TXT.

![Statistik · PDF](../media/de/summary.png)

<a id="g-history"></a>

## Sitzungsverlauf

Wenn zwei Agenten `route.json` geändert haben, halte beide an und sichere eigene Änderungen separat.

1. **⌘2 → ⌘F** · Projekt, Datei, Agent oder PID. Sitzungen ohne Schnappschüsse stehen im Protokoll. Sie können nicht bestätigen, dass die Dateien unverändert geblieben sind.

   ![1 · Sitzungsverlauf](../media/de/history.png)

2. **Änderungskarte** → `route.json`

   ![2 · Änderungskarte](../media/de/session.png)

3. **Dateien → Vorher / Nachher / Unterschiede**. Prüfe, ob die spätere Fassung eine Änderung enthält, die du behalten willst.

   ![3 · Dateien → Vorher / Nachher / Unterschiede](../media/de/files.png)

4. **Sitzungen auswählen → Änderungen anzeigen → Wiederherstellungsvorschau** (⇧⌘R). Wähle beide Läufe. Lösche die Filter und prüfe vor der Bestätigung alle gewählten Pfade einschließlich Löschungen.

   ![4 · Sitzungen auswählen → Änderungen anzeigen → Wiederherstellungsvorschau](../media/de/batch.png)

### Wiederherstellungsvorschau

- **Sicher**. Überspringt Konflikte, Lücken und Änderungen unklarer Herkunft.
- **Änderungen zusammenführen**. Behält kompatible Textänderungen bei. Überspringt Dateien mit ungelösten Konflikten.
- **Vollständige Wiederherstellung**. Setzt die Pfade jedes Projekts auf den Beginn der frühesten ausgewählten Sitzung zurück. Neuere Arbeit kann dabei verloren gehen.

![Sitzungsverlauf](../media/de/rollback.png)

**Zurücksetzen rückgängig machen**. Öffne den neuen Eintrag der Rücknahme, prüfe den umgekehrten Plan und bestätige ihn. Kontrolliere bei mehreren Projekten jeden Eintrag einzeln.

![Sitzungsverlauf · Moonpost](../media/de/result.png)

<a id="g-points"></a>

## Wiederherstellungspunkte

Sichere den Ausgangszustand vor einer Migration. Nimm das Datum in den Namen auf.

1. **⇧⌘S → Name des Wiederherstellungspunkts → Wiederherstellungspunkt sichern**. Warte, bis keine anderen Prozesse mehr schreiben. Prüfe Ordner und übersprungene Elemente.

   ![1 · Wiederherstellungspunkte](../media/de/point.png)

2. **Wiederherstellungspunkte → Mit dem Mac vergleichen**. Vergleiche nach der Migration die Fassungen und wähle nur die wiederherzustellenden Pfade.

   ![2 · Dateien → Vorher / Nachher / Unterschiede](../media/de/files.png)

3. **Einstellungen → Speicher → Bei laufendem Guard planen → Ordner für Zeitplan wählen**. Wähle ein Intervall und lass Guard laufen.

   ![3 · Einstellungen → Speicher → Daten verwalten](../media/de/storage.png)

4. **Externen Speicher wählen**. Verwende ein unterstütztes Laufwerk mit mindestens der Kapazität des internen Speichers. Lass es zum Lesen der Versionen angeschlossen.

   ![4 · Externen Speicher wählen](../media/de/drives.png)

**Time Machine-Backup starten**. Richte zuerst in den Systemeinstellungen ein Time Machine-Volume ein. Wiederherstellungspunkte von Guard funktionieren unabhängig davon.

<a id="g-storage"></a>

## Guard-Verlauf

Beende vor dem Wechsel auf einen anderen Mac die Aufzeichnungen und verbinde alle Laufwerke mit gespeicherten Versionen.

1. **Einstellungen → Speicher → Daten verwalten** · Guard-Verlauf

   ![1 · Einstellungen → Speicher → Daten verwalten](../media/de/storage.png) ![1 · Guard-Verlauf](../media/de/archive.png)

2. **Exportieren → Ich habe den Schlüssel gesichert → Ordner wählen und exportieren**. Speichere das Archiv außerhalb des Projekts.

   ![2 · Exportieren → Ich habe den Schlüssel gesichert → Ordner wählen und exportieren](../media/de/export.png)

3. **Importieren → Archiv wählen → Archivschlüssel → Archiv überprüfen**. Bewahre den Schlüssel getrennt vom Archiv auf. Prüfe das Archiv, bevor du den Verlauf löschst.

4. **Importieren**. Importiere nur dein eigenes Archiv. Die Projekte bleiben unberührt.

   ![3–4 · Importieren → Archiv wählen → Archivschlüssel → Archiv überprüfen](../media/de/import.png)

**Alles löschen**. Angeheftete Punkte und verknüpfte Versionen auf angeschlossenen Laufwerken werden ebenfalls gelöscht.

![Alles löschen](../media/de/clear.png)

<a id="g-rules"></a>

## Agent Firewall

Teste die Regel mit einer fiktiven Domain, bevor du über die Dauer einer Freigabe entscheidest.

1. **Sicherheit → Agent Firewall → Intelligenter Schutz**. Nur unterstützte Werkzeugaufrufe und der verwaltete Tunnel sind geschützt.

   ![1 · Agent Firewall](../media/de/firewall.png)

2. **Risikoliste → Nachfragen**. Füge `orbit.example` hinzu. Die Regel gilt auch für `data.orbit.example`.

   ![2 · Risikoliste → Nachfragen](../media/de/threats.png)

3. **Einmal erlauben / Aktuelle Sitzung**. Für einen Aufruf oder eine Verbindung oder bis zum Ende der Runde oder des geschützten Laufs.

   ![3 · Einmal erlauben / Aktuelle Sitzung](../media/de/prompt.png)

4. **Ausnahmen → Widerrufen**. Explizite Sperren haben Vorrang.

   ![4 · Ausnahmen → Widerrufen](../media/de/access.png)

**Regel hinzufügen → Ziel → Port → Dauer** · Für 1 Stunde / Für 24 Stunden

![Regel hinzufügen → Ziel → Port → Dauer](../media/de/firewall.png)

**Risikoliste → Datei** · Importieren / Persönliche Liste exportieren / Vollständige Liste exportieren

**HaGeZi TIF Mini** · Laden → Anwenden → Alle 8 Stunden aktualisieren

![HaGeZi TIF Mini](../media/de/threats.png)

**HTTPS verwalten → Verbindung schließen**. Der Client für einen geschützten Befehl muss einen CONNECT-Proxy mit Authentifizierung unterstützen. Dies kann eine Übertragung unterbrechen. Der Agent kann die Verbindung erneut herstellen.

![HTTPS verwalten → Verbindung schließen](../media/de/connection.png)

**Sperrliste für Agenten → Ordner blockieren**. Der Ordner und sein Inhalt werden ab dem nächsten geschützten Start gesperrt. Die Regeln gelten für alle Agenten bei geschützten Starts. Berechtigungen anderer Apps bleiben unverändert.

![Sperrliste für Agenten → Ordner blockieren](../media/de/blocks.png)

<a id="firewall"></a>

## Entscheide, welche Anfragen du zulässt

![Die fiktive Subdomain fällt unter die Regel für die übergeordnete Domain](../media/de/prompt.png)

Wähle unter **Sicherheit → Agent Firewall** die Option **Intelligenter Schutz** und unter **Sicherheit → Risikoliste** die Option **Nachfragen**. Öffne die [Zielliste](../media/de/threats.png), füge `orbit.example` hinzu und aktiviere die Rückfrage für unterstützte Werkzeugaufrufe. Auch `data.orbit.example` fällt unter diese Regel. Blockiere den Aufruf oder erlaube ihn einmalig, für diese Sitzung oder mit einer gespeicherten Regel. Entferne dauerhafte Ausnahmen, sobald du sie nicht mehr brauchst.

![Agent Firewall](../media/de/firewall.png) ![Risikoliste → Nachfragen](../media/de/threats.png)

- Mit **Überwachung** siehst du Treffer. **Zuerst fragen** fordert dich bei unbekannten Zielen zur Prüfung auf. **Strikter Modus** lässt bei erfassten Anfragen nur ausdrückliche Freigaben zu. Grenze jede Regel auf Host, Port, Agent und Dauer ein. Importiere oder exportiere Listen über **Datei**. Aus einer URL übernimmt Guard nur den Host. Prüfe die optionale HaGeZi-Liste, bevor du sie anwendest oder die automatische Aktualisierung aktivierst.
- Aktiviere für einen kompatiblen geschützten Befehl **HTTPS verwalten**. Der Client muss einen CONNECT-Proxy mit Authentifizierung unterstützen. [Verbindung schließen](../media/de/connection.png) beendet einen verwalteten Datenstrom. Eine Sperrregel verhindert neue Verbindungen im Geltungsbereich. Die Abbildung zeigt einen simulierten Datenstrom.
- Prüfe die [Datei- und Ordnerregeln](../media/de/access.png) separat. Kontrolliere vor dem Start eines Agenten den [aktiven Schutzmodus](../media/de/firewall.png).

![HTTPS verwalten → Verbindung schließen](../media/de/connection.png) ![Ausnahmen → Widerrufen](../media/de/access.png)

**Diese Version enthält keinen systemweiten Netzwerkfilter.** Die Regeln greifen bei unterstützten Client-Hooks und im verwalteten Tunnel. Anderer Verkehr kann passieren. Lass betriebliche Sicherheitssoftware, VPN und Geräteverwaltung aktiviert.

<a id="g-skills"></a>

## Skills

Vergleiche bei einem unbekannten Skript den Skill-Pfad im Ereignis mit den installierten Kopien.

![Skills](../media/de/groups.png)

1. **⇧⌘K → Skills → Bibliothek** · Skills suchen

   ![1 · ⇧⌘K → Skills → Bibliothek](../media/de/library.png)

2. **Sicherheit → Skills → Jetzt prüfen**. Guard prüft Anweisungen und Skripte lokal, ohne sie auszuführen. Prüfe die Markierungen im Kontext. Ein Scan ohne Treffer garantiert keine Sicherheit.

3. **Beim Start scannen**. Klappe eine Warnung auf. Lies die Zeile im Zusammenhang und prüfe übersprungene Dateien.

   ![2–3 · Skills](../media/de/skills.png)

4. **Bibliothek → In den Papierkorb legen**. Warte, bis der Skill inaktiv ist. Das Entfernen betrifft den ganzen Ordner und alle Agenten, die ihn nutzen. Stelle ihn bei Bedarf aus dem Papierkorb wieder her.

   ![4 · ⇧⌘K → Skills → Bibliothek](../media/de/library.png)

**Sicherheit → Aktivität** · Download direkt an einen Interpreter weitergeleitet / Änderungen am Startverhalten oder an Hooks / Adresse auf der Risikoliste

![Sicherheit → Aktivität](../media/de/suspicious.png)

<a id="g-reports"></a>

## Statistik

Vergleiche bei einem Anstieg denselben Tag mit und ohne zwischengespeicherte Eingaben.

1. **⇧⌘U → Agenten und Modelle → Ohne Cache**. Wähle im Kalender „Sitzungen“ für Quellen ohne Tokenzahlen.

2. **Aktivitätskalender → Täglich / Wöchentlich / Kumuliert** · Rangliste anzeigen

3. **Datenquellen und Kontingente**. Kontingente sind unabhängig vom ausgewählten Zeitraum.

   ![1–3 · Statistik](../media/de/statistics.png)

4. **Bericht → Berichtsinhalt → Diagramme anzeigen → PDF / TXT**

   ![4 · Statistik · PDF](../media/de/summary.png)

**Übersicht → Bericht → Vollständiger Bericht**. Wähle einzelne Abschnitte oder den vollständigen Bericht. Prüfe die Vorschau vor der Weitergabe.

![Statistik · TXT](../media/de/text.png)

<a id="g-isolation"></a>

## Isolation

Plane Platz für eine virtuelle Festplatte mit 64 GiB und ihre Arbeitskopie ein. Nutze ein Testprojekt ohne Geheimnisse.

1. **Isolation → Aus IPSW erstellen → Leerer Ordner → Basissystem einrichten**. Installiere deine Werkzeuge und fahre das Gastsystem herunter.

2. **Projekt wählen → Separate Kopie starten**. Prüfe versteckte Dateien in `Input`. Starte den Agenten im Gastsystem. Speichere Ergebnisse unter `Export/Project` oder `Export/Other` und fahre das Gastsystem herunter.

   ![1–2 · Isolation → Aus IPSW erstellen → Leerer Ordner → Basissystem einrichten](../media/de/isolation.png)

3. **Auswahl prüfen → Nur Projektdateien**. Prüfe relative Pfade und Importplan vor der Bestätigung.

4. **Alle Änderungen → Ziel für weitere Ergebnisse wählen**. Wähle für zusätzliche Ergebnisse einen separaten Ordner.

   ![3–4 · Auswahl prüfen → Nur Projektdateien](../media/de/guest-import.png)

<a id="g-recovery"></a>

## Systemprüfung

Wenn für einen Agenten kein brauchbarer Schnappschuss vorliegt, kontrolliere den Schutz vor der nächsten Anfrage.

1. **Einstellungen → Systemprüfung → Schutzbewertung · 24 Stunden**. Anteil der abgeschlossenen automatischen Aufzeichnungen mit vollständigen Schnappschüssen.

2. **Wiederherstellungstest**. Der Test verwendet ein temporäres Projekt. Ein erfolgreicher Test prüft keine früheren Schnappschüsse.

3. **Verlauf und Schlüsselbund**. Prüfe den Zugriff auf Schlüssel und Protokoll.

   ![1–3 · Systemprüfung](../media/de/health.png)

4. **Diagnosedaten exportieren**. Nur Prüfergebnisse und Zählerstände. Keine Pfade, Dateiinhalte oder Schlüssel.

   ![4 · JSON · Systemprüfung](../media/de/diagnostics.png)

**Einstellungen → Systemprüfung → Erscheinungsbild exportieren / Erscheinungsbild importieren**

<a id="connected"></a>

## Verbinde Guard mit Veil

Bereite in Veil eine maskierte Kopie vor, aktiviere den Schutz durch Guard und überprüfe die Sitzung in Agent Pulse. [Prüfe die Übergabe](../media/de/handoff.png) auf gemeldete Befehle, Zugriffsversuche auf das Original und Ablehnungen. Das separate Codex-Beispiel enthält drei Befehle, einen Zugriffsversuch und eine gemeldete Ablehnung. Die Zählung hängt von den Pfaden ab, die der Client meldet. Prüfe in Veil die wiederhergestellten Namen und sichere den Vorschlag separat. Du entscheidest, was du im eigenen Repository eincheckst.

![AI Integrity Guard · Agent Pulse](../media/de/handoff.png)

<a id="recovery"></a>

## Bereite die Wiederherstellung vor

Sichere vor einer langen Aufgabe unter **Wiederherstellungspunkte** den Zustand eines Ordners. Prüfe unter **Einstellungen → Speicher** die Aufbewahrungsdauer und den freien Platz oder wähle ein externes Laufwerk. Für geplante Schnappschüsse muss Guard laufen. Ein Time Machine-Backup bietet eine unabhängige Wiederherstellungsmöglichkeit.

![Wiederherstellungspunkte](../media/de/point.png) ![Einstellungen → Speicher → Daten verwalten](../media/de/storage.png)

Exportiere den verschlüsselten Verlauf über **Daten verwalten…**. Bewahre den Schlüssel getrennt auf und prüfe das Archiv, bevor du Daten löschst. Importiere nur vertrauenswürdige Archive. Wähle für einen Bericht die benötigten Abschnitte aus, statt den ganzen Verlauf weiterzugeben.

![Guard-Verlauf](../media/de/archive.png) ![Daten verwalten…](../media/de/export.png)

<a id="shortcuts"></a>

## Tastenkürzel und Einstellungen

Diese Kürzel gelten in der App. Schließe zuerst offene Dialoge. Die Suche erfasst die aktuelle Liste.

- `⌘,` · Einstellungen
- `⌘1` · Übersicht
- `⌘2` · Sitzungsverlauf
- `⌘N` · Geschützter Start
- `⇧⌘S` · Wiederherstellungspunkt erstellen
- `⌥⌘G` · Schutzzentrale
- `⌥⌘L` · Agentenübersicht in separatem Fenster öffnen
- `⇧⌘L` · Agentenkarte
- `⇧⌘A` · Aktivitätsverlauf
- `⇧⌘U` · Statistik
- `⇧⌘K` · Skills

![Tastenkürzel und Einstellungen](../media/de/views.png)

### Einstellungen → Erscheinungsbild

System · Hell · Dunkel · MIL

![Einstellungen → Erscheinungsbild](../media/de/appearance.png)

### AI Integrity Guard → Nach Updates suchen…

Beende laufende Aufgaben und sichere deine Arbeit vor dem Update. Öffne die App erneut aus „Programme“ und prüfe die Version.

![AI Integrity Guard → Nach Updates suchen…](../media/de/updates.png)

### AI Integrity Guard → Feedback senden…

Nenne Version, Schritte und erwartetes Ergebnis. Entferne vor dem Senden private Pfade, Schlüssel und Projekttext.

![AI Integrity Guard → Feedback senden…](../media/de/feedback.png)

<a id="accessibility"></a>

## Bedienungshilfen

**Einstellungen → Erscheinungsbild → Bedienungshilfen** · Wähle ein Farbsehprofil oder den Monochrommodus. Aktiviere Formen und erhöhe den Kontrast. Jede App hat eigene Einstellungen.

![Bedienungshilfen](../media/de/appearance.png)

**Farbpalette**

- Protanopie · Rot

- Deuteranopie · Grün

- Tritanopie · Blau

- Monochrom

- Formen und Muster verwenden

- Kontrast erhöhen

<a id="terminal"></a>

## Terminal und MCP

Verwende das Programm, zu dem der aktive Kanal gehört. Diese Befehle prüfen Registrierung, Speicher und Wiederherstellung.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

![CLI · --help](../media/cli.png)

Öffne **Einstellungen → Systemprüfung → MCP einrichten**, wähle den Client und prüfe die Konfiguration. Starte den Client neu und rufe `guard_status` auf. Aktiviere für `guard_preflight` die Option **Geschützte Aufgaben mit Freigabe** und starte den Client neu. Ein geschützter Start erfordert einen vollständigen Schnappschuss und deine Freigabe innerhalb von 90 Sekunden. Die Berichtsvorschau bietet PDF und TXT an.

![Systemprüfung](../media/de/health.png) ![AI Integrity Guard · MCP](../media/de/mcp.png)

<a id="cli-reference"></a>

## CLI-Referenz

Führe die Beispiele im Terminal aus. Ersetze Platzhalter in Großbuchstaben durch eigene Werte. Setze Pfade mit Leerzeichen in Anführungszeichen.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --version
"$guard" --help
"$guard" --activity "Claude Code"
"$guard" --usage
```

![CLI · --help](../media/cli.png)

| Befehl | Ergebnis |
| --- | --- |
| `--version` · `--help` | Installierte Version und gültige Argumente prüfen. |
| `--status` | Kanal, Hooks und Speicherplatz. Verwende bei `mismatch` die laufende Kopie. |
| `--health-json` | Aktive Aufzeichnungen und Abdeckung durch Snapshots. Das Journal kann Schlüsselbundzugriff erfordern. |
| `--activity [AGENT]` | Abgeschlossene automatische Aufzeichnungen, die in den letzten 24 Stunden begonnen haben. Fehlende Bytewerte bedeuten, dass keine Messung vorliegt. |
| `--usage` | Heutige Tokens, aktive Sitzungen und zwischengespeicherte Kontingente. |
| `--recovery-test` | Wiederherstellung mit temporären Dateien testen. |
| `--report pdf NEW_FILE` · `--report txt NEW_FILE` | Zusammenfassung in einer neuen Datei speichern. |
| `--mcp-config [--with-journal] [--workflow]` | Clientkonfiguration ausgeben. Starte den Client nach Änderungen neu. |
| `--mcp [--with-journal] [--workflow]` | Lokaler Server über Standardeingabe und Standardausgabe. Control-D beendet einen manuellen Test. |

**AGENT** · Codex, Antigravity, Gemini CLI, Claude Code, Kiro, Ollama, OpenCode, Cursor, GitHub Copilot, LM Studio, Windsurf, Aider, Cline, Continue.

Änderungen derselben Datei in zwei Durchläufen zählen doppelt. Ohne ersten Snapshot können Änderungen fehlen. Prüfe die Abdeckung, bevor du einen Nullwert deutest.

### --mcp-monitor

`--mcp-monitor NAME -- /absolute/server [ARGS...]`

Um einen vertrauenswürdigen lokalen Server einzubinden, sichere die alte Konfiguration. Ersetze nur Befehl und Argumente, starte den Client neu und prüfe Agent Pulse. Stelle zum Trennen den ursprünglichen Eintrag wieder her.

```json
{
  "command": "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp",
  "args": ["--mcp-monitor", "catalog", "--", "/absolute/path/to/catalog", "--stdio"]
}
```

Clients können Ergebnisse weiterleiten. Gib keine Geheimnisse als Argumente an.

<a id="mcp-tools"></a>

## MCP-Werkzeuge

Clientkonfiguration ausgeben. Starte den Client nach Änderungen neu.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --mcp-config
```

![AI Integrity Guard · MCP](../media/de/mcp.png)

### Codex · TOML

```toml
[mcp_servers.guard]
command = "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
args = ["--mcp"]
```

| Zugriff | Ergebnis |
| --- | --- |
| `guard_status` | Kanal, Hooks und Speicherplatz. Verwende bei `mismatch` die laufende Kopie. |

### --with-journal

```toml
args = ["--mcp", "--with-journal"]
```

| MCP | Ergebnis |
| --- | --- |
| `guard_coverage` | Aktive Aufzeichnungen und Abdeckung durch Snapshots. Das Journal kann Schlüsselbundzugriff erfordern. |
| `guard_activity {"agent":"Codex"}` | Abgeschlossene automatische Aufzeichnungen, die in den letzten 24 Stunden begonnen haben. Fehlende Bytewerte bedeuten, dass keine Messung vorliegt. |
| `guard_usage` | Heutige Tokens, aktive Sitzungen und zwischengespeicherte Kontingente. |
| `guard_report {"format":"txt"}` · `guard_report {"format":"pdf"}` | Text oder Base64-kodiertes PDF. |

![Statistik · TXT](../media/de/text.png)

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | Ergebnis |
| --- | --- |
| `guard_preflight` | Bereitschaft vor Änderungen prüfen. |
| `guard_start` | Ordner auswählen und bestätigen. Warte auf `"snapshot": "complete"`. |
| `guard_finish` | Auf demselben Server abschließen und Änderungen in Guard prüfen. Es erfolgt keine Rücksetzung. |

![Sitzungsverlauf](../media/de/session.png)

Prüfe bei `"ready": false` vor einem erneuten Versuch die signierte Guard-App, den Speicher und die aktiven Aufzeichnungen. Prüfe nach einem Verbindungsabbruch den ersten Snapshot in Guard. Für Veil reicht `veil_start` aus.

Clients können Ergebnisse weiterleiten. Gib keine Geheimnisse als Argumente an.

Diese Einstellungen gelten nur für diesen Server. Prüfe weitere Datei- und Shell-Berechtigungen des Clients separat.

### Wenn ein Werkzeug fehlt

Ersetze die Argumente im vorhandenen Eintrag, ohne einen zweiten Server anzulegen. Starte den Client neu und liste die Werkzeuge auf. Prüfe nach Updates den Programmpfad. Zum Trennen entferne den Eintrag und starte den Client neu.

<a id="offline"></a>

## Offlinemodus

Öffne **Einstellungen → Datenschutz**, um lokale Daten, Verbindungen und die installierte App zu prüfen. Der **Offlinemodus** pausiert die Suche nach Updates, Downloads, den Onlineabgleich der Integrität und den Feedbackversand. Die lokale Signaturprüfung bleibt verfügbar. Guard pausiert auch die Aktualisierung der Bedrohungsliste, IP-Abfragen und neue Verbindungen über den verwalteten Tunnel.

![Offlinemodus](../media/de/privacy.png)

Aktiviere den Modus in jeder App einzeln. Er isoliert andere Agenten, Browser und Systemdienste nicht. Schalte ihn für Updates wieder aus.

<a id="cancel"></a>

## Steuere laufende Aufgaben

- Bei der Vorbereitung eines Schnappschusses oder einer Wiederherstellung siehst du den aktuellen Schritt und die verstrichene Zeit. Bis zum Beginn der Wiederherstellung kannst du abbrechen oder Esc drücken. Einen begonnenen Schreibvorgang im Protokoll oder die Wiederherstellung einer Datei schließt Guard ab.
- Ein geschützter Start über CLI oder MCP erfordert einen vollständigen Ausgangsstand und eine lokale Freigabe innerhalb von 90 Sekunden. Bricht die Verbindung zum Client ab, verfällt die offene Anfrage.
- Wenn du das Warten auf Time Machine abbrichst, kannst du Guard wieder bedienen. macOS kann das Backup fortsetzen. Andere Aufzeichnungen laufen weiter.

![Steuere laufende Aufgaben](../media/de/cancel.png)

Prüfe aktive Aufgaben vor dem Beenden. Öffne Guard manuell, um den Schutz fortzusetzen. Erlaube den Schlüsselbundzugriff im Hauptfenster vor dem Abruf von Journalübersichten.

<a id="release"></a>

## Versionshinweise

[Versionshinweise · v0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

[Automatischer Agentenschutz](#g-connect) · Für verbundene Agenten standardmäßig aktiv. Entferne das Häkchen, um automatische Aufzeichnung und Adressprüfung zu pausieren. Die Auswahl bleibt beim erneuten Verbinden erhalten.

![Automatischer Agentenschutz](../media/de/protection.png)

[Wiedergabe](#replay) · Vergleiche alle Gruppen oder fasse Prozesse nach App zusammen. Zwei PIDs können zum selben Chat gehören.

![Wiedergabe](../media/de/replay.png)

[Bedienungshilfen](#accessibility) · Wähle ein Farbsehprofil oder den Monochrommodus. Aktiviere Formen und erhöhe den Kontrast. Jede App hat eigene Einstellungen.

![Bedienungshilfen](../media/de/appearance.png)

### Installation


Beende laufende Aufzeichnungen und öffne das mit Developer ID signierte DMG auf einem Mac mit Apple-Chip und macOS 14 oder neuer. Die App zeigt 0.24.2.1 an. Automatische Updates verwenden die vierteilige Versionsnummer 0.24.2.1. Lade die Prüfsummendatei in denselben Ordner wie das DMG und führe dort diesen Befehl aus.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

Prüfe nach der Installation den freien Speicherplatz und die Verfügbarkeit von Schnappschüssen. Ein Aktivitätsprotokoll allein kann keine Dateien wiederherstellen.

![AI Integrity Guard → Nach Updates suchen…](../media/de/updates.png)
