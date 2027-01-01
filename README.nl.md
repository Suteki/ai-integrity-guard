# AI Integrity Guard

[![Versie 0.23.1.1](badges/nl/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) [![Swift-tests 315 geslaagd](badges/nl/swift.svg)](#beveiliging-en-transparantie) [![Overgeslagen 5](badges/nl/skips.svg)](#beveiliging-en-transparantie) [![Beveiliging en privacy 8/8](badges/nl/checks.svg)](#beveiliging-en-transparantie) [![macOS Genotariseerd](badges/nl/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) [![Rapporten Ondertekend](badges/nl/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/guard-privacy-0.23.1.1.zip)

[Controles door de ontwikkelaar en versiegeschiedenis](#beveiliging-en-transparantie)

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [한국어](README.ko.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [繁體中文](README.zh-Hant.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · **Nederlands**

**[Gebruikershandleiding](https://suteki.github.io/ai-integrity-guard/0.23.1.1/nl/)** · [Download voor Mac](https://github.com/Suteki/ai-integrity-guard/releases) · [Versienotities · 0.23.1.1](NOTES.nl.md)

**AI Integrity Guard** voor macOS houdt bij wat AI-programmeeragenten doen en laat je ongewenste bestandswijzigingen ongedaan maken.

Guard kan een lokale snapshot maken van je project voordat een agent begint. Terwijl de agent werkt, kun je zien welke bestanden gewijzigd worden, welke tools er worden uitgevoerd en waar de agent verbinding mee maakt. Bekijk de verschillen uit één of meerdere sessies en herstel alleen de bestanden die je selecteert.

Guard werkt op zijn eigen. Paar het met [Veil](https://github.com/Suteki/veil-releases) om werk te monitoren op een gecodeerde kop van je code.

![Van Kiro en vijf werkers tot twee geselecteerde bestanden en een rollback-record](media/nl/moonpost.gif)

*Moonpost, vlucht MP-07. Daadwerkelijke Guard-schermen met fictieve agents en verkeer. De demo wijzigt vijf bestanden op schijf en rollt twee terug. De CPU, quota en token-waarden zijn voorbeelden.*

## Installeer en controleer de dekking

Om de taal te veranderen, open **Instellingen** en gebruik het wereldkaartmenu in de bovenrechte hoek.

1. Open de gesigneerd en ge-notariseerd DMG voor Apple silicon op macOS 14 of later. Sleep **AI Integrity Guard** naar Applications en start het daar op. Houd één actieve kop open. Beëindig de opnames voordat je de app vervangt.
2. In **Instellingen → Beveiliging**, verbind je client. Codex Desktop en CLI, Antigravity, Gemini CLI en Claude Code kunnen hooks versturen. Bevestig de betrouwbaarheid van de client als gevraagd, dan start een nieuwe sessie. Voor een ander hulpmiddel gebruik je **Beveiligde uitvoering** en kies de opdracht.
3. Open **Health Check** en voer **Recovery Test** uit op gebruiksvrije bestanden. Controleer de projectmap, opslagreservering en opnamestatus voordat u terugval gebruikt. Een aangesloten hook alleen bewijst niet dat een snapshot bestaat.

[Verbindingen van agents](media/nl/protection.png) · [Sessiegeschiedenis](media/nl/history.png) · [Liveactiviteit](media/nl/activity.png)

## Offline modus

Open **Instellingen → Privacy** om te zien wat op je Mac blijft, wanneer de app verbinding maakt en hoe je de geïnstalleerde versie kunt controleren. Schakel **Offline modus** in om controles op updates, downloads, afstandsbasede integriteitscontroles en feedback te pauzeren. Je kunt de lokale signature nog steeds controleren. Guard pauzeert ook het bijwerken van de bedreigingslijst, IP-lookups en nieuwe verbindingen via zijn beheerde tunnel.

Schakel het per app apart in. Het isolateert andere agents, browsers of systeemdiensten niet. Schakel het uit om updates te ontvangen.

## Beveiliging en transparantie

De ontwikkelaar voert de Swift-tests uit en vermeldt overgeslagen tests apart. De acht controles omvatten analyse van Swift-code, geheimen in bestanden en de Git-geschiedenis, bekende kwetsbaarheden in afhankelijkheden, wijzigingen in gevoelige aanroepen, het privacymanifest, het gedrag van CLI en MCP in isolatie en de ondertekening en notarisatie door Apple.

Deze controles van de ontwikkelaar gelden alleen voor de genoemde builds en scenario’s. De inhoud van versleuteld verkeer is niet onderzocht. Gegevensoverdracht in andere situaties blijft mogelijk. De resultaten vormen geen onafhankelijke certificering.

| Versie | Build | Swift-tests · geslaagd | Overgeslagen | Beveiliging en privacy | Rapporten |
|---|---:|---:|---:|---:|---|
| [0.23.1.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) | 83 | 315 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/guard-privacy-0.23.1.1.zip) · [PDF](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/Audit-Summary-0.23.1.1.pdf) |
| [0.23.0.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.0.1) | 79 | 309 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.0.1/guard-privacy-0.23.0.1.zip) · [PDF](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.0.1/Audit-Summary-0.23.0.1.pdf) |
| [0.22.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.22.1.0) | 77 | · | · | · | Geen rapport gepubliceerd |

De PDF vat beide apps samen. Het ZIP-bestand bevat de ondertekende rapporten voor deze app.

Voor 0.23.0.1 komen de Swift-aantallen uit de laatste testlogboeken. De PDF vat beide apps samen. Het ZIP-bestand bevat de ondertekende rapporten van de acht controles.

### Installeer de installer

Download de DMG en `guard-privacy-0.23.1.1.zip` uit dezelfde release. Extraheer de ZIP naast de DMG. De map bevat ondertekende PDF- en JSON rapporten, een softwareinventaris en een standalone-verificator. Controleer de openbare sleutelfingerprint via een apart betrouwbare kanal. In Terminal, open de map die `verify.py` bevat en voer deze opdracht uit met Python 3.10 of nieuwer.

```sh
python3 -B verify.py ../AI-Integrity-Guard-0.23.1.1-arm64-DeveloperID.dmg . --trusted-key-sha256 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5
```

## Houd de route, herstel de brandstofwijziging

In de Moonpost demo verbetert een agent een leveringsroute, maar vermindert daarna ook de brandstofreserves en laat een debugbestand achter. Behoud de nieuwe route en herstel de twee ongewenste wijzigingen.

[Download Moonpost](examples/moonpost-guard.zip) en extraher het in een nieuwe map. U kunt deze oefening uitvoeren zonder dat u een modelaccount hebt. De ingesloten README legt de kopieeropdracht uit.

1. Druk op **⌘N**, selecteer alleen `Moonpost/Before`, kies **Aangepaste opdracht** en voer de volgende regel in.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. Kies **Prepare Run**. Controleer de pad en de initiele snapshot, dan kies **Run**. Open de [sessie](media/nl/session.png) en inspecteer de [bestandsverschil](media/nl/files.png). Er zijn 48 parcelen en drie stops, maar slechts 5% brandstof in reserve.
3. Kies alleen `flight.json` en `debug.trace`. Kies **Preview Rollback… → Safe**. Verwacht één vervanging en één verwijdering. Annuleer als je andere paden ziet.
4. Kies **Roll Back · 2**. Controleer [de rollback record](media/nl/result.png). De reserve is terug naar 20%. De spoorweg is verdwenen. De route, kaart en test blijven staan.

![Safe preview met één vervanging en één deletie](media/nl/rollback.png)

U kunt ook [een live batch bekijken in Agent Pulse](media/nl/batch.png). Voor meerdere runs selecteer je ze in **Session History** en bekijk je de samengevoegde voorbeeldweergave. Safe modus overslaat conflicten, gaps en onzekerheid over eigenaar. Controleer overlappende bewerkingen voordat je een andere beleid kiest. Maak een herstelpunt aan voordat je werk uitgevoerd wordt door meerdere agents.

## Volg de werkzaamheden

![Kiro, RTK, een anoniemiserer en vijf werkbranche in Agent Pulse](media/nl/tree.png)

In **Agent Pulse**, open een node voor zijn ouder, geobserveerde activiteit, tijd en beschikbare bestands- of netwerkgegevens. In de herhaling stuurt Kiro via RTK en een anoniemiserer naar Codex, Antigravity, Claude Code en twee lokale werkers genaamd Qwen3 en Qwen4. De downloadbare oefening gebruikt een enkele lokale opdracht.

- Vergelijk [resource gebruik](media/nl/resources.png) per proces. Gebruik Timeline om te zien wanneer werk overliep, of Destinations om verbindingen te groeperen. Verberg ongebruikte weergaven in Instellingen.
- In [Statistics](media/nl/statistics.png), filteren we de kalender per agent en model. De kleur identificeert de leider, de intensiteit toont de gecombineerde activiteit. Vergelijk invoer, gecacheerde tokens, uitvoer en gemelde quotum. RTK-voordelen zijn schattingen waarbij metingen beschikbaar zijn. Een ontbrekend waarde betekent dat Guard geen lezing heeft.
- Beheer [geflaggde activiteit](media/nl/suspicious.png) en [vaardigheden](media/nl/skills.png). Een download die direct naar een interpreter wordt gestuurd vereist onderzoek. Controleer de bron, bestanden en de oproep voordat een vaardigheid wordt verwijderd. Een waarschuwing alleen kan geen intentie bevestigen.

## Bepaal welke aanvragen verder kunnen gaan

![Een aanvraag voor een fictieve subdomein komt overeen met de parent domein](media/nl/prompt.png)

Onder **Beveiliging → Agent Firewal** kies je **Smart Protection**. In **Beveiliging → Risicolijst** kies je **Vraag**. Open de [doellijst](media/nl/threats.png), voeg `orbit.example` toe en kies de promptpolitiek voor ondersteunde tool calls. In dit voorbeeld komt `data.orbit.example` overeen met de regel. Blokkeer of stel de oproep in voor deze sessie, of via een opgeslagen regel. Verwijder een uitzondering wanneer deze niet meer nodig is.

- Gebruik **Monitoring** om matches te observeren, **Ask First** om onbekende bestemmingen te controleren of **Lockdown** om gevoelige aanvragen te beperken tot expliciete toestemmingen. Stel de regel in op de bedoelde host, poort, agent en duur. Gebruik **File** om een lijst in te voeren of te exporteren. Een URL bijdraagt alleen zijn host. Controleer de optionele HaGeZi-lijst voordat deze wordt toegepast of automatisch wordt vernieuwd.
- Voor een compatibele beveiligde opdracht, schakel **Beheer HTTPS** in. De client heeft een geauthenticeerde CONNECT-proxy nodig. [Verbinding afsluiten](media/nl/connection.png) beëindigt een beheerde stroom. Voeg een blokkeringregel toe om een nieuwe beveiligde verbinding te voorkomen. De afbeelding gebruikt een gesimuleerde stroom.
- Controleer de [regels voor bestanden en mappen](media/nl/access.png) apart. Bekijk de [actieve beveiligingsmodus](media/nl/firewall.png) voordat je een agent start.

**Deze versie bevat geen netwerkfilter op systeemniveau.** De regels gelden voor ondersteunde hooks van de client en de beheerde tunnel. Ander verkeer kan doorgaan. Laat de beveiligingssoftware, VPN’s en het apparaatbeheer van je organisatie actief.

## Paar met Veil

Maak een gemaskerde kopie in Veil, activeer de bescherming met Guard en controleer de sessie in Agent Pulse. [Bekijk de handover](media/nl/handoff.png) om opgevoerde opdrachten, pogingen om de oorsprong te bereiken en afwijzingen te controleren. De aparte voorbeeld van Codex registreert drie opdrachten, één poging om de bron te bereiken en één gemeld verzoek tot afwijzing. Het toegangstelling hangt af van de paden die de client rapporteert. Controleer de herstelde namen in Veil en sla de voorstel apart op. Bepaal zelf wat je in je eigen repository moet integreren.

## Terminal en MCP

Gebruik de uitvoerbare bestand dat de loopt channel. Deze commando's controleren registratie, opslag en herstel.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

In **Instellingen → Gezondheidscontrole → MCP instellen**, kies een MCP-client en controleer de configuratie voordat je deze verbindt. Herstart de client en vraag naar `guard_preflight`. Stel workflow-toegang alleen in wanneer nodig. Een beveiligde start vereist lokale goedkeuring en een volledige basislijn. Guard biedt je 90 seconden om te beslissen. Exporteer een PDF of TXT rapport uit de rapportvoorbeeldweergave.

## Houd een hersteltraject vast

In **Herstelpunten**, sla de werkende toestand van een map op voor een langdurige taak. In **Instellingen → Opslag**, controleer de opslagduur en vrije ruimte of kies externe opslag. Een geplande snapshot vereist dat Guard actief is. Een Time Machine-backup is een apart hersteloptie.

Gebruik **Beheer gegevens…** om de versleutelde geschiedenis te exporteren. Sla de sleutel apart op en controleer de archief vooraf voordat je iets verwijdert. Importeer alleen archieven die je vertrouwt. Voor een rapport kies je de secties die je wilt delen, in plaats van de volledige geschiedenis te exporteren.

## Voor u op roll-back kunt vertrouwen

- Bevestig **Snapshot klaar** voor het exacte project. Te weinig ruimte, ontbrekende permissingen of een onbeschikbare map kunnen slechts een activiteitsregistratie laten overblijven. Houd een afzonderlijke backup.
- Een mapsnapshot kan geheime bestanden en credentiaal bevatten. Geef geëxporteerde archieven bescherming. Lees rapporten vooraf bij deling. Het wissen van de geschiedenis kan de versies verwijderen die nodig zijn voor herstel.
- Wijzigingen die gemaakt zijn door een andere proces in dezelfde map kunnen verschijnen in dezelfde diff. Rollback kan geuploade gegevens niet herstellen, remote API-requests niet ongedaan maken of de hele Mac herstellen.
- Een verbinding kan meerdere aanvragen bevatten. Versleutelde verkeer, kindproces en hulpmiddelen buiten de ondersteunde hooks kunnen slechts gedeeltelijk zichtbaar zijn. Gebruik een geïsoleerde gast voor werk dat niet moet bereiken naar de oorspronkelijke.
