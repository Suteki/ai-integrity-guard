# AI Integrity Guard · 0.24.2.1

[Podręcznik użytkownika](https://suteki.github.io/ai-integrity-guard/0.24.2.1/pl/) · [Pobierz na Maca](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)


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

Guard działa samodzielnie. Zadbaj o niego wraz z [Veil](https://suteki.github.io/veil/0.24.2.1/pl/), aby monitorować pracę na ukrytym kopiowaniu Twojego kodu.

[GateCheck](https://github.com/Suteki/gatecheck) sprawdza ustawienia zabezpieczeń macOS, DNS i repozytoria Git bez wprowadzania zmian.

![Z Kiro i pięciu pracowników do dwóch wybranych plików i rekordu odwrócenia](../media/pl/moonpost.gif)

*Moonpost, lot MP-07. Faktyczne ekranowe interfejsy Guard z fabrycznymi agentami i ruchem. Demo zmienia pięć plików na dysku i cofa dwa. Wartości CPU, limitu i tokenu to przykłady.*

<a id="install"></a>

## Zainstaluj i sprawdź pokrycie

[Pobierz na Maca · 0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

Ponowne uruchomienie przywraca aktywne okno tego samego konta macOS. CLI i MCP mogą działać równolegle.

Aby zmienić język, otwórz **Ustawienia** i skorzystaj z menu globus w prawym górnym rogu.

![Ustawienia](../media/pl/appearance.png)

1. Otwórz podpisany i potwierdzony DMG dla procesorów z architektury Apple silicon na macOS 14 lub nowszym. Przenieś **AI Integrity Guard** do Katalogu Aplikacji i uruchom go tam. Utrzymuj jedną aktywną kopię. Zakończ nagrywanie przed zastąpieniem aplikacji.

   ![1 · AI Integrity Guard](../media/pl/welcome.png)

2. W **Ustawienia → Ochrona**, podłącz klienta. Codex Desktop i CLI, Antigravity, Gemini CLI oraz Claude Code mogą wysyłać hooki. W razie prośby o potwierdzenie zaufania, potwierdź to w konsoli, a następnie uruchom nową sesję. Aby uruchomić inny narzędzie, użyj **Zabezpieczonego uruchamiania** i wybierz jego polecenie.

   ![2 · Automatyczna ochrona agentów](../media/pl/protection.png)

3. Otwórz **Health Check** i uruchom test **Recovery Test** na plikach jednorazowych. Sprawdź folder projektu, rezerwę pamięci oraz stan zapisu przed użyciem funkcji cofnięcia. Połączenie hooka samego w sobie nie wskazuje na istnienie snapshotu.

   ![3 · Diagnostyka](../media/pl/health.png)

[Połączenia agentów](../media/pl/protection.png) · [Historia sesji](../media/pl/history.png) · [Aktywność na żywo](../media/pl/activity.png)

<a id="cases"></a>

## Praca z agentami

**Widzę Codex na mapie. Czy mogę cofnąć następną zmianę?** Sprawdź [połączenie z agentem](../media/pl/protection.png) i rozpocznij nową rozmowę w folderze projektu. Poczekaj na gotową migawkę tego folderu. Jeśli brakuje miejsca, odłóż zadanie. Późniejsze zwolnienie miejsca nie przywróci oryginałów.

![Automatyczna ochrona agentów](../media/pl/protection.png)

**Dwa agenty zmieniły projekt, a ja zmieniłem konfigurację.** Wybierz oba uruchomienia w [historii sesji](../media/pl/history.png). Pozostaw `config.json` bez zaznaczenia, aby zachować swoje zmiany. W podglądzie sprawdź, czy cofnięcie dotyczy tylko wygenerowanych plików.

![Historia sesji](../media/pl/history.png)

**Nowa umiejętność chce połączyć się z nieznaną domeną.** Gdy Guard zapyta o zgodę, odrzuć żądanie. Sprawdź [źródło umiejętności i kto ją wywołał](../media/pl/skills.png). Porównaj domenę z oczekiwaną usługą. Wspólny adres IP nie wskazuje jednoznacznie nadawcy.

![Umiejętności](../media/pl/skills.png)

**W nocy gwałtownie wzrosło zużycie tokenów.** Wybierz dzień w [statystykach](../media/pl/statistics.png) i porównaj agentów oraz modele. Jeśli wzrost dotyczy danych wejściowych z pamięci podręcznej, sprawdź rzeczywiste koszty u dostawcy.

![Statystyki](../media/pl/statistics.png)

<a id="limits"></a>

## Przed tym, aby zależeć od odwrócenia

- Potwierdź **Snapshot gotowy** dla konkretnego projektu. Niskie miejsce, brak uprawnień lub folder nie dostępny mogą pozostawić tylko notatkę aktywności. Utrzymuj kopię zapasową osobną.
- Snajp folderu może zawierać pliki ukryte oraz dane autoryzacyjne. Ochrona archiwów eksportowanych. Przeczytaj raporty przed udzieleniem dostępu. Wyczyszczenie historii może usunąć wersje potrzebne do odzyskiwania.
- Zmiany wprowadzone przez inny proces w tym samym folderze mogą być widoczne w tym samym porównaniu. Odrzucenie nie może odzyskać załadowanych danych, cofnąć wywołania API zdalnego ani przywrócić całego Maca.
- Połączenie może przekazywać wiele żądań. Trwałe ruchy, procesy podrzędne i narzędzia poza obsługą mogą być widoczne tylko częściowo. Użyj izolowanego gościa do pracy, która nie powinna dotrzeć do oryginału.

![Logowanie tylko · Brak stanu](../media/pl/space.png)

<a id="moonpost"></a>

## Zachowaj trasę, cofnij zmianę paliwa

W demonstracji Moonpost agent poprawia trasę dostawy, ale również zmniejsza rezervę paliwa i zostawia plik z logami. Zachowaj nową trasę i cofnij dwa niechciane zmiany.

[Pobierz Moonpost](../examples/moonpost-guard.zip) i rozpakuj archiwum do nowego folderu. Konto u dostawcy modelu nie jest potrzebne. Użyj poleceń kopiowania z dołączonego pliku README.

1. Naciśnij **⌘N**, wybierz tylko `Moonpost/Before`, kliknij **Custom command** i wpisz poniższą linijkę.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

![1 · Chronione uruchomienie](../media/pl/launch.png)

2. Wybierz **Przygotuj uruchomienie**. Sprawdź ścieżkę i snapshot początkowy, potem wybierz **Uruchom**. Otwórz [sesję](../media/pl/session.png) i sprawdź [różnice plików](../media/pl/files.png). W systemie znajduje się 48 parcel i trzy punkty dostawy, ale tylko 5% paliwa w rezervie.

   ![2 · Historia sesji · Moonpost](../media/pl/session.png) ![2 · Pliki → Przed / Po / Różnica](../media/pl/files.png)

3. Wybierz tylko `flight.json` i `debug.trace`. Wybierz **Podgląd odwrócenia… → Bezpieczne**. Oczekiwane jest jedno zastąpienie i jedno usunięcie. Anuluj, jeśli zobaczysz inne ścieżki.

   ![3 · Zabezpieczony podgląd z jednym zastąpieniem i jednym usunięciem](../media/pl/rollback.png)

4. Wybierz **Roll Back · 2**. Sprawdź [zapis rollbacku](../media/pl/result.png). Rezerwa została powrotem na 20%. Ślad został usunięty. Trasa, mapa i test pozostają w miejscu.

   ![4 · Historia sesji · Moonpost](../media/pl/result.png)

Możesz również sprawdzić [aktywny zestaw w Agent Pulse](../media/pl/batch.png). Dla kilku uruchomień zaznacz je w **Historii sesji** i przeanalizuj podgląd połączony. Tryb bezpieczny pomija konflikty, przerywania i niepewne prawa własności. Sprawdź edycje nadające się na przekrywanie przed wyborem innej polityki. Utwórz punkt odzysku przed rozpoczęciem pracy, która obejmuje kilka agentów.

![Wybierz sesje → Pokaż zmiany → Podgląd cofania zmian](../media/pl/batch.png)

<a id="g-connect"></a>

## Automatyczna ochrona agentów

**Ustawienia → Ochrona → Automatyczna ochrona agentów** · Domyślnie włączone dla podłączonych agentów. Odznaczenie pola wstrzymuje automatyczne nagrywanie i kontrolę adresów. Ponowne połączenie zachowuje wybór.

![Ustawienia → Ochrona → Automatyczna ochrona agentów](../media/pl/paused.png)

Sprawdź połączenie w projekcie testowym. Poproś agenta o utworzenie tylko pliku `check.txt` i otwórz odpowiedni wpis w Guard.

1. **Ustawienia → Ochrona → Automatyczna ochrona agentów → Połącz** (⌘,). Podłącz klientów i rozpocznij nową sesję.

2. **Sprawdź kanał**. Test potwierdza tylko połączenie. Nie tworzy migawki.

   ![1–2 · Automatyczna ochrona agentów](../media/pl/protection.png)

3. Przed rozpoczęciem pracy w rzeczywistym projekcie sprawdź, czy widzisz stan **Migawka jest gotowa**.

   ![3 · Migawka jest gotowa](../media/pl/session.png)

### Klient

- **Codex Desktop / CLI** · Zatwierdź polecenia Guard w Hooks. Nagranie obejmuje okres od wysłania prośby do zgłoszenia zakończenia.
- **Antigravity** · Kilka wywołań modelu może należeć do jednego nagrania. Poczekaj na zakończenie głównego żądania.
- **Gemini CLI** · Sprawdź początek i koniec tury agenta lub zakończenie sesji.
- **Claude Code** · Odszukaj prośbę oraz zdarzenie zatrzymania, błędu lub zakończenia sesji.

**Logowanie tylko · Brak stanu**. Sprawdź rezerwę wolnego miejsca lub wybierz mniejszy folder. Sam dziennik nie przywróci plików.

![Logowanie tylko · Brak stanu](../media/pl/space.png)

**Rozłącz**. Przed odłączeniem klienta poczekaj na zakończenie bieżącego zadania.

<a id="g-run"></a>

## Chronione uruchomienie

Wybierz pusty folder poza repozytorium. Wykonaj raz `touch check.txt`. Powinien pojawić się dokładnie jeden nowy plik.

1. **⌘N → Wybierz folder → Własne polecenie**. Użyj nieinteraktywnego polecenia bez haseł i kluczy.

   ![1 · Chronione uruchomienie](../media/pl/launch.png)

2. **Ochrona innego folderu**. Sprawdź ukryte pliki i dodatkowe foldery.

   ![2 · Ochrona innego folderu](../media/pl/folders.png)

3. **Przygotuj uruchomienie → Uruchom** → Pliki → Różnica

   ![3 · Pliki → Przed / Po / Różnica](../media/pl/files.png)

**Ustawienia → Integracje → Dodaj agenta niestandardowego**. Wskaż plik wykonywalny agenta. Wspólny interpreter, np. Node.js, może obejmować także niepowiązane procesy.

**Cursor / GitHub Copilot** · **Integracje → Kopiowanie ustawień zdarzeń**. Sprawdź fragment i dodaj potrzebne wpisy do ustawień klienta. Samo kopiowanie niczego nie zmienia. Same zdarzenia nie tworzą migawki.

![Ustawienia → Integracje → Dodaj agenta niestandardowego](../media/pl/integrations.png)

**Ustawienia → Monitorowanie → Wykrywanie agentów w tle**. Zdarzenia katalogu nie mogą określić, kto zmienił plik. Utwórz punkt odzysku przed dokonaniem zmian.

![Ustawienia → Monitorowanie → Wykrywanie agentów w tle](../media/pl/monitoring.png)

<a id="g-activity"></a>

## Kanał aktywności

Jeśli jeden proces czyta plik, a inny w tym czasie wysyła dane, najpierw ustal, kto uruchomił każdy z nich.

1. **⇧⌘L → Agent Pulse → Drzewo**. Wyszukaj PID i otwórz węzeł podrzędny. Sprawdź proces nadrzędny i czas działania.

   ![1 · Agent Pulse](../media/pl/tree.png)

2. **Zasoby**. Sumy agentów obejmują procesy podrzędne. Szybkości są względne w stosunku do największej wartości w każdej kolumnie.

   ![2 · Zasoby](../media/pl/resources.png)

3. **Cele**. Strzałki wskazują kierunek ruchu. Użycie adresu wspólne nie powoduje komunikacji między agentami.

   ![3 · Cele](../media/pl/destinations.png)

4. **⇧⌘A → Kanał aktywności → 15 min → Wstrzymaj**. Pauza zatrzymuje tylko widok. Nagrywanie trwa.

5. **Pokaż tylko wpisy oznaczone** · Ścieżka, agent lub adres

   ![4–5 · Kanał aktywności](../media/pl/activity.png)

**Sieć → Diagnozy dla tej sesji** · Otrzymane / Wyśłane / Połączenia / Prośby o integrację

![Sieć → Diagnozy dla tej sesji](../media/pl/session.png)

<a id="pulse"></a>

## Przeczytaj pracę

![Agent Pulse](../media/pl/tree.png)

W **Agent Pulse** otwórz węzeł, aby zobaczyć jego rodzica, obserwowane aktywności, czas oraz dostępne informacje plikowe lub sieciowe. W trybie odtwarzania Kiro przekazuje dane przez RTK i anonimizator do Codex, Antigravity, Claude Code oraz dwóch lokalnych pracowników o nazwach Qwen3 i Qwen4. Ćwiczenie do pobrania wykorzystuje pojedynczą lokalną komendę.

![Agent Pulse · PID](../media/pl/processes.png) ![Agent Pulse · Przeczytaj pracę](../media/pl/board.png)


- Porównaj [użycie zasobów](../media/pl/resources.png) według procesu. Użyj Timeline, aby zobaczyć, kiedy działania się nakładały, lub Destinations, aby grupować połączenia. Ukryj nieużywane widoki w Ustawieniach.

![Zasoby](../media/pl/resources.png) ![Agent Pulse · Kanał aktywności](../media/pl/timeline.png) ![Cele](../media/pl/destinations.png) ![Skróty i ustawienia](../media/pl/views.png)

- W [Statystyki](../media/pl/statistics.png), filtruj kalendarz według agenta i modelu. Kolor wskazuje lidera, a intensywność pokazuje połączone aktywności. Porównaj wejście, tokeny zapisane w pamięci, wyjście i raportowane limity. Zoszczędzenia RTK to oszacowania, gdy istnieją pomiary. Brak wartości oznacza, że Guard nie ma danych.

![Statystyki](../media/pl/statistics.png)

- Przeglądaj [aktywność zaznaczoną](../media/pl/suspicious.png) i [umiejętności](../media/pl/skills.png). Pobieranie przekazane bezpośrednio do interpretera wymaga badania. Sprawdź źródło, pliki i wywołujące przed usunięciem umiejętności. Ostrzeżenie samego w sobie nie może ustalić zamiaru.

![Bezpieczeństwo → Aktyność](../media/pl/suspicious.png) ![Umiejętności](../media/pl/skills.png)

<a id="replay"></a>

## Powtórka

**Wszystkie grupy → Według aplikacji** · Porównaj wszystkie grupy lub pogrupuj procesy według aplikacji. Dwa identyfikatory PID mogą dotyczyć jednego czatu.

![Agent Pulse · Przeczytaj pracę](../media/pl/board.png)

**⌥⌘L** · **Obserwuj na pełnym ekranie** · Najpierw przenieś okno na wybrany ekran. Naciśnij Esc, aby wrócić.

### Agent Pulse → Mapa → Powtórka

Wybierz agenta, projekt i kanały. Kliknij oś czasu lub ustaw na niej fokus i użyj ← i →. Spacja włącza lub wstrzymuje odtwarzanie. Zmiana widoku zachowuje pozycję.

![Powtórka](../media/pl/replay.png)

**Wstrzymaj przy zagrożeniach** · Wstrzymuje odtwarzanie przy oznaczonym zdarzeniu. Nagrywanie trwa.

**Dodaj zakładkę → Zakładki** · Zapisz bieżące zdarzenie i wróć do niego z sąsiedniego menu. Wyczyszczenie historii usuwa zakładki.

![Powtórka](../media/pl/clock.png)

### Wybrany przedział

**Porównaj → Zdarzenia** · Ustaw A i B lub przeciągnij z wciśniętym Shift. Filtry zdarzeń zawężają listę. Porównaj pierwszą i ostatnią dostępną migawkę z wybranego okresu. Różnica nie dowodzi, kto i kiedy edytował plik.

**Porównaj → Migawki → Podgląd cofania zmian** · W głównym oknie wybierz pełne sesje z obiema migawkami. Filtry zdarzeń nie ograniczają plików. Przed zatwierdzeniem sprawdź ścieżki i odznacz zmiany, które chcesz zachować. Guard pominie konflikty.

![Porównaj → Zdarzenia](../media/pl/interval.png)

**Raport** · Eksportuj zaznaczony lub widoczny okres do PDF lub TXT.

![Statystyki · PDF](../media/pl/summary.png)

<a id="g-history"></a>

## Historia sesji

Jeśli dwóch agentów zmieniło `route.json`, wstrzymaj pracę obu i zapisz swoje poprawki osobno.

1. **⌘2 → ⌘F** · Projekt, plik, agent lub PID. Sesje bez snapshotów są w logu. Nie mogą potwierdzić, że pliki nie uległy zmianom.

   ![1 · Historia sesji](../media/pl/history.png)

2. **Zmiana mapy** → `route.json`

   ![2 · Zmiana mapy](../media/pl/session.png)

3. **Pliki → Przed / Po / Różnica**. Sprawdź, czy nowsza wersja zawiera zmiany, które chcesz zachować.

   ![3 · Pliki → Przed / Po / Różnica](../media/pl/files.png)

4. **Wybierz sesje → Pokaż zmiany → Podgląd cofania zmian** (⇧⌘R). Wybierz oba uruchomienia. Wyczyść filtry i przed potwierdzeniem sprawdź wszystkie zaznaczone ścieżki, także usuwane pliki.

   ![4 · Wybierz sesje → Pokaż zmiany → Podgląd cofania zmian](../media/pl/batch.png)

### Podgląd cofania zmian

- **Bezpieczny**. Pomija konflikty, luki i zmiany o niepewnym autorstwie.
- **Połączenie edytów**. Zachowuje zgodne zmiany tekstu. Pomija pliki z nierozwiązanymi konfliktami.
- **Pełne przywracanie**. Przywraca wybrane ścieżki w każdym projekcie do stanu z początku najwcześniejszej wybranej sesji. Możesz nadpisać późniejsze zmiany.

![Historia sesji](../media/pl/rollback.png)

**Przywróć cofnięte zmiany**. Aby cofnąć operację, otwórz jej nowy wpis, sprawdź plan odwrotny i zatwierdź go. W przypadku wielu projektów sprawdź każdy wpis osobno.

![Historia sesji · Moonpost](../media/pl/result.png)

<a id="g-points"></a>

## Punkty przywracania

Zapisz stan początkowy przed migracją. Dodaj datę do nazwy.

1. **⇧⌘S → Nazwa punktu odzysku → Zapisz punkt odzysku**. Poczekaj na zakończenie zapisu do plików. Sprawdź folder i pominięte elementy.

   ![1 · Punkty przywracania](../media/pl/point.png)

2. **Punkty przywracania → Porównaj z Macem**. Po migracji sprawdź różnice i wybierz tylko ścieżki, które chcesz przywrócić.

   ![2 · Pliki → Przed / Po / Różnica](../media/pl/files.png)

3. **Ustawienia → Magazyn → Planowanie podczas działania Guard → Wybierz folder do planowania**. Ustaw odstęp i pozostaw Guard uruchomiony.

   ![3 · Ustawienia → Magazyn → Zarządzaj danymi](../media/pl/storage.png)

4. **Wybierz pamięć zewnętrzna**. Wybierz obsługiwany dysk o pojemności co najmniej takiej jak dysk wewnętrzny. Do odczytu wersji musi być podłączony.

   ![4 · Wybierz pamięć zewnętrzna](../media/pl/drives.png)

**Uruchom kopię zapasową Time Machine**. Najpierw skonfiguruj dysk Time Machine w Ustawieniach systemu. Punktowe przywracanie Guard działa osobno.

<a id="g-storage"></a>

## Historia Guard

Przed zmianą Maca zakończ nagrania i podłącz dyski z zapisanymi wersjami.

1. **Ustawienia → Magazyn → Zarządzaj danymi** · Historia Guard

   ![1 · Ustawienia → Magazyn → Zarządzaj danymi](../media/pl/storage.png) ![1 · Historia Guard](../media/pl/archive.png)

2. **Eksportuj → Klucz został zapisany → Wybierz folder i eksportuj**. Zapisz archiwum poza projektem.

   ![2 · Eksportuj → Klucz został zapisany → Wybierz folder i eksportuj](../media/pl/export.png)

3. **Importuj → Wybierz archiwum → Klucz archiwu → Weryfikacja arkusza**. Przechowuj klucz osobno. Sprawdź archiwum przed wyczyszczeniem historii.

4. **Importuj**. Importuj tylko własne archiwa. Projekty pozostają bez zmian.

   ![3–4 · Importuj → Wybierz archiwum → Klucz archiwu → Weryfikacja arkusza](../media/pl/import.png)

**Wyczyścić wszystko**. Czyszczenie usuwa też przypięte punkty i powiązane wersje na podłączonych dyskach.

![Wyczyścić wszystko](../media/pl/clear.png)

<a id="g-rules"></a>

## Zapora agentów

Wypróbuj regułę na fikcyjnej domenie, zanim zdecydujesz o czasie dostępu do rzeczywistej usługi.

1. **Bezpieczeństwo → Zapora agentów → Inteligentna ochrona**. Ochrona obejmuje tylko obsługiwane wywołania narzędzi i zarządzany tunel.

   ![1 · Zapora agentów](../media/pl/firewall.png)

2. **Lista ryzyka → Pytaj**. Dodaj `orbit.example`. Reguła obejmie również `data.orbit.example`.

   ![2 · Lista ryzyka → Pytaj](../media/pl/threats.png)

3. **Zezwól raz / Bieżąca sesja**. Jedno wywołanie lub połączenie albo do końca tury lub chronionego uruchomienia.

   ![3 · Zezwól raz / Bieżąca sesja](../media/pl/prompt.png)

4. **Wyjątki → Anuluj**. Jawne blokady mają pierwszeństwo.

   ![4 · Wyjątki → Anuluj](../media/pl/access.png)

**Dodaj zasadę → Cel → Port → Czas trwania** · Na 1 godzinę / Na 24 godziny

![Dodaj zasadę → Cel → Port → Czas trwania](../media/pl/firewall.png)

**Lista ryzyka → Plik** · Importuj / Eksport listy osobistej / Eksport pełnej listy

**HaGeZi TIF Mini** · Pobranie → Zastosuj → Aktualizacja co 8 godzin

![HaGeZi TIF Mini](../media/pl/threats.png)

**Zarządzaj HTTPS → Zamknij połączenie**. Do chronionego polecenia użyj klienta obsługującego proxy CONNECT z uwierzytelnianiem. To może przerwać przekaz. Agent może się ponownie połączyć

![Zarządzaj HTTPS → Zamknij połączenie](../media/pl/connection.png)

**Lista blokad agentów → Zablokuj folder**. Folder i jego zawartość będą blokowane od następnego chronionego uruchomienia. Reguły są stosowane dla wszystkich agentów w chronionych uruchomieniach. Upoważnienia dla innych aplikacji pozostają niezmienione.

![Lista blokad agentów → Zablokuj folder](../media/pl/blocks.png)

<a id="firewall"></a>

## Zdecyduj, które żądania mogą być przetwarzane

![Zapytanie o niestandardowy poddomenę pasuje do głównego domeny](../media/pl/prompt.png)

Pod **Bezpieczność → Firewall agenta**, wybierz **Smart Protection**. W **Bezpieczność → Lista ryzyka**, wybierz **Zapytaj**. Otwórz [listę celów](../media/pl/threats.png), dodaj `orbit.example` i wybierz politykę wskazówek dla narzędzi obsługiwanych. W tym przykładzie `data.orbit.example` pasuje do zasady. Zablokuj lub zezwól na wywołanie w tym sesji, albo przez zapisaną zasadę. Usuń wyjątki, gdy nie będą już potrzebne.

![Zapora agentów](../media/pl/firewall.png) ![Lista ryzyka → Pytaj](../media/pl/threats.png)

- Użyj **Monitoringu**, aby obserwować matchy, **Ask First**, aby sprawdzić nieznane cele, lub **Lockdown**, aby ograniczyć zapytania do wyraźnych uprawnień. Zdefiniuj zasady dla odpowiedniego hosta, portu, agenta i trwania. Użyj **File**, aby zaimportować lub eksportować listę. Adres URL przekazuje tylko swój host. Przeglądaj opcjonalną listę HaGeZi przed jej zastosowaniem lub włączaniem automatycznego odświeżania.
- Aby włączyć zabezpieczoną komendę, włącz **Zarządzaj HTTPS**. Klient wymaga autoryzowanego proxy CONNECT. [Zamknij połączenie](../media/pl/connection.png) kończy działanie zarządzania. Dodaj zasady blokowania, aby zapobiec nowemu połączeniu zabezpieczonemu. Wizualizacja przedstawia symulowane połączenie.
- Sprawdź osobno [reguły dla plików i folderów](../media/pl/access.png). Przed uruchomieniem agenta sprawdź [aktywny tryb ochrony](../media/pl/firewall.png).

![Zarządzaj HTTPS → Zamknij połączenie](../media/pl/connection.png) ![Wyjątki → Anuluj](../media/pl/access.png)

**Ta wersja nie zawiera systemowego filtra sieciowego.** Reguły obejmują obsługiwane mechanizmy wywołań zwrotnych klienta i zarządzany tunel. Pozostały ruch może przechodzić bez kontroli. Zachowaj firmowe narzędzia zabezpieczeń, VPN i ustawienia zarządzania urządzeniami.

<a id="g-skills"></a>

## Umiejętności

Jeśli uruchomi się nieznany skrypt, porównaj ścieżkę umiejętności w zdarzeniu z zainstalowanymi kopiami.

![Umiejętności](../media/pl/groups.png)

1. **⇧⌘K → Umiejętności → Biblioteka** · Wyszukaj umiejętności

   ![1 · ⇧⌘K → Umiejętności → Biblioteka](../media/pl/library.png)

2. **Bezpieczeństwo → Umiejętności → Sprawdź teraz**. Guard sprawdza instrukcje i skrypty lokalnie, bez ich wykonania. Przeglądaj ostrzeżenia w kontekście. Skan z brakiem zgodności nie gwarantuje bezpieczności.

3. **Skanowanie przy uruchomieniu**. Rozwiń ostrzeżenie. Przeczytaj wiersz w kontekście i sprawdź pominięte pliki.

   ![2–3 · Umiejętności](../media/pl/skills.png)

4. **Biblioteka → Przenieś do kosza**. Poczekaj na zakończenie używania umiejętności. Usunięcie dotyczy całego folderu i wszystkich korzystających z niego agentów. W razie potrzeby przywróć folder z Kosza.

   ![4 · ⇧⌘K → Umiejętności → Biblioteka](../media/pl/library.png)

**Bezpieczeństwo → Aktyność** · Pobieranie kierowane do interpretera / Zmiany w uruchomieniu lub włącznikach / Adres na liście ryzyka

![Bezpieczeństwo → Aktyność](../media/pl/suspicious.png)

<a id="g-reports"></a>

## Statystyki

Jeśli zużycie gwałtownie wzrosło, porównaj ten sam dzień z uwzględnieniem i bez uwzględnienia danych z pamięci podręcznej.

1. **⇧⌘U → Agenty i modele → Odrzucanie katalogu podręcznego**. Wybierz sesje w kalendarzu dla źródeł bez liczb tokenów.

2. **Kalendarz aktywności → Dzienne / Tygodniowo / Skumulowane** · Pokaż rangę

3. **Źródła danych i limity**. Limity są niezależne od wybranego okresu.

   ![1–3 · Statystyki](../media/pl/statistics.png)

4. **Raport → Zgłoś treści → Pokaż wykresy → PDF / TXT**

   ![4 · Statystyki · PDF](../media/pl/summary.png)

**Przegląd → Raport → Całkowity raport**. Wybierz potrzebne sekcje lub pełny raport. Sprawdź podgląd przed udostępnieniem.

![Statystyki · TXT](../media/pl/text.png)

<a id="g-isolation"></a>

## Izolacja

Zapewnij miejsce na dysk wirtualny o pojemności 64 GiB i kopię roboczą. Użyj projektu testowego bez poufnych danych.

1. **Izolacja → Stworzyć z IPSW → Pusty folder → Konfiguracja systemu podstawowego**. Zainstaluj narzędzia i wyłącz system gościa.

2. **Wybierz projekt → Uruchom osobny kopię**. Sprawdź ukryte pliki w `Input`. Uruchom agenta w systemie gościa. Zapisz wyniki w `Export/Project` lub `Export/Other` i wyłącz system gościa.

   ![1–2 · Izolacja → Stworzyć z IPSW → Pusty folder → Konfiguracja systemu podstawowego](../media/pl/isolation.png)

3. **Sprawdź wybór → Tylko pliki projektu**. Przed potwierdzeniem sprawdź ścieżki względne i plan importu.

4. **Wszystkie zmiany → Wybierz miejsce docelowe dla innych wyników**. Wybierz osobny folder na dodatkowe wyniki.

   ![3–4 · Sprawdź wybór → Tylko pliki projektu](../media/pl/guest-import.png)

<a id="g-recovery"></a>

## Diagnostyka

Jeśli agent nie ma użytecznej migawki, sprawdź ochronę przed kolejnym żądaniem.

1. **Ustawienia → Diagnostyka → Wskaznik Bezpieczności · 24 godziny**. Odsetek zakończonych nagrań automatycznych z pełnymi migawkami.

2. **Test odzyskiwania**. Test korzysta z tymczasowego projektu. Udany test nie weryfikuje wcześniejszych migawek.

3. **Historia i Keychain**. Sprawdź dostęp do klucza i dziennika.

   ![1–3 · Diagnostyka](../media/pl/health.png)

4. **Eksportowanie diagnostyki**. Sprawdź tylko wyniki i liczby. Brak ścieżek, treści plików lub kluczy.

   ![4 · JSON · Diagnostyka](../media/pl/diagnostics.png)

**Ustawienia → Diagnostyka → Eksport wyglądów / Importuj wygląd**

<a id="connected"></a>

## Połącz się z Veil

Zrób kopię z maską w Veil, włącz ochronę Guard i zweryfikuj sesję w Agent Pulse. [Zbadaj przekazanie](../media/pl/handoff.png) w celu sprawdzenia zapisanych poleceń, prób dostępu do źródła oraz odrzucenia. Przykład z Codex przedstawia trzy polecenia, jedną próbę dostępu do źródła oraz jedno odrzucenie. Liczba dostępu zależy od ścieżek, które klient zgłasza. Sprawdź ponownie nazwy w Veil i zapisz propozycję osobno. Ostatecznie zdecyduj, co zastosować w swoim repozytorium.

![AI Integrity Guard · Agent Pulse](../media/pl/handoff.png)

<a id="recovery"></a>

## Utrzymuj ścieżkę odzysku

W widoku **Punkty przywracania** zapisz stan folderu przed dłuższym zadaniem. W sekcji **Ustawienia → Pamięć** sprawdź czas przechowywania i wolne miejsce lub wybierz dysk zewnętrzny. Aby zaplanowana migawka powstała, Guard musi działać. Kopia Time Machine to osobna opcja odzyskiwania.

![Punkty przywracania](../media/pl/point.png) ![Ustawienia → Magazyn → Zarządzaj danymi](../media/pl/storage.png)

Użyj **Zarządzaj danymi…** aby eksportować historię zaszyfrowaną. Zapisz klucz osobno i zweryfikuj archiwum przed usuwaniem żadnych danych. Importuj wyłącznie archiwa, które możesz powierzyć. Aby przygotować raport, wybierz sekcje, które chcesz udostępnić, zamiast eksportowania historii.

![Historia Guard](../media/pl/archive.png) ![Zarządzaj danymi…](../media/pl/export.png)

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

![Skróty i ustawienia](../media/pl/views.png)

### Ustawienia → Wygląd

Systemowy · Jasny · Ciemny · MIL

![Ustawienia → Wygląd](../media/pl/appearance.png)

### AI Integrity Guard → Sprawdź aktualizacje…

Przed aktualizacją zakończ zadania i zapisz pracę. Otwórz ponownie program z folderu Aplikacje i sprawdź wersję.

![AI Integrity Guard → Sprawdź aktualizacje…](../media/pl/updates.png)

### AI Integrity Guard → Wysłać opinie…

Podaj wersję, kroki i oczekiwany wynik. Przed wysłaniem usuń prywatne ścieżki, klucze i tekst projektu.

![AI Integrity Guard → Wysłać opinie…](../media/pl/feedback.png)

<a id="accessibility"></a>

## Dostępność

**Ustawienia → Wygląd → Dostępność** · Wybierz profil widzenia barw lub tryb monochromatyczny. Włącz kształty i zwiększ kontrast. Każda aplikacja ma własne ustawienia.

![Dostępność](../media/pl/appearance.png)

**Paleta kolorów**

- Protanopia · czerwony

- Deuteranopia · zielony

- Tritanopia · niebieski

- Monochromatyczny

- Używaj kształtów i wzorów

- Zwiększ kontrast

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

![CLI · --help](../media/cli.png)

Otwórz **Ustawienia → Diagnostyka → Skonfiguruj MCP**, wybierz klienta i sprawdź konfigurację. Uruchom klienta ponownie i wywołaj `guard_status`. Aby użyć `guard_preflight`, włącz **Zabezpieczone zadania z zatwierdzeniem** i ponownie uruchom klienta. Chronione uruchomienie wymaga pełnej migawki i Twojej zgody w ciągu 90 sekund. Z podglądu raportu możesz wyeksportować PDF lub TXT.

![Diagnostyka](../media/pl/health.png) ![AI Integrity Guard · MCP](../media/pl/mcp.png)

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

![CLI · --help](../media/cli.png)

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

<a id="mcp-tools"></a>

## Narzędzia MCP

Wyświetl konfigurację klienta. Po zmianie uruchom go ponownie.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --mcp-config
```

![AI Integrity Guard · MCP](../media/pl/mcp.png)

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

![Statystyki · TXT](../media/pl/text.png)

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | Wynik |
| --- | --- |
| `guard_preflight` | Sprawdź gotowość przed edycją. |
| `guard_start` | Wybierz i zatwierdź folder. Poczekaj na `"snapshot": "complete"`. |
| `guard_finish` | Zakończ na tym samym serwerze i przejrzyj zmiany w Guard. Nic nie zostanie cofnięte. |

![Historia sesji](../media/pl/session.png)

Jeżeli widzisz `"ready": false`, przed ponowną próbą sprawdź podpisaną aplikację Guard, miejsce na dysku i trwające nagrania. Po rozłączeniu sprawdź pierwszą migawkę w Guard. W przypadku Veil wystarczy `veil_start`.

Klient może przekazać wyniki dalej. Nie umieszczaj sekretów w argumentach.

Te ustawienia dotyczą wyłącznie tego serwera. Osobno sprawdź pozostałe uprawnienia klienta do plików i powłoki.

### Jeśli brakuje narzędzia

Zastąp argumenty w obecnym wpisie bez dodawania drugiego serwera. Uruchom ponownie klienta i sprawdź listę narzędzi. Po aktualizacji sprawdź ścieżkę pliku wykonywalnego. Aby rozłączyć, usuń wpis i uruchom ponownie klienta.

<a id="offline"></a>

## Tryb offline

Otwórz **Ustawienia → Prywatność**, aby zobaczyć, co zostaje na Twoim Macu, gdy aplikacja się połączy, oraz jak sprawdzić wersję zainstalowaną. Włącz **tryb offline**, aby zatrzymać sprawdzanie aktualizacji, pobieranie plików, sprawdzanie integralności odległych i zwroty opinii. Możesz nadal sprawdzać lokalną podpis. Guard również zatrzymuje odświeżanie listy zagrożeń, lookup IP i nowe połączenia przez zarządzany tunel.

![Tryb offline](../media/pl/privacy.png)

Włącz to osobno w każdej aplikacji. Nie izoluje innych agentów, przeglądarków ani usług systemowych. Wyłącz to, aby ponownie otrzymywać aktualizacje.

<a id="cancel"></a>

## Kontrolowanie działającego zadania

- Przygotowanie i cofnięcie stanu pokazuje bieżącą fazę oraz upływające czas. W razie potrzeby kliknij Anuluj lub naciśnij ESC przed rozpoczęciem cofania. Guard zakończy kommit dziennika lub przywrócenie pliku w chwili, gdy zacznie działanie.
- Uruchomienie chronionego CLI lub MCP wymaga pełnego podstawowego zestawu i lokalnej decyzji w ciągu 90 sekund. Klient połączony poza siecią utraci żądanie w trakcie.
- Anulowanie oczekiwania Time Machine powoduje, że kontrola wraca do Guard. Kopia zabezpieczana może być kontynuowana w macOS. Inne agenci zachowują swoje nagrania.

![Kontrolowanie działającego zadania](../media/pl/cancel.png)

Przed wyjściem sprawdź trwające zadania. Otwórz Guard ręcznie, aby wznowić ochronę. Zanim pobierzesz podsumowania dziennika, zezwól na dostęp do pęku kluczy w oknie głównym.

<a id="release"></a>

## Informacje o wersji

[Informacje o wersji · v0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

[Automatyczna ochrona agentów](#g-connect) · Domyślnie włączone dla podłączonych agentów. Odznaczenie pola wstrzymuje automatyczne nagrywanie i kontrolę adresów. Ponowne połączenie zachowuje wybór.

![Automatyczna ochrona agentów](../media/pl/protection.png)

[Powtórka](#replay) · Porównaj wszystkie grupy lub pogrupuj procesy według aplikacji. Dwa identyfikatory PID mogą dotyczyć jednego czatu.

![Powtórka](../media/pl/replay.png)

[Dostępność](#accessibility) · Wybierz profil widzenia barw lub tryb monochromatyczny. Włącz kształty i zwiększ kontrast. Każda aplikacja ma własne ustawienia.

![Dostępność](../media/pl/appearance.png)

### Zainstaluj


Użyj pliku Developer ID DMG dla procesorów z podstawą Apple (Apple silicon) w wersji macOS 14 lub nowszej. Zakończ nagrywanie najpierw. Aplikacja wyświetla wersję 0.24.2.1. Pobieranie pliku wykorzystuje cztero-cyfrową wersję 0.24.2.1 do automatycznego aktualizowania. Sprawdź obraz w folderze pobierania za pomocą pliku sumy kontrolnej obok.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

Sprawdź wolne miejsce dysku i pokrycie snapshotów po zainstalowaniu. Log aktywności sam w sobie nie może odzyskać pliku.

![AI Integrity Guard → Sprawdź aktualizacje…](../media/pl/updates.png)
