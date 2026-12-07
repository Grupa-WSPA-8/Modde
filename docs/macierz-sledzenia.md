# Macierz śledzenia — Modde

**Wersja:** 0.4

| Potrzeba / źródło | Wymaganie | Historyjka | Priorytet | Proces | PU | Klasa / stan |
| --- | --- | --- | --- | --- | --- | --- |
| N-02, N-07 | FR-01 Dodanie klocka metodą „przeciągnij i upuść” | US-01 | Must | P-01.4, P-03.1, P-03.7 | UC-04 | ProgramZKlockow, Klocek |
| N-03 | FR-02 Przypisanie programu z klocków do zdarzenia | US-01 | Must | P-01.5, P-01.8, P-01.9 | UC-04 | Zdarzenie, ProgramZKlockow |
| N-05 | FR-03 Zmiana wartości zmiennej klockiem | US-02 | Must | P-01.4 | UC-04 | Zmienna, Klocek |
| N-05 | FR-04 Warunek (wykonanie klocków tylko przy spełnieniu pytania) | US-02 | Must | P-01.4 | UC-04 | Klocek |
| N-05 | FR-05 Pętla (powtarzanie klocków) | US-03 | Must | P-01.4 | UC-04 | Klocek |
| N-03 | FR-06 Zmiana położenia obiektu gry | US-04 | Must | P-01.4 | UC-04 | ObiektGry, Klocek |
| karta projektu | FR-07 Sprawdzenie kolizji obiektów gry | — (Should, bez historyjki) | Should | — (brak kroku, do sprawdzenia) | UC-04 | ObiektGry, Klocek, Zdarzenie |
| N-03 | FR-08 Umieszczenie obiektu gry w scenie | US-04 | Must | P-01.2 | UC-03 | Scena, ObiektGry |
| karta projektu | FR-09 Wybór grafiki z biblioteki grafik | — (Should, bez historyjki) | Should | P-01.3 | UC-03 | ObiektGry, Scena |
| N-01, N-05 | FR-10 Uruchomienie gry w edytorze | US-05 | Must | P-01.6, P-01.7, P-01.9 | UC-05 | ProjektGry, UruchomionaGra: stan początkowy → Uruchomiona, Zatrzymana → Uruchomiona |
| N-04 | FR-11 Zatrzymanie gry przyciskiem „Stop” | US-06 | Must | P-01.10, P-01.11 | UC-05 | UruchomionaGra: Uruchomiona → Zatrzymana |
| N-04 | FR-12 Przerwanie programu z nieskończoną pętlą | — (Could, bez historyjki) | Could | — (brak kroku, tylko wyjątek W-02 w P-01, do sprawdzenia) | UC-05 | ProgramZKlockow, UruchomionaGra: Uruchomiona (przejście wewnętrzne) |
| N-08 | FR-13 Komunikat o błędzie w programie z klocków | — (Should, bez historyjki) | Should | P-01.7 | UC-05 | ProgramZKlockow, Klocek, UruchomionaGra: Uruchomiona (przejście wewnętrzne) |
| N-05, N-12 | FR-14 Podgląd wartości zmiennej w trakcie gry | — (Should, bez historyjki) | Should | P-01.7, P-02.7 | UC-05 | Zmienna, UruchomionaGra: Uruchomiona |
| karta projektu, N-10 | FR-15 Zapis projektu gry | US-07 | Must | P-01.12, P-01.13, P-03.2, P-03.3, P-03.8 | UC-06 | ProjektGry |
| karta projektu, N-10 | FR-16 Wczytanie projektu gry | — (Should, bez historyjki) | Should | P-01.1, P-03.5, P-03.6 | UC-02 | ProjektGry |
| N-11 | FR-17 Eksport gry do pliku | US-08 | Must | P-02.1, P-02.2 | UC-07 | ProjektGry, WyeksportowanaGra |
| N-11 | FR-18 Uruchomienie wyeksportowanej gry przez Odbiorcę gry | US-09 | Must | P-02.4, P-02.5 | UC-08 | WyeksportowanaGra, UruchomionaGra: stan początkowy → Uruchomiona |
| N-12 | FR-19 Sterowanie obiektem gry dotykiem | — (Should, bez historyjki) | Should | P-02.6, P-02.7 | UC-08 | ObiektGry, Zdarzenie, UruchomionaGra: Uruchomiona |
| karta projektu | FR-20 Otwarcie przykładowego projektu gry | — (Could, bez historyjki) | Could | P-01.1 | UC-01 | ProjektGry |
| karta projektu, N-10 | FR-21 Działanie aplikacji także na komputerze | — (Should, bez historyjki) | Should | P-03.1 | — (cecha całej aplikacji) | — |
| N-03 | FR-22 Utworzenie nowego projektu gry z pustą sceną | US-10 | Must | P-01.1 | UC-01 | ProjektGry, Scena |
| N-10, N-11 | FR-23 Komunikat o niewczytanym projekcie gry | — (Should, bez historyjki) | Should | P-03.6 (wyjątek) | UC-02 | ProjektGry |
| N-01, N-05, CR-01 | FR-24 Podgląd programu z klocków po wstrzymaniu wyeksportowanej gry | US-11 | Should | P-02.8 | UC-08 | WyeksportowanaGra, ProgramZKlockow, UruchomionaGra: Uruchomiona → Wstrzymana, Wstrzymana → Uruchomiona |
| N-01, N-05, CR-01 | FR-25 Utworzenie remiksu wyeksportowanej gry w edytorze | US-12 | Should | — | UC-09 | WyeksportowanaGra, ProjektGry |
| N-01, N-05, CR-01 | FR-26 Nieobowiązkowy podpis autora przy eksporcie | US-13 | Should | P-02.1 | UC-07, UC-09 | WyeksportowanaGra.podpisAutora |
| N-01, N-05, CR-01 | FR-27 Dopisek „na podstawie gry: …” przy eksporcie remiksu | US-13 | Should | P-02.2 | UC-07, UC-09 | WyeksportowanaGra.naPodstawieGry, WyeksportowanaGra.podpisAutora |
| N-12 | NFR-01 Reakcja na dotknięcie nie później niż 100 ms | — (NFR: sprawdzane testem) | Should | P-02.7 | UC-08 | UruchomionaGra: Uruchomiona |
| N-01, karta projektu | NFR-02 Co najmniej 30 klatek na sekundę | — (NFR: sprawdzane testem) | Should | — (wymaganie przekrojowe) | — (cecha całej aplikacji) | UruchomionaGra: Uruchomiona |
| N-04 | NFR-03 Zatrzymanie gry w czasie do 1 s | US-06 | Must | P-01.10, P-01.11 | UC-05 | UruchomionaGra: Uruchomiona → Zatrzymana |
| N-03 | NFR-04 Pierwszy projekt ucznia w ciągu 60 minut | — (NFR: sprawdzane testem) | Must | — (wymaganie przekrojowe) | — (cecha całej aplikacji) | — |
| N-07, N-04 | NFR-05 Obszar dotyku elementów co najmniej 9 × 9 mm | — (NFR: sprawdzane testem) | Should | P-03.7 | — (cecha całej aplikacji) | — |
| N-08 | NFR-06 Zrozumiały komunikat o błędzie w ciągu 2 s | — (NFR: sprawdzane testem) | Should | — (brak kroku, tylko wyjątek W-01 w P-01, do sprawdzenia) | UC-05 | Klocek, UruchomionaGra: Uruchomiona (przejście wewnętrzne) |
| N-07 | NFR-07 Edytor mieści się na ekranach 5,0–6,7 cala | — (NFR: sprawdzane testem) | Should | P-03.6 | — (cecha całej aplikacji) | — |
| N-11, karta projektu | NFR-08 Wyeksportowana gra otwiera się na innym telefonie | US-09 | Must | P-02.4 | UC-08 | WyeksportowanaGra |
| N-06, karta projektu | NFR-09 Uruchomienie na komputerze bez instalacji | — (NFR: sprawdzane testem) | Should | P-03.1 | — (cecha całej aplikacji) | — |
| karta projektu | NFR-10 Brak wysyłania danych poza urządzenie | — (NFR: sprawdzane testem) | Must | P-02.3 | — (cecha całej aplikacji) | — |
| słownik: Odbiorca gry | BR-01 Odbiorca gry nie zmienia oryginału, może podejrzeć i zremiksować | US-09, US-11, US-12 | Must | P-02.5, P-02.8 | UC-08, UC-09 | WyeksportowanaGra, ProgramZKlockow, ProjektGry |
| karta projektu, „Zakres IN” i „Główne założenia” | BR-02 Stały zestaw klocków | US-01, US-02, US-03, US-04 | Must | P-01.4 | UC-04 | Klocek |
| karta projektu, „Główne założenia”; N-10 | BR-03 Projekt zapisywany lokalnie, bez kont | US-07, US-10 | Must | P-01.12, P-01.13, P-03.3, P-03.4, P-03.6, P-03.8 | UC-02, UC-06 | ProjektGry |
| słownik: Odbiorca gra; karta projektu, „Zakres OUT”; N-11 | BR-04 Gra przekazywana jako plik, bez sklepów | US-08, US-09 | Must | P-02.2, P-02.3, P-02.5 | UC-07, UC-08 | WyeksportowanaGra |
| słownik: Zdarzenie | BR-05 Program wykonuje się po zdarzeniu | US-01, US-05 | Must | P-01.5, P-01.9 | UC-04, UC-05 | Zdarzenie, ProgramZKlockow |
| karta projektu, „Główne założenia” | BR-06 Brak danych osobowych | — (Must, bez historyjki) | Must | — (reguła przekrojowa, brak kroku) | — (cecha całej aplikacji) | — |
| CR-01 | BR-07 Remiks jest niezależną kopią i nie zmienia pliku źródłowego | US-12 | Should | — | UC-09 | WyeksportowanaGra, ProjektGry |
| CR-01 | BR-08 Podpis autora przy eksporcie jest nieobowiązkowy | US-13 | Should | — | UC-07, UC-09 | WyeksportowanaGra.podpisAutora |

Kolumna „PU” wskazuje przypadki użycia (UC-01…UC-09), w których wymaganie lub reguła biznesowa jest realizowana; „—” z powodem w nawiasie oznacza wymaganie bez przypadku użycia.

Kolumna „Klasa / stan” wskazuje klasy modelu dziedzinowego, których dotyczy wymaganie, a dla klasy UruchomionaGra także stan lub przejście między stanami; „—” oznacza wymaganie, które nie dotyczy żadnej klasy.