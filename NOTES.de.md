# AI Integrity Guard 0.24.2.1

[English](NOTES.md) · [Українська](NOTES.uk.md) · **Deutsch** · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[Benutzerhandbuch](https://suteki.github.io/ai-integrity-guard/0.24.2.1/de/)** · [README](README.de.md)

AI Integrity Guard erfasst, was KI-Agenten auf deinem Mac ändern. Vergleiche das Ergebnis mit einem lokalen Schnappschuss und stelle nur die ausgewählten Dateien wieder her.

## Neu in 0.24.2.1

- Spiele einen aufgezeichneten Zeitraum ab, setze ein Lesezeichen bei einer Warnung und vergleiche verfügbare Dateiversionen. Ein neuer Bericht fasst den Zeitraum zusammen.
- Beobachte mehrere Agenten gleichzeitig, gruppiere Prozesse nach App und verschiebe die Übersicht auf einen zweiten Bildschirm. Neue Farbpaletten, Muster und Kontrastoptionen erleichtern das Lesen der Karte.
- Beim erneuten Öffnen zeigt Guard das bestehende Fenster. Du kannst die Aktualisierung des Verlaufs abbrechen und vor dem Beenden laufende Aufzeichnungen prüfen. Beim erneuten Verbinden von Codex bleibt die Einstellung für den automatischen Schutz erhalten.

## Sicherheit und Datenschutz

**Tests** · 393 bestanden · 5 übersprungen

**Sicherheit & Datenschutz** · 8/8 · `guard-privacy-0.24.2.1.zip`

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

Beende laufende Aufzeichnungen und öffne das mit Developer ID signierte DMG auf einem Mac mit Apple-Chip und macOS 14 oder neuer. Die App zeigt 0.24.2.1 an. Automatische Updates verwenden die vierteilige Versionsnummer 0.24.2.1. Lade die Prüfsummendatei in denselben Ordner wie das DMG und führe dort diesen Befehl aus.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

Prüfe nach der Installation den freien Speicherplatz und die Verfügbarkeit von Schnappschüssen. Ein Aktivitätsprotokoll allein kann keine Dateien wiederherstellen.
