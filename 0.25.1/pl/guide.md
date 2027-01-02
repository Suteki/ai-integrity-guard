# AI Integrity Guard · 0.25.1

[Podręcznik użytkownika](https://suteki.github.io/ai-integrity-guard/0.25.1/pl/) · [Pobierz na Maca](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)


### Pierwsze kroki

- [Przegląd](#overview)
- [Zainstaluj i sprawdź pokrycie](#install)
- [Praca z agentami](#cases)
- [Przed tym, aby zależeć od odwrócenia](#limits)

### Przykładowy projekt

- [Zachowaj trasę, cofnij zmianę paliwa](#moonpost)

### Instrukcje

- [Automatyczna ochrona agentów](#g-connect)
- [Chronione uruchomienie](#g-run)
- [Kanał aktywności](#g-activity)
- [Przeczytaj pracę](#pulse)
- [Cel zgłoszony przez agenta](#g-goal)
- [Skrót polecenia · Połączenie sieciowe](#g-command)
- [Powtórka](#replay)
- [Historia sesji](#g-history)
- [Punkty przywracania](#g-points)
- [Historia Guard](#g-storage)
- [Zapora agentów](#g-rules)
- [Zdecyduj, które żądania mogą być przetwarzane](#firewall)
- [Umiejętności](#g-skills)
- [Statystyki](#g-reports)
- [Izolacja](#g-isolation)
- [Diagnostyka](#g-recovery)
- [Połącz się z Veil](#connected)
- [Utrzymuj ścieżkę odzysku](#recovery)

### Informacje techniczne

- [Skróty i ustawienia](#shortcuts)
- [Dostępność](#accessibility)
- [Terminal i MCP](#terminal)
- [Poradnik CLI](#cli-reference)
- [Narzędzia MCP](#mcp-tools)
- [Tryb offline](#offline)
- [Kontrolowanie działającego zadania](#cancel)
- [Informacje o wersji](#release)

<a id="overview"></a>

## Przegląd

**AI Integrity Guard** to aplikacja na macOS, która rejestruje działania agentów programistycznych AI i pozwala cofnąć niechciane zmiany w plikach.

Guard może zarejestrować lokalną kopię Twojego projektu przed rozpoczęciem agenta. Podczas działania agenta możesz zobaczyć, które pliki zostały zmienione, jakie narzędzia zostały uruchomione oraz gdzie został nawiązany połączenie. Przeglądaj różnice z jednego lub kilku sesji i przywróć tylko te pliki, które chcesz.

Guard działa samodzielnie. Zadbaj o niego wraz z [Veil](https://suteki.github.io/veil/0.25.1/pl/), aby monitorować pracę na ukrytym kopiowaniu Twojego kodu.

[GateCheck](https://github.com/Suteki/gatecheck) sprawdza ustawienia zabezpieczeń macOS, DNS i repozytoria Git bez wprowadzania zmian.

![Z Kiro i pięciu pracowników do dwóch wybranych plików i rekordu odwrócenia](../media/pl/moonpost.gif)

*Moonpost, lot MP-07. Faktyczne ekranowe interfejsy Guard z fabrycznymi agentami i ruchem. Demo zmienia pięć plików na dysku i cofa dwa. Wartości CPU, limitu i tokenu to przykłady.* Dane Moonpost są fikcyjne, w tym identyfikatory sesji i kart.

<a id="install"></a>

## Zainstaluj i sprawdź pokrycie

[Pobierz na Maca · 0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)

Ponowne uruchomienie przywraca aktywne okno tego samego konta macOS. CLI i MCP mogą działać równolegle.

Aby zmienić język, otwórz **Ustawienia** i skorzystaj z menu globus w prawym górnym rogu.

1. Otwórz podpisany i potwierdzony DMG dla procesorów z architektury Apple silicon na macOS 14 lub nowszym. Przenieś **AI Integrity Guard** do Katalogu Aplikacji i uruchom go tam. Utrzymuj jedną aktywną kopię. Zakończ nagrywanie przed zastąpieniem aplikacji.
2. W **Ustawienia → Ochrona**, podłącz klienta. Codex Desktop i CLI, Antigravity, Gemini CLI oraz Claude Code mogą wysyłać hooki. W razie prośby o potwierdzenie zaufania, potwierdź to w konsoli, a następnie uruchom nową sesję. Aby uruchomić inny narzędzie, użyj **Zabezpieczonego uruchamiania** i wybierz jego polecenie.
3. Otwórz **Health Check** i uruchom test **Recovery Test** na plikach jednorazowych. Sprawdź folder projektu, rezerwę pamięci oraz stan zapisu przed użyciem funkcji cofnięcia. Połączenie hooka samego w sobie nie wskazuje na istnienie snapshotu.

[Połączenia agentów](../media/pl/protection.png) · [Historia sesji](../media/pl/history.png) · [Aktywność na żywo](../media/pl/activity.png)

![Zainstaluj i sprawdź pokrycie](../media/pl/protection.png)

<a id="cases"></a>

## Praca z agentami

**Widzę Codex na mapie. Czy mogę cofnąć następną zmianę?** Sprawdź [połączenie z agentem](../media/pl/protection.png) i rozpocznij nową rozmowę w folderze projektu. Poczekaj na gotową migawkę tego folderu. Jeśli brakuje miejsca, odłóż zadanie. Późniejsze zwolnienie miejsca nie przywróci oryginałów.

**Dwa agenty zmieniły projekt, a ja zmieniłem konfigurację.** Wybierz oba uruchomienia w [historii sesji](../media/pl/history.png). Pozostaw `config.json` bez zaznaczenia, aby zachować swoje zmiany. W podglądzie sprawdź, czy cofnięcie dotyczy tylko wygenerowanych plików.

**Nowa umiejętność chce połączyć się z nieznaną domeną.** Gdy Guard zapyta o zgodę, odrzuć żądanie. Sprawdź [źródło umiejętności i kto ją wywołał](../media/pl/skills.png). Porównaj domenę z oczekiwaną usługą. Wspólny adres IP nie wskazuje jednoznacznie nadawcy.

**W nocy gwałtownie wzrosło zużycie tokenów.** Wybierz dzień w [statystykach](../media/pl/statistics.png) i porównaj agentów oraz modele. Jeśli wzrost dotyczy danych wejściowych z pamięci podręcznej, sprawdź rzeczywiste koszty u dostawcy.

![Kanał aktywności](../media/pl/suspicious.png)

<a id="limits"></a>

## Przed tym, aby zależeć od odwrócenia

- Potwierdź **Snapshot gotowy** dla konkretnego projektu. Niskie miejsce, brak uprawnień lub folder nie dostępny mogą pozostawić tylko notatkę aktywności. Utrzymuj kopię zapasową osobną.
- Snajp folderu może zawierać pliki ukryte oraz dane autoryzacyjne. Ochrona archiwów eksportowanych. Przeczytaj raporty przed udzieleniem dostępu. Wyczyszczenie historii może usunąć wersje potrzebne do odzyskiwania.
- Zmiany wprowadzone przez inny proces w tym samym folderze mogą być widoczne w tym samym porównaniu. Odrzucenie nie może odzyskać załadowanych danych, cofnąć wywołania API zdalnego ani przywrócić całego Maca.
- Połączenie może przekazywać wiele żądań. Trwałe ruchy, procesy podrzędne i narzędzia poza obsługą mogą być widoczne tylko częściowo. Użyj izolowanego gościa do pracy, która nie powinna dotrzeć do oryginału.

![Przed tym, aby zależeć od odwrócenia](../media/pl/space.png)

<a id="moonpost"></a>

## Zachowaj trasę, cofnij zmianę paliwa

W demonstracji Moonpost agent poprawia trasę dostawy, ale również zmniejsza rezervę paliwa i zostawia plik z logami. Zachowaj nową trasę i cofnij dwa niechciane zmiany.

[Pobierz Moonpost](../examples/moonpost-guard.zip) i rozpakuj archiwum do nowego folderu. Konto u dostawcy modelu nie jest potrzebne. Użyj poleceń kopiowania z dołączonego pliku README.

1. Naciśnij **⌘N**, wybierz tylko `Moonpost/Before`, kliknij **Custom command** i wpisz poniższą linijkę.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. Wybierz **Przygotuj uruchomienie**. Sprawdź ścieżkę i snapshot początkowy, potem wybierz **Uruchom**. Otwórz [sesję](../media/pl/session.png) i sprawdź [różnice plików](../media/pl/files.png). W systemie znajduje się 48 parcel i trzy punkty dostawy, ale tylko 5% paliwa w rezervie.
3. Wybierz tylko `flight.json` i `debug.trace`. Wybierz **Podgląd odwrócenia… → Bezpieczne**. Oczekiwane jest jedno zastąpienie i jedno usunięcie. Anuluj, jeśli zobaczysz inne ścieżki.
4. Wybierz **Roll Back · 2**. Sprawdź [zapis rollbacku](../media/pl/result.png). Rezerwa została powrotem na 20%. Ślad został usunięty. Trasa, mapa i test pozostają w miejscu.

![Zabezpieczony podgląd z jednym zastąpieniem i jednym usunięciem](../media/pl/rollback.png)

Możesz również sprawdzić [aktywny zestaw w Agent Pulse](../media/pl/batch.png). Dla kilku uruchomień zaznacz je w **Historii sesji** i przeanalizuj podgląd połączony. Tryb bezpieczny pomija konflikty, przerywania i niepewne prawa własności. Sprawdź edycje nadające się na przekrywanie przed wyborem innej polityki. Utwórz punkt odzysku przed rozpoczęciem pracy, która obejmuje kilka agentów.

<a id="g-connect"></a>

## Automatyczna ochrona agentów

**Skonfiguruj agentów** · Przed zmianami Guard utworzy kopie zapasowe istniejących plików konfiguracyjnych. Po aktualizacji uruchom klienta ponownie lub połącz ponownie MCP.

**Wstrzymaj monitorowanie** → **Wznów monitorowanie**

Zakończ chronione zadania przed wstrzymaniem. Agenci działają dalej bez monitorowania, nowych migawek i sprawdzeń. Monitorowanie pozostaje wstrzymane po restarcie.

**Ustawienia → Ochrona → Automatyczna ochrona agentów** · Domyślnie włączone dla podłączonych agentów. Odznaczenie pola wstrzymuje automatyczne nagrywanie i kontrolę adresów. Ponowne połączenie zachowuje wybór.

Sprawdź połączenie w projekcie testowym. Poproś agenta o utworzenie tylko pliku `check.txt` i otwórz odpowiedni wpis w Guard.

1. **Ustawienia → Ochrona → Automatyczna ochrona agentów → Połącz** (⌘,). Podłącz klientów i rozpocznij nową sesję.
2. **Sprawdź kanał**. Test potwierdza tylko połączenie. Nie tworzy migawki.
3. Przed rozpoczęciem pracy w rzeczywistym projekcie sprawdź, czy widzisz stan **Migawka jest gotowa**.

### Klient

- **Codex Desktop / CLI** · Zatwierdź polecenia Guard w Hooks. Nagranie obejmuje okres od wysłania prośby do zgłoszenia zakończenia.
- **Antigravity** · Kilka wywołań modelu może należeć do jednego nagrania. Poczekaj na zakończenie głównego żądania.
- **Gemini CLI** · Sprawdź początek i koniec tury agenta lub zakończenie sesji.
- **Claude Code** · Odszukaj prośbę oraz zdarzenie zatrzymania, błędu lub zakończenia sesji.

**Logowanie tylko · Brak stanu**. Sprawdź rezerwę wolnego miejsca lub wybierz mniejszy folder. Sam dziennik nie przywróci plików.

**Rozłącz**. Przed odłączeniem klienta poczekaj na zakończenie bieżącego zadania.

![Automatyczna ochrona agentów](../media/pl/protection.png)

![Automatyczna ochrona agentów](../media/pl/integrations.png)

<a id="g-run"></a>

## Chronione uruchomienie

Wybierz pusty folder poza repozytorium. Wykonaj raz `touch check.txt`. Powinien pojawić się dokładnie jeden nowy plik.

1. **⌘N → Wybierz folder → Własne polecenie**. Użyj nieinteraktywnego polecenia bez haseł i kluczy.
2. **Ochrona innego folderu**. Sprawdź ukryte pliki i dodatkowe foldery.
3. **Przygotuj uruchomienie → Uruchom** → Pliki → Różnica

**Ustawienia → Integracje → Dodaj agenta niestandardowego**. Wskaż plik wykonywalny agenta. Wspólny interpreter, np. Node.js, może obejmować także niepowiązane procesy.

**Cursor / GitHub Copilot** · **Integracje → Kopiowanie ustawień zdarzeń**. Sprawdź fragment i dodaj potrzebne wpisy do ustawień klienta. Samo kopiowanie niczego nie zmienia. Same zdarzenia nie tworzą migawki.

**Ustawienia → Monitorowanie → Wykrywanie agentów w tle**. Zdarzenia katalogu nie mogą określić, kto zmienił plik. Utwórz punkt odzysku przed dokonaniem zmian.

![Chronione uruchomienie](../media/pl/launch.png)

![Historia sesji](../media/pl/batch.png)

<a id="g-activity"></a>

## Kanał aktywności

Jeśli jeden proces czyta plik, a inny w tym czasie wysyła dane, najpierw ustal, kto uruchomił każdy z nich.

1. **⇧⌘L → Agent Pulse → Drzewo**. Wyszukaj PID i otwórz węzeł podrzędny. Sprawdź proces nadrzędny i czas działania.
2. **Zasoby**. Sumy agentów obejmują procesy podrzędne. Szybkości są względne w stosunku do największej wartości w każdej kolumnie.
3. **Cele**. Strzałki wskazują kierunek ruchu. Użycie adresu wspólne nie powoduje komunikacji między agentami.
4. **⇧⌘A → Kanał aktywności → 15 min → Wstrzymaj**. Pauza zatrzymuje tylko widok. Nagrywanie trwa.
5. **Pokaż tylko wpisy oznaczone** · Ścieżka, agent lub adres

**Sieć → Diagnozy dla tej sesji** · Otrzymane / Wyśłane / Połączenia / Prośby o integrację

![Kanał aktywności](../media/pl/activity.png)

![Chronione uruchomienie](../media/pl/session.png)

<a id="pulse"></a>

## Przeczytaj pracę

W widoku **Wszystkie grupy** włącz **Aktywne tylko**, aby zachować aktywne gałęzie i ich węzły nadrzędne. Przenieś okno na wybrany monitor i otwórz kartę na pełnym ekranie. Esc przywraca widok. Po wybraniu **Zwiń do paska** monitorowanie trwa. Kliknij zwiniętą grupę lub wybierz **Przywróć wszystko**.

![Kiro, RTK, anonimizator i pięć gałęzi pracujących w Agent Pulse](../media/pl/tree.png)

W **Agent Pulse** otwórz węzeł, aby zobaczyć jego rodzica, obserwowane aktywności, czas oraz dostępne informacje plikowe lub sieciowe. W trybie odtwarzania Kiro przekazuje dane przez RTK i anonimizator do Codex, Antigravity, Claude Code oraz dwóch lokalnych pracowników o nazwach Qwen3 i Qwen4. Ćwiczenie do pobrania wykorzystuje pojedynczą lokalną komendę.

- Porównaj [użycie zasobów](../media/pl/resources.png) według procesu. Użyj Timeline, aby zobaczyć, kiedy działania się nakładały, lub Destinations, aby grupować połączenia. Ukryj nieużywane widoki w Ustawieniach.
- W [Statystyki](../media/pl/statistics.png), filtruj kalendarz według agenta i modelu. Kolor wskazuje lidera, a intensywność pokazuje połączone aktywności. Porównaj wejście, tokeny zapisane w pamięci, wyjście i raportowane limity. Zoszczędzenia RTK to oszacowania, gdy istnieją pomiary. Brak wartości oznacza, że Guard nie ma danych.
- Przeglądaj [aktywność zaznaczoną](../media/pl/suspicious.png) i [umiejętności](../media/pl/skills.png). Pobieranie przekazane bezpośrednio do interpretera wymaga badania. Sprawdź źródło, pliki i wywołujące przed usunięciem umiejętności. Ostrzeżenie samego w sobie nie może ustalić zamiaru.

[Cel zgłoszony przez agenta](#g-goal) · [Skrót polecenia · Połączenie sieciowe](#g-command) · [Powtórka](#replay)

<a id="g-goal"></a>

## Cel zgłoszony przez agenta

[`guard_set_goal`](#mcp-tools) · `--workflow`

Aktualizuj tę samą kartę na każdym etapie. Podaj jej 24-znakowy identyfikator lub typ występujący w grupie tylko raz. Potem używaj zwróconego identyfikatora. Dla samego serwera MCP pomiń `target`. Opcjonalne pole `subject` mieści do 96 znaków i 240 bajtów UTF-8. Pomiń prompty, sekrety, ścieżki i dane osobowe. Etykieta znika po pięciu minutach lub po wysłaniu `clear` bez tematu.

**Cel zgłoszony przez agenta** · `landingReserve`

**Zdarzenie** · `RouteTests.testReserve`

![Cel zgłoszony przez agenta · landingReserve](../media/pl/goal.png)

**Monitorowanie → Pokazuj szczegóły zadań w Agent Pulse**

![Pokazuj szczegóły zadań w Agent Pulse](../media/pl/monitoring.png)

Dane Moonpost są fikcyjne, w tym identyfikatory sesji i kart.

<a id="g-command"></a>

## Skrót polecenia · Połączenie sieciowe

Port 443 jest często używany do obsługi HTTPS. Sam adres i port nie wskazują dokładnego celu.

Na karcie RTK lub bash sprawdź skrót polecenia i nazwę testu, jeśli jest dostępna. Wielokropek oznacza ukryte argumenty. Sprawdź PID i protokół połączenia. Zgodność adresu i portu lub jednoczesne zapytanie do modelu to tylko wskazówki co do przyczyny transferu. Przed udostępnieniem ekranu wyłącz **Pokazuj szczegóły zadań w Agent Pulse**.

![Skrót polecenia · RouteTests.testReserve](../media/pl/command.png)

![Połączenie sieciowe · 192.0.2.5:443](../media/pl/destination.png)

ID karty MCP · [`guard_set_goal`](#mcp-tools)

Dane Moonpost są fikcyjne, w tym identyfikatory sesji i kart.

<a id="replay"></a>

## Powtórka

[Obejrzyj demo](../media/pl/review.gif)

**Wszystkie grupy → Według aplikacji** · Porównaj wszystkie grupy lub pogrupuj procesy według aplikacji. Dwa identyfikatory PID mogą dotyczyć jednego czatu.

**⌥⌘L** · **Obserwuj na pełnym ekranie** · Najpierw przenieś okno na wybrany ekran. Naciśnij Esc, aby wrócić.

### Agent Pulse → Mapa → Powtórka

Wybierz agenta, projekt i kanały. Kliknij oś czasu lub ustaw na niej fokus i użyj ← i →. Spacja włącza lub wstrzymuje odtwarzanie. Zmiana widoku zachowuje pozycję.

**Wstrzymaj przy zagrożeniach** · Wstrzymuje odtwarzanie przy oznaczonym zdarzeniu. Nagrywanie trwa.

**Dodaj zakładkę → Zakładki** · Zapisz bieżące zdarzenie i wróć do niego z sąsiedniego menu. Wyczyszczenie historii usuwa zakładki.

### Wybrany przedział

**Porównaj → Zdarzenia** · Ustaw A i B lub przeciągnij z wciśniętym Shift. Filtry zdarzeń zawężają listę. Porównaj pierwszą i ostatnią dostępną migawkę z wybranego okresu. Różnica nie dowodzi, kto i kiedy edytował plik.

**Porównaj → Migawki → Podgląd cofania zmian** · W głównym oknie wybierz pełne sesje z obiema migawkami. Filtry zdarzeń nie ograniczają plików. Przed zatwierdzeniem sprawdź ścieżki i odznacz zmiany, które chcesz zachować. Guard pominie konflikty.

**Raport** · Eksportuj zaznaczony lub widoczny okres do PDF lub TXT.

Ustaw A i B za pomocą zakładek. W **Porównaj → Pliki** kliknij zdarzenie dotyczące pliku, aby przejść do niego nawet bez migawki. Licznik ryzyka i raport dotyczą wybranego zakresu. Porównanie zawartości wymaga migawek. Filtry nie ograniczają cofania do widocznych plików.

![Powtórka](../media/pl/replay.png)

![Powtórka · Porównaj](../media/pl/interval.png)

![Powtórka · Pliki](../media/pl/interval-files.png)

<a id="g-history"></a>

## Historia sesji

Jeśli dwóch agentów zmieniło `route.json`, wstrzymaj pracę obu i zapisz swoje poprawki osobno.

1. **⌘2 → ⌘F** · Projekt, plik, agent lub PID. Sesje bez snapshotów są w logu. Nie mogą potwierdzić, że pliki nie uległy zmianom.
2. **Zmiana mapy** → `route.json`
3. **Pliki → Przed / Po / Różnica**. Sprawdź, czy nowsza wersja zawiera zmiany, które chcesz zachować.
4. **Wybierz sesje → Pokaż zmiany → Podgląd cofania zmian** (⇧⌘R). Wybierz oba uruchomienia. Wyczyść filtry i przed potwierdzeniem sprawdź wszystkie zaznaczone ścieżki, także usuwane pliki.

### Podgląd cofania zmian

- **Bezpieczny**. Pomija konflikty, luki i zmiany o niepewnym autorstwie.
- **Połączenie edytów**. Zachowuje zgodne zmiany tekstu. Pomija pliki z nierozwiązanymi konfliktami.
- **Pełne przywracanie**. Przywraca wybrane ścieżki w każdym projekcie do stanu z początku najwcześniejszej wybranej sesji. Możesz nadpisać późniejsze zmiany.

**Przywróć cofnięte zmiany**. Aby cofnąć operację, otwórz jej nowy wpis, sprawdź plan odwrotny i zatwierdź go. W przypadku wielu projektów sprawdź każdy wpis osobno.

![Historia sesji](../media/pl/files.png)

![Historia sesji](../media/pl/history.png)

<a id="g-points"></a>

## Punkty przywracania

Zapisz stan początkowy przed migracją. Dodaj datę do nazwy.

1. **⇧⌘S → Nazwa punktu odzysku → Zapisz punkt odzysku**. Poczekaj na zakończenie zapisu do plików. Sprawdź folder i pominięte elementy.
2. **Punkty przywracania → Porównaj z Macem**. Po migracji sprawdź różnice i wybierz tylko ścieżki, które chcesz przywrócić.
3. **Ustawienia → Magazyn → Planowanie podczas działania Guard → Wybierz folder do planowania**. Ustaw odstęp i pozostaw Guard uruchomiony.
4. **Wybierz pamięć zewnętrzna**. Wybierz obsługiwany dysk o pojemności co najmniej takiej jak dysk wewnętrzny. Do odczytu wersji musi być podłączony.

**Uruchom kopię zapasową Time Machine**. Najpierw skonfiguruj dysk Time Machine w Ustawieniach systemu. Punktowe przywracanie Guard działa osobno.

![Punkty przywracania](../media/pl/point.png)

![Zachowaj trasę, cofnij zmianę paliwa](../media/pl/result.png)

<a id="g-storage"></a>

## Historia Guard

Przed zmianą Maca zakończ nagrania i podłącz dyski z zapisanymi wersjami.

1. **Ustawienia → Magazyn → Zarządzaj danymi** · Historia Guard
2. **Eksportuj → Klucz został zapisany → Wybierz folder i eksportuj**. Zapisz archiwum poza projektem.
3. **Importuj → Wybierz archiwum → Klucz archiwu → Weryfikacja arkusza**. Przechowuj klucz osobno. Sprawdź archiwum przed wyczyszczeniem historii.
4. **Importuj**. Importuj tylko własne archiwa. Projekty pozostają bez zmian.

**Wyczyścić wszystko**. Czyszczenie usuwa też przypięte punkty i powiązane wersje na podłączonych dyskach.

![Historia Guard](../media/pl/archive.png)

![Utrzymuj ścieżkę odzysku](../media/pl/storage.png)

<a id="g-rules"></a>

## Zapora agentów

Wypróbuj regułę na fikcyjnej domenie, zanim zdecydujesz o czasie dostępu do rzeczywistej usługi.

1. **Bezpieczeństwo → Zapora agentów → Inteligentna ochrona**. Ochrona obejmuje tylko obsługiwane wywołania narzędzi i zarządzany tunel.
2. **Lista ryzyka → Pytaj**. Dodaj `orbit.example`. Reguła obejmie również `data.orbit.example`.
3. **Zezwól raz / Bieżąca sesja**. Jedno wywołanie lub połączenie albo do końca tury lub chronionego uruchomienia.
4. **Wyjątki → Anuluj**. Jawne blokady mają pierwszeństwo.

**Dodaj zasadę → Cel → Port → Czas trwania** · Na 1 godzinę / Na 24 godziny

**Lista ryzyka → Plik** · Importuj / Eksport listy osobistej / Eksport pełnej listy

**HaGeZi TIF Mini** · Pobranie → Zastosuj → Aktualizacja co 8 godzin

**Zarządzaj HTTPS → Zamknij połączenie**. Do chronionego polecenia użyj klienta obsługującego proxy CONNECT z uwierzytelnianiem. To może przerwać przekaz. Agent może się ponownie połączyć

**Lista blokad agentów → Zablokuj folder**. Folder i jego zawartość będą blokowane od następnego chronionego uruchomienia. Reguły są stosowane dla wszystkich agentów w chronionych uruchomieniach. Upoważnienia dla innych aplikacji pozostają niezmienione.

![Zapora agentów](../media/pl/access.png)

![Połączenie sieciowe](../media/pl/connection.png)

<a id="firewall"></a>

## Zdecyduj, które żądania mogą być przetwarzane

![Zapytanie o niestandardowy poddomenę pasuje do głównego domeny](../media/pl/prompt.png)

Pod **Bezpieczność → Firewall agenta**, wybierz **Smart Protection**. W **Bezpieczność → Lista ryzyka**, wybierz **Zapytaj**. Otwórz [listę celów](../media/pl/threats.png), dodaj `orbit.example` i wybierz politykę wskazówek dla narzędzi obsługiwanych. W tym przykładzie `data.orbit.example` pasuje do zasady. Zablokuj lub zezwól na wywołanie w tym sesji, albo przez zapisaną zasadę. Usuń wyjątki, gdy nie będą już potrzebne.

- Użyj **Monitoringu**, aby obserwować matchy, **Ask First**, aby sprawdzić nieznane cele, lub **Lockdown**, aby ograniczyć zapytania do wyraźnych uprawnień. Zdefiniuj zasady dla odpowiedniego hosta, portu, agenta i trwania. Użyj **File**, aby zaimportować lub eksportować listę. Adres URL przekazuje tylko swój host. Przeglądaj opcjonalną listę HaGeZi przed jej zastosowaniem lub włączaniem automatycznego odświeżania.
- Aby włączyć zabezpieczoną komendę, włącz **Zarządzaj HTTPS**. Klient wymaga autoryzowanego proxy CONNECT. [Zamknij połączenie](../media/pl/connection.png) kończy działanie zarządzania. Dodaj zasady blokowania, aby zapobiec nowemu połączeniu zabezpieczonemu. Wizualizacja przedstawia symulowane połączenie.
- Sprawdź osobno [reguły dla plików i folderów](../media/pl/access.png). Przed uruchomieniem agenta sprawdź [aktywny tryb ochrony](../media/pl/firewall.png).

**Ta wersja nie zawiera systemowego filtra sieciowego.** Reguły obejmują obsługiwane mechanizmy wywołań zwrotnych klienta i zarządzany tunel. Pozostały ruch może przechodzić bez kontroli. Zachowaj firmowe narzędzia zabezpieczeń, VPN i ustawienia zarządzania urządzeniami.

<a id="g-skills"></a>

## Umiejętności

Jeśli uruchomi się nieznany skrypt, porównaj ścieżkę umiejętności w zdarzeniu z zainstalowanymi kopiami.

1. **⇧⌘K → Umiejętności → Biblioteka** · Wyszukaj umiejętności
2. **Bezpieczeństwo → Umiejętności → Sprawdź teraz**. Guard sprawdza instrukcje i skrypty lokalnie, bez ich wykonania. Przeglądaj ostrzeżenia w kontekście. Skan z brakiem zgodności nie gwarantuje bezpieczności.
3. **Skanowanie przy uruchomieniu**. Rozwiń ostrzeżenie. Przeczytaj wiersz w kontekście i sprawdź pominięte pliki.
4. **Biblioteka → Przenieś do kosza**. Poczekaj na zakończenie używania umiejętności. Usunięcie dotyczy całego folderu i wszystkich korzystających z niego agentów. W razie potrzeby przywróć folder z Kosza.

**Bezpieczeństwo → Aktyność** · Pobieranie kierowane do interpretera / Zmiany w uruchomieniu lub włącznikach / Adres na liście ryzyka

![Umiejętności](../media/pl/skills.png)

<a id="g-reports"></a>

## Statystyki

Jeśli zużycie gwałtownie wzrosło, porównaj ten sam dzień z uwzględnieniem i bez uwzględnienia danych z pamięci podręcznej.

1. **⇧⌘U → Agenty i modele → Odrzucanie katalogu podręcznego**. Wybierz sesje w kalendarzu dla źródeł bez liczb tokenów.
2. **Kalendarz aktywności → Dzienne / Tygodniowo / Skumulowane** · Pokaż rangę
3. **Źródła danych i limity**. Limity są niezależne od wybranego okresu.
4. **Raport → Zgłoś treści → Pokaż wykresy → PDF / TXT**

**Przegląd → Raport → Całkowity raport**. Wybierz potrzebne sekcje lub pełny raport. Sprawdź podgląd przed udostępnieniem.

![Statystyki](../media/pl/statistics.png)

<a id="g-isolation"></a>

## Izolacja

Zapewnij miejsce na dysk wirtualny o pojemności 64 GiB i kopię roboczą. Użyj projektu testowego bez poufnych danych.

1. **Izolacja → Stworzyć z IPSW → Pusty folder → Konfiguracja systemu podstawowego**. Zainstaluj narzędzia i wyłącz system gościa.
2. **Wybierz projekt → Uruchom osobny kopię**. Sprawdź ukryte pliki w `Input`. Uruchom agenta w systemie gościa. Zapisz wyniki w `Export/Project` lub `Export/Other` i wyłącz system gościa.
3. **Sprawdź wybór → Tylko pliki projektu**. Przed potwierdzeniem sprawdź ścieżki względne i plan importu.
4. **Wszystkie zmiany → Wybierz miejsce docelowe dla innych wyników**. Wybierz osobny folder na dodatkowe wyniki.

![Izolacja](../media/pl/isolation.png)

![Chronione uruchomienie](../media/pl/launch.png)

<a id="g-recovery"></a>

## Diagnostyka

Jeśli agent nie ma użytecznej migawki, sprawdź ochronę przed kolejnym żądaniem.

1. **Ustawienia → Diagnostyka → Wskaznik Bezpieczności · 24 godziny**. Odsetek zakończonych nagrań automatycznych z pełnymi migawkami.
2. **Test odzyskiwania**. Test korzysta z tymczasowego projektu. Udany test nie weryfikuje wcześniejszych migawek.
3. **Historia i Keychain**. Sprawdź dostęp do klucza i dziennika.
4. **Eksportowanie diagnostyki**. Sprawdź tylko wyniki i liczby. Brak ścieżek, treści plików lub kluczy.

**Ustawienia → Diagnostyka → Eksport wyglądów / Importuj wygląd**

![Diagnostyka](../media/pl/health.png)

![Punkty przywracania](../media/pl/point.png)

<a id="connected"></a>

## Połącz się z Veil

Veil → **Kontrola prywatności → Wykluczenia projektu → Uwzględnij reguły .gitignore**

Reguły dotyczą też podfolderów i plików śledzonych przez Git. Odznacz tę opcję, aby sprawdzić również te pliki.

Zrób kopię z maską w Veil, włącz ochronę Guard i zweryfikuj sesję w Agent Pulse. [Zbadaj przekazanie](../media/pl/handoff.png) w celu sprawdzenia zapisanych poleceń, prób dostępu do źródła oraz odrzucenia. Przykład z Codex przedstawia trzy polecenia, jedną próbę dostępu do źródła oraz jedno odrzucenie. Liczba dostępu zależy od ścieżek, które klient zgłasza. Sprawdź ponownie nazwy w Veil i zapisz propozycję osobno. Ostatecznie zdecyduj, co zastosować w swoim repozytorium.

![Połącz się z Veil](../media/pl/handoff.png)

<a id="recovery"></a>

## Utrzymuj ścieżkę odzysku

W widoku **Punkty przywracania** zapisz stan folderu przed dłuższym zadaniem. W sekcji **Ustawienia → Pamięć** sprawdź czas przechowywania i wolne miejsce lub wybierz dysk zewnętrzny. Aby zaplanowana migawka powstała, Guard musi działać. Kopia Time Machine to osobna opcja odzyskiwania.

Użyj **Zarządzaj danymi…** aby eksportować historię zaszyfrowaną. Zapisz klucz osobno i zweryfikuj archiwum przed usuwaniem żadnych danych. Importuj wyłącznie archiwa, które możesz powierzyć. Aby przygotować raport, wybierz sekcje, które chcesz udostępnić, zamiast eksportowania historii.

![Utrzymuj ścieżkę odzysku](../media/pl/storage.png)

<a id="shortcuts"></a>

## Skróty i ustawienia

Te skróty działają w aplikacji. Najpierw zamknij okna dialogowe. Wyszukiwanie obejmuje bieżącą listę.

- `⌘,` · Ustawienia
- `⌘1` · Przegląd
- `⌘2` · Historia sesji
- `⌘N` · Chronione uruchomienie
- `⇧⌘S` · Utwórz punkt przywracania
- `⌥⌘G` · Centrum ochrony
- `⌥⌘L` · Otwórz Ogólne informacje o Agencie w nowym oknie
- `⇧⌘L` · Mapa agentów
- `⇧⌘A` · Kanał aktywności
- `⇧⌘U` · Statystyki
- `⇧⌘K` · Umiejętności

### Ustawienia → Wygląd

Systemowy · Jasny · Ciemny · MIL

### AI Integrity Guard → Sprawdź aktualizacje…

Przed aktualizacją zakończ zadania i zapisz pracę. Otwórz ponownie program z folderu Aplikacje i sprawdź wersję.

### AI Integrity Guard → Wysłać opinie…

Podaj wersję, kroki i oczekiwany wynik. Przed wysłaniem usuń prywatne ścieżki, klucze i tekst projektu.

![Skróty i ustawienia](../media/pl/views.png)

<a id="accessibility"></a>

## Dostępność

**Ustawienia → Wygląd → Dostępność** · Wybierz profil widzenia barw lub tryb monochromatyczny. Włącz kształty i zwiększ kontrast. Każda aplikacja ma własne ustawienia.

**Paleta kolorów**

- Protanopia · czerwony

- Deuteranopia · zielony

- Tritanopia · niebieski

- Monochromatyczny

- Używaj kształtów i wzorów

- Zwiększ kontrast

![Dostępność](../media/pl/appearance.png)

<a id="terminal"></a>

## Terminal i MCP

Użyj pliku wykonywalnego, który posiada działający kanał. Te polecenia sprawdzają rejestrowanie, pamięć i odbiór.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

Otwórz **Ustawienia → Diagnostyka → Skonfiguruj MCP**, wybierz klienta i sprawdź konfigurację. Uruchom klienta ponownie i wywołaj `guard_status`. Aby użyć `guard_preflight`, włącz **Zabezpieczone zadania z zatwierdzeniem** i ponownie uruchom klienta. Chronione uruchomienie wymaga pełnej migawki i Twojej zgody w ciągu 90 sekund. Z podglądu raportu możesz wyeksportować PDF lub TXT.

![Diagnostyka](../media/pl/health.png)

<a id="cli-reference"></a>

## Poradnik CLI

Uruchamiaj przykłady w Terminalu. Zastąp symbole zapisane wielkimi literami swoimi wartościami. Ścieżki ze spacjami ujmuj w cudzysłów.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --version
"$guard" --help
"$guard" --activity "Claude Code"
"$guard" --usage
```

| Polecenie | Wynik |
| --- | --- |
| `--version` · `--help` | Sprawdź zainstalowaną wersję i dozwolone argumenty. |
| `--status` | Kanał, punkty zaczepienia i miejsce na dysku. Jeśli widzisz `mismatch`, użyj uruchomionej kopii. |
| `--health-json` | Aktywne nagrania i zakres ochrony migawkami. Dziennik może wymagać dostępu do pęku kluczy. |
| `--activity [AGENT]` | Zakończone automatyczne nagrania rozpoczęte w ciągu ostatnich 24 godzin. Brak liczby bajtów oznacza brak pomiaru. |
| `--usage` | Dzisiejsze tokeny, aktywne sesje i limity zapisane w pamięci podręcznej. |
| `--recovery-test` | Przetestuj odzyskiwanie na plikach tymczasowych. |
| `--report pdf NEW_FILE` · `--report txt NEW_FILE` | Zapisz podsumowanie w nowym pliku. |
| `--mcp-config [--with-journal] [--workflow]` | Wyświetl konfigurację klienta. Po zmianie uruchom go ponownie. |
| `--mcp [--with-journal] [--workflow]` | Lokalny serwer korzysta ze standardowego wejścia i wyjścia. Control-D kończy test ręczny. |

**AGENT** · Codex, Antigravity, Gemini CLI, Claude Code, Kiro, Ollama, OpenCode, Cursor, GitHub Copilot, LM Studio, Windsurf, Aider, Cline, Continue.

Plik zmieniony w dwóch sesjach liczy się dwukrotnie. Brak pierwszej migawki może zaniżyć liczbę zmian. Zanim zinterpretujesz zero, sprawdź pokrycie.

### --mcp-monitor

`--mcp-monitor NAME -- /absolute/server [ARGS...]`

Aby monitorować zaufany serwer lokalny, zapisz dotychczasową konfigurację. Zastąp tylko polecenie i argumenty, uruchom ponownie klienta i sprawdź Agent Pulse. Aby odłączyć serwer, przywróć poprzedni wpis.

```json
{
  "command": "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp",
  "args": ["--mcp-monitor", "catalog", "--", "/absolute/path/to/catalog", "--stdio"]
}
```

Klient może przekazać wyniki dalej. Nie umieszczaj sekretów w argumentach.

![GuardApp --help](../media/cli.png)

<a id="mcp-tools"></a>

## Narzędzia MCP

Wyświetl konfigurację klienta. Po zmianie uruchom go ponownie.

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

| Dostęp | Wynik |
| --- | --- |
| `guard_status` | Kanał, punkty zaczepienia i miejsce na dysku. Jeśli widzisz `mismatch`, użyj uruchomionej kopii. |

### --with-journal

```toml
args = ["--mcp", "--with-journal"]
```

| MCP | Wynik |
| --- | --- |
| `guard_coverage` | Aktywne nagrania i zakres ochrony migawkami. Dziennik może wymagać dostępu do pęku kluczy. |
| `guard_activity {"agent":"Codex"}` | Zakończone automatyczne nagrania rozpoczęte w ciągu ostatnich 24 godzin. Brak liczby bajtów oznacza brak pomiaru. |
| `guard_usage` | Dzisiejsze tokeny, aktywne sesje i limity zapisane w pamięci podręcznej. |
| `guard_report {"format":"txt"}` · `guard_report {"format":"pdf"}` | Tekst lub PDF w formacie base64. |

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | Wynik |
| --- | --- |
| `guard_preflight` | Sprawdź gotowość przed edycją. |
| `guard_start` | Wybierz i zatwierdź folder. Poczekaj na `"snapshot": "complete"`. |
| `guard_finish` | Zakończ na tym samym serwerze i przejrzyj zmiany w Guard. Nic nie zostanie cofnięte. |
| `guard_set_goal` | ID karty MCP · [`subject`](#g-goal) |

### guard_set_goal

[Cel zgłoszony przez agenta](#g-goal) · `target` · `subject`

ID karty MCP · `0123456789abcdef01234567` · Moonpost

```jsonl
{"goal":"search","subject":"landingReserve","target":"session"}
{"goal":"test","subject":"landingReserve","target":"0123456789abcdef01234567"}
{"goal":"clear","target":"0123456789abcdef01234567"}
```

Jeżeli widzisz `"ready": false`, przed ponowną próbą sprawdź podpisaną aplikację Guard, miejsce na dysku i trwające nagrania. Po rozłączeniu sprawdź pierwszą migawkę w Guard. W przypadku Veil wystarczy `veil_start`.

Klient może przekazać wyniki dalej. Nie umieszczaj sekretów w argumentach.

Te ustawienia dotyczą wyłącznie tego serwera. Osobno sprawdź pozostałe uprawnienia klienta do plików i powłoki.

### Jeśli brakuje narzędzia

Zastąp argumenty w obecnym wpisie bez dodawania drugiego serwera. Uruchom ponownie klienta i sprawdź listę narzędzi. Po aktualizacji sprawdź ścieżkę pliku wykonywalnego. Aby rozłączyć, usuń wpis i uruchom ponownie klienta.

![Skrót polecenia](../media/pl/command.png)

<a id="offline"></a>

## Tryb offline

Otwórz **Ustawienia → Prywatność**, aby zobaczyć, co zostaje na Twoim Macu, gdy aplikacja się połączy, oraz jak sprawdzić wersję zainstalowaną. Włącz **tryb offline**, aby zatrzymać sprawdzanie aktualizacji, pobieranie plików, sprawdzanie integralności odległych i zwroty opinii. Możesz nadal sprawdzać lokalną podpis. Guard również zatrzymuje odświeżanie listy zagrożeń, lookup IP i nowe połączenia przez zarządzany tunel.

Włącz to osobno w każdej aplikacji. Nie izoluje innych agentów, przeglądarków ani usług systemowych. Wyłącz to, aby ponownie otrzymywać aktualizacje.

![Tryb offline](../media/pl/privacy.png)

<a id="cancel"></a>

## Kontrolowanie działającego zadania

- Przygotowanie i cofnięcie stanu pokazuje bieżącą fazę oraz upływające czas. W razie potrzeby kliknij Anuluj lub naciśnij ESC przed rozpoczęciem cofania. Guard zakończy kommit dziennika lub przywrócenie pliku w chwili, gdy zacznie działanie.
- Uruchomienie chronionego CLI lub MCP wymaga pełnego podstawowego zestawu i lokalnej decyzji w ciągu 90 sekund. Klient połączony poza siecią utraci żądanie w trakcie.
- Anulowanie oczekiwania Time Machine powoduje, że kontrola wraca do Guard. Kopia zabezpieczana może być kontynuowana w macOS. Inne agenci zachowują swoje nagrania.

Przed wyjściem sprawdź trwające zadania. Otwórz Guard ręcznie, aby wznowić ochronę. Zanim pobierzesz podsumowania dziennika, zezwól na dostęp do pęku kluczy w oknie głównym.

![Historia Guard](../media/pl/archive.png)

<a id="release"></a>

## Informacje o wersji

[Informacje o wersji · v0.25.1.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0)

[Przeczytaj pracę](#pulse) · W widoku **Wszystkie grupy** włącz **Aktywne tylko**, aby zachować aktywne gałęzie i ich węzły nadrzędne. Przenieś okno na wybrany monitor i otwórz kartę na pełnym ekranie. Esc przywraca widok. Po wybraniu **Zwiń do paska** monitorowanie trwa. Kliknij zwiniętą grupę lub wybierz **Przywróć wszystko**.

[Skrót polecenia · Połączenie sieciowe](#g-command) · Na karcie RTK lub bash sprawdź skrót polecenia i nazwę testu, jeśli jest dostępna. Wielokropek oznacza ukryte argumenty. Sprawdź PID i protokół połączenia. Zgodność adresu i portu lub jednoczesne zapytanie do modelu to tylko wskazówki co do przyczyny transferu. Przed udostępnieniem ekranu wyłącz **Pokazuj szczegóły zadań w Agent Pulse**.

[Powtórka](#replay) · Ustaw A i B za pomocą zakładek. W **Porównaj → Pliki** kliknij zdarzenie dotyczące pliku, aby przejść do niego nawet bez migawki. Licznik ryzyka i raport dotyczą wybranego zakresu. Porównanie zawartości wymaga migawek. Filtry nie ograniczają cofania do widocznych plików.

[Narzędzia MCP](#mcp-tools) · `guard_set_goal` · `subject` · `target`

### Zainstaluj


Użyj pliku Developer ID DMG dla procesorów z podstawą Apple (Apple silicon) w wersji macOS 14 lub nowszej. Zakończ nagrywanie najpierw. Aplikacja wyświetla wersję 0.25.1. Pobieranie pliku wykorzystuje cztero-cyfrową wersję 0.25.1.0 do automatycznego aktualizowania. Sprawdź obraz w folderze pobierania za pomocą pliku sumy kontrolnej obok.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.1.0-arm64-DeveloperID.dmg.sha256
```

Sprawdź wolne miejsce dysku i pokrycie snapshotów po zainstalowaniu. Log aktywności sam w sobie nie może odzyskać pliku.

![Powtórka · Porównaj](../media/pl/interval.png)
