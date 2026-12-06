# Model dziedzinowy — diagramy sekwencji

**Wersja:** 0.1

## UC-05 Uruchom grę w edytorze

```mermaid
sequenceDiagram
    autonumber
    actor Tworca as Twórca gier
    participant Aplikacja as Aplikacja Modde

    Tworca->>Aplikacja: uruchomGre() (FR-10)
    Aplikacja->>Aplikacja: sprawdza program z klocków (FR-10)

    alt błąd w programie z klocków (FR-13, NFR-06)
        Aplikacja-->>Tworca: komunikat o błędzie ze wskazaniem klocka w ciągu 2 sekund od uruchomienia gry (FR-13, NFR-06)
        Note over Tworca,Aplikacja: Twórca gier wraca do programu z klocków, poprawia go i uruchamia grę ponownie
    else program z klocków bez błędu
        Aplikacja-->>Tworca: uruchomiona gra z obiektami gry w scenie (FR-10)
        Aplikacja-->>Tworca: aktualna wartość zmiennej wybranej przez Twórcę gier (FR-14)
        Tworca->>Aplikacja: dotknijEkranu()

        alt program z klocków bez przypisanego zdarzenia (BR-05)
            Aplikacja->>Aplikacja: obiekt gry nie wykonuje programu z klocków (BR-05)
            Note over Tworca,Aplikacja: Twórca gier przypisuje program z klocków do zdarzenia i uruchamia grę ponownie
        else program z klocków przypisany do zdarzenia „dotknięcie ekranu” (BR-05)
            Aplikacja->>Aplikacja: obiekt gry wykonuje przypisany program z klocków (BR-05)
            opt pętla, która się nie kończy w ciągu jednej klatki (FR-12, NFR-03)
                Aplikacja->>Aplikacja: przerywa wykonywanie programu z klocków bez utraty projektu gry (FR-12)
            end
        end

        Tworca->>Aplikacja: zatrzymajGre() (FR-11)
        Aplikacja-->>Tworca: gra zatrzymana nie później niż 1 sekundę po naciśnięciu przycisku „Stop”, program z klocków bez zmian, 0 utraconych klocków (FR-11, NFR-03)
    end
```

Operacje systemu z tego diagramu:

- `uruchomGre()` — Twórca gier uruchamia grę bezpośrednio w edytorze, a Aplikacja Modde sprawdza program z klocków i wyświetla uruchomioną grę (FR-10).
- `dotknijEkranu()` — Twórca gier dotyka ekranu w uruchomionej grze, co wywołuje zdarzenie „dotknięcie ekranu” i wykonanie przypisanego do niego programu z klocków (BR-05).
- `zatrzymajGre()` — Twórca gier zatrzymuje uruchomioną grę przyciskiem „Stop”, a Aplikacja Modde zachowuje program z klocków bez zmian (FR-11, NFR-03).

## UC-08 Zagraj w otrzymaną grę

```mermaid
sequenceDiagram
    autonumber
    actor Odbiorca as Odbiorca gry
    participant Komunikator as Komunikator
    participant OS as System operacyjny urządzenia
    participant Aplikacja as Aplikacja Modde

    Komunikator-->>Odbiorca: plik wyeksportowanej gry od Twórcy gier (BR-04)
    Odbiorca->>OS: otwiera plik wyeksportowanej gry (NFR-08)
    OS->>Aplikacja: otworzWyeksportowanaGre(plik) (FR-18)

    alt plik nie otwiera się (P-02, W-1, NFR-08)
        Aplikacja-->>Odbiorca: gra nie zostaje uruchomiona
        Note over Odbiorca,Aplikacja: dalsze działanie Odbiorcy gry i Twórcy gier do ustalenia (Q-13)
    else plik otwiera się
        Aplikacja->>Aplikacja: wczytuje grę z pliku i uruchamia ją w trybie odtwarzania (FR-18, BR-01)
        Aplikacja-->>Odbiorca: scena z obiektami gry i aktualna wartość zmiennej (FR-14)
        Odbiorca->>Aplikacja: dotknijEkranu() (FR-19)
        Aplikacja-->>Odbiorca: reakcja obiektu gry nie później niż 100 ms po dotknięciu (FR-19, NFR-01)

        opt Odbiorca gry próbuje zmienić program z klocków (BR-01, P-02, W-3)
            Odbiorca->>Aplikacja: zmienProgramZKlockow()
            Aplikacja-->>Odbiorca: zmiana niedozwolona, gra pozostaje taka, jaką przygotował Twórca gier (BR-01)
        end
    end
```

Operacje systemu z tego diagramu:

- `otworzWyeksportowanaGre(plik)` — System operacyjny urządzenia przekazuje Aplikacji Modde plik wyeksportowanej gry otwarty przez Odbiorcę gry, a Aplikacja Modde uruchamia grę w trybie odtwarzania (FR-18, BR-01, BR-04).
- `dotknijEkranu()` — Odbiorca gry steruje obiektem gry przez dotknięcie ekranu, a Aplikacja Modde pokazuje reakcję obiektu gry (FR-19, NFR-01).
- `zmienProgramZKlockow()` — próba zmiany programu z klocków przez Odbiorcę gry, którą Aplikacja Modde odrzuca (BR-01).
