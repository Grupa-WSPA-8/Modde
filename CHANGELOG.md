# Dziennik zmian

Ten plik opisuje wszystkie istotne zmiany w dokumentacji projektu Modde. Format wpisów jest zgodny z zasadami [Keep a Changelog](https://keepachangelog.com/pl/1.1.0/), a numery wersji odpowiadają kolejnym wydaniom dokumentacji w repozytorium. Wpisy opisują, co zmieniło się w dokumentacji i z jakiego powodu, a nie pojedyncze commity.

## [Nieopublikowane](https://github.com/Grupa-WSPA-8/Modde/compare/v0.5...main)

### Dodane

* Zmiana wymagań `CR-01` „Podgląd klocków, remiks i podpis autora wyeksportowanej gry” (#165): Odbiorca gry może wstrzymać wyeksportowaną grę i podejrzeć jej program z klocków, utworzyć w edytorze własną kopię gry (remiks) bez naruszania oryginału, a Twórca gier może przy eksporcie dodać nieobowiązkowy podpis autora.
* Nowe wymagania funkcjonalne `FR-24`–`FR-27`: podgląd programu z klocków po wstrzymaniu gry, utworzenie remiksu, nieobowiązkowy podpis autora przy eksporcie oraz dopisek „na podstawie gry: …” przy eksporcie remiksu.
* Nowe reguły biznesowe `BR-07` (remiks jest niezależną kopią i nie zmienia pliku źródłowego) i `BR-08` (podpis autora jest nieobowiązkowy).
* Nowe historyjki użytkownika `US-11`–`US-13` oraz nowy przypadek użycia `UC-09: Zremiksuj grę`.
* Nowe terminy w słowniku: „Remiks” i „Podpis autora”.
* Nowy stan „Wstrzymana” uruchomionej gry.
* Nowy rekord decyzji architektonicznej `ADR-004`: zapis podpisu autora i pochodzenia remiksu w pliku wyeksportowanej gry oraz otwieranie gier wyeksportowanych przed zmianą.
* Model dziedzinowy: kandydaci na klasy z diagramem klas, diagram stanów uruchomionej gry, 2 diagramy sekwencji (`UC-05`, `UC-08`) oraz lista operacji.
* Model danych: Modde zapisuje dane w plikach (ZIP + JSON), a nie w bazie danych, więc powstał opis tego, co zawiera plik projektu gry i plik wyeksportowanej gry, w postaci diagramu ERD i schematu logicznego, razem z miejscem, w którym jest pilnowana każda reguła biznesowa. Dzięki temu zespół wie, jakie dane i w jakiej postaci zapisuje aplikacja, także przy remiksie i podpisie autora.
* Diagram przepływu danych (poziom 0 i 1): pokazuje, jakie dane przechodzą między Twórcą gier, Odbiorcą gry, Komunikatorem i Modde oraz gdzie są przechowywane, razem z utworzeniem remiksu.
* Polityka danych: opisuje, jakie dane zapisuje Modde, do czego służą, jak długo są przechowywane i kto ma do nich dostęp. Wskazuje, że jedyną daną, która może wskazywać ucznia, jest nieobowiązkowy podpis autora.
* Macierz uprawnień: zestawia każdą operację systemu z rolami Twórcy gier i Odbiorcy gry, aby było jasne, kto co może zrobić i że Odbiorca gry nie zmienia wyeksportowanej gry.
* Lista kandydatów na ekrany: 14 ekranów wyprowadzonych z przypadków użycia, razem z ekranem podglądu programu z klocków i oknem podpisu autora, jako punkt wyjścia do projektowania interfejsu.

### Zmienione

* Reguła biznesowa `BR-01`: Odbiorca gry nadal nie zmienia oryginału, ale po wstrzymaniu gry może podejrzeć program z klocków i utworzyć remiks.
* Przypadki użycia `UC-07: Eksportuj grę` i `UC-08: Zagraj w otrzymaną grę` oraz proces `P-02` uwzględniają podpis autora, podgląd programu z klocków i przejście do remiksu.
* Opis kontenerów: tryb odtwarzania z wstrzymaniem gry i podglądem programu z klocków tylko do odczytu oraz otwieranie plików sprzed zmiany.
* Diagram przypadków użycia uzupełniony o `UC-09`.
* Macierz śledzenia: nowa kolumna „Klasa / stan” oraz wiersze dla nowych wymagań, historyjek i przypadku użycia.
* Pytanie otwarte `Q-13` zamknięte: do zagrania w wyeksportowaną grę edytor Modde nie jest potrzebny, do utworzenia remiksu jest potrzebny. Wraz z nim zamknięte ryzyko `R-07`.
* Wymagania w wersji 0.5 z historią zmian: w dokumencie widać, co i kiedy zmieniono, w tym zmianę reguły biznesowej `BR-01` w ramach `CR-01`.
* Macierz śledzenia: nowa kolumna „Tabela / ograniczenie” pokazuje, w której tabeli danych albo w jakim ograniczeniu jest pilnowane każde wymaganie, oraz dodana historia zmian dokumentu.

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
