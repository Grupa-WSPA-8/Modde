# ADR-004: Podpis autora i pochodzenie remiksu w pliku wyeksportowanej gry (CR-01)

**Status:** przyjęta
**Data:** 2026-12-06
**Autorzy:** Arsenii Liapin

## Kontekst

Zmiana CR-01 (`docs/spotkania/CR-01-analiza-wplywu.md`) wprowadza podgląd programu z klocków po wstrzymaniu wyeksportowanej gry, remiks oraz podpis autora. Ten ADR ustala, gdzie w pliku wyeksportowanej gry zapisujemy podpis autora i pochodzenie remiksu oraz jak otwieramy pliki wyeksportowane przed zmianą. Format pliku projektu gry (ZIP + JSON z polem wersji formatu) pochodzi z `make-or-buy.md` i jest do potwierdzenia prototypem (ADR-003).

Wymagania, które najmocniej wpływają na wybór:
- FR-26: Twórca gier może przy eksporcie wpisać nieobowiązkowy podpis autora, zapisywany tylko w pliku wyeksportowanej gry.
- FR-27: przy eksporcie remiksu system dopisuje „na podstawie gry: …” z podpisem autora oryginału.
- BR-07: remiks jest niezależną kopią i nie zmienia pliku źródłowego.
- BR-08: podpis autora przy eksporcie jest nieobowiązkowy.
- BR-06: dane osobowe użytkowników nie są zbierane ani przetwarzane; podpis autora wpisuje Twórca gier sam i może go pominąć.
- NFR-10: system wysyła poza urządzenie 0 bajtów danych Twórcy gier; podpis autora pozostaje wyłącznie w pliku wyeksportowanej gry.
- NFR-08: wyeksportowana gra otwiera się i uruchamia na innym telefonie z Androidem w 10 z 10 prób po przesłaniu pliku przez komunikator.

Dodatkowo klient zażądał, aby pliki wyeksportowanej gry utworzone przed zmianą CR-01 nadal się otwierały; mogą działać bez podglądu programu z klocków i bez podpisu autora.

## Rozważane opcje

1. **Nieobowiązkowe pola w pliku wyeksportowanej gry.** Podpis autora i „na podstawie gry: …” są nieobowiązkowymi polami w tym samym pliku wyeksportowanej gry; wersja formatu zostaje podniesiona.
2. **Osobny plik z podpisem obok gry.** Podpis autora i „na podstawie gry: …” są zapisywane w osobnym pliku, który Twórca gier przesyła razem z plikiem wyeksportowanej gry; format pliku wyeksportowanej gry pozostaje bez zmian.

| Wymaganie | 1. Nieobowiązkowe pola w pliku wyeksportowanej gry | 2. Osobny plik z podpisem obok gry |
|---|---|---|
| Wyeksportowana gra jako jeden plik po przesłaniu przez komunikator (NFR-08) | spełnia: nadal jeden plik | nie spełnia: dwa pliki, a Odbiorca gry może otrzymać tylko jeden z nich |
| Podpis autora pozostaje przy grze (FR-26) | spełnia: podpis jest w tym samym pliku | ryzyko: plik z podpisem może zostać zgubiony lub pomylony z innym |
| „Na podstawie gry: …” przy eksporcie remiksu (FR-27) | spełnia: odczytany z pliku oryginału i zapisany w pliku remiksu | wymaga odnalezienia pliku z podpisem oryginału |
| Podpis nieobowiązkowy (BR-08) | spełnia: puste pole | spełnia: brak osobnego pliku |
| Podpis tylko lokalnie w pliku (BR-06, NFR-10) | spełnia | spełnia |
| Otwieranie plików sprzed zmiany CR-01 | spełnia: plik starszej wersji formatu nie ma tych pól | spełnia: format pliku gry bez zmian |
| Zmiana formatu pliku | tak: nowa wersja formatu | nie: tylko nowy, osobny plik |

## Decyzja

Wybieramy opcję 1: nieobowiązkowe pola podpisu autora i „na podstawie gry: …” w pliku wyeksportowanej gry, z nową wersją formatu.

| Element | Decyzja |
|---|---|
| podpis autora | nieobowiązkowe pole w pliku wyeksportowanej gry (FR-26, BR-08) |
| „na podstawie gry: …” | nieobowiązkowe pole w pliku wyeksportowanej gry; wypełniane przy eksporcie remiksu podpisem autora oryginału (FR-27) |
| wersja formatu | podniesiona do nowej wersji |
| plik bez tych pól (starsza wersja formatu) | otwiera się i uruchamia bez podglądu programu z klocków i bez podpisu autora |

Dlaczego nie osobny plik z podpisem obok gry: wyeksportowana gra przestałaby być jednym plikiem, co zagraża NFR-08, a podpis autora mógłby zostać oddzielony od gry podczas przesyłania przez komunikator.

## Konsekwencje

Co zyskujemy:
- Wyeksportowana gra pozostaje jednym plikiem, więc przesłanie przez komunikator działa tak jak przed zmianą (NFR-08); nie zwiększamy ryzyka R-09.
- Podpis autora i „na podstawie gry: …” są zawsze przy grze, więc nauczyciel rozpozna autora pracy, a remiks wskazuje oryginał (FR-26, FR-27).
- Pola są nieobowiązkowe i zostają wyłącznie w pliku, bez wysyłania poza urządzenie (BR-06, BR-08, NFR-10).
- Pliki wyeksportowanej gry sprzed zmiany CR-01 nadal się otwierają.

Co tracimy / jakie są ryzyka:
- Zmiana formatu pliku dotyczy modułów `storage/`, interpretera i runnera; może zepsuć pracę innych członków zespołu (R-03).
- Każdy moduł, który czyta plik wyeksportowanej gry, musi obsłużyć brak tych pól i starszą wersję formatu.
- Plik wyeksportowanej gry starszej wersji formatu otwiera się bez podglądu programu z klocków i bez podpisu autora.
- Podgląd programu z klocków zależy od `wersja_formatu`, a nie od braku danych: plik wersji 1 zawiera program z klocków, ale jego autor eksportował grę, zanim podgląd istniał, i nie wiedział, że inni zobaczą jego klocki (`docs/08-baza-danych/schemat.md`, sekcja „Wersje formatu”).

Co musimy zrobić:
- Opisać szczegóły pól (nazwy, typy, numer nowej wersji formatu) i reguły odczytu plików starszej wersji formatu w `contract/` na zajęciach 12; w analizie wpływu CR-01 wiersz `contract/` jest pracą przyszłą. (Arsenii)
- Omówić zmianę kontraktu na czacie zespołu przed jej wprowadzeniem (reakcja na R-03). (Arsenii)
- Dodać do planu testów test otwarcia pliku wyeksportowanej gry sprzed zmiany CR-01 oraz test eksportu remiksu z „na podstawie gry: …” (NFR-08, R-09). (Daryna M.)