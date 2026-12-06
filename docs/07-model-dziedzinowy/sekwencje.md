# Model dziedzinowy — diagramy sekwencji

**Wersja:** 0.1

## UC-05 Uruchom grę w edytorze

```mermaid
sequenceDiagram
    autonumber
    actor Tworca as Twórca gier
    participant Aplikacja as Aplikacja Modde

    Tworca ->> Aplikacja: uruchomGre() [FR-10]

    alt Błąd w programie z klocków [FR-13, NFR-06]
        Aplikacja -->> Tworca: wyświetl komunikat o błędzie ze wskazaniem klocka w ciągu 2 s [FR-13, NFR-06]
    else Program z klocków poprawny [FR-10, FR-14]
        Aplikacja -->> Tworca: wyświetl uruchomioną grę w scenie oraz wartość zmiennej [FR-10, FR-14]

        opt Zdarzenie wywołane dotykiem przez Twórcę gier [BR-05]
            Tworca ->> Aplikacja: dotknijEkranu() [BR-05]
        end

        alt Program bez przypisanego zdarzenia [BR-05]
            Aplikacja -->> Tworca: brak wykonania programu z klocków [BR-05]
        else Pętla, która się nie kończy [FR-12, NFR-03]
            Aplikacja ->> Aplikacja: przerwij wykonywanie programu w klatce bez utraty projektu gry [FR-12]
            Aplikacja -->> Tworca: zatrzymaj pętlę i zachowaj program z klocków [FR-12, NFR-03]
        else Wystąpiło przypisane zdarzenie [BR-05, FR-14]
            Aplikacja ->> Aplikacja: wykonaj program z klocków dla obiektu gry [BR-05]
            Aplikacja -->> Tworca: zaktualizuj scenę i wartość zmiennej [FR-10, FR-14]
        end

        alt Zatrzymanie gry przyciskiem „Stop” [FR-11, NFR-03]
            Tworca ->> Aplikacja: zatrzymajGre() [FR-11]
            Aplikacja -->> Tworca: zatrzymaj grę w ciągu 1 s i zachowaj program z klocków bez zmian [FR-11, NFR-03]
        else Kontynuacja działania gry w edytorze [FR-10, FR-14]
            Aplikacja -->> Tworca: kontynuuj wyświetlanie sceny i zmiennej [FR-10, FR-14]
        end
    end
```

### Operacje systemu

- `uruchomGre()` — Twórca gier uruchamia grę bezpośrednio w edytorze, aby sprawdzić działanie programu z klocków w scenie (FR-10).
- `dotknijEkranu()` — Twórca gier wywołuje zdarzenie dotknięcia ekranu w uruchomionej grze, co uruchamia przypisany do niego program z klocków (BR-05).
- `zatrzymajGre()` — Twórca gier zatrzymuje uruchomioną grę przyciskiem „Stop”, zachowując program z klocków bez utraty klocków (FR-11, NFR-03).

## UC-08 Zagraj w otrzymaną grę

```mermaid
sequenceDiagram
    autonumber
    actor Odbiorca as Odbiorca gry
    participant Komunikator as Komunikator
    participant Aplikacja as Aplikacja Modde

    Komunikator -->> Odbiorca: dostarcz plik wyeksportowanej gry [BR-04]
    Odbiorca ->> Komunikator: otworzWyeksportowanaGre() [FR-18, BR-04]
    Komunikator ->> Aplikacja: otworzWyeksportowanaGre() [FR-18, BR-04]

    alt Plik wyeksportowanej gry nie otwiera się [P-02 W-1, NFR-08]
        Aplikacja -->> Odbiorca: wyświetl komunikat o błędzie otwarcia pliku [P-02 W-1, NFR-08]
    else Plik wyeksportowanej gry poprawny [FR-18, BR-04, NFR-08]
        Aplikacja -->> Odbiorca: uruchom wyeksportowaną grę w trybie odtwarzania [FR-18, BR-04]

        opt Sterowanie dotykowe w uruchomionej grze [FR-19, NFR-01]
            Odbiorca ->> Aplikacja: dotknijEkranu() [FR-19]
            Aplikacja -->> Odbiorca: wyświetl reakcję obiektu gry w ciągu 100 ms [FR-19, NFR-01]
        end

        alt Próba zmiany programu z klocków [BR-01]
            Odbiorca ->> Aplikacja: probujZmienicProgram() [BR-01]
            Aplikacja -->> Odbiorca: zablokuj zmianę programu z klocków w trybie odtwarzania [BR-01]
        else Kontynuacja rozgrywki w trybie odtwarzania [FR-18, BR-01]
            Aplikacja -->> Odbiorca: kontynuuj działanie wyeksportowanej gry [FR-18, BR-01]
        end
    end

Diagram powstanie w osobnej karcie.
