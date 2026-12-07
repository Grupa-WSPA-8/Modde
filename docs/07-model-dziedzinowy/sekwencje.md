# Model dziedzinowy — diagramy sekwencji

**Wersja:** 0.1

## UC-05 Uruchom grę w edytorze

Komunikaty między Twórcą gier a Aplikacją Modde podczas uruchomienia gry w edytorze (UC-05), z wyjątkami W1–W3 pokazanymi jako fragmenty alt.

```mermaid
sequenceDiagram
    autonumber
    actor T as Twórca gier
    participant A as Aplikacja Modde

    T->>A: uruchomGre() (FR-10)
    A->>A: sprawdzenie programu z klocków (FR-10)
    alt błąd w programie z klocków (W1)
        A-->>T: komunikat o błędzie ze wskazaniem klocka w ciągu 2 s od uruchomienia gry (FR-13, NFR-06)
        Note over T,A: Twórca gier wraca do programu z klocków, poprawia go i ponownie uruchamia grę (P-01.4)
    else program z klocków bez błędu
        A-->>T: uruchomiona gra z obiektami gry w scenie (FR-10)
        A-->>T: aktualna wartość zmiennej wybranej przez Twórcę gier, np. wynik (FR-14)
        T->>A: dotknijEkranu() (zdarzenie „dotknięcie ekranu”)
        alt program z klocków przypisany do zdarzenia (BR-05)
            A->>A: obiekt gry wykonuje program z klocków (BR-05)
            alt pętla, która się nie kończy (W2)
                A->>A: przerwanie programu z klocków, w którym pętla nie kończy się w ciągu jednej klatki, bez utraty projektu gry (FR-12)
            else pętla kończy się w ciągu jednej klatki
                A-->>T: wynik wykonania programu z klocków widoczny w scenie (FR-10)
            end
        else program z klocków bez przypisanego zdarzenia (W3)
            Note over T,A: obiekt gry nie wykonuje programu z klocków, bo nie wystąpiło zdarzenie, do którego go przypisano (BR-05)
        end
        T->>A: zatrzymajGre() (przycisk „Stop”, FR-11)
        A-->>T: gra zatrzymana nie później niż 1 s po naciśnięciu przycisku „Stop”, 0 utraconych klocków (FR-11, NFR-03)
    end
```

Operacje systemu z tego diagramu:

- **uruchomGre()** — Twórca gier uruchamia grę bezpośrednio w edytorze, a Aplikacja Modde sprawdza program z klocków i wyświetla uruchomioną grę albo komunikat o błędzie (FR-10, FR-13).
- **dotknijEkranu()** — Twórca gier dotyka ekranu w uruchomionej grze, co wywołuje zdarzenie „dotknięcie ekranu” i wykonanie przypisanego do niego programu z klocków (BR-05).
- **zatrzymajGre()** — Twórca gier naciska przycisk „Stop”, a Aplikacja Modde zatrzymuje grę w ciągu 1 sekundy i zachowuje program z klocków bez zmian (FR-11, NFR-03).

## UC-08 Zagraj w otrzymaną grę

Komunikaty między Odbiorcą gry, Komunikatorem, Systemem operacyjnym urządzenia i Aplikacją Modde podczas gry w otrzymaną wyeksportowaną grę (UC-08), razem ze wstrzymaniem gry i podglądem programu z klocków ze zmiany CR-01, z wyjątkami pokazanymi jako fragmenty alt.

```mermaid
sequenceDiagram
    autonumber
    actor O as Odbiorca gry
    participant K as Komunikator
    participant S as System operacyjny urządzenia
    participant A as Aplikacja Modde

    K-->>O: plik wyeksportowanej gry od Twórcy gier (BR-04)
    O->>S: otwarcie pliku wyeksportowanej gry (NFR-08)
    S->>A: otworzWyeksportowanaGre(plik) (FR-18, BR-04)
    alt plik nie otwiera się (W1, P-02 W-1)
        A-->>O: gra nie zostaje uruchomiona (NFR-08)
    else plik się otwiera
        A-->>O: gra w trybie odtwarzania ze sceną i obiektami gry (FR-18)
        A-->>O: aktualna wartość zmiennej wybranej przez Twórcę gier, np. wynik (FR-14)
        O->>A: dotknijEkranu() (FR-19)
        A-->>O: reakcja obiektu gry nie później niż 100 ms po dotknięciu ekranu (FR-19, NFR-01)
        O->>A: wstrzymajGre() (US-11)
        alt plik wyeksportowany przed zmianą CR-01
            A-->>O: gra wstrzymana bez podglądu programu z klocków i bez podpisu autora
        else plik wyeksportowany po zmianie CR-01
            A-->>O: gra wstrzymana (US-11)
            O->>A: pokazProgramZKlockow() (FR-24)
            A-->>O: program z klocków tylko do podglądu, bez możliwości zmiany (FR-24, BR-01)
            alt Odbiorca gry próbuje zmienić program z klocków (W2, P-02 W-3)
                A-->>O: System nie pozwala na zmianę, plik wyeksportowanej gry pozostaje bez zmian (BR-01)
            else Odbiorca gry tylko ogląda program z klocków
                Note over O,A: program z klocków pozostaje taki, jaki przygotował Twórca gier (BR-01)
            end
        end
        O->>A: wznowGre() (US-11)
        A-->>O: gra działa dalej od miejsca, w którym została wstrzymana (US-11)
    end
```

Operacje systemu z tego diagramu:

- **otworzWyeksportowanaGre(plik)** — System operacyjny urządzenia przekazuje Aplikacji Modde plik wyeksportowanej gry otrzymany przez Komunikator, a Aplikacja Modde uruchamia grę w trybie odtwarzania albo jej nie uruchamia, gdy plik się nie otwiera (FR-18, BR-04, NFR-08).
- **dotknijEkranu()** — Odbiorca gry dotyka ekranu, co wywołuje zdarzenie „dotknięcie ekranu” i reakcję obiektu gry w ciągu 100 ms (FR-19, NFR-01).
- **wstrzymajGre()** — Odbiorca gry wstrzymuje wyeksportowaną grę, aby móc obejrzeć jej program z klocków (US-11).
- **pokazProgramZKlockow()** — Aplikacja Modde pokazuje Odbiorcy gry program z klocków wstrzymanej gry tylko do podglądu, bez możliwości zmiany (FR-24, BR-01).
- **wznowGre()** — Odbiorca gry wraca do gry, która działa dalej od miejsca, w którym została wstrzymana (US-11).
