# AI Integrity Guard · 0.24.2.1

[Gebruikershandleiding](https://suteki.github.io/ai-integrity-guard/0.24.2.1/nl/) · [Download voor Mac](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)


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

Guard werkt op zijn eigen. Paar het met [Veil](https://suteki.github.io/veil/0.24.2.1/nl/) om werk te monitoren op een gecodeerde kop van je code.

[GateCheck](https://github.com/Suteki/gatecheck) controleert de beveiligingsinstellingen van macOS, DNS en Git-repositories zonder iets te wijzigen.

![Van Kiro en vijf werkers tot twee geselecteerde bestanden en een rollback-record](../media/nl/moonpost.gif)

*Moonpost, vlucht MP-07. Daadwerkelijke Guard-schermen met fictieve agents en verkeer. De demo wijzigt vijf bestanden op schijf en rollt twee terug. De CPU, quota en token-waarden zijn voorbeelden.*

<a id="install"></a>

## Installeer en controleer de dekking

[Download voor Mac · 0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

Opnieuw openen brengt je naar het actieve venster van dezelfde macOS-account. CLI en MCP kunnen tegelijk draaien.

Om de taal te veranderen, open **Instellingen** en gebruik het wereldkaartmenu in de bovenrechte hoek.

![Instellingen](../media/nl/appearance.png)

1. Open de gesigneerd en ge-notariseerd DMG voor Apple silicon op macOS 14 of later. Sleep **AI Integrity Guard** naar Applications en start het daar op. Houd één actieve kop open. Beëindig de opnames voordat je de app vervangt.

   ![1 · AI Integrity Guard](../media/nl/welcome.png)

2. In **Instellingen → Beveiliging**, verbind je client. Codex Desktop en CLI, Antigravity, Gemini CLI en Claude Code kunnen hooks versturen. Bevestig de betrouwbaarheid van de client als gevraagd, dan start een nieuwe sessie. Voor een ander hulpmiddel gebruik je **Beveiligde uitvoering** en kies de opdracht.

   ![2 · Automatische bescherming voor agents](../media/nl/protection.png)

3. Open **Health Check** en voer **Recovery Test** uit op gebruiksvrije bestanden. Controleer de projectmap, opslagreservering en opnamestatus voordat u terugval gebruikt. Een aangesloten hook alleen bewijst niet dat een snapshot bestaat.

   ![3 · Statuscontrole](../media/nl/health.png)

[Verbindingen van agents](../media/nl/protection.png) · [Sessiegeschiedenis](../media/nl/history.png) · [Liveactiviteit](../media/nl/activity.png)

<a id="cases"></a>

## Werken met codeagenten

**Ik zie Codex op de kaart. Kan ik de volgende wijziging terugdraaien?** Controleer de [verbinding met de agent](../media/nl/protection.png) en start een nieuwe chat in de projectmap. Wacht tot de momentopname van die map klaar is. Stel de taak uit als er te weinig ruimte is. Achteraf ruimte vrijmaken brengt de oorspronkelijke bestanden niet terug.

![Automatische bescherming voor agents](../media/nl/protection.png)

**Twee agenten en ik hebben hetzelfde project bewerkt.** Selecteer beide uitvoeringen in de [sessiegeschiedenis](../media/nl/history.png). Laat `config.json` uitgevinkt om je wijzigingen te behouden. Controleer in het herstelvoorbeeld of alleen de gegenereerde bestanden zijn geselecteerd.

![Sessiegeschiedenis](../media/nl/history.png)

**Een nieuwe skill wil een onbekend domein bereiken.** Weiger het verzoek als Guard om toestemming vraagt. Controleer [de bron van de skill en wie deze heeft aangeroepen](../media/nl/skills.png). Vergelijk het domein met de verwachte dienst. Een gedeeld IP-adres zegt niet wie het verzoek deed.

![Vaardigheden](../media/nl/skills.png)

**Het tokengebruik is vannacht flink gestegen.** Kies de dag in [Statistieken](../media/nl/statistics.png) en vergelijk agenten en modellen. Komt de stijging vooral door invoer uit de cache, controleer dan de werkelijke kosten bij de aanbieder.

![Statistieken](../media/nl/statistics.png)

<a id="limits"></a>

## Voor u op roll-back kunt vertrouwen

- Bevestig **Snapshot klaar** voor het exacte project. Te weinig ruimte, ontbrekende permissingen of een onbeschikbare map kunnen slechts een activiteitsregistratie laten overblijven. Houd een afzonderlijke backup.
- Een mapsnapshot kan geheime bestanden en credentiaal bevatten. Geef geëxporteerde archieven bescherming. Lees rapporten vooraf bij deling. Het wissen van de geschiedenis kan de versies verwijderen die nodig zijn voor herstel.
- Wijzigingen die gemaakt zijn door een andere proces in dezelfde map kunnen verschijnen in dezelfde diff. Rollback kan geuploade gegevens niet herstellen, remote API-requests niet ongedaan maken of de hele Mac herstellen.
- Een verbinding kan meerdere aanvragen bevatten. Versleutelde verkeer, kindproces en hulpmiddelen buiten de ondersteunde hooks kunnen slechts gedeeltelijk zichtbaar zijn. Gebruik een geïsoleerde gast voor werk dat niet moet bereiken naar de oorspronkelijke.

![Loggen alleen · Geen momentopname](../media/nl/space.png)

<a id="moonpost"></a>

## Houd de route, herstel de brandstofwijziging

In de Moonpost demo verbetert een agent een leveringsroute, maar vermindert daarna ook de brandstofreserves en laat een debugbestand achter. Behoud de nieuwe route en herstel de twee ongewenste wijzigingen.

[Download Moonpost](../examples/moonpost-guard.zip) en extraher het in een nieuwe map. U kunt deze oefening uitvoeren zonder dat u een modelaccount hebt. De ingesloten README legt de kopieeropdracht uit.

1. Druk op **⌘N**, selecteer alleen `Moonpost/Before`, kies **Aangepaste opdracht** en voer de volgende regel in.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

![1 · Beveiligde uitvoering](../media/nl/launch.png)

2. Kies **Prepare Run**. Controleer de pad en de initiele snapshot, dan kies **Run**. Open de [sessie](../media/nl/session.png) en inspecteer de [bestandsverschil](../media/nl/files.png). Er zijn 48 parcelen en drie stops, maar slechts 5% brandstof in reserve.

   ![2 · Sessiegeschiedenis · Moonpost](../media/nl/session.png) ![2 · Bestanden → Vooraf / Na / Verschil](../media/nl/files.png)

3. Kies alleen `flight.json` en `debug.trace`. Kies **Preview Rollback… → Safe**. Verwacht één vervanging en één verwijdering. Annuleer als je andere paden ziet.

   ![3 · Safe preview met één vervanging en één deletie](../media/nl/rollback.png)

4. Kies **Roll Back · 2**. Controleer [de rollback record](../media/nl/result.png). De reserve is terug naar 20%. De spoorweg is verdwenen. De route, kaart en test blijven staan.

   ![4 · Sessiegeschiedenis · Moonpost](../media/nl/result.png)

U kunt ook [een live batch bekijken in Agent Pulse](../media/nl/batch.png). Voor meerdere runs selecteer je ze in **Session History** en bekijk je de samengevoegde voorbeeldweergave. Safe modus overslaat conflicten, gaps en onzekerheid over eigenaar. Controleer overlappende bewerkingen voordat je een andere beleid kiest. Maak een herstelpunt aan voordat je werk uitgevoerd wordt door meerdere agents.

![Sessies selecteren → Veranderingen weergeven → Terugdraaien voorvertonen](../media/nl/batch.png)

<a id="g-connect"></a>

## Automatische bescherming voor agents

**Instellingen → Bescherming → Automatische bescherming voor agents** · Standaard ingeschakeld voor verbonden agents. Haal het vinkje weg om automatische opnamen en adrescontroles te pauzeren. Je keuze blijft na opnieuw verbinden behouden.

![Instellingen → Bescherming → Automatische bescherming voor agents](../media/nl/paused.png)

Test de koppeling eerst in een tijdelijk project. Vraag de agent alleen `check.txt` aan te maken en open de bijbehorende registratie in Guard.

1. **Instellingen → Bescherming → Automatische bescherming voor agents → Verbind** (⌘,). Koppel elke gewenste client en start een nieuwe sessie.

2. **Kanalen controleren**. De test controleert alleen de verbinding en maakt geen momentopname.

   ![1–2 · Automatische bescherming voor agents](../media/nl/protection.png)

3. Controleer vóór gebruik in het echte project de status **Momentopname gereed**.

   ![3 · Momentopname gereed](../media/nl/session.png)

### Client

- **Codex Desktop / CLI** · Keur de opdrachten van Guard goed onder Hooks. De opname loopt van de aanvraag tot de melding dat het werk klaar is.
- **Antigravity** · Meerdere modelaanroepen kunnen bij dezelfde opname horen. Wacht tot de hoofdaanvraag is afgerond.
- **Gemini CLI** · Controleer het begin en einde van de beurt van de agent of het einde van de sessie.
- **Claude Code** · Zoek de aanvraag en de melding van een stop, fout of sessie-einde.

**Loggen alleen · Geen momentopname**. Controleer de vrije ruimte of kies een kleinere map. Alleen het logboek is onvoldoende voor herstel.

![Loggen alleen · Geen momentopname](../media/nl/space.png)

**Verbreek verbinding**. Wacht tot de huidige taak klaar is voordat je de verbinding met de client verbreekt.

<a id="g-run"></a>

## Beveiligde uitvoering

Kies een lege map buiten de repository. Voer `touch check.txt` één keer uit. Er hoort precies één nieuw bestand te verschijnen.

1. **⌘N → Map kiezen → Aangepaste opdracht**. Gebruik een niet-interactieve opdracht zonder wachtwoorden of sleutels.

   ![1 · Beveiligde uitvoering](../media/nl/launch.png)

2. **Andere map beschermen**. Controleer verborgen bestanden en extra mappen.

   ![2 · Andere map beschermen](../media/nl/folders.png)

3. **Run voorbereiden → Voer uit** → Bestanden → Verschil

   ![3 · Bestanden → Vooraf / Na / Verschil](../media/nl/files.png)

**Instellingen → Integraties → Aanpassen van agent**. Kies het uitvoerbare bestand van de agent. Een gedeelde interpreter als Node.js kan ook andere processen meenemen.

**Cursor / GitHub Copilot** · **Integraties → Kopieer gebeurtenisinstellingen**. Lees het fragment en voeg de relevante onderdelen toe aan de clientinstellingen. Alleen kopiëren verandert niets. Gebeurtenissen op zich leveren geen momentopname op.

![Instellingen → Integraties → Aanpassen van agent](../media/nl/integrations.png)

**Instellingen → Toetsing → Detecteer agentprocessen in de achtergrond**. Mapgebeurtenissen kunnen niet bepalen wie een bestand heeft gewijzigd. Maak een herstelpunt aan voordat je veranderingen maakt.

![Instellingen → Toetsing → Detecteer agentprocessen in de achtergrond](../media/nl/monitoring.png)

<a id="g-activity"></a>

## Activiteitenfeed

Een proces leest een bestand terwijl een ander gegevens verstuurt. Ga na wie elk proces heeft gestart voordat je een verband legt.

1. **⇧⌘L → Agent Pulse → Boom**. Zoek op PID en open het onderliggende knooppunt. Controleer het bovenliggende proces en de verstreken tijd.

   ![1 · Agent Pulse](../media/nl/tree.png)

2. **Bronnen**. Agent totaals inclusief kindproces. Balken zijn relatief ten opzichte van de grootste waarde in elke kolom.

   ![2 · Bronnen](../media/nl/resources.png)

3. **Doelen**. Pijlen tonen de richting van de verkeer. Een gedeelde adres biedt geen communicatie tussen agents.

   ![3 · Doelen](../media/nl/destinations.png)

4. **⇧⌘A → Activiteitenfeed → 15 min → Pauzeer**. Alleen het scherm pauzeert. De opname gaat door.

5. **Alleen geïnformeerd items weergeven** · Pad, agent of adres

   ![4–5 · Activiteitenfeed](../media/nl/activity.png)

**Netwerk → Diagnoses voor deze run** · Ontvangen / Verzonden / Verbindingen / Integratie aanvragen

![Netwerk → Diagnoses voor deze run](../media/nl/session.png)

<a id="pulse"></a>

## Volg de werkzaamheden

![Agent Pulse](../media/nl/tree.png)

In **Agent Pulse**, open een node voor zijn ouder, geobserveerde activiteit, tijd en beschikbare bestands- of netwerkgegevens. In de herhaling stuurt Kiro via RTK en een anoniemiserer naar Codex, Antigravity, Claude Code en twee lokale werkers genaamd Qwen3 en Qwen4. De downloadbare oefening gebruikt een enkele lokale opdracht.

![Agent Pulse · PID](../media/nl/processes.png) ![Agent Pulse · Volg de werkzaamheden](../media/nl/board.png)


- Vergelijk [resource gebruik](../media/nl/resources.png) per proces. Gebruik Timeline om te zien wanneer werk overliep, of Destinations om verbindingen te groeperen. Verberg ongebruikte weergaven in Instellingen.

![Bronnen](../media/nl/resources.png) ![Agent Pulse · Activiteitenfeed](../media/nl/timeline.png) ![Doelen](../media/nl/destinations.png) ![Sneltoetsen en voorkeuren](../media/nl/views.png)

- In [Statistics](../media/nl/statistics.png), filteren we de kalender per agent en model. De kleur identificeert de leider, de intensiteit toont de gecombineerde activiteit. Vergelijk invoer, gecacheerde tokens, uitvoer en gemelde quotum. RTK-voordelen zijn schattingen waarbij metingen beschikbaar zijn. Een ontbrekend waarde betekent dat Guard geen lezing heeft.

![Statistieken](../media/nl/statistics.png)

- Beheer [geflaggde activiteit](../media/nl/suspicious.png) en [vaardigheden](../media/nl/skills.png). Een download die direct naar een interpreter wordt gestuurd vereist onderzoek. Controleer de bron, bestanden en de oproep voordat een vaardigheid wordt verwijderd. Een waarschuwing alleen kan geen intentie bevestigen.

![Beveiliging → Activiteit](../media/nl/suspicious.png) ![Vaardigheden](../media/nl/skills.png)

<a id="replay"></a>

## Terugkijken

**Alle groepen → Per app** · Vergelijk alle groepen of groepeer processen per app. Twee PID’s kunnen bij één chat horen.

![Agent Pulse · Volg de werkzaamheden](../media/nl/board.png)

**⌥⌘L** · **Volg in schermvullende weergave** · Verplaats het venster eerst naar het juiste scherm. Druk op Esc om terug te gaan.

### Agent Pulse → Kaart → Terugkijken

Kies de agent, het project en de kanalen. Klik in de tijdlijn of gebruik ← en → als de tijdlijn focus heeft. De spatiebalk start of pauzeert het afspelen. Je positie blijft behouden als je van weergave wisselt.

![Terugkijken](../media/nl/replay.png)

**Pauzeren bij risico's** · Pauzeert bij een gemarkeerde gebeurtenis. De opname loopt door.

**Bladwijzer toevoegen → Bladwijzers** · Bewaar de huidige gebeurtenis en keer terug via het menu ernaast. Bij het wissen van de geschiedenis verdwijnen de bladwijzers.

![Terugkijken](../media/nl/clock.png)

### Geselecteerd interval

**Vergelijken → Gebeurtenissen** · Stel A en B in of sleep met Shift ingedrukt. Gebeurtenisfilters beperken de lijst. Vergelijk de eerste en laatste beschikbare momentopname in de periode. Het verschil bewijst niet wie het bestand heeft bewerkt of wanneer.

**Vergelijken → Momentopnamen → Terugdraaien voorvertonen** · Selecteer in het hoofdvenster volledige sessies met beide momentopnamen. Gebeurtenisfilters beperken de bestanden niet. Controleer de paden en deselecteer wijzigingen die je wilt behouden voordat je bevestigt. Guard slaat conflicten over.

![Vergelijken → Gebeurtenissen](../media/nl/interval.png)

**Rapport** · Exporteer de geselecteerde of zichtbare periode als PDF of TXT.

![Statistieken · PDF](../media/nl/summary.png)

<a id="g-history"></a>

## Sessiegeschiedenis

Als twee agents `route.json` hebben gewijzigd, pauzeer ze dan allebei en bewaar je eigen wijzigingen apart.

1. **⌘2 → ⌘F** · Project, bestand, agent of PID. Sessies zonder momentopnamen staan in de log. Ze kunnen niet bevestigen dat bestanden onveranderd bleven.

   ![1 · Sessiegeschiedenis](../media/nl/history.png)

2. **Kaart wijzigen** → `route.json`

   ![2 · Kaart wijzigen](../media/nl/session.png)

3. **Bestanden → Vooraf / Na / Verschil**. Kijk of de latere versie een wijziging bevat die je wilt behouden.

   ![3 · Bestanden → Vooraf / Na / Verschil](../media/nl/files.png)

4. **Sessies selecteren → Veranderingen weergeven → Terugdraaien voorvertonen** (⇧⌘R). Selecteer beide uitvoeringen. Wis de filters en controleer alle geselecteerde paden, ook verwijderingen, voordat je bevestigt.

   ![4 · Sessies selecteren → Veranderingen weergeven → Terugdraaien voorvertonen](../media/nl/batch.png)

### Terugdraaien voorvertonen

- **Veilig**. Slaat conflicten, hiaten en wijzigingen van onduidelijke herkomst over.
- **Samenvoegen bewerkingen**. Behoudt compatibele tekstwijzigingen en slaat bestanden met openstaande conflicten over.
- **Volledig herstel**. Herstelt de paden per project naar het begin van de eerste geselecteerde sessie. Je kunt hiermee nieuwer werk overschrijven.

![Sessiegeschiedenis](../media/nl/rollback.png)

**Terugdraaien ongedaan maken**. Open de nieuwe vermelding van de terugdraaiing, controleer het omgekeerde plan en bevestig. Controleer bij meerdere projecten elke vermelding apart.

![Sessiegeschiedenis · Moonpost](../media/nl/result.png)

<a id="g-points"></a>

## Herstelpunten

Leg vóór een migratie de beginsituatie vast. Zet de datum in de naam.

1. **⇧⌘S → Naam van herstelpunt → Herstelpunt opslaan**. Wacht tot alle schrijfbewerkingen klaar zijn. Controleer de map en overgeslagen onderdelen.

   ![1 · Herstelpunten](../media/nl/point.png)

2. **Herstelpunten → Vergelijk met Mac**. Vergelijk na de migratie de versies en selecteer alleen de paden die je wilt herstellen.

   ![2 · Bestanden → Vooraf / Na / Verschil](../media/nl/files.png)

3. **Instellingen → Opslag → Planen tijdens het uitvoeren van Guard → Map kiezen voor planning**. Kies een interval en laat Guard actief.

   ![3 · Instellingen → Opslag → Data beheren](../media/nl/storage.png)

4. **Kies externe opslag**. Gebruik een ondersteunde schijf met minstens de capaciteit van de interne schijf. Laat de schijf aangesloten om versies te lezen.

   ![4 · Kies externe opslag](../media/nl/drives.png)

**Start backup van Time Machine**. Stel eerst een Time Machine-disk in Systeeminstellingen in. Guard-herstelpunten werken onafhankelijk.

<a id="g-storage"></a>

## Guard historie

Beëindig de opnamen en sluit de schijven met opgeslagen versies aan voordat je naar een andere Mac overstapt.

1. **Instellingen → Opslag → Data beheren** · Guard historie

   ![1 · Instellingen → Opslag → Data beheren](../media/nl/storage.png) ![1 · Guard historie](../media/nl/archive.png)

2. **Exporteer → Ik heb de sleutel opgeslagen → Kies map en exporteer**. Bewaar het archief buiten het project.

   ![2 · Exporteer → Ik heb de sleutel opgeslagen → Kies map en exporteer](../media/nl/export.png)

3. **Importeer → Archief kiezen → Archief sleutel → Archief verifiëren**. Bewaar de sleutel apart. Controleer het archief voordat je de geschiedenis wist.

4. **Importeren**. Importeer alleen je eigen archief. Projecten blijven intact.

   ![3–4 · Importeer → Archief kiezen → Archief sleutel → Archief verifiëren](../media/nl/import.png)

**Alles wissen**. Wissen verwijdert ook vastgezette herstelpunten en gekoppelde versies op aangesloten schijven.

![Alles wissen](../media/nl/clear.png)

<a id="g-rules"></a>

## Firewall voor agents

Gebruik een fictief domein om de regel te testen voordat je een echte dienst toegang geeft.

1. **Beveiliging → Firewall voor agents → Slimme bescherming**. Alleen ondersteunde toolaanroepen en de beheerde tunnel vallen onder de beveiliging.

   ![1 · Firewall voor agents](../media/nl/firewall.png)

2. **Risicolijst → Vraag**. Voeg `orbit.example` toe. De regel geldt ook voor `data.orbit.example`.

   ![2 · Risicolijst → Vraag](../media/nl/threats.png)

3. **Sta één keer toe / Huidige sessie**. Eén aanroep of verbinding, of tot het einde van de beurt of beveiligde uitvoering.

   ![3 · Sta één keer toe / Huidige sessie](../media/nl/prompt.png)

4. **Uitzonderingen → Ondertekenen**. Expliciete blokkades hebben voorrang.

   ![4 · Uitzonderingen → Ondertekenen](../media/nl/access.png)

**Regels toevoegen → Doel → Poort → Duur** · 1 uur / 24 uur

![Regels toevoegen → Doel → Poort → Duur](../media/nl/firewall.png)

**Risicolijst → Bestand** · Importeer / Persoonlijke lijst exporteren / Gehele lijst exporteren

**HaGeZi TIF Mini** · Downloaden → Pas toe → Elke 8 uur bijwerken

![HaGeZi TIF Mini](../media/nl/threats.png)

**HTTPS beheren → Sluit verbinding**. Gebruik voor een beveiligde opdracht een client die een CONNECT-proxy met authenticatie ondersteunt. Dit kan een overdracht onderbreken. De agent kan zich herstellen.

![HTTPS beheren → Sluit verbinding](../media/nl/connection.png)

**Blokkeerlijst voor agents → Blokkeer map**. De map en de inhoud worden vanaf de volgende beveiligde uitvoering geblokkeerd. Regels gelden voor alle agenten in beveiligde launches. Permissies voor andere apps blijven hetzelfde.

![Blokkeerlijst voor agents → Blokkeer map](../media/nl/blocks.png)

<a id="firewall"></a>

## Bepaal welke aanvragen verder kunnen gaan

![Een aanvraag voor een fictieve subdomein komt overeen met de parent domein](../media/nl/prompt.png)

Onder **Beveiliging → Agent Firewal** kies je **Smart Protection**. In **Beveiliging → Risicolijst** kies je **Vraag**. Open de [doellijst](../media/nl/threats.png), voeg `orbit.example` toe en kies de promptpolitiek voor ondersteunde tool calls. In dit voorbeeld komt `data.orbit.example` overeen met de regel. Blokkeer of stel de oproep in voor deze sessie, of via een opgeslagen regel. Verwijder een uitzondering wanneer deze niet meer nodig is.

![Firewall voor agents](../media/nl/firewall.png) ![Risicolijst → Vraag](../media/nl/threats.png)

- Gebruik **Monitoring** om matches te observeren, **Ask First** om onbekende bestemmingen te controleren of **Lockdown** om gevoelige aanvragen te beperken tot expliciete toestemmingen. Stel de regel in op de bedoelde host, poort, agent en duur. Gebruik **File** om een lijst in te voeren of te exporteren. Een URL bijdraagt alleen zijn host. Controleer de optionele HaGeZi-lijst voordat deze wordt toegepast of automatisch wordt vernieuwd.
- Voor een compatibele beveiligde opdracht, schakel **Beheer HTTPS** in. De client heeft een geauthenticeerde CONNECT-proxy nodig. [Verbinding afsluiten](../media/nl/connection.png) beëindigt een beheerde stroom. Voeg een blokkeringregel toe om een nieuwe beveiligde verbinding te voorkomen. De afbeelding gebruikt een gesimuleerde stroom.
- Controleer de [regels voor bestanden en mappen](../media/nl/access.png) apart. Bekijk de [actieve beveiligingsmodus](../media/nl/firewall.png) voordat je een agent start.

![HTTPS beheren → Sluit verbinding](../media/nl/connection.png) ![Uitzonderingen → Ondertekenen](../media/nl/access.png)

**Deze versie bevat geen netwerkfilter op systeemniveau.** De regels gelden voor ondersteunde hooks van de client en de beheerde tunnel. Ander verkeer kan doorgaan. Laat de beveiligingssoftware, VPN’s en het apparaatbeheer van je organisatie actief.

<a id="g-skills"></a>

## Vaardigheden

Vergelijk bij een onbekend script het pad van de skill in de gebeurtenis met de geïnstalleerde kopieën.

![Vaardigheden](../media/nl/groups.png)

1. **⇧⌘K → Vaardigheden → Bibliotheek** · Vaardigheden zoeken

   ![1 · ⇧⌘K → Vaardigheden → Bibliotheek](../media/nl/library.png)

2. **Beveiliging → Vaardigheden → Controleer nu**. Guard controleert instructies en scripts lokaal zonder ze uit te voeren. Bekijk waarschuwingen in context. Een scan zonder overeenkomsten kan de veiligheid niet garanderen.

3. **Scan op starten**. Klap een waarschuwing open. Lees de regel in zijn context en controleer de overgeslagen bestanden.

   ![2–3 · Vaardigheden](../media/nl/skills.png)

4. **Bibliotheek → Verplaatsen naar Prullenbak**. Wacht tot de skill niet meer in gebruik is. Verwijderen heeft gevolgen voor de hele map en alle agents die deze delen. Zet de map zo nodig terug uit de prullenmand.

   ![4 · ⇧⌘K → Vaardigheden → Bibliotheek](../media/nl/library.png)

**Beveiliging → Activiteit** · Download geïnterpreteerd naar een interpreter / Opstart of hookwijzigingen / Adres op risicolijst

![Beveiliging → Activiteit](../media/nl/suspicious.png)

<a id="g-reports"></a>

## Statistieken

Vergelijk bij een verbruikspiek dezelfde dag met en zonder invoer uit de cache.

1. **⇧⌘U → Agents en modellen → Cache uitgezonderd**. Kies Sessies in de kalender voor bronnen zonder tokenaantal.

2. **Activiteitskalender → Dagelijks / Wekelijks / Cumulatief** · Ranking weergeven

3. **Databronnen en quotum**. De gekozen periode heeft geen invloed op de quota.

   ![1–3 · Statistieken](../media/nl/statistics.png)

4. **Rapport → Inhoud rapporteren → Charts weergeven → PDF / TXT**

   ![4 · Statistieken · PDF](../media/nl/summary.png)

**Overzicht → Rapport → Volledige rapportage**. Kies de gewenste onderdelen of het volledige rapport. Controleer de voorvertoning voordat je het deelt.

![Statistieken · TXT](../media/nl/text.png)

<a id="g-isolation"></a>

## Isolatie

Houd ruimte vrij voor een virtuele schijf van 64 GiB en de werkkopie. Gebruik een testproject zonder geheimen.

1. **Isolatie → Aanmaken uit IPSW → Lege map → Basisysteem instellen**. Installeer je hulpmiddelen en sluit het gastsysteem af.

2. **Project kiezen → Een aparte kopie uitvoeren**. Controleer verborgen bestanden in `Input`. Start de agent in het gastsysteem. Bewaar de resultaten in `Export/Project` of `Export/Other` en sluit het gastsysteem af.

   ![1–2 · Isolatie → Aanmaken uit IPSW → Lege map → Basisysteem instellen](../media/nl/isolation.png)

3. **Selectie controleren → Alleen projectbestanden**. Controleer relatieve paden en het importplan voordat je bevestigt.

4. **Alle wijzigingen → Doelmap voor andere resultaten kiezen**. Kies een aparte map voor extra resultaten.

   ![3–4 · Selectie controleren → Alleen projectbestanden](../media/nl/guest-import.png)

<a id="g-recovery"></a>

## Statuscontrole

Verschijnt een agent zonder bruikbare momentopname, controleer dan de beveiliging vóór de volgende aanvraag.

1. **Instellingen → Statuscontrole → Beveiligingscore · 24 uur**. Aandeel van de afgeronde automatische opnamen met volledige momentopnamen.

2. **Hersteltest**. De test gebruikt een tijdelijk project. Een geslaagde test controleert eerdere momentopnamen niet.

3. **Historie en Keychain**. Toegang tot de sleutel en journal controleren.

   ![1–3 · Statuscontrole](../media/nl/health.png)

4. **Diagnostiek exporteren**. Alleen resultaten en tellingen controleren. Geen paden, bestandsinhoud of sleutels.

   ![4 · JSON · Statuscontrole](../media/nl/diagnostics.png)

**Instellingen → Statuscontrole → Uitwerking exporteren / Uiterlijk importeren**

<a id="connected"></a>

## Paar met Veil

Maak een gemaskerde kopie in Veil, activeer de bescherming met Guard en controleer de sessie in Agent Pulse. [Bekijk de handover](../media/nl/handoff.png) om opgevoerde opdrachten, pogingen om de oorsprong te bereiken en afwijzingen te controleren. De aparte voorbeeld van Codex registreert drie opdrachten, één poging om de bron te bereiken en één gemeld verzoek tot afwijzing. Het toegangstelling hangt af van de paden die de client rapporteert. Controleer de herstelde namen in Veil en sla de voorstel apart op. Bepaal zelf wat je in je eigen repository moet integreren.

![AI Integrity Guard · Agent Pulse](../media/nl/handoff.png)

<a id="recovery"></a>

## Houd een hersteltraject vast

In **Herstelpunten**, sla de werkende toestand van een map op voor een langdurige taak. In **Instellingen → Opslag**, controleer de opslagduur en vrije ruimte of kies externe opslag. Een geplande snapshot vereist dat Guard actief is. Een Time Machine-backup is een apart hersteloptie.

![Herstelpunten](../media/nl/point.png) ![Instellingen → Opslag → Data beheren](../media/nl/storage.png)

Gebruik **Beheer gegevens…** om de versleutelde geschiedenis te exporteren. Sla de sleutel apart op en controleer de archief vooraf voordat je iets verwijdert. Importeer alleen archieven die je vertrouwt. Voor een rapport kies je de secties die je wilt delen, in plaats van de volledige geschiedenis te exporteren.

![Guard historie](../media/nl/archive.png) ![Beheer gegevens…](../media/nl/export.png)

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

![Sneltoetsen en voorkeuren](../media/nl/views.png)

### Instellingen → Weergave

Systeem · Licht · Donker · MIL

![Instellingen → Weergave](../media/nl/appearance.png)

### AI Integrity Guard → Controleer op updates…

Rond taken af en bewaar je werk voor de update. Open de app opnieuw vanuit Apps en controleer de versie.

![AI Integrity Guard → Controleer op updates…](../media/nl/updates.png)

### AI Integrity Guard → Feedback sturen…

Vermeld de versie, de stappen en het verwachte resultaat. Verwijder privépaden, sleutels en projecttekst voordat je het bericht verstuurt.

![AI Integrity Guard → Feedback sturen…](../media/nl/feedback.png)

<a id="accessibility"></a>

## Toegankelijkheid

**Instellingen → Weergave → Toegankelijkheid** · Kies een kleurwaarnemingsprofiel of monochrome weergave. Schakel vormen in en verhoog het contrast. Elke app heeft eigen instellingen.

![Toegankelijkheid](../media/nl/appearance.png)

**Kleurenpalet**

- Protanopie · rood

- Deuteranopie · groen

- Tritanopie · blauw

- Monochroom

- Vormen en patronen gebruiken

- Verhoog contrast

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

![CLI · --help](../media/cli.png)

Open **Instellingen → Statuscontrole → MCP instellen**, kies de client en controleer de configuratie. Start de client opnieuw en roep `guard_status` aan. Schakel voor `guard_preflight` de optie **Beveiligde taken met goedkeuring** in en herstart de client. Voor een beveiligde start zijn een volledige momentopname en je goedkeuring binnen 90 seconden vereist. Exporteer het rapport via de voorvertoning als PDF of TXT.

![Statuscontrole](../media/nl/health.png) ![AI Integrity Guard · MCP](../media/nl/mcp.png)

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

![CLI · --help](../media/cli.png)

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

<a id="mcp-tools"></a>

## MCP-hulpmiddelen

Toon de clientconfiguratie. Herstart de client na een wijziging.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --mcp-config
```

![AI Integrity Guard · MCP](../media/nl/mcp.png)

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

![Statistieken · TXT](../media/nl/text.png)

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | Resultaat |
| --- | --- |
| `guard_preflight` | Controleer voor het bewerken of alles gereed is. |
| `guard_start` | Kies en bevestig de map. Wacht op `"snapshot": "complete"`. |
| `guard_finish` | Rond af op dezelfde server en controleer de wijzigingen in Guard. Er wordt niets teruggedraaid. |

![Sessiegeschiedenis](../media/nl/session.png)

Controleer bij `"ready": false` de ondertekende Guard-app, de opslag en actieve opnamen en probeer het opnieuw. Controleer na een verbroken verbinding de eerste momentopname in Guard. Voor Veil volstaat `veil_start`.

Clients kunnen resultaten doorsturen. Zet geen geheimen in argumenten.

Deze instellingen gelden alleen voor deze server. Controleer de overige bestands- en shellrechten van de client afzonderlijk.

### Als er een hulpmiddel ontbreekt

Vervang de argumenten in de bestaande vermelding zonder een tweede server toe te voegen. Herstart de client en bekijk de lijst met hulpmiddelen. Controleer na een update het pad naar het uitvoerbare bestand. Verwijder de vermelding en herstart de client om te ontkoppelen.

<a id="offline"></a>

## Offline modus

Open **Instellingen → Privacy** om te zien wat op je Mac blijft, wanneer de app verbinding maakt en hoe je de geïnstalleerde versie kunt controleren. Schakel **Offline modus** in om controles op updates, downloads, afstandsbasede integriteitscontroles en feedback te pauzeren. Je kunt de lokale signature nog steeds controleren. Guard pauzeert ook het bijwerken van de bedreigingslijst, IP-lookups en nieuwe verbindingen via zijn beheerde tunnel.

![Offline modus](../media/nl/privacy.png)

Schakel het per app apart in. Het isolateert andere agents, browsers of systeemdiensten niet. Schakel het uit om updates te ontvangen.

<a id="cancel"></a>

## Een looptask beheren

- Snelheid en herstel voorbereiding tonen de huidige stap en de verlopen tijd. Klik op Annuleren of druk op Esc voordat herstel begint. Guard voltooit een journaalcommit of een bestandsherstel zodra het begint.
- Een beveiligde CLI of MCP-start vereist een volledige basislijn en een lokale beslissing binnen 90 seconden. Een verbonden aanroep verliest de openstaande aanvraag.
- Het afbreken van een Time Machine-wacht geeft het bestuur terug aan Guard. De backup kan doorgaan in macOS. Andere agents behouden hun opnames.

![Een looptask beheren](../media/nl/cancel.png)

Controleer actieve taken voordat je stopt. Open Guard handmatig om de bescherming te hervatten. Sta in het hoofdvenster toegang tot de sleutelhanger toe voordat je logboekoverzichten opvraagt.

<a id="release"></a>

## Versie-informatie

[Versie-informatie · v0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

[Automatische bescherming voor agents](#g-connect) · Standaard ingeschakeld voor verbonden agents. Haal het vinkje weg om automatische opnamen en adrescontroles te pauzeren. Je keuze blijft na opnieuw verbinden behouden.

![Automatische bescherming voor agents](../media/nl/protection.png)

[Terugkijken](#replay) · Vergelijk alle groepen of groepeer processen per app. Twee PID’s kunnen bij één chat horen.

![Terugkijken](../media/nl/replay.png)

[Toegankelijkheid](#accessibility) · Kies een kleurwaarnemingsprofiel of monochrome weergave. Schakel vormen in en verhoog het contrast. Elke app heeft eigen instellingen.

![Toegankelijkheid](../media/nl/appearance.png)

### Installeer


Gebruik de Developer ID DMG op Apple silicon met macOS 14 of nieuwer. Beëindig eerst de opnames. De app toont 0.24.2.1. De download gebruikt de vierdeelversie 0.24.2.1 voor automatische updates. Controleer het beeld in de downloadmap met de bijbehorende somherstelbestand.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

Controleer de vrije ruimte en de snapshot-afdekking na installatie. Een activiteitslog bestaat niet in staat om een bestand te herstellen.

![AI Integrity Guard → Controleer op updates…](../media/nl/updates.png)
