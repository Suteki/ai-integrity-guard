# AI Integrity Guard 0.25.0

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · **Nederlands**

**[Gebruikershandleiding](https://suteki.github.io/ai-integrity-guard/0.25.0/nl/)** · [README](README.nl.md)

AI Integrity Guard voor macOS houdt bij wat AI-programmeeragenten doen en laat je ongewenste bestandswijzigingen ongedaan maken.

## Nieuw in 0.25.0

- **Agents instellen** · Guard maakt vóór de wijzigingen een reservekopie van de bestaande configuratiebestanden. Herstart de client na de update of verbind MCP opnieuw.
- **Monitoring pauzeren** → **Monitoring hervatten** · Voltooi beveiligde taken voordat je pauzeert. Agents blijven draaien zonder monitoring, nieuwe snapshots of controles. Monitoring blijft gepauzeerd na herstart.
- Poort 443 wordt vaak gebruikt voor HTTPS. Alleen het adres en de poort geven geen uitsluitsel over het precieze doel.
- Schakel in **Alle groepen** de optie **Alleen actief** in om actieve takken en bovenliggende knooppunten te zien. Verplaats het venster naar het gewenste scherm en open een kaart op volledig scherm. Esc brengt je terug. Met **Minimaliseer naar strook** blijft de bewaking actief. Klik op een verkleinde groep of kies **Herstel alles**.
- Open de RTK- of bash-kaart voor de samenvatting van de opdracht en zo mogelijk de testnaam. Drie punten geven verborgen argumenten aan. Controleer het PID en het protocol van de verbinding. Hetzelfde adres en dezelfde poort of een gelijktijdig modelverzoek geven slechts een aanwijzing voor de reden van het verkeer. Schakel **Taakdetails tonen in Agent Pulse** uit voordat je je scherm deelt.
- Kies A en B via bladwijzers. Klik in **Vergelijken → Bestanden** op een bestandsgebeurtenis om er ook zonder momentopname naartoe te gaan. De risicoteller en het rapport volgen het interval. Voor een inhoudsvergelijking zijn momentopnamen nodig. Filters beperken het terugdraaien niet tot zichtbare bestanden.
- `guard_set_goal` · Werk bij elke stap dezelfde kaart bij. Geef de ID van 24 tekens of een uniek type in de groep op. Gebruik daarna de ontvangen ID. Laat `target` weg voor de MCP-server zelf. Het optionele veld `subject` bevat maximaal 96 tekens en 240 UTF-8-bytes. Vermijd prompts, geheimen, paden en persoonsgegevens. Het label verdwijnt na vijf minuten of via `clear` zonder onderwerp.

## Beveiligings- en privacycontroles

**Tests** · 451 geslaagd · 5 overgeslagen

**Beveiliging en privacy** · 8/8 · `guard-privacy-0.25.0.zip`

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

Gebruik de Developer ID DMG op Apple silicon met macOS 14 of nieuwer. Beëindig eerst de opnames. De app toont 0.25.0. De download gebruikt de vierdeelversie 0.25.0.0 voor automatische updates. Controleer het beeld in de downloadmap met de bijbehorende somherstelbestand.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.0.0-arm64-DeveloperID.dmg.sha256
```

Controleer de vrije ruimte en de snapshot-afdekking na installatie. Een activiteitslog bestaat niet in staat om een bestand te herstellen.
