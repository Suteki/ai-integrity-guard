# AI Integrity Guard

[![Wersja 0.25.1](badges/pl/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Testy 457/457](badges/pl/total.svg)](#bezpieczeństwo-i-przejrzystość) [![Testy osobne 5/5](badges/pl/separate.svg)](#bezpieczeństwo-i-przejrzystość) [![Bezpieczeństwo i prywatność 8/8](badges/pl/checks.svg)](#bezpieczeństwo-i-przejrzystość) [![macOS Notaryzacja Apple](badges/pl/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Raporty Podpisane](badges/pl/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip)

[Kontrole dewelopera i historia wersji](#bezpieczeństwo-i-przejrzystość)

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [한국어](README.ko.md) · [Italiano](README.it.md) · **Polski** · [繁體中文](README.zh-Hant.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[Podręcznik użytkownika](https://suteki.github.io/ai-integrity-guard/0.25.1/pl/)** · [Pobierz na Maca](https://github.com/Suteki/ai-integrity-guard/releases) · [Informacje o wydaniu · 0.25.1](NOTES.pl.md)

**AI Integrity Guard** to aplikacja na macOS, która rejestruje działania agentów programistycznych AI i pozwala cofnąć niechciane zmiany w plikach.

Guard może zarejestrować lokalną kopię Twojego projektu przed rozpoczęciem agenta. Podczas działania agenta możesz zobaczyć, które pliki zostały zmienione, jakie narzędzia zostały uruchomione oraz gdzie został nawiązany połączenie. Przeglądaj różnice z jednego lub kilku sesji i przywróć tylko te pliki, które chcesz.

Guard działa samodzielnie. Zadbaj o niego wraz z [Veil](https://github.com/Suteki/veil), aby monitorować pracę na ukrytym kopiowaniu Twojego kodu.

[GateCheck](https://github.com/Suteki/gatecheck) sprawdza ustawienia zabezpieczeń macOS, DNS i repozytoria Git bez wprowadzania zmian.

[Pierwsze uruchomienie](#zainstaluj-i-sprawdź-pokrycie) · [Przykłady zastosowań](#praca-z-agentami) · [Wypróbuj Moonpost](#zachowaj-trasę-cofnij-zmianę-paliwa) · [Veil + Guard](#połącz-się-z-veil) · [CLI / MCP](#terminal-i-mcp)

![Z Kiro i pięciu pracowników do dwóch wybranych plików i rekordu odwrócenia](media/pl/moonpost.gif)

*Moonpost, lot MP-07. Faktyczne ekranowe interfejsy Guard z fabrycznymi agentami i ruchem. Demo zmienia pięć plików na dysku i cofa dwa. Wartości CPU, limitu i tokenu to przykłady.*

Dane Moonpost są fikcyjne, w tym identyfikatory sesji i kart.

## Zainstaluj i sprawdź pokrycie

Aby zmienić język, otwórz **Ustawienia** i skorzystaj z menu globus w prawym górnym rogu.

1. Otwórz podpisany i potwierdzony DMG dla procesorów z architektury Apple silicon na macOS 14 lub nowszym. Przenieś **AI Integrity Guard** do Katalogu Aplikacji i uruchom go tam. Utrzymuj jedną aktywną kopię. Zakończ nagrywanie przed zastąpieniem aplikacji.
2. W **Ustawienia → Ochrona**, podłącz klienta. Codex Desktop i CLI, Antigravity, Gemini CLI oraz Claude Code mogą wysyłać hooki. W razie prośby o potwierdzenie zaufania, potwierdź to w konsoli, a następnie uruchom nową sesję. Aby uruchomić inny narzędzie, użyj **Zabezpieczonego uruchamiania** i wybierz jego polecenie.
3. Otwórz **Health Check** i uruchom test **Recovery Test** na plikach jednorazowych. Sprawdź folder projektu, rezerwę pamięci oraz stan zapisu przed użyciem funkcji cofnięcia. Połączenie hooka samego w sobie nie wskazuje na istnienie snapshotu.

[Połączenia agentów](media/pl/protection.png) · [Historia sesji](media/pl/history.png) · [Aktywność na żywo](media/pl/activity.png)

**Ustawienia → Ochrona → Automatyczna ochrona agentów**

Po pierwszej instalacji pole jest zaznaczone. Podłącz każdego klienta osobno. Usuń zaznaczenie, aby wstrzymać automatyczne migawki i kontrolę adresów tych klientów. Guard pyta o zgodę przed zakończeniem aktywnych nagrań. Przy zamykaniu okna wybierz **Pozostaw w tle**, aby zachować ochronę. Po wyjściu z Guard otwórz aplikację ręcznie, aby przywrócić automatyczny start.

![Zainstaluj i sprawdź pokrycie](media/pl/protection.png)

[Automatyczna ochrona agentów](media/pl/integrations.png) · [Monitorowanie](media/pl/monitoring.png)

## Praca z agentami

**Widzę Codex na mapie. Czy mogę cofnąć następną zmianę?** Sprawdź [połączenie z agentem](media/pl/protection.png) i rozpocznij nową rozmowę w folderze projektu. Poczekaj na gotową migawkę tego folderu. Jeśli brakuje miejsca, odłóż zadanie. Późniejsze zwolnienie miejsca nie przywróci oryginałów.

**Dwa agenty zmieniły projekt, a ja zmieniłem konfigurację.** Wybierz oba uruchomienia w [historii sesji](media/pl/history.png). Pozostaw `config.json` bez zaznaczenia, aby zachować swoje zmiany. W podglądzie sprawdź, czy cofnięcie dotyczy tylko wygenerowanych plików.

**Nowa umiejętność chce połączyć się z nieznaną domeną.** Gdy Guard zapyta o zgodę, odrzuć żądanie. Sprawdź [źródło umiejętności i kto ją wywołał](media/pl/skills.png). Porównaj domenę z oczekiwaną usługą. Wspólny adres IP nie wskazuje jednoznacznie nadawcy.

**W nocy gwałtownie wzrosło zużycie tokenów.** Wybierz dzień w [statystykach](media/pl/statistics.png) i porównaj agentów oraz modele. Jeśli wzrost dotyczy danych wejściowych z pamięci podręcznej, sprawdź rzeczywiste koszty u dostawcy.

![Kanał aktywności](media/pl/suspicious.png)

## Bezpieczeństwo i przejrzystość

**0.25.1 · 2027-01-02** · Wszystkie testy (457) zakończyły się powodzeniem. Dotyczy to również 5 testów pominiętych za pierwszym razem i uruchomionych osobno. Tabela zawiera pierwotne wyniki z podpisanych raportów.

Deweloper podpisuje podsumowanie testów, prób obciążeniowych oraz kontroli bezpieczeństwa i prywatności tego instalatora. Pominięte testy są liczone oddzielnie.

Kontrole dewelopera dotyczą tylko wskazanych kompilacji i scenariuszy. Nie obejmują treści szyfrowanego ruchu i nie wykluczają przesyłania danych w innych sytuacjach. Nie stanowią niezależnej certyfikacji.

| Wersja | Kompilacja | Testy · zaliczone | Pominięte | Bezpieczeństwo i prywatność | Raporty |
|---|---:|---:|---:|---:|---|
| [0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) | 115 | 452 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip) |
| [0.25.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.0.0) | 114 | 451 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.0.0/guard-privacy-0.25.0.zip) |
| [0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1) | 102 | 393 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.24.2.1/guard-privacy-0.24.2.1.zip) |

### Tryb offline

Otwórz **Ustawienia → Prywatność**, aby zobaczyć, co zostaje na Twoim Macu, gdy aplikacja się połączy, oraz jak sprawdzić wersję zainstalowaną. Włącz **tryb offline**, aby zatrzymać sprawdzanie aktualizacji, pobieranie plików, sprawdzanie integralności odległych i zwroty opinii. Możesz nadal sprawdzać lokalną podpis. Guard również zatrzymuje odświeżanie listy zagrożeń, lookup IP i nowe połączenia przez zarządzany tunel.

Włącz to osobno w każdej aplikacji. Nie izoluje innych agentów, przeglądarków ani usług systemowych. Wyłącz to, aby ponownie otrzymywać aktualizacje.

![Tryb offline](media/pl/privacy.png)

### Zweryfikuj instalator

Pobierz DMG i `guard-privacy-0.25.1.zip` z tego samego wydania. Rozpakuj ZIP w pustym folderze i umieść w nim DMG. Potwierdź odcisk klucza publicznego innym zaufanym kanałem. Wykonaj polecenia w tym folderze w Terminalu. Przerwij, jeśli którakolwiek kontrola się nie powiedzie.

```sh
printf '%s  public.pem\n' 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5 | shasum -a 256 -c - &&
openssl dgst -sha256 -verify public.pem -signature SHA256SUMS.sig SHA256SUMS &&
shasum -a 256 -c SHA256SUMS
```

[Dostępność](media/pl/appearance.png)

## Zachowaj trasę, cofnij zmianę paliwa

W demonstracji Moonpost agent poprawia trasę dostawy, ale również zmniejsza rezervę paliwa i zostawia plik z logami. Zachowaj nową trasę i cofnij dwa niechciane zmiany.

[Pobierz Moonpost](examples/moonpost-guard.zip) i rozpakuj archiwum do nowego folderu. Konto u dostawcy modelu nie jest potrzebne. Użyj poleceń kopiowania z dołączonego pliku README.

1. Naciśnij **⌘N**, wybierz tylko `Moonpost/Before`, kliknij **Custom command** i wpisz poniższą linijkę.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. Wybierz **Przygotuj uruchomienie**. Sprawdź ścieżkę i snapshot początkowy, potem wybierz **Uruchom**. Otwórz [sesję](media/pl/session.png) i sprawdź [różnice plików](media/pl/files.png). W systemie znajduje się 48 parcel i trzy punkty dostawy, ale tylko 5% paliwa w rezervie.
3. Wybierz tylko `flight.json` i `debug.trace`. Wybierz **Podgląd odwrócenia… → Bezpieczne**. Oczekiwane jest jedno zastąpienie i jedno usunięcie. Anuluj, jeśli zobaczysz inne ścieżki.
4. Wybierz **Roll Back · 2**. Sprawdź [zapis rollbacku](media/pl/result.png). Rezerwa została powrotem na 20%. Ślad został usunięty. Trasa, mapa i test pozostają w miejscu.

![Zabezpieczony podgląd z jednym zastąpieniem i jednym usunięciem](media/pl/rollback.png)

Możesz również sprawdzić [aktywny zestaw w Agent Pulse](media/pl/batch.png). Dla kilku uruchomień zaznacz je w **Historii sesji** i przeanalizuj podgląd połączony. Tryb bezpieczny pomija konflikty, przerywania i niepewne prawa własności. Sprawdź edycje nadające się na przekrywanie przed wyborem innej polityki. Utwórz punkt odzysku przed rozpoczęciem pracy, która obejmuje kilka agentów.

[Chronione uruchomienie](media/pl/launch.png)

## Przeczytaj pracę

![Kiro, RTK, anonimizator i pięć gałęzi pracujących w Agent Pulse](media/pl/tree.png)

W **Agent Pulse** otwórz węzeł, aby zobaczyć jego rodzica, obserwowane aktywności, czas oraz dostępne informacje plikowe lub sieciowe. W trybie odtwarzania Kiro przekazuje dane przez RTK i anonimizator do Codex, Antigravity, Claude Code oraz dwóch lokalnych pracowników o nazwach Qwen3 i Qwen4. Ćwiczenie do pobrania wykorzystuje pojedynczą lokalną komendę.

- Porównaj [użycie zasobów](media/pl/resources.png) według procesu. Użyj Timeline, aby zobaczyć, kiedy działania się nakładały, lub Destinations, aby grupować połączenia. Ukryj nieużywane widoki w Ustawieniach.
- W [Statystyki](media/pl/statistics.png), filtruj kalendarz według agenta i modelu. Kolor wskazuje lidera, a intensywność pokazuje połączone aktywności. Porównaj wejście, tokeny zapisane w pamięci, wyjście i raportowane limity. Zoszczędzenia RTK to oszacowania, gdy istnieją pomiary. Brak wartości oznacza, że Guard nie ma danych.
- Przeglądaj [aktywność zaznaczoną](media/pl/suspicious.png) i [umiejętności](media/pl/skills.png). Pobieranie przekazane bezpośrednio do interpretera wymaga badania. Sprawdź źródło, pliki i wywołujące przed usunięciem umiejętności. Ostrzeżenie samego w sobie nie może ustalić zamiaru.

W drzewie na żywo wybierz **Wszystkie grupy** lub **Według aplikacji**. Naciśnij ⌥⌘L, przenieś podgląd na właściwy ekran i wybierz **Obserwuj na pełnym ekranie**. Aby wrócić, naciśnij Esc.

W porównaniu tekstu włącz **Tylko zmiany** i **Pokaż białe znaki**, aby znaleźć niewidoczne zmiany. W sekcji **Wygląd → Dostępność** wybierz profil widzenia barw albo włącz kształty i wzory.

W widoku **Wszystkie grupy** włącz **Aktywne tylko**, aby zachować aktywne gałęzie i ich węzły nadrzędne. Przenieś okno na wybrany monitor i otwórz kartę na pełnym ekranie. Esc przywraca widok. Po wybraniu **Zwiń do paska** monitorowanie trwa. Kliknij zwiniętą grupę lub wybierz **Przywróć wszystko**.

Na karcie RTK lub bash sprawdź skrót polecenia i nazwę testu, jeśli jest dostępna. Wielokropek oznacza ukryte argumenty. Sprawdź PID i protokół połączenia. Zgodność adresu i portu lub jednoczesne zapytanie do modelu to tylko wskazówki co do przyczyny transferu. Przed udostępnieniem ekranu wyłącz **Pokazuj szczegóły zadań w Agent Pulse**.

![Skrót polecenia](media/pl/command.png)

![Połączenie sieciowe](media/pl/destination.png)

### Sprawdzanie zmian między dwoma zdarzeniami

**Agent Pulse → Mapa → Powtórka**

Wybierz agenta lub projekt. Przeciągnij kursor do zmiany w pliku i przełącz widok, aby sprawdzić aktywność sieciową w tej samej chwili. Dodaj zakładkę do zdarzenia. Opcja **Wstrzymaj przy zagrożeniach** wstrzymuje odtwarzanie, a nagrywanie trwa.

**Porównaj → Migawki**

Przeciągnij z wciśniętym klawiszem Shift, aby zaznaczyć A i B. Porównaj zdarzenia lub wybierz **Raport**, aby wyeksportować podsumowanie do PDF lub TXT. W głównym oknie wybierz pełne sesje i przejrzyj plan wycofania zmian. Migawki obejmują całe sesje. Filtry zdarzeń nie ograniczają listy plików.

Ustaw A i B za pomocą zakładek. W **Porównaj → Pliki** kliknij zdarzenie dotyczące pliku, aby przejść do niego nawet bez migawki. Licznik ryzyka i raport dotyczą wybranego zakresu. Porównanie zawartości wymaga migawek. Filtry nie ograniczają cofania do widocznych plików.

![Powtórka](media/pl/review.gif)

[Przegląd](media/pl/replay.png) · [Powtórka · Porównaj](media/pl/interval.png) · [Powtórka · Pliki](media/pl/interval-files.png) · [Skróty i ustawienia](media/pl/views.png)

## Zdecyduj, które żądania mogą być przetwarzane

![Zapytanie o niestandardowy poddomenę pasuje do głównego domeny](media/pl/prompt.png)

Pod **Bezpieczność → Firewall agenta**, wybierz **Smart Protection**. W **Bezpieczność → Lista ryzyka**, wybierz **Zapytaj**. Otwórz [listę celów](media/pl/threats.png), dodaj `orbit.example` i wybierz politykę wskazówek dla narzędzi obsługiwanych. W tym przykładzie `data.orbit.example` pasuje do zasady. Zablokuj lub zezwól na wywołanie w tym sesji, albo przez zapisaną zasadę. Usuń wyjątki, gdy nie będą już potrzebne.

- Użyj **Monitoringu**, aby obserwować matchy, **Ask First**, aby sprawdzić nieznane cele, lub **Lockdown**, aby ograniczyć zapytania do wyraźnych uprawnień. Zdefiniuj zasady dla odpowiedniego hosta, portu, agenta i trwania. Użyj **File**, aby zaimportować lub eksportować listę. Adres URL przekazuje tylko swój host. Przeglądaj opcjonalną listę HaGeZi przed jej zastosowaniem lub włączaniem automatycznego odświeżania.
- Aby włączyć zabezpieczoną komendę, włącz **Zarządzaj HTTPS**. Klient wymaga autoryzowanego proxy CONNECT. [Zamknij połączenie](media/pl/connection.png) kończy działanie zarządzania. Dodaj zasady blokowania, aby zapobiec nowemu połączeniu zabezpieczonemu. Wizualizacja przedstawia symulowane połączenie.
- Sprawdź osobno [reguły dla plików i folderów](media/pl/access.png). Przed uruchomieniem agenta sprawdź [aktywny tryb ochrony](media/pl/firewall.png).

**Ta wersja nie zawiera systemowego filtra sieciowego.** Reguły obejmują obsługiwane mechanizmy wywołań zwrotnych klienta i zarządzany tunel. Pozostały ruch może przechodzić bez kontroli. Zachowaj firmowe narzędzia zabezpieczeń, VPN i ustawienia zarządzania urządzeniami.

## Połącz się z Veil

Veil → **Kontrola prywatności → Wykluczenia projektu → Uwzględnij reguły .gitignore**

Reguły dotyczą też podfolderów i plików śledzonych przez Git. Odznacz tę opcję, aby sprawdzić również te pliki.

Zrób kopię z maską w Veil, włącz ochronę Guard i zweryfikuj sesję w Agent Pulse. [Zbadaj przekazanie](media/pl/handoff.png) w celu sprawdzenia zapisanych poleceń, prób dostępu do źródła oraz odrzucenia. Przykład z Codex przedstawia trzy polecenia, jedną próbę dostępu do źródła oraz jedno odrzucenie. Liczba dostępu zależy od ścieżek, które klient zgłasza. Sprawdź ponownie nazwy w Veil i zapisz propozycję osobno. Ostatecznie zdecyduj, co zastosować w swoim repozytorium.

![Połącz się z Veil](media/pl/handoff.png)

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

![Diagnostyka](media/pl/health.png)

![GuardApp --help](media/cli.png)

`--workflow` · `guard_set_goal`

Aktualizuj tę samą kartę na każdym etapie. Podaj jej 24-znakowy identyfikator lub typ występujący w grupie tylko raz. Potem używaj zwróconego identyfikatora. Dla samego serwera MCP pomiń `target`. Opcjonalne pole `subject` mieści do 96 znaków i 240 bajtów UTF-8. Pomiń prompty, sekrety, ścieżki i dane osobowe. Etykieta znika po pięciu minutach lub po wysłaniu `clear` bez tematu.

![Cel zgłoszony przez agenta](media/pl/goal.png)

[Izolacja](media/pl/isolation.png)

## Utrzymuj ścieżkę odzysku

W widoku **Punkty przywracania** zapisz stan folderu przed dłuższym zadaniem. W sekcji **Ustawienia → Pamięć** sprawdź czas przechowywania i wolne miejsce lub wybierz dysk zewnętrzny. Aby zaplanowana migawka powstała, Guard musi działać. Kopia Time Machine to osobna opcja odzyskiwania.

Użyj **Zarządzaj danymi…** aby eksportować historię zaszyfrowaną. Zapisz klucz osobno i zweryfikuj archiwum przed usuwaniem żadnych danych. Importuj wyłącznie archiwa, które możesz powierzyć. Aby przygotować raport, wybierz sekcje, które chcesz udostępnić, zamiast eksportowania historii.

![Utrzymuj ścieżkę odzysku](media/pl/storage.png)

[Historia Guard](media/pl/archive.png) · [Punkty przywracania](media/pl/point.png)

## Przed tym, aby zależeć od odwrócenia

- Potwierdź **Snapshot gotowy** dla konkretnego projektu. Niskie miejsce, brak uprawnień lub folder nie dostępny mogą pozostawić tylko notatkę aktywności. Utrzymuj kopię zapasową osobną.
- Snajp folderu może zawierać pliki ukryte oraz dane autoryzacyjne. Ochrona archiwów eksportowanych. Przeczytaj raporty przed udzieleniem dostępu. Wyczyszczenie historii może usunąć wersje potrzebne do odzyskiwania.
- Zmiany wprowadzone przez inny proces w tym samym folderze mogą być widoczne w tym samym porównaniu. Odrzucenie nie może odzyskać załadowanych danych, cofnąć wywołania API zdalnego ani przywrócić całego Maca.
- Połączenie może przekazywać wiele żądań. Trwałe ruchy, procesy podrzędne i narzędzia poza obsługą mogą być widoczne tylko częściowo. Użyj izolowanego gościa do pracy, która nie powinna dotrzeć do oryginału.

![Przed tym, aby zależeć od odwrócenia](media/pl/space.png)
