# Macierz śledzenia — Modde

# Macierz śledzenia — Modde

**Wersja:** 0.5

| Potrzeba / źródło | Wymaganie | Historyjka | Priorytet | Proces | PU | Klasa / stan | Tabela / ograniczenie |
| --- | --- | --- | --- | --- | --- | --- | --- |
| N-02, N-07 | FR-01 Dodanie klocka metodą „przeciągnij i upuść” | US-01 | Must | P-01.4, P-03.1, P-03.7 | UC-04 | ProgramZKlockow, Klocek | klocek.program_z_klockow_id, klocek.kolejnosc (≥ 1, unikalna w programie) |
| N-03 | FR-02 Przypisanie programu z klocków do zdarzenia | US-01 | Must | P-01.5, P-01.8, P-01.9 | UC-04 | Zdarzenie, ProgramZKlockow | zdarzenie.rodzaj (lista wartości), program_z_klockow.zdarzenie_id (UNIQUE) |
| N-05 | FR-03 Zmiana wartości zmiennej klockiem | US-02 | Must | P-01.4 | UC-04 | Zmienna, Klocek | zmienna.nazwa (unikalna w obiekcie gry), zmienna.wartosc, klocek.parametry |
| N-05 | FR-04 Warunek (wykonanie klocków tylko przy spełnieniu pytania) | US-02 | Must | P-01.4 | UC-04 | Klocek | klocek.rodzaj (lista wartości) |
| N-05 | FR-05 Pętla (powtarzanie klocków) | US-03 | Must | P-01.4 | UC-04 | Klocek | klocek.rodzaj (lista wartości), klocek.parametry |
| N-03 | FR-06 Zmiana położenia obiektu gry | US-04 | Must | P-01.4 | UC-04 | ObiektGry, Klocek | obiekt_gry.polozenie_x, obiekt_gry.polozenie_y, klocek.rodzaj (lista wartości) |
| karta projektu | FR-07 Sprawdzenie kolizji obiektów gry | — (Should, bez historyjki) | Should | — (brak kroku, do sprawdzenia) | UC-04 | ObiektGry, Klocek, Zdarzenie | klocek.rodzaj (lista wartości), zdarzenie.rodzaj (lista wartości) |
| N-03 | FR-08 Umieszczenie obiektu gry w scenie | US-04 | Must | P-01.2 | UC-03 | Scena, ObiektGry | obiekt_gry.scena_id, scena.projekt_gry_id (projekt gry ma co najmniej jedną scenę) |
| karta projektu | FR-09 Wybór grafiki z biblioteki grafik | — (Should, bez historyjki) | Should | P-01.3 | UC-03 | ObiektGry, Scena | obiekt_gry.grafika_obiektu (identyfikator obrazu), scena.tlo (identyfikator obrazu) |
| N-01, N-05 | FR-10 Uruchomienie gry w edytorze | US-05 | Must | P-01.6, P-01.7, P-01.9 | UC-05 | ProjektGry, UruchomionaGra: Uruchomiona, Zatrzymana → Uruchomiona | program_z_klockow.zdarzenie_id (NOT NULL, UNIQUE); stan uruchomionej gry tylko w pamięci |
| N-04 | FR-11 Zatrzymanie gry przyciskiem „Stop” | US-06 | Must | P-01.10, P-01.11 | UC-05 | UruchomionaGra: Uruchomiona → Zatrzymana | program_z_klockow, klocek.kolejnosc (program bez zmian po zatrzymaniu); stan uruchomionej gry tylko w pamięci |
| N-04 | FR-12 Przerwanie programu z nieskończoną pętlą | — (Could, bez historyjki) | Could | — (brak kroku, tylko wyjątek W-02 w P-01, do sprawdzenia) | UC-05 | ProgramZKlockow, UruchomionaGra: Uruchomiona | — (stan uruchomionej gry tylko w pamięci) |
| N-08 | FR-13 Komunikat o błędzie w programie z klocków | — (Should, bez historyjki) | Should | P-01.7 | UC-05 | ProgramZKlockow, Klocek, UruchomionaGra: Uruchomiona | — (dotyczy interfejsu) |
| N-05, N-12 | FR-14 Podgląd wartości zmiennej w trakcie gry | — (Should, bez historyjki) | Should | P-01.7, P-02.7 | UC-05 | Zmienna, UruchomionaGra: Uruchomiona | zmienna.nazwa, zmienna.wartosc |
| karta projektu, N-10 | FR-15 Zapis projektu gry | US-07 | Must | P-01.12, P-01.13, P-03.2, P-03.3, P-03.8 | UC-06 | ProjektGry | projekt_gry.id, projekt_gry.nazwa (niepusty tekst), projekt_gry.ustawienia |
| karta projektu, N-10 | FR-16 Wczytanie projektu gry | — (Should, bez historyjki) | Should | P-01.1, P-03.5, P-03.6 | UC-02 | ProjektGry | projekt_gry.id, projekt_gry.wersja_formatu (≥ 1) |
| N-11 | FR-17 Eksport gry do pliku | US-08 | Must | P-02.1, P-02.2 | UC-07 | ProjektGry, WyeksportowanaGra | wyeksportowana_gra.id, wyeksportowana_gra.projekt_gry_id (UNIQUE) |
| N-11 | FR-18 Uruchomienie wyeksportowanej gry przez Odbiorcę gry | US-09 | Must | P-02.4, P-02.5 | UC-08 | WyeksportowanaGra, UruchomionaGra: Uruchomiona | wyeksportowana_gra.projekt_gry_id (UNIQUE), wyeksportowana_gra.tylko_do_odczytu (zawsze true) |
| N-12 | FR-19 Sterowanie obiektem gry dotykiem | — (Should, bez historyjki) | Should | P-02.6, P-02.7 | UC-08 | ObiektGry, Zdarzenie, UruchomionaGra: Uruchomiona | zdarzenie.rodzaj (lista wartości, dotkniecie_ekranu) |
| karta projektu | FR-20 Otwarcie przykładowego projektu gry | — (Could, bez historyjki) | Could | P-01.1 | UC-01 | ProjektGry | projekt_gry (przykładowy projekt gry jako plik projektu gry) |
| karta projektu, N-10 | FR-21 Działanie aplikacji także na komputerze | — (Should, bez historyjki) | Should | P-03.1 | — (cecha całej aplikacji) | — | — (dotyczy całej aplikacji, nie danych w pliku) |
| N-03 | FR-22 Utworzenie nowego projektu gry z pustą sceną | US-10 | Must | P-01.1 | UC-01 | ProjektGry, Scena | projekt_gry.id, scena.projekt_gry_id (projekt gry ma co najmniej jedną scenę) |
| N-10, N-11 | FR-23 Komunikat o niewczytanym projekcie gry | — (Should, bez historyjki) | Should | P-03.6 (wyjątek) | UC-02 | ProjektGry | projekt_gry.wersja_formatu (≥ 1), klocek.rodzaj (lista wartości) |
| N-01, N-05, CR-01 | FR-24 Podgląd programu z klocków po wstrzymaniu wyeksportowanej gry | US-11 | Should | P-02.8 | UC-08 | WyeksportowanaGra, ProgramZKlockow, UruchomionaGra: Uruchomiona → Wstrzymana, Wstrzymana → Uruchomiona | program_z_klockow, klocek (tylko odczyt) |
| N-01, N-05, CR-01 | FR-25 Utworzenie remiksu wyeksportowanej gry w edytorze | US-12 | Should | — | UC-09 | WyeksportowanaGra, ProjektGry | projekt_gry.na_podstawie_gry (NULL, gdy projekt gry nie jest remiksem) |
| N-01, N-05, CR-01 | FR-26 Nieobowiązkowy podpis autora przy eksporcie | US-13 | Should | P-02.1 | UC-07, UC-09 | WyeksportowanaGra.podpisAutora | wyeksportowana_gra.podpis_autora (nieobowiązkowy) |
| N-01, N-05, CR-01 | FR-27 Dopisek „na podstawie gry: …” przy eksporcie remiksu | US-13 | Should | P-02.2 | UC-07, UC-09 | WyeksportowanaGra.naPodstawieGry, WyeksportowanaGra.podpisAutora | projekt_gry.na_podstawie_gry (migawka podpisu autora oryginału), wyeksportowana_gra.na_podstawie_gry (migawka, tylko przy eksporcie remiksu) |
| N-12 | NFR-01 Reakcja na dotknięcie nie później niż 100 ms | — (NFR: sprawdzane testem) | Should | P-02.7 | UC-08 | UruchomionaGra: Uruchomiona | — (stan uruchomionej gry tylko w pamięci) |
| N-01, karta projektu | NFR-02 Co najmniej 30 klatek na sekundę | — (NFR: sprawdzane testem) | Should | — (wymaganie przekrojowe) | — (cecha całej aplikacji) | UruchomionaGra: Uruchomiona | — (stan uruchomionej gry tylko w pamięci) |
| N-04 | NFR-03 Zatrzymanie gry w czasie do 1 s | US-06 | Must | P-01.10, P-01.11 | UC-05 | UruchomionaGra: Uruchomiona → Zatrzymana | klocek.kolejnosc (≥ 1, unikalna w programie) |
| N-03 | NFR-04 Pierwszy projekt ucznia w ciągu 60 minut | — (NFR: sprawdzane testem) | Must | — (wymaganie przekrojowe) | — (cecha całej aplikacji) | — | — (dotyczy interfejsu) |
| N-07, N-04 | NFR-05 Obszar dotyku elementów co najmniej 9 × 9 mm | — (NFR: sprawdzane testem) | Should | P-03.7 | — (cecha całej aplikacji) | — | — (dotyczy interfejsu) |
| N-08 | NFR-06 Zrozumiały komunikat o błędzie w ciągu 2 s | — (NFR: sprawdzane testem) | Should | — (brak kroku, tylko wyjątek W-01 w P-01, do sprawdzenia) | UC-05 | Klocek, UruchomionaGra: Uruchomiona | — (dotyczy interfejsu) |
| N-07 | NFR-07 Edytor mieści się na ekranach 5,0–6,7 cala | — (NFR: sprawdzane testem) | Should | P-03.6 | — (cecha całej aplikacji) | — | — (dotyczy interfejsu) |
| N-11, karta projektu | NFR-08 Wyeksportowana gra otwiera się na innym telefonie | US-09 | Must | P-02.4 | UC-08 | WyeksportowanaGra | wyeksportowana_gra.wersja_formatu (≥ 1), wyeksportowana_gra.projekt_gry_id (UNIQUE) |
| N-06, karta projektu | NFR-09 Uruchomienie na komputerze bez instalacji | — (NFR: sprawdzane testem) | Should | P-03.1 | — (cecha całej aplikacji) | — | — (dotyczy sposobu uruchomienia aplikacji) |
| karta projektu | NFR-10 Brak wysyłania danych poza urządzenie | — (NFR: sprawdzane testem) | Must | P-02.3 | — (cecha całej aplikacji) | — | wyeksportowana_gra.podpis_autora (jedyna kolumna z danymi osobowymi, nieobowiązkowa) |
| słownik: Odbiorca gry | BR-01 Odbiorca gry nie zmienia oryginału, może podejrzeć i zremiksować | US-09, US-11, US-12 | Must | P-02.5, P-02.8 | UC-08, UC-09 | WyeksportowanaGra, ProgramZKlockow, ProjektGry | wyeksportowana_gra.tylko_do_odczytu (zawsze true) |
| karta projektu, „Zakres IN” i „Główne założenia” | BR-02 Stały zestaw klocków | US-01, US-02, US-03, US-04 | Must | P-01.4 | UC-04 | Klocek | klocek.rodzaj (lista wartości) |
| karta projektu, „Główne założenia”; N-10 | BR-03 Projekt zapisywany lokalnie, bez kont | US-07, US-10 | Must | P-01.12, P-01.13, P-03.3, P-03.4, P-03.6, P-03.8 | UC-02, UC-06 | ProjektGry | projekt_gry (brak tabel i kolumn kont użytkowników) |
| słownik: Odbiorca gra; karta projektu, „Zakres OUT”; N-11 | BR-04 Gra przekazywana jako plik, bez sklepów | US-08, US-09 | Must | P-02.2, P-02.3, P-02.5 | UC-07, UC-08 | WyeksportowanaGra | wyeksportowana_gra.projekt_gry_id (UNIQUE) |
| słownik: Zdarzenie | BR-05 Program wykonuje się po zdarzeniu | US-01, US-05 | Must | P-01.5, P-01.9 | UC-04, UC-05 | Zdarzenie, ProgramZKlockow | program_z_klockow.zdarzenie_id (NOT NULL, UNIQUE), zdarzenie.rodzaj (lista wartości) |
| karta projektu, „Główne założenia” | BR-06 Brak danych osobowych | — (Must, bez historyjki) | Must | — (reguła przekrojowa, brak kroku) | — (cecha całej aplikacji) | — | wyeksportowana_gra.podpis_autora (jedyna kolumna z danymi osobowymi, nieobowiązkowa) |
| CR-01 | BR-07 Remiks jest niezależną kopią i nie zmienia pliku źródłowego | US-12 | Should | — | UC-09 | WyeksportowanaGra, ProjektGry | projekt_gry.na_podstawie_gry (migawka tekstu, bez klucza obcego) |
| CR-01 | BR-08 Podpis autora przy eksporcie jest nieobowiązkowy | US-13 | Should | — | UC-07, UC-09 | WyeksportowanaGra.podpisAutora | wyeksportowana_gra.podpis_autora (nieobowiązkowy, NULL) |

Kolumna „PU” wskazuje przypadki użycia (UC-01…UC-09), w których wymaganie lub reguła biznesowa jest realizowana; „—” z powodem w nawiasie oznacza wymaganie bez przypadku użycia.

Kolumna „Klasa / stan” wskazuje klasy modelu dziedzinowego, których dotyczy wymaganie, a dla klasy UruchomionaGra także stan lub przejście między stanami; „—” oznacza wymaganie, które nie dotyczy żadnej klasy.

Kolumna „Tabela / ograniczenie” wskazuje tabele i kolumny ze schematu logicznego danych (`schemat.md`), w których zapisane jest wymaganie lub reguła biznesowa, a w nawiasie krótki opis ograniczenia; „—” z powodem w nawiasie oznacza wymaganie, które nie dotyczy żadnej tabeli.

Sprawdzenie: każda z 8 tabel z `schemat.md` (`projekt_gry`, `scena`, `obiekt_gry`, `zmienna`, `zdarzenie`, `program_z_klockow`, `klocek`, `wyeksportowana_gra`) występuje w co najmniej jednym wierszu kolumny „Tabela / ograniczenie”.

## Historia zmian

| Wersja | Data | Zmiana |
| --- | --- | --- |
| 0.4 | 2026-12-07 | Kolumna „Klasa / stan” i wiersze CR-01, [CR-01: Podgląd klocków, remiks i podpis autora wyeksportowanej gry #165](https://github.com/Grupa-WSPA-8/Modde/issues/165). |
| 0.5 | 2026-12-11 | Kolumna „Tabela / ograniczenie”. |
