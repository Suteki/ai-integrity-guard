# AI Integrity Guard 0.23.1.1

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · **Nederlands**

**[Gebruikershandleiding](https://suteki.github.io/ai-integrity-guard/0.23.1.1/nl/)** · [README](README.nl.md)

AI Integrity Guard registreert wat code-agenten wijzigen op jouw Mac. Neem een snapshot op het moment dat je werkt, bekijk de bestandsversies en herstel alleen de wijzigingen die je selecteert.

## Nieuw in 0.23.1.1

Kies uit 15 talen in het wereldmenu. Deze update voegt Frans, Japanse, Braziliaanse Portugees, vereenvoudigd Chinees, Koreaans, Italiaans, Pools, traditioneel Chinees, Turkse, Arabische en Nederlands toe. Arabisch gebruikt een rechts-naar-links layout. Opdrachten en code behouden hun oorspronkelijke richting.

## Beveiligings- en privacycontroles

**Swift-tests** · 315 geslaagd · 5 overgeslagen

**Beveiliging en privacy** · 8/8 · `guard-privacy-0.23.1.1.zip`

De ondertekende rapporten bevatten de Swift-testresultaten. De handleiding beschrijft de reikwijdte en de verificatie.

## Een sessie volgen

- Codex, Antigravity, Gemini CLI of Claude Code verbinden. Gebruik Protected Run voor een aangepaste opdracht.
- In Agent Pulse, volg processen, hulpmiddelen en verbindingen. Controleer gesignaleerde vaardigheden en verdacht gedrag. Vergelijk gemeld tokengebruik en RTK-schattingen.
- Vraag voor een ondersteunde netwerkverbinding of blokkeer een bestemming. Regels omvatten ondersteunde hooks en de beheerde HTTPS-tunnel. Deze build heeft geen systeemnetwerkfilter.
- Een rollback voor een of meerdere sessies voorstellen, een PDF- of TXT-bericht exporteren, of in combinatie werken met Veil om een gedeclareerde kopie te bewaken.

## Een looptask beheren

- Snelheid en herstel voorbereiding tonen de huidige stap en de verlopen tijd. Klik op Annuleren of druk op Esc voordat herstel begint. Guard voltooit een journaalcommit of een bestandsherstel zodra het begint.
- Een beveiligde CLI of MCP-start vereist een volledige basislijn en een lokale beslissing binnen 90 seconden. Een verbonden aanroep verliest de openstaande aanvraag.
- Het afbreken van een Time Machine-wacht geeft het bestuur terug aan Guard. De backup kan doorgaan in macOS. Andere agents behouden hun opnames.

## Probeer het

Volg vijf bestandswijzigingen in [Moonpost](examples/moonpost-guard.zip) en draai er twee terug. De gids behandelt ook regels voor bestemmingen, gemarkeerde vaardigheden en de overdracht aan Veil.

## Talen

De interface, waarschuwingen, rapportages, gidsen en Moonpost-demos zijn beschikbaar in alle 15 talen. Gebruik de links bovenaan deze pagina om de taal te wijzigen.

## Installeer

Gebruik de Developer ID DMG op Apple silicon met macOS 14 of nieuwer. Beëindig eerst de opnames. De app toont 0.23.1.1. De download gebruikt de vierdeelversie 0.23.1.1 voor automatische updates. Controleer het beeld in de downloadmap met de bijbehorende somherstelbestand.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.23.1.1-arm64-DeveloperID.dmg.sha256
```

Controleer de vrije ruimte en de snapshot-afdekking na installatie. Een activiteitslog bestaat niet in staat om een bestand te herstellen.
