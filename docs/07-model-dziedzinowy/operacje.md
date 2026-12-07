# Model dziedzinowy — operacje systemu

**Wersja:** 0.1

Lista operacji systemu wywoływanych przez aktorów we wszystkich przypadkach użycia, razem z operacjami ze zmiany CR-01, stanowi wejście do kontraktu API.

## Operacje systemu

| ID | Operacja | Kto wywołuje | Dane wejściowe | Wynik | Błędy | PU |
|---|---|---|---|---|---|---|
| OP-01 | utworzProjektGry | Twórca gier | — | otwarty nowy projekt gry z pustą sceną, bez konta użytkownika (FR-22, BR-03) | — | UC-01 |
| OP-02 | otworzPrzykladowyProjektGry | Twórca gier | wybrany przykładowy projekt gry: gra z widokiem z góry lub prosta platformówka | otwarty przykładowy projekt gry (FR-20) | — | UC-01 |
| OP-03 | wczytajProjektGry | Twórca gier | projekt gry zapisany na urządzeniu | otwarty wczytany projekt gry (FR-16, BR-03) | PROJEKT_NIE_WCZYTUJE_SIE (FR-23) | UC-02 |
| OP-04 | umiescObiektGry | Twórca gier | obiekt gry, położenie x i y w scenie | obiekt gry umieszczony w scenie (FR-08) | — | UC-03 |
| OP-05 | wybierzGrafike | Twórca gier | obiekt gry lub scena, grafika obiektu lub tło z biblioteki grafik | obiekt gry z wybraną grafiką obiektu albo scena z wybranym tłem (FR-09) | — | UC-03 |
| OP-06 | dodajKlocek | Twórca gier | program z klocków obiektu gry, klocek ze stałego zestawu klocków, miejsce w programie z klocków | program z klocków z dodanym klockiem, np. klockiem zmiany zmiennej, warunku, pętli, zmiany położenia lub sprawdzenia kolizji (FR-01, FR-03–FR-07) | KLOCEK_SPOZA_ZESTAWU (BR-02, wyjątek W1 w UC-04) | UC-04 |
| OP-07 | ustawParametrKlocka | Twórca gier | klocek w programie z klocków, wartość parametru, np. wartość, o jaką zmienia się zmienna | klocek z ustawionym parametrem (FR-03–FR-06) | — | UC-04 |
| OP-08 | przypiszProgramDoZdarzenia | Twórca gier | program z klocków, zdarzenie: początek gry, każda klatka, dotknięcie ekranu, kolizja lub upływ czasu | program z klocków przypisany do wskazanego zdarzenia (FR-02, BR-05) | — | UC-04 |
| OP-09 | uruchomGre | Twórca gier | projekt gry otwarty w edytorze | uruchomiona gra z obiektami gry w scenie i aktualną wartością zmiennej wybranej przez Twórcę gier (FR-10, FR-14) | BLAD_W_PROGRAMIE (FR-13, NFR-06, wyjątek W1 w UC-05) | UC-05 |
| OP-10 | dotknijEkranu | Twórca gier (UC-05), Odbiorca gry (UC-08) | — (zdarzenie „dotknięcie ekranu” w uruchomionej grze) | obiekt gry wykonuje program z klocków przypisany do zdarzenia „dotknięcie ekranu”, a reakcja jest widoczna w scenie nie później niż 100 ms po dotknięciu (BR-05, FR-19, NFR-01) | PETLA_BEZ_KONCA (FR-12, wyjątek W2 w UC-05) | UC-05, UC-08 |
| OP-11 | zatrzymajGre | Twórca gier | uruchomiona gra | gra zatrzymana nie później niż 1 sekundę po naciśnięciu przycisku „Stop”, 0 utraconych klocków (FR-11, NFR-03) | — | UC-05 |
| OP-12 | zapiszProjektGry | Twórca gier | projekt gry, nazwa projektu gry | projekt gry zapisany lokalnie na urządzeniu, bez konta użytkownika (FR-15, BR-03) | — (reakcja na użytą już nazwę czeka na odpowiedź klienta, Q-11) | UC-06 |
| OP-13 | eksportujGre | Twórca gier | projekt gry, [podpis autora] | plik wyeksportowanej gry z osobnym rozszerzeniem i znacznikiem „tylko do odczytu”, z podpisem autora zapisanym tylko w pliku, jeśli go wpisano; w eksporcie remiksu także dopisek „na podstawie gry: …” z podpisem autora oryginału (FR-17, FR-26, FR-27, BR-04, BR-08, NFR-10) | — (reakcja na błąd w programie z klocków czeka na odpowiedź klienta, Q-12, wyjątek 2a w UC-07) | UC-07 |
| OP-14 | otworzWyeksportowanaGre | Odbiorca gry | plik wyeksportowanej gry | gra uruchomiona w trybie odtwarzania, bez możliwości zmiany programu z klocków, ze sceną z obiektami gry i aktualną wartością zmiennej; plik wyeksportowany przed zmianą CR-01 otwiera się bez podglądu programu z klocków i bez podpisu autora (FR-18, FR-14, BR-01, BR-04) | PLIK_NIE_OTWIERA_SIE (P-02 W-1, NFR-08, wyjątek W1 w UC-08) | UC-08 |
| OP-15 | wstrzymajGre | Odbiorca gry | gra uruchomiona w trybie odtwarzania | gra wstrzymana w miejscu, w którym ją wstrzymano (FR-24) | — | UC-08 |
| OP-16 | pokazProgramZKlockow | Odbiorca gry | wstrzymana gra, obiekt gry | program z klocków obiektu gry wyświetlony tylko do odczytu (FR-24, BR-01) | ZMIANA_NIEDOZWOLONA (BR-01, wyjątek W2 w UC-08); PODGLAD_NIEDOSTEPNY (CR-01: plik wyeksportowany przed zmianą) | UC-08 |
| OP-17 | wznowGre | Odbiorca gry | wstrzymana gra | gra wznowiona od miejsca, w którym ją wstrzymano (FR-24) | — | UC-08 |
| OP-18 | utworzRemiks | Odbiorca gry | plik wyeksportowanej gry | nowy projekt gry (remiks) otwarty w edytorze, z odwołaniem do podpisu autora oryginału; plik wyeksportowanej gry pozostaje bez zmian (FR-25, BR-07) | PLIK_NIE_OTWIERA_SIE (P-02 W-1, NFR-08) | UC-09 |

## Sprawdzenie

Każda operacja z tabeli ma co najmniej jeden przypadek użycia, a każdy przypadek użycia od UC-01 do UC-09 ma co najmniej jedną operację systemu.
