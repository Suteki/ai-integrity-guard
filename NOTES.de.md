# AI Integrity Guard 0.25.0

[English](NOTES.md) · [Українська](NOTES.uk.md) · **Deutsch** · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[Benutzerhandbuch](https://suteki.github.io/ai-integrity-guard/0.25.0/de/)** · [README](README.de.md)

AI Integrity Guard erfasst, was KI-Agenten auf deinem Mac ändern. Vergleiche das Ergebnis mit einem lokalen Schnappschuss und stelle nur die ausgewählten Dateien wieder her.

## Neu in 0.25.0

- **Agenten einrichten** · Guard sichert vorhandene Konfigurationsdateien vor jeder Änderung. Starte nach dem Update den Client neu oder verbinde MCP erneut.
- **Überwachung pausieren** → **Überwachung fortsetzen** · Geschützte Aufgaben vor dem Pausieren abschließen. Agenten laufen ohne Überwachung, neue Snapshots oder Prüfungen weiter. Die Überwachung bleibt nach dem Neustart pausiert.
- Port 443 wird oft für HTTPS verwendet. Adresse und Port allein verraten den genauen Zweck nicht.
- Aktiviere unter **Alle Gruppen** die Option **Nur aktive**. Aktive Zweige und ihre übergeordneten Knoten bleiben sichtbar. Verschiebe das Fenster auf den gewünschten Bildschirm und öffne eine Karte im Vollbild. Esc führt zurück. Bei **In die Leiste minimieren** läuft die Überwachung weiter. Klicke auf eine minimierte Gruppe oder auf **Alle wiederherstellen**.
- Die RTK- oder bash-Karte zeigt die Befehlsübersicht und, falls bekannt, den Testnamen. Auslassungspunkte markieren verborgene Argumente. Prüfe bei Verbindungen PID und Protokoll. Dieselbe Adresse und derselbe Port oder eine zeitgleiche Modellanfrage liefern nur Hinweise auf den Grund der Übertragung. Deaktiviere vor der Bildschirmfreigabe **Aufgabendetails in Agent Pulse anzeigen**.
- Lege A und B über Lesezeichen fest. Klicke unter **Vergleichen → Dateien** auf ein Dateiereignis, um auch ohne Snapshot dorthin zu springen. Risikoanzahl und Bericht beziehen sich auf das Intervall. Der Inhaltsvergleich braucht Snapshots. Filter beschränken die Wiederherstellung nicht auf sichtbare Dateien.
- `guard_set_goal` · Aktualisiere dieselbe Karte bei jedem Schritt. Gib ihre 24-stellige ID oder einen eindeutigen Typ in der Gruppe an. Verwende danach die zurückgegebene ID. Für den MCP-Server selbst entfällt `target`. Das optionale Feld `subject` erlaubt maximal 96 Zeichen und 240 UTF-8-Bytes. Keine Prompts, Geheimnisse, Pfade oder persönlichen Daten. Die Anzeige erlischt nach fünf Minuten oder durch `clear` ohne Betreff.

## Sicherheit und Datenschutz

**Tests** · 451 bestanden · 5 übersprungen

**Sicherheit & Datenschutz** · 8/8 · `guard-privacy-0.25.0.zip`

## Verfolge eine Sitzung

- Verbinde Codex, Antigravity, Gemini CLI oder Claude Code. Nutze für eigene Befehle die Funktion „Geschützter Start“.
- Verfolge in Agent Pulse Prozesse, Werkzeuge und Verbindungen. Prüfe markierte Skills, auffällige Aktivitäten, den gemeldeten Tokenverbrauch und die Schätzungen von RTK.
- Lass vor einem unterstützten Netzwerkaufruf nachfragen oder sperre ein Ziel. Die Regeln gelten für unterstützte Hooks und den verwalteten HTTPS-Tunnel. Diese Version enthält keinen systemweiten Netzwerkfilter.
- Prüfe in der Vorschau, was aus einer oder mehreren Sitzungen zurückgesetzt wird. Exportiere einen PDF- oder TXT-Bericht oder verbinde Veil, um eine maskierte Kopie zu überwachen.

## Steuere laufende Aufgaben

- Bei der Vorbereitung eines Schnappschusses oder einer Wiederherstellung siehst du den aktuellen Schritt und die verstrichene Zeit. Bis zum Beginn der Wiederherstellung kannst du abbrechen oder Esc drücken. Einen begonnenen Schreibvorgang im Protokoll oder die Wiederherstellung einer Datei schließt Guard ab.
- Ein geschützter Start über CLI oder MCP erfordert einen vollständigen Ausgangsstand und eine lokale Freigabe innerhalb von 90 Sekunden. Bricht die Verbindung zum Client ab, verfällt die offene Anfrage.
- Wenn du das Warten auf Time Machine abbrichst, kannst du Guard wieder bedienen. macOS kann das Backup fortsetzen. Andere Aufzeichnungen laufen weiter.

## Probiere die Wiederherstellung aus

Verfolge in [Moonpost](examples/moonpost-guard.zip) fünf Änderungen und setze zwei davon zurück. Die Anleitung erklärt außerdem Zielregeln, markierte Skills und die Übergabe von Veil.

## Sprachen

Oberfläche, Warnungen, Berichte, Anleitungen und Moonpost-Demos sind in allen 15 Sprachen verfügbar. Die Links oben wechseln die Sprache dieser Seite.

## Installation

Beende laufende Aufzeichnungen und öffne das mit Developer ID signierte DMG auf einem Mac mit Apple-Chip und macOS 14 oder neuer. Die App zeigt 0.25.0 an. Automatische Updates verwenden die vierteilige Versionsnummer 0.25.0.0. Lade die Prüfsummendatei in denselben Ordner wie das DMG und führe dort diesen Befehl aus.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.0.0-arm64-DeveloperID.dmg.sha256
```

Prüfe nach der Installation den freien Speicherplatz und die Verfügbarkeit von Schnappschüssen. Ein Aktivitätsprotokoll allein kann keine Dateien wiederherstellen.
