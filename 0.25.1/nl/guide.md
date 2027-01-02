# AI Integrity Guard · 0.25.1

[Gebruikershandleiding](https://suteki.github.io/ai-integrity-guard/0.25.1/nl/) · [Download voor Mac](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)


### Aan de slag

- [Overzicht](#overview)
- [Installeer en controleer de dekking](#install)
- [Werken met codeagenten](#cases)
- [Voor u op roll-back kunt vertrouwen](#limits)

### Voorbeeldproject

- [Houd de route, herstel de brandstofwijziging](#moonpost)

### Instructies

- [Automatische bescherming voor agents](#g-connect)
- [Beveiligde uitvoering](#g-run)
- [Activiteitenfeed](#g-activity)
- [Volg de werkzaamheden](#pulse)
- [Door agent gemeld doel](#g-goal)
- [Samenvatting van opdracht · Netwerkverbinding](#g-command)
- [Terugkijken](#replay)
- [Sessiegeschiedenis](#g-history)
- [Herstelpunten](#g-points)
- [Guard historie](#g-storage)
- [Firewall voor agents](#g-rules)
- [Bepaal welke aanvragen verder kunnen gaan](#firewall)
- [Vaardigheden](#g-skills)
- [Statistieken](#g-reports)
- [Isolatie](#g-isolation)
- [Statuscontrole](#g-recovery)
- [Paar met Veil](#connected)
- [Houd een hersteltraject vast](#recovery)

### Naslagwerk

- [Sneltoetsen en voorkeuren](#shortcuts)
- [Toegankelijkheid](#accessibility)
- [Terminal en MCP](#terminal)
- [CLI-naslaggids](#cli-reference)
- [MCP-hulpmiddelen](#mcp-tools)
- [Offline modus](#offline)
- [Een looptask beheren](#cancel)
- [Versie-informatie](#release)

<a id="overview"></a>

## Overzicht

**AI Integrity Guard** voor macOS houdt bij wat AI-programmeeragenten doen en laat je ongewenste bestandswijzigingen ongedaan maken.

Guard kan een lokale snapshot maken van je project voordat een agent begint. Terwijl de agent werkt, kun je zien welke bestanden gewijzigd worden, welke tools er worden uitgevoerd en waar de agent verbinding mee maakt. Bekijk de verschillen uit één of meerdere sessies en herstel alleen de bestanden die je selecteert.

Guard werkt op zijn eigen. Paar het met [Veil](https://suteki.github.io/veil/0.25.1/nl/) om werk te monitoren op een gecodeerde kop van je code.

[GateCheck](https://github.com/Suteki/gatecheck) controleert de beveiligingsinstellingen van macOS, DNS en Git-repositories zonder iets te wijzigen.

![Van Kiro en vijf werkers tot twee geselecteerde bestanden en een rollback-record](../media/nl/moonpost.gif)

*Moonpost, vlucht MP-07. Daadwerkelijke Guard-schermen met fictieve agents en verkeer. De demo wijzigt vijf bestanden op schijf en rollt twee terug. De CPU, quota en token-waarden zijn voorbeelden.* Alle gegevens van Moonpost zijn fictief, inclusief de sessie- en kaart-ID’s.

<a id="install"></a>

## Installeer en controleer de dekking

[Download voor Mac · 0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)

Opnieuw openen brengt je naar het actieve venster van dezelfde macOS-account. CLI en MCP kunnen tegelijk draaien.

Om de taal te veranderen, open **Instellingen** en gebruik het wereldkaartmenu in de bovenrechte hoek.

1. Open de gesigneerd en ge-notariseerd DMG voor Apple silicon op macOS 14 of later. Sleep **AI Integrity Guard** naar Applications en start het daar op. Houd één actieve kop open. Beëindig de opnames voordat je de app vervangt.
2. In **Instellingen → Beveiliging**, verbind je client. Codex Desktop en CLI, Antigravity, Gemini CLI en Claude Code kunnen hooks versturen. Bevestig de betrouwbaarheid van de client als gevraagd, dan start een nieuwe sessie. Voor een ander hulpmiddel gebruik je **Beveiligde uitvoering** en kies de opdracht.
3. Open **Health Check** en voer **Recovery Test** uit op gebruiksvrije bestanden. Controleer de projectmap, opslagreservering en opnamestatus voordat u terugval gebruikt. Een aangesloten hook alleen bewijst niet dat een snapshot bestaat.

[Verbindingen van agents](../media/nl/protection.png) · [Sessiegeschiedenis](../media/nl/history.png) · [Liveactiviteit](../media/nl/activity.png)

![Installeer en controleer de dekking](../media/nl/protection.png)

<a id="cases"></a>

## Werken met codeagenten

**Ik zie Codex op de kaart. Kan ik de volgende wijziging terugdraaien?** Controleer de [verbinding met de agent](../media/nl/protection.png) en start een nieuwe chat in de projectmap. Wacht tot de momentopname van die map klaar is. Stel de taak uit als er te weinig ruimte is. Achteraf ruimte vrijmaken brengt de oorspronkelijke bestanden niet terug.

**Twee agenten en ik hebben hetzelfde project bewerkt.** Selecteer beide uitvoeringen in de [sessiegeschiedenis](../media/nl/history.png). Laat `config.json` uitgevinkt om je wijzigingen te behouden. Controleer in het herstelvoorbeeld of alleen de gegenereerde bestanden zijn geselecteerd.

**Een nieuwe skill wil een onbekend domein bereiken.** Weiger het verzoek als Guard om toestemming vraagt. Controleer [de bron van de skill en wie deze heeft aangeroepen](../media/nl/skills.png). Vergelijk het domein met de verwachte dienst. Een gedeeld IP-adres zegt niet wie het verzoek deed.

**Het tokengebruik is vannacht flink gestegen.** Kies de dag in [Statistieken](../media/nl/statistics.png) en vergelijk agenten en modellen. Komt de stijging vooral door invoer uit de cache, controleer dan de werkelijke kosten bij de aanbieder.

![Activiteitenfeed](../media/nl/suspicious.png)

<a id="limits"></a>

## Voor u op roll-back kunt vertrouwen

- Bevestig **Snapshot klaar** voor het exacte project. Te weinig ruimte, ontbrekende permissingen of een onbeschikbare map kunnen slechts een activiteitsregistratie laten overblijven. Houd een afzonderlijke backup.
- Een mapsnapshot kan geheime bestanden en credentiaal bevatten. Geef geëxporteerde archieven bescherming. Lees rapporten vooraf bij deling. Het wissen van de geschiedenis kan de versies verwijderen die nodig zijn voor herstel.
- Wijzigingen die gemaakt zijn door een andere proces in dezelfde map kunnen verschijnen in dezelfde diff. Rollback kan geuploade gegevens niet herstellen, remote API-requests niet ongedaan maken of de hele Mac herstellen.
- Een verbinding kan meerdere aanvragen bevatten. Versleutelde verkeer, kindproces en hulpmiddelen buiten de ondersteunde hooks kunnen slechts gedeeltelijk zichtbaar zijn. Gebruik een geïsoleerde gast voor werk dat niet moet bereiken naar de oorspronkelijke.

![Voor u op roll-back kunt vertrouwen](../media/nl/space.png)

<a id="moonpost"></a>

## Houd de route, herstel de brandstofwijziging

In de Moonpost demo verbetert een agent een leveringsroute, maar vermindert daarna ook de brandstofreserves en laat een debugbestand achter. Behoud de nieuwe route en herstel de twee ongewenste wijzigingen.

[Download Moonpost](../examples/moonpost-guard.zip) en extraher het in een nieuwe map. U kunt deze oefening uitvoeren zonder dat u een modelaccount hebt. De ingesloten README legt de kopieeropdracht uit.

1. Druk op **⌘N**, selecteer alleen `Moonpost/Before`, kies **Aangepaste opdracht** en voer de volgende regel in.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. Kies **Prepare Run**. Controleer de pad en de initiele snapshot, dan kies **Run**. Open de [sessie](../media/nl/session.png) en inspecteer de [bestandsverschil](../media/nl/files.png). Er zijn 48 parcelen en drie stops, maar slechts 5% brandstof in reserve.
3. Kies alleen `flight.json` en `debug.trace`. Kies **Preview Rollback… → Safe**. Verwacht één vervanging en één verwijdering. Annuleer als je andere paden ziet.
4. Kies **Roll Back · 2**. Controleer [de rollback record](../media/nl/result.png). De reserve is terug naar 20%. De spoorweg is verdwenen. De route, kaart en test blijven staan.

![Safe preview met één vervanging en één deletie](../media/nl/rollback.png)

U kunt ook [een live batch bekijken in Agent Pulse](../media/nl/batch.png). Voor meerdere runs selecteer je ze in **Session History** en bekijk je de samengevoegde voorbeeldweergave. Safe modus overslaat conflicten, gaps en onzekerheid over eigenaar. Controleer overlappende bewerkingen voordat je een andere beleid kiest. Maak een herstelpunt aan voordat je werk uitgevoerd wordt door meerdere agents.

<a id="g-connect"></a>

## Automatische bescherming voor agents

**Agents instellen** · Guard maakt vóór de wijzigingen een reservekopie van de bestaande configuratiebestanden. Herstart de client na de update of verbind MCP opnieuw.

**Monitoring pauzeren** → **Monitoring hervatten**

Voltooi beveiligde taken voordat je pauzeert. Agents blijven draaien zonder monitoring, nieuwe snapshots of controles. Monitoring blijft gepauzeerd na herstart.

**Instellingen → Bescherming → Automatische bescherming voor agents** · Standaard ingeschakeld voor verbonden agents. Haal het vinkje weg om automatische opnamen en adrescontroles te pauzeren. Je keuze blijft na opnieuw verbinden behouden.

Test de koppeling eerst in een tijdelijk project. Vraag de agent alleen `check.txt` aan te maken en open de bijbehorende registratie in Guard.

1. **Instellingen → Bescherming → Automatische bescherming voor agents → Verbind** (⌘,). Koppel elke gewenste client en start een nieuwe sessie.
2. **Kanalen controleren**. De test controleert alleen de verbinding en maakt geen momentopname.
3. Controleer vóór gebruik in het echte project de status **Momentopname gereed**.

### Client

- **Codex Desktop / CLI** · Keur de opdrachten van Guard goed onder Hooks. De opname loopt van de aanvraag tot de melding dat het werk klaar is.
- **Antigravity** · Meerdere modelaanroepen kunnen bij dezelfde opname horen. Wacht tot de hoofdaanvraag is afgerond.
- **Gemini CLI** · Controleer het begin en einde van de beurt van de agent of het einde van de sessie.
- **Claude Code** · Zoek de aanvraag en de melding van een stop, fout of sessie-einde.

**Loggen alleen · Geen momentopname**. Controleer de vrije ruimte of kies een kleinere map. Alleen het logboek is onvoldoende voor herstel.

**Verbreek verbinding**. Wacht tot de huidige taak klaar is voordat je de verbinding met de client verbreekt.

![Automatische bescherming voor agents](../media/nl/protection.png)

![Automatische bescherming voor agents](../media/nl/integrations.png)

<a id="g-run"></a>

## Beveiligde uitvoering

Kies een lege map buiten de repository. Voer `touch check.txt` één keer uit. Er hoort precies één nieuw bestand te verschijnen.

1. **⌘N → Map kiezen → Aangepaste opdracht**. Gebruik een niet-interactieve opdracht zonder wachtwoorden of sleutels.
2. **Andere map beschermen**. Controleer verborgen bestanden en extra mappen.
3. **Run voorbereiden → Voer uit** → Bestanden → Verschil

**Instellingen → Integraties → Aanpassen van agent**. Kies het uitvoerbare bestand van de agent. Een gedeelde interpreter als Node.js kan ook andere processen meenemen.

**Cursor / GitHub Copilot** · **Integraties → Kopieer gebeurtenisinstellingen**. Lees het fragment en voeg de relevante onderdelen toe aan de clientinstellingen. Alleen kopiëren verandert niets. Gebeurtenissen op zich leveren geen momentopname op.

**Instellingen → Toetsing → Detecteer agentprocessen in de achtergrond**. Mapgebeurtenissen kunnen niet bepalen wie een bestand heeft gewijzigd. Maak een herstelpunt aan voordat je veranderingen maakt.

![Beveiligde uitvoering](../media/nl/launch.png)

![Sessiegeschiedenis](../media/nl/batch.png)

<a id="g-activity"></a>

## Activiteitenfeed

Een proces leest een bestand terwijl een ander gegevens verstuurt. Ga na wie elk proces heeft gestart voordat je een verband legt.

1. **⇧⌘L → Agent Pulse → Boom**. Zoek op PID en open het onderliggende knooppunt. Controleer het bovenliggende proces en de verstreken tijd.
2. **Bronnen**. Agent totaals inclusief kindproces. Balken zijn relatief ten opzichte van de grootste waarde in elke kolom.
3. **Doelen**. Pijlen tonen de richting van de verkeer. Een gedeelde adres biedt geen communicatie tussen agents.
4. **⇧⌘A → Activiteitenfeed → 15 min → Pauzeer**. Alleen het scherm pauzeert. De opname gaat door.
5. **Alleen geïnformeerd items weergeven** · Pad, agent of adres

**Netwerk → Diagnoses voor deze run** · Ontvangen / Verzonden / Verbindingen / Integratie aanvragen

![Activiteitenfeed](../media/nl/activity.png)

![Beveiligde uitvoering](../media/nl/session.png)

<a id="pulse"></a>

## Volg de werkzaamheden

Schakel in **Alle groepen** de optie **Alleen actief** in om actieve takken en bovenliggende knooppunten te zien. Verplaats het venster naar het gewenste scherm en open een kaart op volledig scherm. Esc brengt je terug. Met **Minimaliseer naar strook** blijft de bewaking actief. Klik op een verkleinde groep of kies **Herstel alles**.

![Kiro, RTK, een anoniemiserer en vijf werkbranche in Agent Pulse](../media/nl/tree.png)

In **Agent Pulse**, open een node voor zijn ouder, geobserveerde activiteit, tijd en beschikbare bestands- of netwerkgegevens. In de herhaling stuurt Kiro via RTK en een anoniemiserer naar Codex, Antigravity, Claude Code en twee lokale werkers genaamd Qwen3 en Qwen4. De downloadbare oefening gebruikt een enkele lokale opdracht.

- Vergelijk [resource gebruik](../media/nl/resources.png) per proces. Gebruik Timeline om te zien wanneer werk overliep, of Destinations om verbindingen te groeperen. Verberg ongebruikte weergaven in Instellingen.
- In [Statistics](../media/nl/statistics.png), filteren we de kalender per agent en model. De kleur identificeert de leider, de intensiteit toont de gecombineerde activiteit. Vergelijk invoer, gecacheerde tokens, uitvoer en gemelde quotum. RTK-voordelen zijn schattingen waarbij metingen beschikbaar zijn. Een ontbrekend waarde betekent dat Guard geen lezing heeft.
- Beheer [geflaggde activiteit](../media/nl/suspicious.png) en [vaardigheden](../media/nl/skills.png). Een download die direct naar een interpreter wordt gestuurd vereist onderzoek. Controleer de bron, bestanden en de oproep voordat een vaardigheid wordt verwijderd. Een waarschuwing alleen kan geen intentie bevestigen.

[Door agent gemeld doel](#g-goal) · [Samenvatting van opdracht · Netwerkverbinding](#g-command) · [Terugkijken](#replay)

<a id="g-goal"></a>

## Door agent gemeld doel

[`guard_set_goal`](#mcp-tools) · `--workflow`

Werk bij elke stap dezelfde kaart bij. Geef de ID van 24 tekens of een uniek type in de groep op. Gebruik daarna de ontvangen ID. Laat `target` weg voor de MCP-server zelf. Het optionele veld `subject` bevat maximaal 96 tekens en 240 UTF-8-bytes. Vermijd prompts, geheimen, paden en persoonsgegevens. Het label verdwijnt na vijf minuten of via `clear` zonder onderwerp.

**Door agent gemeld doel** · `landingReserve`

**Gebeurtenis** · `RouteTests.testReserve`

![Door agent gemeld doel · landingReserve](../media/nl/goal.png)

**Toetsing → Taakdetails tonen in Agent Pulse**

![Taakdetails tonen in Agent Pulse](../media/nl/monitoring.png)

Alle gegevens van Moonpost zijn fictief, inclusief de sessie- en kaart-ID’s.

<a id="g-command"></a>

## Samenvatting van opdracht · Netwerkverbinding

Poort 443 wordt vaak gebruikt voor HTTPS. Alleen het adres en de poort geven geen uitsluitsel over het precieze doel.

Open de RTK- of bash-kaart voor de samenvatting van de opdracht en zo mogelijk de testnaam. Drie punten geven verborgen argumenten aan. Controleer het PID en het protocol van de verbinding. Hetzelfde adres en dezelfde poort of een gelijktijdig modelverzoek geven slechts een aanwijzing voor de reden van het verkeer. Schakel **Taakdetails tonen in Agent Pulse** uit voordat je je scherm deelt.

![Samenvatting van opdracht · RouteTests.testReserve](../media/nl/command.png)

![Netwerkverbinding · 192.0.2.5:443](../media/nl/destination.png)

MCP-kaart-ID · [`guard_set_goal`](#mcp-tools)

Alle gegevens van Moonpost zijn fictief, inclusief de sessie- en kaart-ID’s.

<a id="replay"></a>

## Terugkijken

[Bekijk demo](../media/nl/review.gif)

**Alle groepen → Per app** · Vergelijk alle groepen of groepeer processen per app. Twee PID’s kunnen bij één chat horen.

**⌥⌘L** · **Volg in schermvullende weergave** · Verplaats het venster eerst naar het juiste scherm. Druk op Esc om terug te gaan.

### Agent Pulse → Kaart → Terugkijken

Kies de agent, het project en de kanalen. Klik in de tijdlijn of gebruik ← en → als de tijdlijn focus heeft. De spatiebalk start of pauzeert het afspelen. Je positie blijft behouden als je van weergave wisselt.

**Pauzeren bij risico's** · Pauzeert bij een gemarkeerde gebeurtenis. De opname loopt door.

**Bladwijzer toevoegen → Bladwijzers** · Bewaar de huidige gebeurtenis en keer terug via het menu ernaast. Bij het wissen van de geschiedenis verdwijnen de bladwijzers.

### Geselecteerd interval

**Vergelijken → Gebeurtenissen** · Stel A en B in of sleep met Shift ingedrukt. Gebeurtenisfilters beperken de lijst. Vergelijk de eerste en laatste beschikbare momentopname in de periode. Het verschil bewijst niet wie het bestand heeft bewerkt of wanneer.

**Vergelijken → Momentopnamen → Terugdraaien voorvertonen** · Selecteer in het hoofdvenster volledige sessies met beide momentopnamen. Gebeurtenisfilters beperken de bestanden niet. Controleer de paden en deselecteer wijzigingen die je wilt behouden voordat je bevestigt. Guard slaat conflicten over.

**Rapport** · Exporteer de geselecteerde of zichtbare periode als PDF of TXT.

Kies A en B via bladwijzers. Klik in **Vergelijken → Bestanden** op een bestandsgebeurtenis om er ook zonder momentopname naartoe te gaan. De risicoteller en het rapport volgen het interval. Voor een inhoudsvergelijking zijn momentopnamen nodig. Filters beperken het terugdraaien niet tot zichtbare bestanden.

![Terugkijken](../media/nl/replay.png)

![Terugkijken · Vergelijken](../media/nl/interval.png)

![Terugkijken · Bestanden](../media/nl/interval-files.png)

<a id="g-history"></a>

## Sessiegeschiedenis

Als twee agents `route.json` hebben gewijzigd, pauzeer ze dan allebei en bewaar je eigen wijzigingen apart.

1. **⌘2 → ⌘F** · Project, bestand, agent of PID. Sessies zonder momentopnamen staan in de log. Ze kunnen niet bevestigen dat bestanden onveranderd bleven.
2. **Kaart wijzigen** → `route.json`
3. **Bestanden → Vooraf / Na / Verschil**. Kijk of de latere versie een wijziging bevat die je wilt behouden.
4. **Sessies selecteren → Veranderingen weergeven → Terugdraaien voorvertonen** (⇧⌘R). Selecteer beide uitvoeringen. Wis de filters en controleer alle geselecteerde paden, ook verwijderingen, voordat je bevestigt.

### Terugdraaien voorvertonen

- **Veilig**. Slaat conflicten, hiaten en wijzigingen van onduidelijke herkomst over.
- **Samenvoegen bewerkingen**. Behoudt compatibele tekstwijzigingen en slaat bestanden met openstaande conflicten over.
- **Volledig herstel**. Herstelt de paden per project naar het begin van de eerste geselecteerde sessie. Je kunt hiermee nieuwer werk overschrijven.

**Terugdraaien ongedaan maken**. Open de nieuwe vermelding van de terugdraaiing, controleer het omgekeerde plan en bevestig. Controleer bij meerdere projecten elke vermelding apart.

![Sessiegeschiedenis](../media/nl/files.png)

![Sessiegeschiedenis](../media/nl/history.png)

<a id="g-points"></a>

## Herstelpunten

Leg vóór een migratie de beginsituatie vast. Zet de datum in de naam.

1. **⇧⌘S → Naam van herstelpunt → Herstelpunt opslaan**. Wacht tot alle schrijfbewerkingen klaar zijn. Controleer de map en overgeslagen onderdelen.
2. **Herstelpunten → Vergelijk met Mac**. Vergelijk na de migratie de versies en selecteer alleen de paden die je wilt herstellen.
3. **Instellingen → Opslag → Planen tijdens het uitvoeren van Guard → Map kiezen voor planning**. Kies een interval en laat Guard actief.
4. **Kies externe opslag**. Gebruik een ondersteunde schijf met minstens de capaciteit van de interne schijf. Laat de schijf aangesloten om versies te lezen.

**Start backup van Time Machine**. Stel eerst een Time Machine-disk in Systeeminstellingen in. Guard-herstelpunten werken onafhankelijk.

![Herstelpunten](../media/nl/point.png)

![Houd de route, herstel de brandstofwijziging](../media/nl/result.png)

<a id="g-storage"></a>

## Guard historie

Beëindig de opnamen en sluit de schijven met opgeslagen versies aan voordat je naar een andere Mac overstapt.

1. **Instellingen → Opslag → Data beheren** · Guard historie
2. **Exporteer → Ik heb de sleutel opgeslagen → Kies map en exporteer**. Bewaar het archief buiten het project.
3. **Importeer → Archief kiezen → Archief sleutel → Archief verifiëren**. Bewaar de sleutel apart. Controleer het archief voordat je de geschiedenis wist.
4. **Importeren**. Importeer alleen je eigen archief. Projecten blijven intact.

**Alles wissen**. Wissen verwijdert ook vastgezette herstelpunten en gekoppelde versies op aangesloten schijven.

![Guard historie](../media/nl/archive.png)

![Houd een hersteltraject vast](../media/nl/storage.png)

<a id="g-rules"></a>

## Firewall voor agents

Gebruik een fictief domein om de regel te testen voordat je een echte dienst toegang geeft.

1. **Beveiliging → Firewall voor agents → Slimme bescherming**. Alleen ondersteunde toolaanroepen en de beheerde tunnel vallen onder de beveiliging.
2. **Risicolijst → Vraag**. Voeg `orbit.example` toe. De regel geldt ook voor `data.orbit.example`.
3. **Sta één keer toe / Huidige sessie**. Eén aanroep of verbinding, of tot het einde van de beurt of beveiligde uitvoering.
4. **Uitzonderingen → Ondertekenen**. Expliciete blokkades hebben voorrang.

**Regels toevoegen → Doel → Poort → Duur** · 1 uur / 24 uur

**Risicolijst → Bestand** · Importeer / Persoonlijke lijst exporteren / Gehele lijst exporteren

**HaGeZi TIF Mini** · Downloaden → Pas toe → Elke 8 uur bijwerken

**HTTPS beheren → Sluit verbinding**. Gebruik voor een beveiligde opdracht een client die een CONNECT-proxy met authenticatie ondersteunt. Dit kan een overdracht onderbreken. De agent kan zich herstellen.

**Blokkeerlijst voor agents → Blokkeer map**. De map en de inhoud worden vanaf de volgende beveiligde uitvoering geblokkeerd. Regels gelden voor alle agenten in beveiligde launches. Permissies voor andere apps blijven hetzelfde.

![Firewall voor agents](../media/nl/access.png)

![Netwerkverbinding](../media/nl/connection.png)

<a id="firewall"></a>

## Bepaal welke aanvragen verder kunnen gaan

![Een aanvraag voor een fictieve subdomein komt overeen met de parent domein](../media/nl/prompt.png)

Onder **Beveiliging → Agent Firewal** kies je **Smart Protection**. In **Beveiliging → Risicolijst** kies je **Vraag**. Open de [doellijst](../media/nl/threats.png), voeg `orbit.example` toe en kies de promptpolitiek voor ondersteunde tool calls. In dit voorbeeld komt `data.orbit.example` overeen met de regel. Blokkeer of stel de oproep in voor deze sessie, of via een opgeslagen regel. Verwijder een uitzondering wanneer deze niet meer nodig is.

- Gebruik **Monitoring** om matches te observeren, **Ask First** om onbekende bestemmingen te controleren of **Lockdown** om gevoelige aanvragen te beperken tot expliciete toestemmingen. Stel de regel in op de bedoelde host, poort, agent en duur. Gebruik **File** om een lijst in te voeren of te exporteren. Een URL bijdraagt alleen zijn host. Controleer de optionele HaGeZi-lijst voordat deze wordt toegepast of automatisch wordt vernieuwd.
- Voor een compatibele beveiligde opdracht, schakel **Beheer HTTPS** in. De client heeft een geauthenticeerde CONNECT-proxy nodig. [Verbinding afsluiten](../media/nl/connection.png) beëindigt een beheerde stroom. Voeg een blokkeringregel toe om een nieuwe beveiligde verbinding te voorkomen. De afbeelding gebruikt een gesimuleerde stroom.
- Controleer de [regels voor bestanden en mappen](../media/nl/access.png) apart. Bekijk de [actieve beveiligingsmodus](../media/nl/firewall.png) voordat je een agent start.

**Deze versie bevat geen netwerkfilter op systeemniveau.** De regels gelden voor ondersteunde hooks van de client en de beheerde tunnel. Ander verkeer kan doorgaan. Laat de beveiligingssoftware, VPN’s en het apparaatbeheer van je organisatie actief.

<a id="g-skills"></a>

## Vaardigheden

Vergelijk bij een onbekend script het pad van de skill in de gebeurtenis met de geïnstalleerde kopieën.

1. **⇧⌘K → Vaardigheden → Bibliotheek** · Vaardigheden zoeken
2. **Beveiliging → Vaardigheden → Controleer nu**. Guard controleert instructies en scripts lokaal zonder ze uit te voeren. Bekijk waarschuwingen in context. Een scan zonder overeenkomsten kan de veiligheid niet garanderen.
3. **Scan op starten**. Klap een waarschuwing open. Lees de regel in zijn context en controleer de overgeslagen bestanden.
4. **Bibliotheek → Verplaatsen naar Prullenbak**. Wacht tot de skill niet meer in gebruik is. Verwijderen heeft gevolgen voor de hele map en alle agents die deze delen. Zet de map zo nodig terug uit de prullenmand.

**Beveiliging → Activiteit** · Download geïnterpreteerd naar een interpreter / Opstart of hookwijzigingen / Adres op risicolijst

![Vaardigheden](../media/nl/skills.png)

<a id="g-reports"></a>

## Statistieken

Vergelijk bij een verbruikspiek dezelfde dag met en zonder invoer uit de cache.

1. **⇧⌘U → Agents en modellen → Cache uitgezonderd**. Kies Sessies in de kalender voor bronnen zonder tokenaantal.
2. **Activiteitskalender → Dagelijks / Wekelijks / Cumulatief** · Ranking weergeven
3. **Databronnen en quotum**. De gekozen periode heeft geen invloed op de quota.
4. **Rapport → Inhoud rapporteren → Charts weergeven → PDF / TXT**

**Overzicht → Rapport → Volledige rapportage**. Kies de gewenste onderdelen of het volledige rapport. Controleer de voorvertoning voordat je het deelt.

![Statistieken](../media/nl/statistics.png)

<a id="g-isolation"></a>

## Isolatie

Houd ruimte vrij voor een virtuele schijf van 64 GiB en de werkkopie. Gebruik een testproject zonder geheimen.

1. **Isolatie → Aanmaken uit IPSW → Lege map → Basisysteem instellen**. Installeer je hulpmiddelen en sluit het gastsysteem af.
2. **Project kiezen → Een aparte kopie uitvoeren**. Controleer verborgen bestanden in `Input`. Start de agent in het gastsysteem. Bewaar de resultaten in `Export/Project` of `Export/Other` en sluit het gastsysteem af.
3. **Selectie controleren → Alleen projectbestanden**. Controleer relatieve paden en het importplan voordat je bevestigt.
4. **Alle wijzigingen → Doelmap voor andere resultaten kiezen**. Kies een aparte map voor extra resultaten.

![Isolatie](../media/nl/isolation.png)

![Beveiligde uitvoering](../media/nl/launch.png)

<a id="g-recovery"></a>

## Statuscontrole

Verschijnt een agent zonder bruikbare momentopname, controleer dan de beveiliging vóór de volgende aanvraag.

1. **Instellingen → Statuscontrole → Beveiligingscore · 24 uur**. Aandeel van de afgeronde automatische opnamen met volledige momentopnamen.
2. **Hersteltest**. De test gebruikt een tijdelijk project. Een geslaagde test controleert eerdere momentopnamen niet.
3. **Historie en Keychain**. Toegang tot de sleutel en journal controleren.
4. **Diagnostiek exporteren**. Alleen resultaten en tellingen controleren. Geen paden, bestandsinhoud of sleutels.

**Instellingen → Statuscontrole → Uitwerking exporteren / Uiterlijk importeren**

![Statuscontrole](../media/nl/health.png)

![Herstelpunten](../media/nl/point.png)

<a id="connected"></a>

## Paar met Veil

Veil → **Privacycontrole → Projectuitsluitingen → .gitignore-regels gebruiken**

De regels gelden ook voor submappen en bestanden die Git bijhoudt. Schakel deze optie uit om ook die bestanden te controleren.

Maak een gemaskerde kopie in Veil, activeer de bescherming met Guard en controleer de sessie in Agent Pulse. [Bekijk de handover](../media/nl/handoff.png) om opgevoerde opdrachten, pogingen om de oorsprong te bereiken en afwijzingen te controleren. De aparte voorbeeld van Codex registreert drie opdrachten, één poging om de bron te bereiken en één gemeld verzoek tot afwijzing. Het toegangstelling hangt af van de paden die de client rapporteert. Controleer de herstelde namen in Veil en sla de voorstel apart op. Bepaal zelf wat je in je eigen repository moet integreren.

![Paar met Veil](../media/nl/handoff.png)

<a id="recovery"></a>

## Houd een hersteltraject vast

In **Herstelpunten**, sla de werkende toestand van een map op voor een langdurige taak. In **Instellingen → Opslag**, controleer de opslagduur en vrije ruimte of kies externe opslag. Een geplande snapshot vereist dat Guard actief is. Een Time Machine-backup is een apart hersteloptie.

Gebruik **Beheer gegevens…** om de versleutelde geschiedenis te exporteren. Sla de sleutel apart op en controleer de archief vooraf voordat je iets verwijdert. Importeer alleen archieven die je vertrouwt. Voor een rapport kies je de secties die je wilt delen, in plaats van de volledige geschiedenis te exporteren.

![Houd een hersteltraject vast](../media/nl/storage.png)

<a id="shortcuts"></a>

## Sneltoetsen en voorkeuren

Deze sneltoetsen werken in de app. Sluit eerst de dialoogvensters. De zoekfunctie doorzoekt de huidige lijst.

- `⌘,` · Instellingen
- `⌘1` · Overzicht
- `⌘2` · Sessiegeschiedenis
- `⌘N` · Beveiligde uitvoering
- `⇧⌘S` · Herstelpunt maken
- `⌥⌘G` · Beveiligingscentrum
- `⌥⌘L` · Open Agent Overview in een apart venster
- `⇧⌘L` · Agentkaart
- `⇧⌘A` · Activiteitenfeed
- `⇧⌘U` · Statistieken
- `⇧⌘K` · Vaardigheden

### Instellingen → Weergave

Systeem · Licht · Donker · MIL

### AI Integrity Guard → Controleer op updates…

Rond taken af en bewaar je werk voor de update. Open de app opnieuw vanuit Apps en controleer de versie.

### AI Integrity Guard → Feedback sturen…

Vermeld de versie, de stappen en het verwachte resultaat. Verwijder privépaden, sleutels en projecttekst voordat je het bericht verstuurt.

![Sneltoetsen en voorkeuren](../media/nl/views.png)

<a id="accessibility"></a>

## Toegankelijkheid

**Instellingen → Weergave → Toegankelijkheid** · Kies een kleurwaarnemingsprofiel of monochrome weergave. Schakel vormen in en verhoog het contrast. Elke app heeft eigen instellingen.

**Kleurenpalet**

- Protanopie · rood

- Deuteranopie · groen

- Tritanopie · blauw

- Monochroom

- Vormen en patronen gebruiken

- Verhoog contrast

![Toegankelijkheid](../media/nl/appearance.png)

<a id="terminal"></a>

## Terminal en MCP

Gebruik de uitvoerbare bestand dat de loopt channel. Deze commando's controleren registratie, opslag en herstel.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

Open **Instellingen → Statuscontrole → MCP instellen**, kies de client en controleer de configuratie. Start de client opnieuw en roep `guard_status` aan. Schakel voor `guard_preflight` de optie **Beveiligde taken met goedkeuring** in en herstart de client. Voor een beveiligde start zijn een volledige momentopname en je goedkeuring binnen 90 seconden vereist. Exporteer het rapport via de voorvertoning als PDF of TXT.

![Statuscontrole](../media/nl/health.png)

<a id="cli-reference"></a>

## CLI-naslaggids

Voer de voorbeelden uit in Terminal. Vervang de aanduidingen in hoofdletters door je eigen waarden. Zet paden met spaties tussen aanhalingstekens.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --version
"$guard" --help
"$guard" --activity "Claude Code"
"$guard" --usage
```

| Opdracht | Resultaat |
| --- | --- |
| `--version` · `--help` | Controleer de geïnstalleerde versie en geldige argumenten. |
| `--status` | Kanaal, hooks en schijfruimte. Gebruik bij `mismatch` de kopie die al actief is. |
| `--health-json` | Actieve opnamen en dekking door momentopnamen. Het logboek kan toegang tot de sleutelhanger vereisen. |
| `--activity [AGENT]` | Voltooide automatische opnamen die in de afgelopen 24 uur zijn gestart. Ontbrekende bytewaarden wijzen op een ontbrekende meting. |
| `--usage` | Tokens van vandaag, actieve sessies en opgeslagen quota. |
| `--recovery-test` | Test het herstel met tijdelijke bestanden. |
| `--report pdf NEW_FILE` · `--report txt NEW_FILE` | Bewaar een overzicht in een nieuw bestand. |
| `--mcp-config [--with-journal] [--workflow]` | Toon de clientconfiguratie. Herstart de client na een wijziging. |
| `--mcp [--with-journal] [--workflow]` | Lokale server via standaardinvoer en standaarduitvoer. Control-D sluit een handmatige test af. |

**AGENT** · Codex, Antigravity, Gemini CLI, Claude Code, Kiro, Ollama, OpenCode, Cursor, GitHub Copilot, LM Studio, Windsurf, Aider, Cline, Continue.

Eén bestand dat in twee sessies is gewijzigd telt dubbel. Zonder eerste momentopname kunnen wijzigingen ontbreken. Controleer de dekking voordat je conclusies trekt uit een nulwaarde.

### --mcp-monitor

`--mcp-monitor NAME -- /absolute/server [ARGS...]`

Bewaar de oude configuratie om een vertrouwde lokale server te volgen. Vervang alleen de opdracht en argumenten, herstart de client en controleer Agent Pulse. Zet de oorspronkelijke vermelding terug om de verbinding te verbreken.

```json
{
  "command": "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp",
  "args": ["--mcp-monitor", "catalog", "--", "/absolute/path/to/catalog", "--stdio"]
}
```

Clients kunnen resultaten doorsturen. Zet geen geheimen in argumenten.

![GuardApp --help](../media/cli.png)

<a id="mcp-tools"></a>

## MCP-hulpmiddelen

Toon de clientconfiguratie. Herstart de client na een wijziging.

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

| Toegang | Resultaat |
| --- | --- |
| `guard_status` | Kanaal, hooks en schijfruimte. Gebruik bij `mismatch` de kopie die al actief is. |

### --with-journal

```toml
args = ["--mcp", "--with-journal"]
```

| MCP | Resultaat |
| --- | --- |
| `guard_coverage` | Actieve opnamen en dekking door momentopnamen. Het logboek kan toegang tot de sleutelhanger vereisen. |
| `guard_activity {"agent":"Codex"}` | Voltooide automatische opnamen die in de afgelopen 24 uur zijn gestart. Ontbrekende bytewaarden wijzen op een ontbrekende meting. |
| `guard_usage` | Tokens van vandaag, actieve sessies en opgeslagen quota. |
| `guard_report {"format":"txt"}` · `guard_report {"format":"pdf"}` | Tekst of PDF in base64. |

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | Resultaat |
| --- | --- |
| `guard_preflight` | Controleer voor het bewerken of alles gereed is. |
| `guard_start` | Kies en bevestig de map. Wacht op `"snapshot": "complete"`. |
| `guard_finish` | Rond af op dezelfde server en controleer de wijzigingen in Guard. Er wordt niets teruggedraaid. |
| `guard_set_goal` | MCP-kaart-ID · [`subject`](#g-goal) |

### guard_set_goal

[Door agent gemeld doel](#g-goal) · `target` · `subject`

MCP-kaart-ID · `0123456789abcdef01234567` · Moonpost

```jsonl
{"goal":"search","subject":"landingReserve","target":"session"}
{"goal":"test","subject":"landingReserve","target":"0123456789abcdef01234567"}
{"goal":"clear","target":"0123456789abcdef01234567"}
```

Controleer bij `"ready": false` de ondertekende Guard-app, de opslag en actieve opnamen en probeer het opnieuw. Controleer na een verbroken verbinding de eerste momentopname in Guard. Voor Veil volstaat `veil_start`.

Clients kunnen resultaten doorsturen. Zet geen geheimen in argumenten.

Deze instellingen gelden alleen voor deze server. Controleer de overige bestands- en shellrechten van de client afzonderlijk.

### Als er een hulpmiddel ontbreekt

Vervang de argumenten in de bestaande vermelding zonder een tweede server toe te voegen. Herstart de client en bekijk de lijst met hulpmiddelen. Controleer na een update het pad naar het uitvoerbare bestand. Verwijder de vermelding en herstart de client om te ontkoppelen.

![Samenvatting van opdracht](../media/nl/command.png)

<a id="offline"></a>

## Offline modus

Open **Instellingen → Privacy** om te zien wat op je Mac blijft, wanneer de app verbinding maakt en hoe je de geïnstalleerde versie kunt controleren. Schakel **Offline modus** in om controles op updates, downloads, afstandsbasede integriteitscontroles en feedback te pauzeren. Je kunt de lokale signature nog steeds controleren. Guard pauzeert ook het bijwerken van de bedreigingslijst, IP-lookups en nieuwe verbindingen via zijn beheerde tunnel.

Schakel het per app apart in. Het isolateert andere agents, browsers of systeemdiensten niet. Schakel het uit om updates te ontvangen.

![Offline modus](../media/nl/privacy.png)

<a id="cancel"></a>

## Een looptask beheren

- Snelheid en herstel voorbereiding tonen de huidige stap en de verlopen tijd. Klik op Annuleren of druk op Esc voordat herstel begint. Guard voltooit een journaalcommit of een bestandsherstel zodra het begint.
- Een beveiligde CLI of MCP-start vereist een volledige basislijn en een lokale beslissing binnen 90 seconden. Een verbonden aanroep verliest de openstaande aanvraag.
- Het afbreken van een Time Machine-wacht geeft het bestuur terug aan Guard. De backup kan doorgaan in macOS. Andere agents behouden hun opnames.

Controleer actieve taken voordat je stopt. Open Guard handmatig om de bescherming te hervatten. Sta in het hoofdvenster toegang tot de sleutelhanger toe voordat je logboekoverzichten opvraagt.

![Guard historie](../media/nl/archive.png)

<a id="release"></a>

## Versie-informatie

[Versie-informatie · v0.25.1.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)

[Volg de werkzaamheden](#pulse) · Schakel in **Alle groepen** de optie **Alleen actief** in om actieve takken en bovenliggende knooppunten te zien. Verplaats het venster naar het gewenste scherm en open een kaart op volledig scherm. Esc brengt je terug. Met **Minimaliseer naar strook** blijft de bewaking actief. Klik op een verkleinde groep of kies **Herstel alles**.

[Samenvatting van opdracht · Netwerkverbinding](#g-command) · Open de RTK- of bash-kaart voor de samenvatting van de opdracht en zo mogelijk de testnaam. Drie punten geven verborgen argumenten aan. Controleer het PID en het protocol van de verbinding. Hetzelfde adres en dezelfde poort of een gelijktijdig modelverzoek geven slechts een aanwijzing voor de reden van het verkeer. Schakel **Taakdetails tonen in Agent Pulse** uit voordat je je scherm deelt.

[Terugkijken](#replay) · Kies A en B via bladwijzers. Klik in **Vergelijken → Bestanden** op een bestandsgebeurtenis om er ook zonder momentopname naartoe te gaan. De risicoteller en het rapport volgen het interval. Voor een inhoudsvergelijking zijn momentopnamen nodig. Filters beperken het terugdraaien niet tot zichtbare bestanden.

[MCP-hulpmiddelen](#mcp-tools) · `guard_set_goal` · `subject` · `target`

### Installeer


Gebruik de Developer ID DMG op Apple silicon met macOS 14 of nieuwer. Beëindig eerst de opnames. De app toont 0.25.1. De download gebruikt de vierdeelversie 0.25.1.0 voor automatische updates. Controleer het beeld in de downloadmap met de bijbehorende somherstelbestand.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.1.0-arm64-DeveloperID.dmg.sha256
```

Controleer de vrije ruimte en de snapshot-afdekking na installatie. Een activiteitslog bestaat niet in staat om een bestand te herstellen.

![Terugkijken · Vergelijken](../media/nl/interval.png)
