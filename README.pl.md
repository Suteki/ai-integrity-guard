# AI Integrity Guard

[![Wersja 0.23.1.1](badges/pl/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) [![Testy Swift 315 zaliczone](badges/pl/swift.svg)](#bezpieczeństwo-i-przejrzystość) [![Pominięte 5](badges/pl/skips.svg)](#bezpieczeństwo-i-przejrzystość) [![Bezpieczeństwo i prywatność 8/8](badges/pl/checks.svg)](#bezpieczeństwo-i-przejrzystość) [![macOS Notaryzacja Apple](badges/pl/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) [![Raporty Podpisane](badges/pl/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/guard-privacy-0.23.1.1.zip)

[Kontrole dewelopera i historia wersji](#bezpieczeństwo-i-przejrzystość)

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [한국어](README.ko.md) · [Italiano](README.it.md) · **Polski** · [繁體中文](README.zh-Hant.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[Podręcznik użytkownika](https://suteki.github.io/ai-integrity-guard/0.23.1.1/pl/)** · [Pobierz na Maca](https://github.com/Suteki/ai-integrity-guard/releases) · [Informacje o wydaniu · 0.23.1.1](NOTES.pl.md)

**AI Integrity Guard** to aplikacja na macOS, która rejestruje działania agentów programistycznych AI i pozwala cofnąć niechciane zmiany w plikach.

Guard może zarejestrować lokalną kopię Twojego projektu przed rozpoczęciem agenta. Podczas działania agenta możesz zobaczyć, które pliki zostały zmienione, jakie narzędzia zostały uruchomione oraz gdzie został nawiązany połączenie. Przeglądaj różnice z jednego lub kilku sesji i przywróć tylko te pliki, które chcesz.

Guard działa samodzielnie. Zadbaj o niego wraz z [Veil](https://github.com/Suteki/veil-releases), aby monitorować pracę na ukrytym kopiowaniu Twojego kodu.

![Z Kiro i pięciu pracowników do dwóch wybranych plików i rekordu odwrócenia](media/pl/moonpost.gif)

*Moonpost, lot MP-07. Faktyczne ekranowe interfejsy Guard z fabrycznymi agentami i ruchem. Demo zmienia pięć plików na dysku i cofa dwa. Wartości CPU, limitu i tokenu to przykłady.*

## Zainstaluj i sprawdź pokrycie

Aby zmienić język, otwórz **Ustawienia** i skorzystaj z menu globus w prawym górnym rogu.

1. Otwórz podpisany i potwierdzony DMG dla procesorów z architektury Apple silicon na macOS 14 lub nowszym. Przenieś **AI Integrity Guard** do Katalogu Aplikacji i uruchom go tam. Utrzymuj jedną aktywną kopię. Zakończ nagrywanie przed zastąpieniem aplikacji.
2. W **Ustawienia → Ochrona**, podłącz klienta. Codex Desktop i CLI, Antigravity, Gemini CLI oraz Claude Code mogą wysyłać hooki. W razie prośby o potwierdzenie zaufania, potwierdź to w konsoli, a następnie uruchom nową sesję. Aby uruchomić inny narzędzie, użyj **Zabezpieczonego uruchamiania** i wybierz jego polecenie.
3. Otwórz **Health Check** i uruchom test **Recovery Test** na plikach jednorazowych. Sprawdź folder projektu, rezerwę pamięci oraz stan zapisu przed użyciem funkcji cofnięcia. Połączenie hooka samego w sobie nie wskazuje na istnienie snapshotu.

[Połączenia agentów](media/pl/protection.png) · [Historia sesji](media/pl/history.png) · [Aktywność na żywo](media/pl/activity.png)

## Tryb offline

Otwórz **Ustawienia → Prywatność**, aby zobaczyć, co zostaje na Twoim Macu, gdy aplikacja się połączy, oraz jak sprawdzić wersję zainstalowaną. Włącz **tryb offline**, aby zatrzymać sprawdzanie aktualizacji, pobieranie plików, sprawdzanie integralności odległych i zwroty opinii. Możesz nadal sprawdzać lokalną podpis. Guard również zatrzymuje odświeżanie listy zagrożeń, lookup IP i nowe połączenia przez zarządzany tunel.

Włącz to osobno w każdej aplikacji. Nie izoluje innych agentów, przeglądarków ani usług systemowych. Wyłącz to, aby ponownie otrzymywać aktualizacje.

## Bezpieczeństwo i przejrzystość

Deweloper uruchamia testy Swift i osobno podaje liczbę pominiętych testów. Osiem kontroli obejmuje analizę kodu Swift, wyszukiwanie sekretów w plikach i historii Git, znane luki w zależnościach, zmiany wywołań wrażliwych funkcji, manifest prywatności, działanie CLI i MCP w izolacji oraz podpis i notaryzację Apple.

Kontrole dewelopera dotyczą tylko wskazanych kompilacji i scenariuszy. Nie obejmują treści szyfrowanego ruchu i nie wykluczają przesyłania danych w innych sytuacjach. Nie stanowią niezależnej certyfikacji.

| Wersja | Kompilacja | Testy Swift · zaliczone | Pominięte | Bezpieczeństwo i prywatność | Raporty |
|---|---:|---:|---:|---:|---|
| [0.23.1.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) | 83 | 315 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/guard-privacy-0.23.1.1.zip) · [PDF](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/Audit-Summary-0.23.1.1.pdf) |
| [0.23.0.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.0.1) | 79 | 309 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.0.1/guard-privacy-0.23.0.1.zip) · [PDF](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.0.1/Audit-Summary-0.23.0.1.pdf) |
| [0.22.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.22.1.0) | 77 | · | · | · | Brak opublikowanego raportu |

PDF podsumowuje obie aplikacje. ZIP zawiera podpisane raporty dotyczące tej aplikacji.

W wersji 0.23.0.1 liczby testów Swift pochodzą z dzienników końcowych przebiegów. PDF podsumowuje obie aplikacje. ZIP zawiera podpisane raporty z ośmiu kontroli.

### Zweryfikuj instalator

Pobierz plik DMG i `guard-privacy-0.23.1.1.zip` z tej samej wersji. Odtwórz ZIP obok pliku DMG. Katalog zawiera podpisane raporty PDF i JSON, raport o oprogramowaniu, oraz osobny weryfikator. Potwierdź fingerprint klucza publicznego przez osobny, zaufany kanał. W Terminalu otwórz katalog zawierający `verify.py` i uruchom poniższy komendę z Python 3.10 lub nowszym wersją.

```sh
python3 -B verify.py ../AI-Integrity-Guard-0.23.1.1-arm64-DeveloperID.dmg . --trusted-key-sha256 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5
```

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

## Przeczytaj pracę

![Kiro, RTK, anonimizator i pięć gałęzi pracujących w Agent Pulse](media/pl/tree.png)

W **Agent Pulse** otwórz węzeł, aby zobaczyć jego rodzica, obserwowane aktywności, czas oraz dostępne informacje plikowe lub sieciowe. W trybie odtwarzania Kiro przekazuje dane przez RTK i anonimizator do Codex, Antigravity, Claude Code oraz dwóch lokalnych pracowników o nazwach Qwen3 i Qwen4. Ćwiczenie do pobrania wykorzystuje pojedynczą lokalną komendę.

- Porównaj [użycie zasobów](media/pl/resources.png) według procesu. Użyj Timeline, aby zobaczyć, kiedy działania się nakładały, lub Destinations, aby grupować połączenia. Ukryj nieużywane widoki w Ustawieniach.
- W [Statystyki](media/pl/statistics.png), filtruj kalendarz według agenta i modelu. Kolor wskazuje lidera, a intensywność pokazuje połączone aktywności. Porównaj wejście, tokeny zapisane w pamięci, wyjście i raportowane limity. Zoszczędzenia RTK to oszacowania, gdy istnieją pomiary. Brak wartości oznacza, że Guard nie ma danych.
- Przeglądaj [aktywność zaznaczoną](media/pl/suspicious.png) i [umiejętności](media/pl/skills.png). Pobieranie przekazane bezpośrednio do interpretera wymaga badania. Sprawdź źródło, pliki i wywołujące przed usunięciem umiejętności. Ostrzeżenie samego w sobie nie może ustalić zamiaru.

## Zdecyduj, które żądania mogą być przetwarzane

![Zapytanie o niestandardowy poddomenę pasuje do głównego domeny](media/pl/prompt.png)

Pod **Bezpieczność → Firewall agenta**, wybierz **Smart Protection**. W **Bezpieczność → Lista ryzyka**, wybierz **Zapytaj**. Otwórz [listę celów](media/pl/threats.png), dodaj `orbit.example` i wybierz politykę wskazówek dla narzędzi obsługiwanych. W tym przykładzie `data.orbit.example` pasuje do zasady. Zablokuj lub zezwól na wywołanie w tym sesji, albo przez zapisaną zasadę. Usuń wyjątki, gdy nie będą już potrzebne.

- Użyj **Monitoringu**, aby obserwować matchy, **Ask First**, aby sprawdzić nieznane cele, lub **Lockdown**, aby ograniczyć zapytania do wyraźnych uprawnień. Zdefiniuj zasady dla odpowiedniego hosta, portu, agenta i trwania. Użyj **File**, aby zaimportować lub eksportować listę. Adres URL przekazuje tylko swój host. Przeglądaj opcjonalną listę HaGeZi przed jej zastosowaniem lub włączaniem automatycznego odświeżania.
- Aby włączyć zabezpieczoną komendę, włącz **Zarządzaj HTTPS**. Klient wymaga autoryzowanego proxy CONNECT. [Zamknij połączenie](media/pl/connection.png) kończy działanie zarządzania. Dodaj zasady blokowania, aby zapobiec nowemu połączeniu zabezpieczonemu. Wizualizacja przedstawia symulowane połączenie.
- Sprawdź osobno [reguły dla plików i folderów](media/pl/access.png). Przed uruchomieniem agenta sprawdź [aktywny tryb ochrony](media/pl/firewall.png).

**Ta wersja nie zawiera systemowego filtra sieciowego.** Reguły obejmują obsługiwane mechanizmy wywołań zwrotnych klienta i zarządzany tunel. Pozostały ruch może przechodzić bez kontroli. Zachowaj firmowe narzędzia zabezpieczeń, VPN i ustawienia zarządzania urządzeniami.

## Połącz się z Veil

Zrób kopię z maską w Veil, włącz ochronę Guard i zweryfikuj sesję w Agent Pulse. [Zbadaj przekazanie](media/pl/handoff.png) w celu sprawdzenia zapisanych poleceń, prób dostępu do źródła oraz odrzucenia. Przykład z Codex przedstawia trzy polecenia, jedną próbę dostępu do źródła oraz jedno odrzucenie. Liczba dostępu zależy od ścieżek, które klient zgłasza. Sprawdź ponownie nazwy w Veil i zapisz propozycję osobno. Ostatecznie zdecyduj, co zastosować w swoim repozytorium.

## Terminal i MCP

Użyj pliku wykonywalnego, który posiada działający kanał. Te polecenia sprawdzają rejestrowanie, pamięć i odbiór.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

W **Ustawienia → Sprawdzenie zdrowia → Skonfigurowanie MCP**, wybierz klienta MCP i sprawdź konfigurację przed podłączeniem. Zrestartuj klienta i zapytaj o `guard_preflight`. Aktywuj dostęp do pracy tylko wtedy, gdy to konieczne. Uruchomienie zabezpieczonego startu wymaga lokalnej aprobaty oraz pełnego podstawowego stanu. Guard udziela Ci 90 sekund na decyzję. Eksportuj raport w formacie PDF lub TXT z przewidzianego raportu.

## Utrzymuj ścieżkę odzysku

W widoku **Punkty przywracania** zapisz stan folderu przed dłuższym zadaniem. W sekcji **Ustawienia → Pamięć** sprawdź czas przechowywania i wolne miejsce lub wybierz dysk zewnętrzny. Aby zaplanowana migawka powstała, Guard musi działać. Kopia Time Machine to osobna opcja odzyskiwania.

Użyj **Zarządzaj danymi…** aby eksportować historię zaszyfrowaną. Zapisz klucz osobno i zweryfikuj archiwum przed usuwaniem żadnych danych. Importuj wyłącznie archiwa, które możesz powierzyć. Aby przygotować raport, wybierz sekcje, które chcesz udostępnić, zamiast eksportowania historii.

## Przed tym, aby zależeć od odwrócenia

- Potwierdź **Snapshot gotowy** dla konkretnego projektu. Niskie miejsce, brak uprawnień lub folder nie dostępny mogą pozostawić tylko notatkę aktywności. Utrzymuj kopię zapasową osobną.
- Snajp folderu może zawierać pliki ukryte oraz dane autoryzacyjne. Ochrona archiwów eksportowanych. Przeczytaj raporty przed udzieleniem dostępu. Wyczyszczenie historii może usunąć wersje potrzebne do odzyskiwania.
- Zmiany wprowadzone przez inny proces w tym samym folderze mogą być widoczne w tym samym porównaniu. Odrzucenie nie może odzyskać załadowanych danych, cofnąć wywołania API zdalnego ani przywrócić całego Maca.
- Połączenie może przekazywać wiele żądań. Trwałe ruchy, procesy podrzędne i narzędzia poza obsługą mogą być widoczne tylko częściowo. Użyj izolowanego gościa do pracy, która nie powinna dotrzeć do oryginału.
