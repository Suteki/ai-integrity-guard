# AI Integrity Guard 0.23.0.1

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Español](NOTES.es.md) · **Deutsch** · [Anleitung und Demo](README.de.md)

AI Integrity Guard erfasst, was KI-Agenten auf deinem Mac ändern. Vergleiche das Ergebnis mit einem lokalen Schnappschuss und stelle nur die ausgewählten Dateien wieder her.

## Neu in 0.23.0.1

Unter **Einstellungen → Datenschutz** siehst du lokale Daten und Netzwerkaktivitäten. Der Offlinemodus pausiert Netzwerkprüfungen und Downloads der App. Andere Agenten bleiben davon unberührt. Schalte ihn für Updates aus.

## Sicherheit und Datenschutz

Dieses Installationspaket bestand alle acht Prüfungen des Entwicklers. In einer virtuellen Maschine mit macOS 26.6.2 wurden bei den lokalen CLI- und MCP-Aufgaben sowie beim Start im Offlinemodus keine ausgehenden Pakete beobachtet. Mit den Standardeinstellungen suchte die App nach Updates. Das einzige beobachtete Ziel entsprach `api.github.com`. Die Tests entschlüsselten keine TLS-Inhalte und deckten nur ausgewählte Abläufe ab. Sie sind keine unabhängige Zertifizierung.

Die gemeinsamen Ergebnisse stehen in `Audit-Summary-0.23.0.1.pdf`. Das Archiv `guard-privacy-0.23.0.1.zip` enthält signierte Berichte und das Prüfprogramm. Der Befehl steht in der Anleitung.

**Wiederherstellung.** In Guard scheiterten einmalig die Tests zur Wiederherstellung zweier Agentenwörterbücher nach einem Abbruch und zur Feedbacksperre. Bei Wiederholung bestanden beide Tests. Die Ursachen sind ungeklärt. Bewahre separate Sicherungskopien auf.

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

Die Oberfläche, Warnungen, Berichte und Moonpost-Demos sind auf Deutsch, Englisch, Spanisch und Ukrainisch verfügbar.

## Installation

Beende laufende Aufzeichnungen und öffne das mit Developer ID signierte DMG auf einem Mac mit Apple-Chip und macOS 14 oder neuer. Die App zeigt 0.23.0.1 an. Automatische Updates verwenden die vierteilige Versionsnummer 0.23.0.1. Lade die Prüfsummendatei in denselben Ordner wie das DMG und führe dort diesen Befehl aus.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.23.0.1-arm64-DeveloperID.dmg.sha256
```

Prüfe nach der Installation den freien Speicherplatz und die Verfügbarkeit von Schnappschüssen. Ein Aktivitätsprotokoll allein kann keine Dateien wiederherstellen.
