# Wymagania — Modde

**Wersja:** 0.5
**Data:** 2026-12-07
**Autorzy:** Arsenii Liapin, Bekzhigit Kuatbek, Daryna Melnyk, Daryna Kotiash, Temirlan Kalibekov

## Zasady wypełniania

- Każdy wypełnia tylko sekcje, przy których jest podpisany. Numery ID nadajemy po kolei i raz, potem ich nie zmieniamy.
- Źródłem każdego wymagania jest co najmniej jedna potrzeba N-xx z sekcji „Potrzeby”. Terminy muszą być zgodne ze słownikiem (`docs/02-slownik.md`).
- Unikamy słów-pułapek: „szybko”, „intuicyjnie”, „itp.”, „wszystkie”, „w miarę możliwości”, „obsługa”, „zarządzanie”. Jedno wymaganie opisuje jedną rzecz.

## Potrzeby: Daryna M.

| ID | Potrzeba (językiem klienta) | Typ | Kto zgłosił | Źródło |
|---|---|---|---|---|
| N-01 | Brakuje nam czegoś, dzięki czemu uczniowie od razu zobaczą, jak kroki algorytmu działają w prawdziwej grze. | potrzeba | Nauczyciel | wywiad-1, pytanie 5 |
| N-02 | Wizualne środowisko programowania na wzór Scratcha → uczeń od razu tworzy proste skrypty. | rozwiązanie | Nauczyciel | wywiad-1, pytanie 1 |
| N-03 | Po pierwszej godzinie uczeń ma stworzyć prosty interaktywny projekt: podstawowy ruch, animację lub reakcję na zdarzenie. | potrzeba | Nauczyciel | wywiad-1, pytanie 2 |
| N-04 | Widoczny i łatwo dostępny przycisk „Stop” / reset musi przerwać nieskończoną pętlę bez utraty dotychczasowej pracy ucznia. | żądanie | Twórca gier | wywiad-1, pytanie 4 |
| N-05 | Uczniowie mylą warunek z pętlą i nie rozumieją, że zmienna, np. liczba punktów, zmienia się w trakcie gry; pomaga, gdy od razu widzą efekt na ekranie. | potrzeba | Nauczyciel | wywiad-1, pytanie 7 |
| N-06 | Na szkolnych komputerach instalowanie nowych programów bywa zablokowane. | potrzeba | Nauczyciel | wywiad-1, pytanie 6 |
| N-07 | W domu uczeń ma tylko telefon, a ćwiczenia są przygotowane pod komputer, więc na małym ekranie trudno je wykonać. | potrzeba | Twórca gier | wywiad-1, pytanie 8 |
| N-08 | W domu nikt nie podpowie uczniowi, co poszło nie tak, więc szybko się zniechęca i odkłada zadanie. | potrzeba | Twórca gier | wywiad-1, pytanie 8 |
| N-09 | Uczniowie łatwo tracą cierpliwość, dlatego potrzebne jest stopniowanie trudności zadań (poza zakresem). | potrzeba | Nauczyciel | wywiad-1, pytanie 11 |
| N-10 | Praca zostaje na szkolnym komputerze, a uczeń chce ją dokończyć w domu na telefonie. | potrzeba | Twórca gier | wywiad-1, pytanie 15 |
| N-11 | Pliki wysyłane przez komunikator nie zawsze udaje się otworzyć na innym urządzeniu. | potrzeba | Twórca gier | wywiad-1, pytanie 13 |
| N-12 | Odbiorca od razu chce widzieć, co jest jego postacią, co dzieje się po dotknięciu ekranu i jaki ma wynik. | potrzeba | Odbiorca gry | wywiad-1, pytanie 16 |

## Wymagania funkcjonalne (FR): Daryna M.

| ID    | Treść                                                                                                                                                   | Źródło         | Priorytet | Uwagi        |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | --------- | ------------ |
| FR-01 | System umożliwia Twórcy gier dodanie klocka do programu z klocków metodą „przeciągnij i upuść” na ekranie dotykowym telefonu.                           | N-02, N-07     | Must      | BR-02        |
| FR-02 | System umożliwia Twórcy gier przypisanie programu z klocków do jednego ze zdarzeń: początek gry, każda klatka, dotknięcie ekranu, kolizja, upływ czasu. | N-03           | Must      | BR-05        |
| FR-03 | System umożliwia Twórcy gier zmianę wartości zmiennej za pomocą klocka, np. zwiększenie wyniku o 1.                                                     | N-05           | Must      | BR-02        |
| FR-04 | System umożliwia Twórcy gier użycie warunku, który wykonuje wskazane klocki tylko wtedy, gdy sprawdzane pytanie ma odpowiedź twierdzącą.                | N-05           | Must      | BR-02        |
| FR-05 | System umożliwia Twórcy gier użycie pętli, która powtarza wskazane klocki określoną liczbę razy lub dopóki warunek jest spełniony.                      | N-05           | Must      | BR-02        |
| FR-06 | System umożliwia Twórcy gier zmianę położenia x i y obiektu gry za pomocą klocka.                                                                       | N-03           | Must      | BR-02        |
| FR-07 | System umożliwia Twórcy gier sprawdzenie za pomocą klocka, czy obiekt gry ma kolizję z obiektem gry wskazanego typu.                                    | karta projektu | Should    | BR-02; brak potrzeby N-xx |
| FR-08 | System umożliwia Twórcy gier umieszczenie obiektu gry w scenie.                                                                                         | N-03           | Must      |              |
| FR-09 | System umożliwia Twórcy gier wybór grafiki obiektu lub tła z biblioteki grafik.                                                                         | karta projektu | Should    | brak potrzeby N-xx |
| FR-10 | System umożliwia Twórcy gier uruchomienie gry bezpośrednio w edytorze.                                                                                  | N-01, N-05     | Must      | BR-05        |
| FR-11 | System zatrzymuje uruchomioną grę po naciśnięciu przycisku „Stop”, zachowując program z klocków bez zmian.                                              | N-04           | Must      |              |
| FR-12 | System przerywa wykonywanie programu z klocków, w którym pętla nie kończy się w ciągu jednej klatki, bez utraty projektu gry.                           | N-04           | Could     |              |
| FR-13 | System wyświetla Twórcy gier komunikat o błędzie w programie z klocków ze wskazaniem klocka, którego błąd dotyczy.                                      | N-08           | Should    |              |
| FR-14 | System wyświetla w trakcie gry aktualną wartość zmiennej wybranej przez Twórcę gier, np. wyniku.                                                        | N-05, N-12     | Should    |              |
| FR-15 | System umożliwia Twórcy gier zapis projektu gry na urządzeniu.                                                                                          | karta projektu, N-10 | Must      | BR-03 |
| FR-16 | System umożliwia Twórcy gier wczytanie zapisanego projektu gry z urządzenia.                                                                            | karta projektu, N-10 | Should    | BR-03 |
| FR-17 | System umożliwia Twórcy gier eksport projektu gry do pliku jako wyeksportowanej gry.                                                                    | N-11           | Must      | BR-04        |
| FR-18 | System umożliwia Odbiorcy gry uruchomienie wyeksportowanej gry na innym telefonie niż ten, na którym ją utworzono.                                      | N-11           | Must      | BR-01, BR-04 |
| FR-19 | System umożliwia Odbiorcy gry sterowanie obiektem gry przez dotknięcie ekranu.                                                                          | N-12           | Should    |              |
| FR-20 | System umożliwia Twórcy gier otwarcie jednego z dwóch przykładowych projektów gry: gry z widokiem z góry lub prostej platformówki.                      | karta projektu | Could     | brak potrzeby N-xx |
| FR-21 | System umożliwia Twórcy gier korzystanie z edytora i uruchamianie gier także na komputerze, w tej samej aplikacji.                                      | karta projektu, N-10 | Should    | do rozdzielenia? |
| FR-22 | System umożliwia Twórcy gier utworzenie nowego projektu gry z pustą sceną. | N-03 | Must | BR-03; walkthrough P-01.1 |
| FR-23 | System wyświetla Twórcy gier komunikat, gdy zapisany projekt gry nie daje się wczytać. | N-10, N-11 | Should | FR-16; walkthrough P-03.6 |
| FR-24 | System umożliwia Odbiorcy gry podgląd programu z klocków wyeksportowanej gry po jej wstrzymaniu, bez możliwości zmiany programu z klocków. | N-01, N-05, CR-01 | Should | BR-01; wstrzymanie i powrót do gry w US-11 |
| FR-25 | System umożliwia Odbiorcy gry, który ma edytor Modde, utworzenie remiksu: nowego projektu gry, który jest kopią wyeksportowanej gry i który można zmieniać. | N-01, N-05, CR-01 | Should | BR-07 |
| FR-26 | System umożliwia Twórcy gier wpisanie przy eksporcie nieobowiązkowego podpisu autora, zapisywanego tylko w pliku wyeksportowanej gry. | N-01, N-05, CR-01 | Should | BR-08, BR-06, NFR-10 |
| FR-27 | System dopisuje przy eksporcie remiksu „na podstawie gry: …” z podpisem autora oryginału. | N-01, N-05, CR-01 | Should | FR-25, FR-26 |

## Wymagania niefunkcjonalne (NFR): Daryna K.

| ID | Kategoria (ISO/IEC 25010) | Treść (mierzalna) | Źródło | Priorytet | Uwagi (sposób sprawdzenia) |
|---|---|---|---|---|---|
| NFR-01 | wydajność | Reakcja obiektu gry na dotknięcie ekranu przez Odbiorcę gry jest widoczna na ekranie nie później niż 100 ms po dotknięciu, w scenie z 50 obiektami gry, na telefonie z Androidem z 3 GB pamięci RAM. | N-12 | Should | Pomiar na telefonie z Androidem: 20 dotknięć, w co najmniej 19 z nich czas ≤ 100 ms. Wartość 100 ms oraz parametry telefonu: wartość założona przez zespół, do potwierdzenia. |
| NFR-02 | wydajność | W trakcie uruchomionej gry system rysuje średnio co najmniej 30 klatek na sekundę, w scenie z 50 obiektami gry, przez 5 minut ciągłej gry, na telefonie z Androidem z 3 GB pamięci RAM. | N-01, karta projektu | Should | Pomiar liczby klatek na sekundę na telefonie z Androidem w 3 uruchomieniach po 5 minut. Wartości 30 klatek, 50 obiektów, 5 minut i 3 GB: wartość założona przez zespół, do potwierdzenia. |
| NFR-03 | niezawodność | Od naciśnięcia przycisku „Stop” do zatrzymania uruchomionej gry mija nie więcej niż 1 sekunda, także gdy program z klocków zawiera pętlę, która nie kończy się, a po zatrzymaniu liczba klocków w programie z klocków jest równa liczbie sprzed uruchomienia (0 utraconych klocków). | N-04 | Must | Test na 10 programach z klocków z pętlą bez końca, na telefonie z Androidem: 10 z 10 zatrzymań w czasie ≤ 1 s i 0 utraconych klocków. Wartość 1 s: wartość założona przez zespół, do potwierdzenia. Do rozdzielenia? |
| NFR-04 | użyteczność | Twórca gier, który wcześniej nie używał aplikacji, w ciągu 60 minut od pierwszego uruchomienia samodzielnie tworzy prosty interaktywny projekt (obiekt gry, który porusza się po zdarzeniu „dotknięcie ekranu”); wymaganie spełnia co najmniej 4 z 5 uczniów. | N-03 | Must | Test na 5 uczniach podczas lekcji pilotażowej, czas mierzony stoperem. Próg 60 minut wynika z wywiadu (pytanie 2); próg 4 z 5 uczniów: wartość założona przez zespół, do potwierdzenia. |
| NFR-05 | użyteczność | Każdy klocek i przycisk „Stop” w edytorze ma obszar dotyku co najmniej 9 × 9 mm na ekranie telefonu o przekątnej 5,5 cala, a Twórca gier trafia w wybrany element w co najmniej 9 na 10 prób. | N-07, N-04 | Should | Pomiar rozmiaru elementów na telefonie z Androidem oraz test na 5 uczniach (po 10 prób każdy). Wartości 9 mm i 9 na 10: wartość założona przez zespół, do potwierdzenia. Do rozdzielenia? |
| NFR-06 | użyteczność | Komunikat o błędzie w programie z klocków pojawia się w ciągu 2 sekund od uruchomienia gry i pozwala co najmniej 4 z 5 uczniów wskazać błędny klocek w ciągu 2 minut, bez pomocy innej osoby. | N-08 | Should | Test na 5 uczniach z 3 programami z klocków zawierającymi błąd, czas mierzony stoperem. Wartości 2 s, 2 minuty i 4 z 5: wartość założona przez zespół, do potwierdzenia. Do rozdzielenia? |
| NFR-07 | kompatybilność | Edytor wyświetla się w całości, bez obciętych klocków i przycisków, na ekranach telefonów o przekątnej od 5,0 do 6,7 cala, w orientacji pionowej i poziomej. | N-07 | Should | Sprawdzenie na 3 telefonach z Androidem o przekątnych 5,0; 5,5 i 6,7 cala: 0 obciętych elementów. Zakres przekątnych: wartość założona przez zespół, do potwierdzenia. |
| NFR-08 | kompatybilność | Wyeksportowana gra otwiera się i uruchamia na innym telefonie z Androidem niż ten, na którym ją utworzono, w 10 z 10 prób, po przesłaniu pliku przez komunikator. | N-11, karta projektu | Must | Test na 2 różnych telefonach z Androidem, 10 prób. Liczba prób i sposób przesłania pliku: wartość założona przez zespół, do potwierdzenia. |
| NFR-09 | przenośność | Aplikację można uruchomić na komputerze z kontem bez uprawnień administratora, na którym instalowanie programów jest zablokowane, wykonując nie więcej niż 3 czynności Twórcy gier od pobrania aplikacji do widoku edytora. | N-06, karta projektu | Should | Test w pracowni szkolnej na komputerze z zablokowaną instalacją, 3 próby, liczenie czynności. Wartość 3 czynności: wartość założona przez zespół, do potwierdzenia. |
| NFR-10 | bezpieczeństwo | W ciągu 30 minut użytkowania aplikacji (układanie programu z klocków, zapis projektu gry, uruchomienie gry, eksport) system wysyła poza urządzenie 0 bajtów danych Twórcy gier. | karta projektu | Must | Test na telefonie z Androidem z rejestrowaniem ruchu sieciowego przez 30 minut: 0 połączeń wychodzących z danymi Twórcy gier. Czas 30 minut: wartość założona przez zespół, do potwierdzenia. Brak potrzeby N-xx. |

## Reguły biznesowe (BR): Temirlan

| ID    | Reguła                                                                                                                       | Źródło                                              | Uwagi (których FR dotyczy)               |
| ----- | ---------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- | ---------------------------------------- |
| BR-01 | Odbiorca gry nie może zmieniać wyeksportowanej gry; może ją uruchomić, po wstrzymaniu podejrzeć program z klocków i utworzyć remiks, a plik oryginału pozostaje bez zmian.                                                 | słownik: Odbiorca gry                               | FR-18, FR-24, FR-25, CR-01                                    |
| BR-02 | Twórca gier układa program wyłącznie ze stałego zestawu klocków i nie może dodawać własnych.                                 | karta projektu, „Zakres IN” i „Główne założenia” | FR-01, FR-03, FR-04, FR-05, FR-06, FR-07; brak potrzeby N-xx |
| BR-03 | Projekt gry jest zapisywany wyłącznie lokalnie na urządzeniu Twórcy gier, bez kont użytkowników. Twórca gier może sam przenieść plik projektu gry na inne urządzenie poza aplikacją. | karta projektu, „Główne założenia”; N-10 | FR-15, FR-16, FR-22, FR-23; walkthrough P-03.4; priorytet: Must |
| BR-04 | Odbiorca gry otrzymuje wyeksportowaną grę od Twórcy gier jako plik, bez publikacji w sklepach z aplikacjami.                 | słownik: Odbiorca gry; karta projektu, „Zakres OUT”; N-11 | FR-17, FR-18 |
| BR-05 | Obiekt gry wykonuje przypisany mu program z klocków dopiero wtedy, gdy wystąpi zdarzenie, do którego ten program przypisano. | słownik: Zdarzenie                                  | FR-02, FR-10                             |
| BR-06 | Dane osobowe użytkowników nie są zbierane ani przetwarzane.                                                                  | karta projektu, „Główne założenia” | brak FR; zob. NFR-10; brak potrzeby N-xx |
| BR-07 | Remiks jest niezależną kopią — zmiany w remiksie nie zmieniają pliku wyeksportowanej gry, z której powstał. | CR-01 | FR-25 |
| BR-08 | Podpis autora jest nieobowiązkowy, wpisuje go sam Twórca gier przy eksporcie i pozostaje on tylko w pliku wyeksportowanej gry, bez wysyłania poza urządzenie. | CR-01 | FR-26; zob. BR-06, NFR-10 |

## Ograniczenia: Daryna K.

- System musi działać na telefonie oraz na komputerze (uzasadnienie: poza szkołą uczniowie mają głównie smartfon, a w pracowni szkolnej komputery stacjonarne lub laptopy; wywiad-1, pytanie 9, N-07, karta projektu; forma aplikacji instalowanej na Androidzie: ADR-002)
- Na szkolnych komputerach nie można zakładać możliwości instalowania nowych programów (uzasadnienie: instalowanie nowych programów na szkolnych komputerach bywa zablokowane; wywiad-1, pytanie 6, N-06)
- Grafiki obiektów gry i teł muszą pochodzić z zasobów przygotowanych przez zespół lub z otwartych źródeł, na licencjach dopuszczających takie użycie (uzasadnienie: projekt korzysta z gotowego zestawu grafik, a warunki licencji narzucają ich autorzy; karta projektu, sekcja „Główne założenia”)
- Dokumentacja powstaje w pierwszym semestrze, a kod aplikacji w drugim, a zakres projektu zatwierdza prowadzący przedmiot (uzasadnienie: terminy i zasady oceny wynikają z przedmiotu; karta projektu, sekcje „Interesariusze” i „Wstępne ryzyka”)
- Projekt realizuje zespół pięciu osób (uzasadnienie: skład zespołu jest wskazany w karcie projektu, a zakres musi być wykonalny dla tego składu)
- Wybór technologii jest wstępny i wymaga potwierdzenia po wykonaniu prototypu (uzasadnienie: do potwierdzenia w ADR-003; karta projektu, sekcja „Wstępnie rozważane technologie”)

## Historyjki użytkownika: Daryna K.

#### US-01: Układanie programu z klocków i przypisanie go do zdarzenia
Wymagania: FR-01, FR-02, BR-02, BR-05 · Priorytet: Must

**Jako** Twórca gier **chcę** ułożyć program z klocków i przypisać go do zdarzenia, **aby** stworzyć prosty interaktywny projekt, w którym obiekt gry reaguje na zdarzenie.

Kryteria akceptacji:
- **Scenariusz 1: Przypisanie programu z klocków do zdarzenia**
  - **Given** Twórca gier dodał do programu z klocków obiektu gry klocek metodą „przeciągnij i upuść”.
  - **When** Twórca gier przypisuje ten program z klocków do zdarzenia „dotknięcie ekranu”.
  - **Then** program z klocków jest przypisany do zdarzenia „dotknięcie ekranu”.
- **Scenariusz 2: Program z klocków nie wykonuje się bez zdarzenia**
  - **Given** obiekt gry ma program z klocków przypisany do zdarzenia „dotknięcie ekranu”.
  - **When** Twórca gier uruchamia grę bez dotykania ekranu.
  - **Then** obiekt gry nie wykonuje przypisanego programu z klocków (BR-05).
- **Scenariusz 3: Własny klocek nie może zostać dodany do programu**
  - **Given** Twórca gier ma otwarty program z klocków obiektu gry.
  - **When** Twórca gier próbuje dodać do programu własny klocek spoza stałego zestawu.
  - **Then** program z klocków nie zawiera własnego klocka (BR-02).

#### US-02: Zmiana zmiennej i reakcja za pomocą warunku
Wymagania: FR-03, FR-04, BR-02 · Priorytet: Must

**Jako** Twórca gier **chcę** zmienić wartość zmiennej i uzależnić reakcję obiektu gry od warunku, **aby** zrozumieć, że zmienna zmienia się w trakcie gry, a warunek sprawdza, a nie powtarza.

Kryteria akceptacji:
- **Scenariusz 1: Zmiana wartości zmiennej za pomocą klocka**
  - **Given** obiekt gry ma program z klocków, który po zdarzeniu „dotknięcie ekranu” zwiększa zmienną „wynik” o 1, a zmienna „wynik” wynosi 0.
  - **When** Twórca gier dotyka ekranu w uruchomionej grze.
  - **Then** zmienna „wynik” wynosi 1.
- **Scenariusz 2: Warunek nie jest spełniony**
  - **Given** obiekt gry ma program z klocków z warunkiem „czy wynik jest większy niż 10?”, który wykonuje wskazany klocek tylko przy odpowiedzi twierdzącej, a zmienna „wynik” wynosi 5.
  - **When** Twórca gier uruchamia ten program z klocków.
  - **Then** wskazany w warunku klocek nie zostaje wykonany.
- **Scenariusz 3: Własny klocek zmieniający zmienną nie może zostać dodany**
  - **Given** Twórca gier ma otwarty program z klocków obiektu gry.
  - **When** Twórca gier próbuje dodać do programu własny klocek zmieniający zmienną, spoza stałego zestawu.
  - **Then** program z klocków nie zawiera własnego klocka (BR-02).

#### US-03: Powtarzanie klocków za pomocą pętli
Wymagania: FR-05, BR-02 · Priorytet: Must

**Jako** Twórca gier **chcę** użyć pętli, która powtarza wskazane klocki, **aby** zrozumieć różnicę między pętlą, która powtarza, a warunkiem, który tylko sprawdza.

Kryteria akceptacji:
- **Scenariusz 1: Powtarzanie klocków określoną liczbę razy**
  - **Given** obiekt gry ma program z klocków z pętlą, która 3 razy powtarza klocek zwiększający zmienną „wynik” o 1, a zmienna „wynik” wynosi 0.
  - **When** Twórca gier uruchamia ten program z klocków.
  - **Then** zmienna „wynik” wynosi 3.
- **Scenariusz 2: Warunek pętli kończy powtarzanie**
  - **Given** obiekt gry ma program z klocków z pętlą, która powtarza klocek zwiększający zmienną „wynik” o 1, dopóki „wynik” jest mniejszy niż 5, a zmienna „wynik” wynosi 0.
  - **When** Twórca gier uruchamia ten program z klocków.
  - **Then** zmienna „wynik” wynosi 5.
- **Scenariusz 3: Własny rodzaj pętli nie może zostać dodany**
  - **Given** Twórca gier ma otwarty program z klocków obiektu gry.
  - **When** Twórca gier próbuje dodać do programu własny rodzaj pętli, spoza stałego zestawu klocków.
  - **Then** program z klocków nie zawiera własnego rodzaju pętli (BR-02).

#### US-04: Umieszczenie obiektu gry w scenie i zmiana jego położenia
Wymagania: FR-06, FR-08, BR-02 · Priorytet: Must

**Jako** Twórca gier **chcę** umieścić obiekt gry w scenie i zmienić jego położenie, **aby** stworzyć prosty interaktywny projekt z podstawowym ruchem.

Kryteria akceptacji:
- **Scenariusz 1: Umieszczenie obiektu gry w scenie**
  - **Given** Twórca gier ma otwarty projekt gry z pustą sceną.
  - **When** Twórca gier umieszcza obiekt gry w scenie.
  - **Then** obiekt gry znajduje się w scenie.
- **Scenariusz 2: Zmiana położenia obiektu gry za pomocą klocka**
  - **Given** obiekt gry w scenie ma położenie x = 10 i y = 20 oraz program z klocków, który ustawia jego położenie na x = 30 i y = 40.
  - **When** Twórca gier uruchamia ten program z klocków.
  - **Then** położenie obiektu gry wynosi x = 30 i y = 40.
- **Scenariusz 3: Własny klocek zmieniający położenie nie może zostać dodany**
  - **Given** Twórca gier ma otwarty program z klocków obiektu gry.
  - **When** Twórca gier próbuje dodać do programu własny klocek zmieniający położenie, spoza stałego zestawu.
  - **Then** program z klocków nie zawiera własnego klocka (BR-02).

#### US-05: Uruchomienie gry w edytorze
Wymagania: FR-10, BR-05 · Priorytet: Must

**Jako** Twórca gier **chcę** uruchomić grę bezpośrednio w edytorze, **aby** od razu zobaczyć, jak kroki programu działają w prawdziwej grze.

Kryteria akceptacji:
- **Scenariusz 1: Uruchomienie gry w edytorze**
  - **Given** Twórca gier ma otwarty projekt gry z obiektem gry w scenie.
  - **When** Twórca gier uruchamia grę w edytorze.
  - **Then** w edytorze wyświetla się uruchomiona gra z obiektem gry w scenie.
- **Scenariusz 2: Program z klocków bez przypisanego zdarzenia**
  - **Given** obiekt gry ma program z klocków, który nie jest przypisany do żadnego zdarzenia.
  - **When** Twórca gier uruchamia grę w edytorze.
  - **Then** obiekt gry nie wykonuje programu z klocków (BR-05).
- **Scenariusz 3: Program z klocków po wystąpieniu zdarzenia**
  - **Given** obiekt gry ma program z klocków przypisany do zdarzenia „dotknięcie ekranu”, a gra jest uruchomiona w edytorze.
  - **When** Twórca gier dotyka ekranu.
  - **Then** obiekt gry wykonuje przypisany program z klocków (BR-05).

## Historyjki użytkownika: Daryna M.

#### US-06: Zatrzymanie uruchomionej gry przyciskiem „Stop”
Wymagania: FR-11, NFR-03 · Priorytet: Must

**Jako** Twórca gier **chcę** zatrzymać uruchomioną grę, **aby** nie stracić dotychczasowej pracy, gdy program z klocków się zawiesi.

Kryteria akceptacji:
- **Scenariusz 1: Zatrzymanie działającej gry**
  - **Given** Twórca gier uruchomił grę w edytorze, a program z klocków zawiera 12 klocków,
  - **When** Twórca gier naciska przycisk „Stop”,
  - **Then** uruchomiona gra zostaje zatrzymana.
- **Scenariusz 2: Pętla, która się nie kończy**
  - **Given** Twórca gier uruchomił grę, w której program z klocków zawiera pętlę, która się nie kończy,
  - **When** Twórca gier naciska przycisk „Stop”,
  - **Then** gra zostaje zatrzymana nie później niż 1 sekundę po naciśnięciu przycisku (NFR-03).
- **Scenariusz 3: Program z klocków po zatrzymaniu**
  - **Given** program z klocków zawierał 12 klocków przed uruchomieniem gry, a gra została zatrzymana przyciskiem „Stop”,
  - **When** Twórca gier wraca do programu z klocków,
  - **Then** program z klocków nadal zawiera 12 klocków, czyli 0 utraconych klocków (NFR-03).

#### US-07: Zapis projektu gry na urządzeniu
Wymagania: FR-15, BR-03 · Priorytet: Must

**Jako** Twórca gier **chcę** zapisać projekt gry na swoim urządzeniu, **aby** móc go później wczytać i dalej zmieniać.

Kryteria akceptacji:
- **Scenariusz 1: Zapis projektu gry**
  - **Given** Twórca gier ułożył program z klocków w projekcie gry „Las”,
  - **When** Twórca gier zapisuje projekt gry,
  - **Then** projekt gry „Las” jest zapisany na urządzeniu Twórcy gier.
- **Scenariusz 2: Zapis bez konta użytkownika**
  - **Given** Twórca gier nie ma konta użytkownika i nie jest zalogowany,
  - **When** Twórca gier zapisuje projekt gry „Las”,
  - **Then** projekt gry zostaje zapisany lokalnie na urządzeniu, bez prośby o założenie konta lub zalogowanie (BR-03).

#### US-08: Eksport gry do pliku
Wymagania: FR-17, BR-04 · Priorytet: Must

**Jako** Twórca gier **chcę** wyeksportować projekt gry do pliku, **aby** wysłać grę koledze tak, żeby otworzyła się na jego telefonie.

Kryteria akceptacji:
- **Scenariusz 1: Eksport projektu gry**
  - **Given** Twórca gier ma zapisany projekt gry „Las”,
  - **When** Twórca gier eksportuje projekt gry,
  - **Then** na urządzeniu Twórcy gier powstaje plik wyeksportowanej gry „Las”.
- **Scenariusz 2: Przekazanie gry jako pliku**
  - **Given** Twórca gier ma plik wyeksportowanej gry „Las”,
  - **When** Twórca gier przesyła ten plik Odbiorcy gry przez komunikator,
  - **Then** Odbiorca gry otrzymuje grę jako plik, bez publikacji gry w sklepie z aplikacjami (BR-04).

#### US-09: Uruchomienie otrzymanej gry przez Odbiorcę gry
Wymagania: FR-18, BR-01, BR-04, NFR-08 · Priorytet: Must

**Jako** Odbiorca gry **chcę** uruchomić grę otrzymaną od Twórcy gier na swoim telefonie, **aby** zagrać w nią, mimo że przesłane pliki nie zawsze otwierają się na innym urządzeniu.

Kryteria akceptacji:
- **Scenariusz 1: Uruchomienie otrzymanej gry**
  - **Given** Odbiorca gry otrzymał przez komunikator plik wyeksportowanej gry „Las” utworzonej na innym telefonie,
  - **When** Odbiorca gry otwiera ten plik na swoim telefonie,
  - **Then** gra „Las” uruchamia się.
- **Scenariusz 2: Próba zmiany otrzymanej gry**
  - **Given** Odbiorca gry uruchomił otrzymaną wyeksportowaną grę „Las”,
  - **When** Odbiorca gry próbuje zmienić program z klocków tej gry,
  - **Then** system nie pozwala na zmianę i gra pozostaje taka, jaką przygotował Twórca gier (BR-01).
- **Scenariusz 3: Gra bez sklepu z aplikacjami**
  - **Given** Odbiorca gry otrzymał wyeksportowaną grę „Las” jako plik, a gra nie jest opublikowana w sklepie z aplikacjami,
  - **When** Odbiorca gry otwiera ten plik,
  - **Then** gra uruchamia się bez pobierania jej ze sklepu z aplikacjami (BR-04).
- **Scenariusz 4: Uruchomienie na innym telefonie z Androidem**
  - **Given** plik wyeksportowanej gry „Las” przesłano przez komunikator 10 razy na inny telefon z Androidem,
  - **When** Odbiorca gry otwiera plik po każdym przesłaniu,
  - **Then** gra uruchamia się w 10 z 10 prób (NFR-08).

#### US-10: Utworzenie nowego projektu gry
Wymagania: FR-22, BR-03 · Priorytet: Must

**Jako** Twórca gier **chcę** utworzyć nowy projekt gry, **aby** od razu zacząć budować własną grę od pustej sceny.

Kryteria akceptacji:
- **Scenariusz 1: Utworzenie nowego projektu gry**
  - **Given** Twórca gier nie ma otwartego projektu gry,
  - **When** Twórca gier tworzy nowy projekt gry,
  - **Then** otwiera się nowy projekt gry z pustą sceną.
- **Scenariusz 2: Utworzenie projektu gry bez konta użytkownika**
  - **Given** Twórca gier nie ma konta użytkownika i nie jest zalogowany,
  - **When** Twórca gier tworzy nowy projekt gry,
  - **Then** nowy projekt gry zostaje utworzony bez prośby o założenie konta lub zalogowanie (BR-03).

#### US-11: Podgląd programu z klocków otrzymanej gry
Wymagania: FR-24, BR-01 · Priorytet: Should

**Jako** Odbiorca gry **chcę** po wstrzymaniu otrzymanej gry podejrzeć jej program z klocków, **aby** zobaczyć, jak Twórca gier zbudował zasady gry.

Kryteria akceptacji:
- **Scenariusz 1: Wstrzymanie gry i podgląd programu z klocków**
  - **Given** Odbiorca gry uruchomił otrzymaną wyeksportowaną grę „Las”,
  - **When** Odbiorca gry wstrzymuje grę,
  - **Then** gra „Las” zostaje wstrzymana, a Odbiorca gry widzi jej program z klocków (FR-24).
- **Scenariusz 2: Podgląd bez możliwości zmiany**
  - **Given** Odbiorca gry ogląda program z klocków wstrzymanej gry „Las”,
  - **When** Odbiorca gry próbuje przesunąć lub usunąć klocek,
  - **Then** system nie pozwala na zmianę, a plik wyeksportowanej gry „Las” pozostaje bez zmian (BR-01).
- **Scenariusz 3: Powrót do gry**
  - **Given** gra „Las” jest wstrzymana, a Odbiorca gry ogląda jej program z klocków,
  - **When** Odbiorca gry wraca do gry,
  - **Then** gra „Las” działa dalej od miejsca, w którym została wstrzymana.
- **Scenariusz 4: Gra wyeksportowana przed zmianą CR-01**
  - **Given** Odbiorca gry otrzymał plik wyeksportowanej gry „Las” utworzony w wersji Modde sprzed zmiany CR-01,
  - **When** Odbiorca gry otwiera ten plik,
  - **Then** gra „Las” uruchamia się, ale podgląd programu z klocków jest niedostępny.

#### US-12: Utworzenie remiksu otrzymanej gry
Wymagania: FR-25, BR-07 · Priorytet: Should

**Jako** Odbiorca gry **chcę** utworzyć remiks otrzymanej gry, **aby** zmienić ją po swojemu bez zmiany gry kolegi.

Kryteria akceptacji:
- **Scenariusz 1: Utworzenie remiksu**
  - **Given** Odbiorca gry ma edytor Modde i ogląda program z klocków wstrzymanej gry „Las”,
  - **When** Odbiorca gry tworzy remiks,
  - **Then** w edytorze otwiera się nowy projekt gry z tym samym programem z klocków, który można zmieniać (FR-25).
- **Scenariusz 2: Oryginał bez zmian**
  - **Given** Odbiorca gry utworzył remiks gry „Las” i zmienił w nim 3 klocki,
  - **When** Odbiorca gry ponownie otwiera otrzymany plik wyeksportowanej gry „Las”,
  - **Then** gra „Las” działa tak samo jak przed utworzeniem remiksu, czyli 0 zmienionych klocków w oryginale (BR-07).
- **Scenariusz 3: Gra wyeksportowana przed zmianą CR-01**
  - **Given** Odbiorca gry otrzymał plik wyeksportowanej gry „Las” utworzony w wersji Modde sprzed zmiany CR-01,
  - **When** Odbiorca gry otwiera ten plik,
  - **Then** gra „Las” uruchamia się, ale utworzenie remiksu jest niedostępne.

#### US-13: Podpis autora przy eksporcie gry
Wymagania: FR-26, FR-27, BR-08 · Priorytet: Should

**Jako** Twórca gier **chcę** przy eksporcie podpisać swoją grę, **aby** nauczyciel i koledzy wiedzieli, kto ją zrobił, a przy remiksie także, na podstawie czyjej gry powstał.

Kryteria akceptacji:
- **Scenariusz 1: Eksport z podpisem autora**
  - **Given** Twórca gier eksportuje projekt gry „Las”,
  - **When** Twórca gier wpisuje podpis autora „Ola, 7b” i kończy eksport,
  - **Then** plik wyeksportowanej gry „Las” zawiera podpis autora „Ola, 7b” (FR-26).
- **Scenariusz 2: Eksport bez podpisu autora**
  - **Given** Twórca gier eksportuje projekt gry „Las”,
  - **When** Twórca gier zostawia podpis autora pusty i kończy eksport,
  - **Then** plik wyeksportowanej gry „Las” powstaje bez podpisu autora (BR-08).
- **Scenariusz 3: Podpis autora tylko w pliku**
  - **Given** Twórca gier wpisał podpis autora „Ola, 7b” przy eksporcie gry „Las”,
  - **When** eksport się kończy,
  - **Then** podpis autora jest zapisany tylko w pliku wyeksportowanej gry i nie jest wysyłany poza urządzenie (BR-08, BR-06).
- **Scenariusz 4: Eksport remiksu**
  - **Given** Twórca gier ma remiks gry „Las”, której podpis autora to „Ola, 7b”,
  - **When** Twórca gier wpisuje podpis autora „Kuba” i kończy eksport remiksu,
  - **Then** plik wyeksportowanej gry zawiera podpis autora „Kuba” i dopisek „na podstawie gry: Las, Ola, 7b” (FR-27).

## Pytania otwarte: Temirlan

| Nr | Pytanie | Do kogo |
|---|---|---|
| Q-01 | Jakie dokładnie funkcje i jaki interfejs są dla klienta niezbędne? Klient zaznaczył, że zakres pozostaje do doprecyzowania (Pytanie 1). | klient |
| Q-02 | W jakim stanie powinna zostać gra po użyciu przycisku awaryjnego zatrzymania (Pytanie 4)? | klient |
| Q-03 | Jakie zasady korzystania z własnych telefonów na lekcji obowiązują dziś uczniów, skoro klient wskazuje rozpraszanie się i problem z regulaminem (Pytania 9, 10)? | klient |
| Q-04 | W jaki sposób uczeń ma dokończyć w domu na telefonie pracę zaczętą na szkolnym komputerze (Pytania 8, 15)? | klient |
| Q-05 | Ile czasu uczniowie utrzymują skupienie na jednym zadaniu? Odpowiedź wymaga lekcji pilotażowej (Pytanie 12). | klient |
| Q-06 | Jak dziś stopniuje Pan/Pani trudność zadań dla uczniów o różnym poziomie umiejętności? (N-09) | klient |
| Q-07 | Jak uczniowie uruchamiają dziś programy w pracowni, skoro na szkolnych komputerach instalowanie nowych programów bywa zablokowane? (N-06) | klient |
| Q-08 | Kto albo co podpowiada dziś uczniowi w domu, co poszło nie tak w jego pracy? (N-08) | klient |
| Q-09 | Co powinien zobaczyć kolega, który po raz pierwszy uruchamia czyjąś grę, żeby od razu wiedzieć, co ma robić? (N-12) | klient |
| Q-10 | Co dokładnie rozumie Pan/Pani przez animację w pierwszym projekcie ucznia? (N-03) | klient |
| Q-11 | Co powinno się stać, gdy uczeń zapisuje swoją pracę pod nazwą, której już użył? (US-07) | klient |
| Q-12 | Co powinno się stać, gdy uczeń próbuje przekazać dalej grę, w której program zawiera błąd? (US-08) | klient |
| Q-13 | Co musi mieć na telefonie kolega, aby otworzyć grę wysłaną przez ucznia? (US-09) Zamknięte (CR-01, 2026-12-06): do grania edytor Modde nie jest potrzebny, do remiksu jest potrzebny. | klient |
| Q-14 | Gdzie uczeń zapisuje swoją pracę w pracowni szkolnej i co się z nią dzieje po lekcji, zanim zacznie ją dokańczać w domu? (P-00.5) | klient |
| Q-15 | Skąd uczniowie dostają ćwiczenia do wykonania w domu i w jakiej formie (np. plik, wydruk, wiadomość)? (P-00.6) | klient |
| Q-16 | Jak Pan/Pani sprawdza i ocenia prace po ich zebraniu (np. według jakich kryteriów) i ile czasu zajmuje to przy całej klasie? (P-00.10) | klient |
| Q-17 | Co robi Pan/Pani, gdy zebrana praca nie otwiera się na komputerze? (P-00.9) | klient |
| Q-18 | Kiedy i na jakich zasadach uczeń ma dostęp do komputera w pracowni szkolnej po lekcji, np. gdy zapomni zapisać swoją pracę? (P-03.2) | klient |

## Historia zmian

| Wersja | Data       | Zmiana                                                                                                                                                                                                                                                                  |
| ------ | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0.5    | 2026-12-07 | CR-01 (CR-01: Podgląd klocków, remiks i podpis autora wyeksportowanej gry #165): zmienione BR-01 (poprzednie brzmienie: «Odbiorca gry może tylko uruchomić wyeksportowaną grę, nie może jej zmieniać.»); dodane FR-24–FR-27, BR-07, BR-08, US-11–US-13; zamknięte Q-13. |