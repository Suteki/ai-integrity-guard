# AI Integrity Guard

[![Version 0.25.1](badges/de/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Tests 457/457](badges/de/total.svg)](#sicherheit-und-transparenz) [![Separat geprüft 5/5](badges/de/separate.svg)](#sicherheit-und-transparenz) [![Sicherheit & Datenschutz 8/8](badges/de/checks.svg)](#sicherheit-und-transparenz) [![macOS Notarisiert](badges/de/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Berichte Signiert](badges/de/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip)

[Entwicklertests und Versionsverlauf](#sicherheit-und-transparenz)

[English](README.md) · [Українська](README.uk.md) · **Deutsch** · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [한국어](README.ko.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [繁體中文](README.zh-Hant.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[Benutzerhandbuch](https://suteki.github.io/ai-integrity-guard/0.25.1/de/)** · [Für Mac laden](https://github.com/Suteki/ai-integrity-guard/releases) · [Versionshinweise zu 0.25.1](NOTES.de.md)

**AI Integrity Guard** ist eine macOS-App, die dir zeigt, was KI-Agenten beim Programmieren tun. Unerwünschte Änderungen an Dateien kannst du gezielt rückgängig machen.

Vor dem Start eines Agenten kann Guard einen lokalen Schnappschuss deines Projekts erstellen. Während der Sitzung siehst du, welche Dateien der Agent ändert, welche Werkzeuge er aufruft und wohin er Verbindungen aufbaut. Vergleiche die Änderungen aus einer oder mehreren Sitzungen und stelle nur die ausgewählten Dateien wieder her.

Guard funktioniert eigenständig. Zusammen mit [Veil](https://github.com/Suteki/veil) kannst du auch die Arbeit an einer maskierten Kopie deines Codes überwachen.

[GateCheck](https://github.com/Suteki/gatecheck) prüft die Sicherheitseinstellungen von macOS, DNS und Git-Repositories, ohne Änderungen vorzunehmen.

[Erster Start](#installiere-guard-und-prüfe-den-schutz) · [Praxisbeispiele](#arbeiten-mit-coding-agenten) · [Moonpost ausprobieren](#behalte-die-route-und-stelle-die-treibstoffreserve-wieder-her) · [Veil + Guard](#verbinde-guard-mit-veil) · [CLI / MCP](#terminal-und-mcp)

![Von Kiro und fünf Agenten bis zur Auswahl von zwei Dateien und dem Wiederherstellungsprotokoll](media/de/moonpost.gif)

*Moonpost, Flug MP-07. Die Aufnahmen zeigen die echte Oberfläche von Guard mit fiktiven Agenten und simuliertem Netzwerkverkehr. Die Demo ändert fünf Dateien auf der Festplatte und setzt zwei davon zurück. CPU-Auslastung, Kontingente und Tokenzahlen sind Beispielwerte.*

Die Daten von Moonpost sind fiktiv, einschließlich der Sitzungs- und Karten-IDs.

## Installiere Guard und prüfe den Schutz

Öffne zum Ändern der Sprache die **Einstellungen** und wähle oben rechts das Menü mit dem Globus.

1. Öffne das signierte und notarisierte DMG auf einem Mac mit Apple-Chip und macOS 14 oder neuer. Ziehe **AI Integrity Guard** in den Ordner „Programme“ und starte die App von dort. Verwende nur eine aktive Kopie. Beende laufende Aufzeichnungen, bevor du die App ersetzt.
2. Verbinde deinen Client unter **Einstellungen → Schutz**. Codex Desktop und CLI, Antigravity, Gemini CLI und Claude Code unterstützen Hooks. Prüfe und bestätige bei Bedarf die Hooks im Client und starte anschließend eine neue Sitzung. Für andere Werkzeuge wähle **Geschützter Start** und gib den Befehl an.
3. Öffne **Systemprüfung** und starte mit entbehrlichen Dateien den **Wiederherstellungstest**. Prüfe Projektordner, Speicherreserve und Aufzeichnungsstatus. Ein eingerichteter Hook allein belegt noch keinen Schnappschuss.

[Verbundene Agenten](media/de/protection.png) · [Sitzungsverlauf](media/de/history.png) · [Live-Aktivität](media/de/activity.png)

**Einstellungen → Schutz → Automatischer Agentenschutz**

Bei einer Neuinstallation ist das Kästchen markiert. Verbinde jeden Client einzeln. Entferne das Häkchen, um automatische Schnappschüsse und Adressprüfungen für diese Clients zu pausieren. Guard fragt nach, bevor es laufende Aufzeichnungen beendet. Wähle beim Schließen des Fensters **Im Hintergrund lassen**, damit der Schutz aktiv bleibt. Wenn du Guard beendest, öffne es einmal manuell, um den automatischen Start fortzusetzen.

![Installiere Guard und prüfe den Schutz](media/de/protection.png)

[Automatischer Agentenschutz](media/de/integrations.png) · [Überwachung](media/de/monitoring.png)

## Arbeiten mit Coding-Agenten

**Codex ist sichtbar. Kann ich die nächste Änderung rückgängig machen?** Prüfe die [Verbindung zum Agenten](media/de/protection.png) und beginne einen neuen Chat im Projektordner. Warte auf den fertigen Schnappschuss dieses Ordners. Fehlt Platz, verschiebe die Aufgabe. Später freigegebener Speicher bringt den Ausgangszustand nicht zurück.

**Zwei Agenten und ich haben dasselbe Projekt bearbeitet.** Wähle beide Läufe im [Sitzungsverlauf](media/de/history.png). Lass `config.json` abgewählt, um deine Änderungen zu behalten. Prüfe in der Vorschau, ob nur die generierten Dateien zurückgesetzt werden.

**Ein neuer Skill kontaktiert einen unbekannten Host.** Lehne die Anfrage ab, falls Guard nachfragt. Prüfe [Quelle und Aufrufer des Skills](media/de/skills.png) und vergleiche den Host mit dem erwarteten Dienst. Eine gemeinsam genutzte IP verrät nicht, wer die Anfrage ausgelöst hat.

**Über Nacht ist der Tokenverbrauch gestiegen.** Wähle den Tag in der [Statistik](media/de/statistics.png) und vergleiche Agenten und Modelle. Entfällt der Anstieg auf Eingaben aus dem Cache, prüfe die tatsächlichen Kosten beim Anbieter.

![Aktivitätsverlauf](media/de/suspicious.png)

## Sicherheit und Transparenz

**0.25.1 · 2027-01-02** · Alle 457 Tests bestanden. Die 5 zunächst übersprungenen Tests wurden separat ausgeführt und bestanden. Die Tabelle zeigt die ursprünglichen Ergebnisse aus den signierten Berichten.

Der Entwickler signiert eine Zusammenfassung der Tests, Lasttests sowie Sicherheits- und Datenschutzprüfungen für dieses Installationspaket. Übersprungene Tests werden separat gezählt.

Die Entwicklertests gelten für die aufgeführten Builds und Szenarien. Sie prüfen keine verschlüsselten Inhalte und schließen Datenübertragungen in anderen Abläufen nicht aus. Eine unabhängige Zertifizierung liegt damit nicht vor.

| Version | Build | Tests · bestanden | Übersprungen | Sicherheit & Datenschutz | Berichte |
|---|---:|---:|---:|---:|---|
| [0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) | 115 | 452 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip) |
| [0.25.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.0.0) | 114 | 451 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.0.0/guard-privacy-0.25.0.zip) |
| [0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1) | 102 | 393 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.24.2.1/guard-privacy-0.24.2.1.zip) |

### Offlinemodus

Öffne **Einstellungen → Datenschutz**, um lokale Daten, Verbindungen und die installierte App zu prüfen. Der **Offlinemodus** pausiert die Suche nach Updates, Downloads, den Onlineabgleich der Integrität und den Feedbackversand. Die lokale Signaturprüfung bleibt verfügbar. Guard pausiert auch die Aktualisierung der Bedrohungsliste, IP-Abfragen und neue Verbindungen über den verwalteten Tunnel.

Aktiviere den Modus in jeder App einzeln. Er isoliert andere Agenten, Browser und Systemdienste nicht. Schalte ihn für Updates wieder aus.

![Offlinemodus](media/de/privacy.png)

### Installationsdatei prüfen

Lade DMG und `guard-privacy-0.25.1.zip` derselben Version herunter. Entpacke die ZIP-Datei in einen leeren Ordner und lege die DMG-Datei dort ab. Prüfe den Fingerabdruck des öffentlichen Schlüssels über einen zweiten vertrauenswürdigen Kanal. Führe die Befehle in diesem Ordner im Terminal aus. Brich bei einem Fehler ab.

```sh
printf '%s  public.pem\n' 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5 | shasum -a 256 -c - &&
openssl dgst -sha256 -verify public.pem -signature SHA256SUMS.sig SHA256SUMS &&
shasum -a 256 -c SHA256SUMS
```

[Bedienungshilfen](media/de/appearance.png)

## Behalte die Route und stelle die Treibstoffreserve wieder her

In der Moonpost-Demo verbessert ein Agent die Lieferroute. Gleichzeitig senkt er die Treibstoffreserve und lässt eine Debug-Datei zurück. Behalte die neue Route und mache die beiden unerwünschten Änderungen rückgängig.

[Lade Moonpost](examples/moonpost-guard.zip) und entpacke das Archiv in einen neuen Ordner. Du brauchst kein Konto bei einem KI-Anbieter. Die beiliegende README erklärt den Kopierbefehl.

1. Drücke **⌘N**, wähle nur `Moonpost/Before`, dann **Eigener Befehl** und gib die folgende Zeile ein.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. Klicke auf **Start vorbereiten**. Prüfe den Pfad und den ersten Schnappschuss. Klicke auf **Ausführen**. Öffne die [Sitzung](media/de/session.png) und prüfe den [Dateivergleich](media/de/files.png). Es gibt 48 Pakete und drei Stopps, aber nur noch 5 % Reserve.
3. Markiere nur `flight.json` und `debug.trace`. Wähle **Vorschau vor dem Zurücksetzen… → Sicher**. Eine Datei sollte ersetzt und eine gelöscht werden. Brich ab, falls andere Pfade erscheinen.
4. Klicke auf **Zurücksetzen · 2**. Prüfe das [Protokoll](media/de/result.png). Die Reserve liegt wieder bei 20 %, die Debug-Datei ist entfernt. Route, Karte und Test bleiben erhalten.

![Vorschau im sicheren Modus mit einem Austausch und einer Löschung](media/de/rollback.png)

Auch in [Agent Pulse](media/de/batch.png) kannst du zusammengehörige Änderungen während der Arbeit prüfen. Wähle im **Sitzungsverlauf** mehrere Sitzungen für eine gemeinsame Vorschau aus. Der sichere Modus überspringt Konflikte, Lücken und Änderungen mit unklarer Zuordnung. Prüfe Überschneidungen, bevor du eine andere Richtlinie wählst. Lege vor der Arbeit mit mehreren Agenten einen Wiederherstellungspunkt an.

[Geschützter Start](media/de/launch.png)

## Verfolge die Arbeit der Agenten

![Kiro, RTK, ein Anonymisierungsdienst und fünf Zweige in Agent Pulse](media/de/tree.png)

Öffne in **Agent Pulse** einen Knoten. Dort siehst du den übergeordneten Prozess, die beobachteten Aktivitäten, die Dauer und verfügbare Datei- oder Netzwerkdetails. In der Demo delegiert Kiro über RTK und einen Anonymisierungsdienst an Codex, Antigravity, Claude Code und zwei lokale Agenten namens Qwen3 und Qwen4. Die Übung zum Herunterladen führt einen einzelnen lokalen Befehl aus.

- Vergleiche den [Ressourcenverbrauch](media/de/resources.png) der Prozesse. Die Zeitachse zeigt parallele Aufgaben. Unter „Ziele“ kannst du Verbindungen gruppieren. Blende ungenutzte Ansichten in den Einstellungen aus.
- Filtere den Kalender in der [Statistik](media/de/statistics.png) nach Agent und Modell. Die Farbe zeigt den aktivsten Agenten, die Intensität die gemeinsame Aktivität. Vergleiche Eingabe-, Cache- und Ausgabetokens sowie die gemeldeten Kontingente. Guard schätzt die RTK-Einsparung anhand verfügbarer Messungen. Fehlt ein Wert, liegt keine Messung vor.
- Prüfe [auffällige Aktivitäten](media/de/suspicious.png) und [Skills](media/de/skills.png). Sieh genauer hin, wenn ein Download direkt an einen Interpreter geht. Prüfe vor dem Entfernen eines Skills die Quelle, die Dateien und den Aufrufer. Eine Warnung allein belegt keine böse Absicht.

Wähle im Live-Baum **Alle Gruppen** oder **Nach App**. Drücke ⌥⌘L, verschiebe die Übersicht auf den gewünschten Bildschirm und wähle **Im Vollbild beobachten**. Mit Esc kehrst du zurück.

Nutze im Textvergleich **Nur Änderungen** und **Leerraum anzeigen**, um unsichtbare Änderungen zu finden. Unter **Erscheinungsbild → Bedienungshilfen** kannst du ein Farbsehprofil wählen oder Formen und Muster aktivieren.

Aktiviere unter **Alle Gruppen** die Option **Nur aktive**. Aktive Zweige und ihre übergeordneten Knoten bleiben sichtbar. Verschiebe das Fenster auf den gewünschten Bildschirm und öffne eine Karte im Vollbild. Esc führt zurück. Bei **In die Leiste minimieren** läuft die Überwachung weiter. Klicke auf eine minimierte Gruppe oder auf **Alle wiederherstellen**.

Die RTK- oder bash-Karte zeigt die Befehlsübersicht und, falls bekannt, den Testnamen. Auslassungspunkte markieren verborgene Argumente. Prüfe bei Verbindungen PID und Protokoll. Dieselbe Adresse und derselbe Port oder eine zeitgleiche Modellanfrage liefern nur Hinweise auf den Grund der Übertragung. Deaktiviere vor der Bildschirmfreigabe **Aufgabendetails in Agent Pulse anzeigen**.

![Kurzfassung des Befehls](media/de/command.png)

![Netzwerkverbindung](media/de/destination.png)

### Änderungen zwischen zwei Ereignissen untersuchen

**Agent Pulse → Karte → Wiedergabe**

Wähle einen Agenten oder ein Projekt. Ziehe die Zeitmarke auf eine Dateiänderung und wechsle die Ansicht, um die gleichzeitige Netzwerkaktivität zu prüfen. Speichere das Ereignis als Lesezeichen. **Bei Risiken pausieren** hält die Wiedergabe an. Die Aufzeichnung läuft weiter.

**Vergleichen → Schnappschüsse**

Markiere mit gedrückter Umschalttaste den Bereich von A bis B. Vergleiche die Ereignisse oder exportiere mit **Bericht** die Summen als PDF oder TXT. Wähle im Hauptfenster vollständige Sitzungen und prüfe die Vorschau der Rücknahme. Schnappschüsse umfassen ganze Sitzungen. Ereignisfilter grenzen die Dateiauswahl nicht ein.

Lege A und B über Lesezeichen fest. Klicke unter **Vergleichen → Dateien** auf ein Dateiereignis, um auch ohne Snapshot dorthin zu springen. Risikoanzahl und Bericht beziehen sich auf das Intervall. Der Inhaltsvergleich braucht Snapshots. Filter beschränken die Wiederherstellung nicht auf sichtbare Dateien.

![Wiedergabe](media/de/review.gif)

[Überblick](media/de/replay.png) · [Wiedergabe · Vergleichen](media/de/interval.png) · [Wiedergabe · Dateien](media/de/interval-files.png) · [Tastenkürzel und Einstellungen](media/de/views.png)

## Entscheide, welche Anfragen du zulässt

![Die fiktive Subdomain fällt unter die Regel für die übergeordnete Domain](media/de/prompt.png)

Wähle unter **Sicherheit → Agent Firewall** die Option **Intelligenter Schutz** und unter **Sicherheit → Risikoliste** die Option **Nachfragen**. Öffne die [Zielliste](media/de/threats.png), füge `orbit.example` hinzu und aktiviere die Rückfrage für unterstützte Werkzeugaufrufe. Auch `data.orbit.example` fällt unter diese Regel. Blockiere den Aufruf oder erlaube ihn einmalig, für diese Sitzung oder mit einer gespeicherten Regel. Entferne dauerhafte Ausnahmen, sobald du sie nicht mehr brauchst.

- Mit **Überwachung** siehst du Treffer. **Zuerst fragen** fordert dich bei unbekannten Zielen zur Prüfung auf. **Strikter Modus** lässt bei erfassten Anfragen nur ausdrückliche Freigaben zu. Grenze jede Regel auf Host, Port, Agent und Dauer ein. Importiere oder exportiere Listen über **Datei**. Aus einer URL übernimmt Guard nur den Host. Prüfe die optionale HaGeZi-Liste, bevor du sie anwendest oder die automatische Aktualisierung aktivierst.
- Aktiviere für einen kompatiblen geschützten Befehl **HTTPS verwalten**. Der Client muss einen CONNECT-Proxy mit Authentifizierung unterstützen. [Verbindung schließen](media/de/connection.png) beendet einen verwalteten Datenstrom. Eine Sperrregel verhindert neue Verbindungen im Geltungsbereich. Die Abbildung zeigt einen simulierten Datenstrom.
- Prüfe die [Datei- und Ordnerregeln](media/de/access.png) separat. Kontrolliere vor dem Start eines Agenten den [aktiven Schutzmodus](media/de/firewall.png).

**Diese Version enthält keinen systemweiten Netzwerkfilter.** Die Regeln greifen bei unterstützten Client-Hooks und im verwalteten Tunnel. Anderer Verkehr kann passieren. Lass betriebliche Sicherheitssoftware, VPN und Geräteverwaltung aktiviert.

## Verbinde Guard mit Veil

Veil → **Datenschutzprüfung → Projektausschlüsse → .gitignore berücksichtigen**

Die Regeln gelten auch in Unterordnern und für versionierte Dateien. Deaktiviere die Option, um diese Dateien ebenfalls zu prüfen.

Bereite in Veil eine maskierte Kopie vor, aktiviere den Schutz durch Guard und überprüfe die Sitzung in Agent Pulse. [Prüfe die Übergabe](media/de/handoff.png) auf gemeldete Befehle, Zugriffsversuche auf das Original und Ablehnungen. Das separate Codex-Beispiel enthält drei Befehle, einen Zugriffsversuch und eine gemeldete Ablehnung. Die Zählung hängt von den Pfaden ab, die der Client meldet. Prüfe in Veil die wiederhergestellten Namen und sichere den Vorschlag separat. Du entscheidest, was du im eigenen Repository eincheckst.

![Verbinde Guard mit Veil](media/de/handoff.png)

## Terminal und MCP

Verwende das Programm, zu dem der aktive Kanal gehört. Diese Befehle prüfen Registrierung, Speicher und Wiederherstellung.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

Öffne **Einstellungen → Systemprüfung → MCP einrichten**, wähle den Client und prüfe die Konfiguration. Starte den Client neu und rufe `guard_status` auf. Aktiviere für `guard_preflight` die Option **Geschützte Aufgaben mit Freigabe** und starte den Client neu. Ein geschützter Start erfordert einen vollständigen Schnappschuss und deine Freigabe innerhalb von 90 Sekunden. Die Berichtsvorschau bietet PDF und TXT an.

![Systemprüfung](media/de/health.png)

![GuardApp --help](media/cli.png)

`--workflow` · `guard_set_goal`

Aktualisiere dieselbe Karte bei jedem Schritt. Gib ihre 24-stellige ID oder einen eindeutigen Typ in der Gruppe an. Verwende danach die zurückgegebene ID. Für den MCP-Server selbst entfällt `target`. Das optionale Feld `subject` erlaubt maximal 96 Zeichen und 240 UTF-8-Bytes. Keine Prompts, Geheimnisse, Pfade oder persönlichen Daten. Die Anzeige erlischt nach fünf Minuten oder durch `clear` ohne Betreff.

![Vom Agenten gemeldetes Ziel](media/de/goal.png)

[Isolation](media/de/isolation.png)

## Bereite die Wiederherstellung vor

Sichere vor einer langen Aufgabe unter **Wiederherstellungspunkte** den Zustand eines Ordners. Prüfe unter **Einstellungen → Speicher** die Aufbewahrungsdauer und den freien Platz oder wähle ein externes Laufwerk. Für geplante Schnappschüsse muss Guard laufen. Ein Time Machine-Backup bietet eine unabhängige Wiederherstellungsmöglichkeit.

Exportiere den verschlüsselten Verlauf über **Daten verwalten…**. Bewahre den Schlüssel getrennt auf und prüfe das Archiv, bevor du Daten löschst. Importiere nur vertrauenswürdige Archive. Wähle für einen Bericht die benötigten Abschnitte aus, statt den ganzen Verlauf weiterzugeben.

![Bereite die Wiederherstellung vor](media/de/storage.png)

[Guard-Verlauf](media/de/archive.png) · [Wiederherstellungspunkte](media/de/point.png)

## Grenzen der Wiederherstellung

- Prüfe für das richtige Projekt die Meldung **Schnappschuss bereit**. Bei Platzmangel, fehlenden Rechten oder einem nicht erreichbaren Ordner kann nur ein Aktivitätsprotokoll vorliegen. Bewahre ein unabhängiges Backup auf.
- Ein Schnappschuss kann versteckte Dateien und Zugangsdaten enthalten. Schütze exportierte Archive. Lies Berichte vor der Weitergabe. Beim Löschen des Verlaufs können benötigte Dateiversionen verloren gehen.
- Änderungen anderer Prozesse im selben Ordner können im Vergleich erscheinen. Das Zurücksetzen kann keine hochgeladenen Daten zurückholen, entfernte API-Aufrufe rückgängig machen oder den gesamten Mac wiederherstellen.
- Eine Verbindung kann viele Anfragen übertragen. Verschlüsselter Verkehr, Unterprozesse und Werkzeuge außerhalb unterstützter Hooks sind unter Umständen nur teilweise sichtbar. Nutze ein isoliertes Gastsystem, wenn der Zugriff auf das Original ausgeschlossen sein muss.

![Grenzen der Wiederherstellung](media/de/space.png)
