# Bezpieczeństwo — uprawnienia

**Wersja:** 0.1

Modde nie ma kont (BR-03), więc rola wynika z trybu pracy aplikacji (edytor albo tryb odtwarzania wyeksportowanej gry), a nie z logowania.

## Macierz rola–operacja

| Operacja (z operacje.md) | Twórca gier | Odbiorca gry | System | Reguła |
|---|---|---|---|---|
| OP-01 utworzProjektGry | ✔ | — | — | BR-03, FR-22 |
| OP-02 otworzPrzykladowyProjektGry | ✔ | — | — | FR-20 |
| OP-03 wczytajProjektGry | W | — | — | BR-03, FR-16, FR-23 |
| OP-04 umiescObiektGry | W | — | — | FR-08 |
| OP-05 wybierzGrafike | W | — | — | FR-09 |
| OP-06 dodajKlocek | W | — | — | BR-02, FR-01 |
| OP-07 ustawParametrKlocka | W | — | — | FR-03–FR-06 |
| OP-08 przypiszProgramDoZdarzenia | W | — | — | BR-05, FR-02 |
| OP-09 uruchomGre | W | — | — | FR-10 |
| OP-10 dotknijEkranu | W | W | — | BR-05, FR-19 |
| OP-11 zatrzymajGre | W | — | — | FR-11 |
| OP-12 zapiszProjektGry | W | — | — | BR-03, FR-15 |
| OP-13 eksportujGre | W | — | — | BR-01, BR-04, BR-08, FR-17 |
| OP-14 otworzWyeksportowanaGre | — | W | — | BR-01, FR-18 |
| OP-15 wstrzymajGre | — | W | — | FR-24 |
| OP-16 pokazProgramZKlockow | — | W | — | BR-01, FR-24 |
| OP-17 wznowGre | — | W | — | FR-24 |
| OP-18 utworzRemiks | — | W | — | BR-07, FR-25 |

Legenda: ✔ — wszystkie obiekty, W — tylko własne, — — brak dostępu.

Modde nie ma zadań wykonywanych bez udziału użytkownika, dlatego w kolumnie System w każdym wierszu jest „—”.

## Zasady

- **Najmniejsze uprawnienia.** Czego nie ma w macierzy, jest zabronione. Odbiorca gry nie ma żadnej operacji zmieniającej wyeksportowaną grę (BR-01): może ją uruchomić, wstrzymać, podejrzeć jej program z klocków tylko do odczytu i utworzyć remiks.
- **Role się sumują.** Po utworzeniu remiksu (OP-18) Odbiorca gry pracuje w edytorze jako Twórca gier na nowym projekcie gry, a plik wyeksportowanej gry pozostaje bez zmian (BR-07). Ta sama osoba może więc mieć obie role, ale w każdym trybie pracy obowiązują uprawnienia tylko jednej z nich.
- **Znaczenie słowa „własne” bez kont.** Aplikacja nie rozróżnia osób, więc „własne” oznacza projekty gry zapisane na urządzeniu użytkownika (BR-03) oraz, dla Odbiorcy gry, plik wyeksportowanej gry otwarty na jego urządzeniu. Dostęp wynika z tego, że plik znajduje się na urządzeniu, a nie z tożsamości użytkownika.
- **Podpis autora nie jest uwierzytelnieniem.** Jest nieobowiązkowym tekstem zapisanym tylko w pliku wyeksportowanej gry (BR-08), a aplikacja nie wysyła go poza urządzenie (NFR-10, BR-06).

## Otwarte kwestie

1. Tryb odtwarzania nie chroni pliku przed zmianą poza aplikacją: znacznik „tylko do odczytu” nie blokuje zmian sam z siebie, a plik wyeksportowanej gry znajduje się u Odbiorcy gry. Czy zespół akceptuje to ryzyko, czy potrzebne jest sprawdzanie, czy plik nie został zmieniony?
2. Czy podgląd programu z klocków ma być dostępny dla gier wyeksportowanych przed zmianą CR-01? **Zamknięte:** nie. Podgląd zależy od `wersja_formatu`: jest niedostępny dla plików wersji 1, bo ich autor eksportował grę, zanim podgląd istniał, i nie wiedział, że inni zobaczą jego klocki ([schemat.md](../08-baza-danych/schemat.md), sekcja „Wersje formatu”; ADR-004); operacja pokazProgramZKlockow zwraca wtedy błąd PODGLAD_NIEDOSTEPNY.
3. Czy Twórca gier, który otwiera własną wyeksportowaną grę w trybie odtwarzania, działa wtedy jako Odbiorca gry? Macierz zakłada, że tak, bo rola wynika z trybu pracy, ale dokumenty tego nie opisują.
4. Czy akceptujemy, że bez kont każdy może wpisać przy eksporcie cudzy podpis autora i nie da się tego sprawdzić?
