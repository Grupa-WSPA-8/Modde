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

Diagram powstanie w osobnej karcie.