# Model dziedzinowy — diagramy sekwencji

**Wersja:** 0.1

## UC-05 Uruchom grę w edytorze

```mermaid
sequenceDiagram
    autonumber
    actor Tworca as Twórca gier
    participant Aplikacja as Aplikacja Modde

    Tworca->>Aplikacja: uruchomGre()
    Aplikacja->>Aplikacja: sprawdza program z klocków (FR-10)

    alt błąd w programie z klocków (FR-13, NFR-06)
        Aplikacja-->>Tworca: komunikat o błędzie ze wskazaniem klocka, w ciągu 2 sekund od uruchomienia gry (FR-13, NFR-06)
        Note over Tworca,Aplikacja: Twórca gier wraca do programu z klocków, poprawia go i uruchamia grę ponownie
    else program z klocków bez błędu
        Aplikacja-->>Tworca: wyświetla uruchomioną grę z obiektami gry w scenie (FR-10)
        Aplikacja-->>Tworca: wyświetla aktualną wartość zmiennej wybranej przez Twórcę gier (FR-14)
        Tworca->>Aplikacja: dotknijEkran()

        alt program z klocków bez przypisanego zdarzenia (BR-05)
            Aplikacja->>Aplikacja: obiekt gry nie wykonuje programu z klocków (BR-05)
            Note over Tworca,Aplikacja: Twórca gier przypisuje program z klocków do zdarzenia i uruchamia grę ponownie
        else zdarzenie, do którego przypisano program z klocków
            Aplikacja->>Aplikacja: obiekt gry wykonuje przypisany program z klocków (BR-05)

            alt pętla, która się nie kończy (FR-12, NFR-03)
                Aplikacja->>Aplikacja: przerywa wykonywanie programu z klocków, bez utraty projektu gry (FR-12)
            end
        end

        alt zatrzymanie przyciskiem „Stop” (FR-11, NFR-03)
            Tworca->>Aplikacja: zatrzymajGre()
            Aplikacja-->>Tworca: gra zatrzymana nie później niż 1 sekundę po naciśnięciu przycisku „Stop”, program z klocków bez zmian, 0 utraconych klocków (FR-11, NFR-03)
        end
    end
```

Operacje systemu z tego diagramu:

- `uruchomGre()` — Twórca gier uruchamia grę bezpośrednio w edytorze, a Aplikacja Modde sprawdza program z klocków i wyświetla uruchomioną grę.
- `dotknijEkran()` — Twórca gier dotyka ekranu w uruchomionej grze, co wywołuje zdarzenie „dotknięcie ekranu”.
- `zatrzymajGre()` — Twórca gier zatrzymuje uruchomioną grę przyciskiem „Stop”, a Aplikacja Modde zachowuje program z klocków bez zmian.

## UC-08 Zagraj w otrzymaną grę

Diagram powstanie w osobnej karcie.
