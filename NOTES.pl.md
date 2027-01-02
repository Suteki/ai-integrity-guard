# AI Integrity Guard 0.25.0

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · **Polski** · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[Podręcznik użytkownika](https://suteki.github.io/ai-integrity-guard/0.25.0/pl/)** · [README](README.pl.md)

AI Integrity Guard to aplikacja na macOS, która rejestruje działania agentów programistycznych AI i pozwala cofnąć niechciane zmiany w plikach.

## Nowe w 0.25.0

- **Skonfiguruj agentów** · Przed zmianami Guard utworzy kopie zapasowe istniejących plików konfiguracyjnych. Po aktualizacji uruchom klienta ponownie lub połącz ponownie MCP.
- **Wstrzymaj monitorowanie** → **Wznów monitorowanie** · Zakończ chronione zadania przed wstrzymaniem. Agenci działają dalej bez monitorowania, nowych migawek i sprawdzeń. Monitorowanie pozostaje wstrzymane po restarcie.
- Port 443 jest często używany do obsługi HTTPS. Sam adres i port nie wskazują dokładnego celu.
- W widoku **Wszystkie grupy** włącz **Aktywne tylko**, aby zachować aktywne gałęzie i ich węzły nadrzędne. Przenieś okno na wybrany monitor i otwórz kartę na pełnym ekranie. Esc przywraca widok. Po wybraniu **Zwiń do paska** monitorowanie trwa. Kliknij zwiniętą grupę lub wybierz **Przywróć wszystko**.
- Na karcie RTK lub bash sprawdź skrót polecenia i nazwę testu, jeśli jest dostępna. Wielokropek oznacza ukryte argumenty. Sprawdź PID i protokół połączenia. Zgodność adresu i portu lub jednoczesne zapytanie do modelu to tylko wskazówki co do przyczyny transferu. Przed udostępnieniem ekranu wyłącz **Pokazuj szczegóły zadań w Agent Pulse**.
- Ustaw A i B za pomocą zakładek. W **Porównaj → Pliki** kliknij zdarzenie dotyczące pliku, aby przejść do niego nawet bez migawki. Licznik ryzyka i raport dotyczą wybranego zakresu. Porównanie zawartości wymaga migawek. Filtry nie ograniczają cofania do widocznych plików.
- `guard_set_goal` · Aktualizuj tę samą kartę na każdym etapie. Podaj jej 24-znakowy identyfikator lub typ występujący w grupie tylko raz. Potem używaj zwróconego identyfikatora. Dla samego serwera MCP pomiń `target`. Opcjonalne pole `subject` mieści do 96 znaków i 240 bajtów UTF-8. Pomiń prompty, sekrety, ścieżki i dane osobowe. Etykieta znika po pięciu minutach lub po wysłaniu `clear` bez tematu.

## Kontrole bezpieczeństwa i prywatności

**Testy** · 451 zaliczone · 5 pominięte

**Bezpieczeństwo i prywatność** · 8/8 · `guard-privacy-0.25.0.zip`

## Odbierz sesję

- Połącz Codex, Antigravity, Gemini CLI lub Claude Code. Użyj Zabezpieczonego uruchamiania do wykonania komendy niestandardowej.
- W Agent Pulse śledź procesy, narzędzia i połączenia. Sprawdź oznaczone umiejętności i podejrzane aktywności. Porównaj zgłoszone zużycie tokenów i oszacowania RTK.
- Zapytaj przed wywołaniem wywołania w sieci wspieranej lub zablokuj cel. Reguły obejmują obsługiwane hooki oraz zarządzane tunelowanie HTTPS. Ta wersja nie ma systemowego filtru sieci.
- Zobacz wersję cofnięcia dla jednej lub wielu sesji, eksportuj raport w formacie PDF lub TXT, lub połącz się z Veil, aby monitorować ukrytą kopię.

## Kontrolowanie działającego zadania

- Przygotowanie i cofnięcie stanu pokazuje bieżącą fazę oraz upływające czas. W razie potrzeby kliknij Anuluj lub naciśnij ESC przed rozpoczęciem cofania. Guard zakończy kommit dziennika lub przywrócenie pliku w chwili, gdy zacznie działanie.
- Uruchomienie chronionego CLI lub MCP wymaga pełnego podstawowego zestawu i lokalnej decyzji w ciągu 90 sekund. Klient połączony poza siecią utraci żądanie w trakcie.
- Anulowanie oczekiwania Time Machine powoduje, że kontrola wraca do Guard. Kopia zabezpieczana może być kontynuowana w macOS. Inne agenci zachowują swoje nagrania.

## Zacznij od eksperymentu

W przykładzie [Moonpost](examples/moonpost-guard.zip) prześledź pięć zmian w plikach i cofnij tylko dwie. Przewodnik opisuje też reguły dotyczące adresów docelowych, oznaczone umiejętności i przekazywanie sesji do Veil.

## Języki

Interfejs, ostrzeżenia, raporty, instrukcje i demonstracje Moonpost są dostępne w wszystkich 15 językach. Użyj linków na górze tej strony, aby zmienić język.

## Zainstaluj

Użyj pliku Developer ID DMG dla procesorów z podstawą Apple (Apple silicon) w wersji macOS 14 lub nowszej. Zakończ nagrywanie najpierw. Aplikacja wyświetla wersję 0.25.0. Pobieranie pliku wykorzystuje cztero-cyfrową wersję 0.25.0.0 do automatycznego aktualizowania. Sprawdź obraz w folderze pobierania za pomocą pliku sumy kontrolnej obok.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.0.0-arm64-DeveloperID.dmg.sha256
```

Sprawdź wolne miejsce dysku i pokrycie snapshotów po zainstalowaniu. Log aktywności sam w sobie nie może odzyskać pliku.
