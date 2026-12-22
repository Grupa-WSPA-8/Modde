# Model danych — ERD

**Wersja:** 0.1

Modde nie ma serwera ani SZBD, a dane są zapisane w pliku projektu gry i pliku wyeksportowanej gry (ZIP + JSON, make-or-buy, kontenery), więc „tabela” oznacza tu kolekcję rekordów w pliku JSON.

## Diagram

```mermaid
erDiagram
    projekt_gry ||--|{ scena : "składa się z"
    scena ||--o{ obiekt_gry : "zawiera"
    obiekt_gry ||--o{ zmienna : "ma własne"
    obiekt_gry ||--o{ zdarzenie : "reaguje na"
    zdarzenie ||--|| program_z_klockow : "ma przypisany"
    program_z_klockow ||--o{ klocek : "składa się z"
    wyeksportowana_gra |o--|| projekt_gry : "powstaje przy eksporcie z"

    projekt_gry {
        tekst id PK "unikalny w obrębie pliku"
        tekst nazwa
        tekst ustawienia
        tekst wersja_formatu "1 — pliki sprzed zmiany CR-01, 2 — pliki po zmianie CR-01; ADR-004"
        tekst na_podstawie_gry "nazwa gry oryginału i, jeśli jest, podpis jej autora, np. „Las, Ola, 7b”; bez podpisu tylko nazwa gry; nieobowiązkowe, tylko w remiksie"
    }
    scena {
        tekst id PK
        tekst projekt_gry_id FK
        obraz tlo
    }
    obiekt_gry {
        tekst id PK
        tekst scena_id FK
        obraz grafika_obiektu
        liczba polozenie_x
        liczba polozenie_y
    }
    zmienna {
        tekst id PK
        tekst obiekt_gry_id FK
        tekst nazwa
        liczba wartosc
    }
    zdarzenie {
        tekst id PK
        tekst obiekt_gry_id FK
        tekst rodzaj "CHECK, zob. sekcja Klasy"
    }
    program_z_klockow {
        tekst id PK
        tekst zdarzenie_id FK, UK "związek 1:1"
    }
    klocek {
        tekst id PK
        tekst program_z_klockow_id FK
        liczba kolejnosc "kolejność w programie"
        tekst rodzaj "CHECK, zob. sekcja Klasy"
        tekst parametry
    }
    wyeksportowana_gra {
        tekst id PK
        tekst projekt_gry_id FK, UK "jedna kopia projektu gry"
        tak_nie tylko_do_odczytu
        tekst wersja_formatu "1 — pliki sprzed zmiany CR-01, 2 — pliki po zmianie CR-01; ADR-004"
        tekst podpis_autora "nieobowiązkowe"
        tekst na_podstawie_gry "nazwa gry oryginału i, jeśli jest, podpis jej autora, np. „Las, Ola, 7b”; bez podpisu tylko nazwa gry; nieobowiązkowe, tylko przy eksporcie remiksu"
    }
```

## Klasy bez tabeli

Klasa UruchomionaGra istnieje tylko w pamięci aplikacji w trakcie gry, więc nie ma własnej tabeli, a jej stan (Uruchomiona, Zatrzymana i Wstrzymana ze zmiany CR-01) nie jest zapisywany ani w pliku projektu gry, ani w pliku wyeksportowanej gry.

Typy wyliczeniowe nie mają osobnych tabel. Są listą dozwolonych wartości kolumny `rodzaj` (CHECK):

- RodzajZdarzenia, kolumna `zdarzenie.rodzaj` (FR-02): początek gry, każda klatka, dotknięcie ekranu, kolizja, upływ czasu.
- RodzajKlocka, kolumna `klocek.rodzaj`: zmiana zmiennej, zmiana położenia, sprawdzenie kolizji, warunek, pętla.

## Na co zwrócić uwagę

- **Kompozycja jako zagnieżdżenie w JSON:** sceny leżą wewnątrz projektu gry, obiekty gry wewnątrz sceny, a klocki wewnątrz programu z klocków. Klucze obce `scena.projekt_gry_id`, `obiekt_gry.scena_id` i `klocek.program_z_klockow_id` opisują te kompozycje w modelu logicznym, a w pliku wynika to z miejsca zagnieżdżenia. Po usunięciu całości znikają jej części. Klucze `zmienna.obiekt_gry_id`, `zdarzenie.obiekt_gry_id` i `program_z_klockow.zdarzenie_id` opisują zwykłe asocjacje, tak jak w klasy.md, a nie kompozycje.
- **Dlaczego `id` jest potrzebne mimo zagnieżdżenia:** klucz obcy wskazuje wiersz przez jego `id`, więc model logiczny potrzebuje identyfikatora, nawet gdy w pliku element leży wewnątrz rodzica. Dzięki temu zdarzenie jest przypisane do konkretnego obiektu gry (FR-02), a program z klocków do dokładnie jednego zdarzenia (BR-05). `id` jest unikalne tylko w obrębie jednego pliku, więc remiks jako kopia nie koliduje z oryginałem (BR-07).
- **Dlaczego `projekt_gry.na_podstawie_gry` to tekst, a nie klucz obcy:** oryginał jest w innym pliku, którego może nie być na urządzeniu Odbiorcy gry, a remiks jest niezależną kopią (BR-07). Dlatego asocjacja „powstał z” o krotności 0..1 między Projektem gry a Wyeksportowaną grą jest w pliku nieobowiązkowym tekstem, wypełnionym tylko w remiksie (FR-25, FR-27).
- **Dlaczego `wyeksportowana_gra.projekt_gry_id` jest UNIQUE:** plik wyeksportowanej gry zawiera jedną kopię projektu gry, więc w pliku jeden projekt gry ma co najwyżej jedną wyeksportowaną grę (krotność 0..1 w ERD). W diagramie klas WyeksportowanaGra ma krotność 0..*, bo ten sam projekt gry można wyeksportować wiele razy do osobnych plików. Pola `podpis_autora` i `na_podstawie_gry` są nieobowiązkowe, a plik sprzed zmiany CR-01 bez tych pól nadal się otwiera dzięki polu `wersja_formatu` (ADR-004, BR-08).
- **Podpis autora tylko w pliku:** `podpis_autora` wpisuje Twórca gier sam i może go pominąć, a dane nie opuszczają urządzenia (FR-26, BR-06, NFR-10).
