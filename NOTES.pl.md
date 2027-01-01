# AI Integrity Guard 0.24.2.1

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · **Polski** · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[Podręcznik użytkownika](https://suteki.github.io/ai-integrity-guard/0.24.2.1/pl/)** · [README](README.pl.md)

AI Integrity Guard to aplikacja na macOS, która rejestruje działania agentów programistycznych AI i pozwala cofnąć niechciane zmiany w plikach.

## Nowe w 0.24.2.1

- Odtwórz zarejestrowany przedział czasu, dodaj zakładkę przy ostrzeżeniu i porównaj dostępne wersje plików. Nowy raport podsumowuje ten okres.
- Obserwuj kilku agentów na jednym ekranie, grupuj procesy według aplikacji i przenieś podgląd na drugi monitor. Nowe palety, wzory i ustawienia kontrastu ułatwiają odczyt mapy.
- Ponowne uruchomienie Guard przywraca istniejące okno. Możesz anulować odświeżanie historii i sprawdzić aktywne nagrania przed wyjściem. Ponowne podłączenie Codex zachowuje wybór automatycznej ochrony.

## Kontrole bezpieczeństwa i prywatności

**Testy** · 393 zaliczone · 5 pominięte

**Bezpieczeństwo i prywatność** · 8/8 · `guard-privacy-0.24.2.1.zip`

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

Użyj pliku Developer ID DMG dla procesorów z podstawą Apple (Apple silicon) w wersji macOS 14 lub nowszej. Zakończ nagrywanie najpierw. Aplikacja wyświetla wersję 0.24.2.1. Pobieranie pliku wykorzystuje cztero-cyfrową wersję 0.24.2.1 do automatycznego aktualizowania. Sprawdź obraz w folderze pobierania za pomocą pliku sumy kontrolnej obok.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

Sprawdź wolne miejsce dysku i pokrycie snapshotów po zainstalowaniu. Log aktywności sam w sobie nie może odzyskać pliku.
