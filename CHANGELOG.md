# Dziennik zmian

Ten plik opisuje wszystkie istotne zmiany w dokumentacji projektu Modde. Format wpisów jest zgodny z zasadami [Keep a Changelog](https://keepachangelog.com/pl/1.1.0/), a numery wersji odpowiadają kolejnym wydaniom dokumentacji w repozytorium. Wpisy opisują, co zmieniło się w dokumentacji i z jakiego powodu, a nie pojedyncze commity.

## [Nieopublikowane]

### Dodane

- Zmiana wymagań `CR-01` „Podgląd klocków, remiks i podpis autora wyeksportowanej gry” (#165): Odbiorca gry może wstrzymać wyeksportowaną grę i podejrzeć jej program z klocków, utworzyć w edytorze własną kopię gry (remiks) bez naruszania oryginału, a Twórca gier może przy eksporcie dodać nieobowiązkowy podpis autora.
- Nowe wymagania funkcjonalne `FR-24`–`FR-27`: podgląd programu z klocków po wstrzymaniu gry, utworzenie remiksu, nieobowiązkowy podpis autora przy eksporcie oraz dopisek „na podstawie gry: …” przy eksporcie remiksu.
- Nowe reguły biznesowe `BR-07` (remiks jest niezależną kopią i nie zmienia pliku źródłowego) i `BR-08` (podpis autora jest nieobowiązkowy).
- Nowe historyjki użytkownika `US-11`–`US-13` oraz nowy przypadek użycia `UC-09: Zremiksuj grę`.
- Nowe terminy w słowniku: „Remiks” i „Podpis autora”.
- Nowy stan „Wstrzymana” uruchomionej gry.
- Nowy rekord decyzji architektonicznej `ADR-004`: zapis podpisu autora i pochodzenia remiksu w pliku wyeksportowanej gry oraz otwieranie gier wyeksportowanych przed zmianą.
- Model dziedzinowy: kandydaci na klasy z diagramem klas, diagram stanów uruchomionej gry, 2 diagramy sekwencji (`UC-05`, `UC-08`) oraz lista operacji.

### Zmienione

- Reguła biznesowa `BR-01`: Odbiorca gry nadal nie zmienia oryginału, ale po wstrzymaniu gry może podejrzeć program z klocków i utworzyć remiks.
- Przypadki użycia `UC-07: Eksportuj grę` i `UC-08: Zagraj w otrzymaną grę` oraz proces `P-02` uwzględniają podpis autora, podgląd programu z klocków i przejście do remiksu.
- Opis kontenerów: tryb odtwarzania z wstrzymaniem gry i podglądem programu z klocków tylko do odczytu oraz otwieranie plików sprzed zmiany.
- Diagram przypadków użycia uzupełniony o `UC-09`.
- Macierz śledzenia: nowa kolumna „Klasa / stan” oraz wiersze dla nowych wymagań, historyjek i przypadku użycia.
- Pytanie otwarte `Q-13` zamknięte: do zagrania w wyeksportowaną grę edytor Modde nie jest potrzebny, do utworzenia remiksu jest potrzebny. Wraz z nim zamknięte ryzyko `R-07`.

## [0.5] — 2026-11-25

### Dodane

- Specyfikacja wymagań na kamień milowy M1.
- Karta projektu, słownik dziedzinowy oraz notatki ze spotkań z klientem (wywiad i pytania do klienta).
- Wymagania: potrzeby, wymagania funkcjonalne i niefunkcjonalne, reguły biznesowe, ograniczenia, historyjki użytkownika `US-01`–`US-10` oraz pytania otwarte.
- Procesy `P-00`–`P-03`, w tym model BPMN procesu `P-01`.
- Opis aktorów i lista przypadków użycia.
- Architektura: kontekst systemu (C4, poziom 1), kontenery, analiza make-or-buy oraz rekordy decyzji `ADR-001`–`ADR-003`.
- Macierz śledzenia i rejestr ryzyk.

[Nieopublikowane]: https://github.com/Grupa-WSPA-8/Modde/compare/v0.5...main
[0.5]: https://github.com/Grupa-WSPA-8/Modde/releases/tag/v0.5
