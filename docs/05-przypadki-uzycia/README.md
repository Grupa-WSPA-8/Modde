# Przypadki użycia — Modde

**Wersja:** 0.2

## 1. Aktorzy

| Aktor | Rodzaj | Na diagramie kontekstu jako | Uczestniczy w |
|---|---|---|---|
| Twórca gier | aktor główny (osoba) | Twórca gier [osoba] | UC-01, UC-02, UC-03, UC-04, UC-05, UC-06, UC-07 |
| Odbiorca gry | aktor główny (osoba) | Odbiorca gry [osoba] | UC-08 |
| System operacyjny urządzenia | aktor pomocniczy (system) | System operacyjny urządzenia (Android, Windows) [system zewnętrzny] | UC-02, UC-06, UC-07, UC-08 |

Komunikatora nie ma na diagramie przypadków użycia, bo Modde nie wymienia z nim danych: plik wyeksportowanej gry przesyła Twórca gier poza Silnikiem (P-02.3).

## 2. Przypadki użycia

| ID | Nazwa | Aktor główny | Aktorzy pomocniczy | Wymagania | Priorytet | Scenariusz szczegółowy |
|---|---|---|---|---|---|---|
| UC-01 | Utwórz projekt gry (nowy lub przykładowy) | Twórca gier | — | FR-22, FR-20 | Must | nie piszemy: przebieg ma jeden krok (P-01.1) i dokumenty nie opisują dla niego wyjątków |
| UC-02 | Wczytaj projekt gry | Twórca gier | System operacyjny urządzenia | FR-16, FR-23, BR-03 | Should | nie piszemy: przebieg i jedyny wyjątek (FR-23) opisuje już proces P-03 |
| UC-03 | Zbuduj scenę gry | Twórca gier | — | FR-08, FR-09 | Must | nie piszemy: krótki przebieg (P-01.2, P-01.3) bez reguł biznesowych i wyjątków |
| UC-04 | Ułóż program z klocków | Twórca gier | — | FR-01–FR-07, BR-02, BR-05 | Must | [UC-04-uloz-program-z-klockow.md](UC-04-uloz-program-z-klockow.md) |
| UC-05 | Uruchom grę w edytorze | Twórca gier | — | FR-10–FR-14, NFR-03, BR-05 | Must | [UC-05-uruchom-gre-w-edytorze.md](UC-05-uruchom-gre-w-edytorze.md) |
| UC-06 | Zapisz projekt gry | Twórca gier | System operacyjny urządzenia | FR-15, BR-03 | Must | nie piszemy: przebieg opisują kroki P-01.12 i P-01.13, a reakcja na użytą już nazwę czeka na odpowiedź klienta (Q-11) |
| UC-07 | Eksportuj grę | Twórca gier | System operacyjny urządzenia | FR-17, FR-26, FR-27, BR-04, BR-08 | Must | [UC-07-eksportuj-gre.md](UC-07-eksportuj-gre.md) |
| UC-08 | Zagraj w otrzymaną grę | Odbiorca gry | System operacyjny urządzenia | FR-18, FR-19, FR-24, BR-01, BR-04, NFR-08 | Must | [UC-08-zagraj-w-otrzymana-gre.md](UC-08-zagraj-w-otrzymana-gre.md) |
| UC-09 | Zremiksuj grę | Odbiorca gry | System operacyjny urządzenia | FR-24, FR-25, FR-27, BR-07 | Should | [UC-09-zremiksuj-gre.md](UC-09-zremiksuj-gre.md) |

Priorytet przypadku użycia to najwyższy priorytet jego wymagań funkcjonalnych w 03-wymagania.md.

## 3. Od historyjki do przypadku użycia

| Historyjka | Przypadek użycia | Jak wchodzi do PU |
|---|---|---|
| US-01 | UC-04 | scenariusz główny: ułożenie programu z klocków i przypisanie go do zdarzenia |
| US-02 | UC-04 | scenariusz alternatywny: zmiana zmiennej i użycie warunku |
| US-03 | UC-04 | scenariusz alternatywny: użycie pętli |
| US-04 | UC-03, UC-04 | umieszczenie obiektu gry w scenie w UC-03 (FR-08), zmiana jego położenia klockiem w UC-04 (FR-06) |
| US-05 | UC-05 | scenariusz główny: uruchomienie gry w edytorze i wykonanie programu z klocków po zdarzeniu |
| US-06 | UC-05 | kroki zatrzymania gry przyciskiem „Stop” i wyjątek pętli, która się nie kończy (FR-11, NFR-03) |
| US-07 | UC-06 | scenariusz główny: zapis projektu gry na urządzeniu |
| US-08 | UC-07 | scenariusz główny: eksport gry do pliku |
| US-09 | UC-08 | scenariusz główny: uruchomienie otrzymanej gry przez Odbiorcę gry |
| US-10 | UC-01 | scenariusz główny: utworzenie nowego projektu gry; otwarcie przykładowego projektu gry (FR-20) to wariant tego samego celu |

Sprawdzenie odwrotne:

- Każdy przypadek użycia ma co najmniej jedno wymaganie funkcjonalne (sekcja 2). UC-02 nie ma historyjki i wynika wyłącznie z FR-16 i FR-23.
- FR bez przypadku użycia: FR-21 (działanie aplikacji także na komputerze) to cecha całej aplikacji, a nie osobny cel aktora, więc nie ma własnego przypadku użycia.

## 4. Diagram

![Diagram przypadków użycia — Modde](diagram-pu.svg)

Źródło: [diagram-pu.puml](diagram-pu.puml) (PlantUML)
