# UC-08: Zagraj w otrzymaną grę

| Pole | Wartość |
|---|---|
| ID | UC-08 |
| Nazwa | Zagraj w otrzymaną grę |
| Aktor główny | Odbiorca gry |
| Aktorzy pomocniczy | System operacyjny urządzenia |
| Wymagania | FR-18, FR-19, FR-14, NFR-01, NFR-08 |
| Historyjki / proces | US-09; P-02.4–P-02.7 |
| Warunki początkowe | Odbiorca gry otrzymał plik wyeksportowanej gry i ma Modde (założenie robocze do odpowiedzi na Q-13, ADR-002). |
| Wyzwalacz | Odbiorca gry chce zagrać w grę otrzymaną od Twórcy gier i otwiera otrzymany plik wyeksportowanej gry na swoim telefonie. |

## Scenariusz główny

1. Odbiorca gry otwiera otrzymany plik wyeksportowanej gry na swoim telefonie (NFR-08).
2. System operacyjny urządzenia udostępnia Silnikowi otrzymany plik wyeksportowanej gry.
3. System wczytuje grę z pliku wyeksportowanej gry.
4. System uruchamia grę w trybie odtwarzania, bez możliwości zmiany programu z klocków.
5. System wyświetla scenę z obiektami gry.
6. Odbiorca gry steruje obiektem gry przez sterowanie dotykowe.
7. System pokazuje reakcję obiektu gry na dotknięcie ekranu (NFR-01).
8. System wyświetla w trakcie gry aktualną wartość zmiennej wybranej przez Twórcę gier, np. wynik.

## Scenariusze alternatywne

**1a. Plik zapisany wcześniej na urządzeniu.** Odbiorca gry otwiera plik wyeksportowanej gry, który wcześniej zapisał na swoim urządzeniu, zamiast otwierać go bezpośrednio z komunikatora; scenariusz przechodzi do kroku 2.

**6a. Gra bez dotknięcia ekranu.** Odbiorca gry nie dotyka ekranu, a obiekt gry wykonuje program z klocków przypisany do zdarzenia „początek gry”, „każda klatka” lub „upływ czasu” (BR-05); scenariusz przechodzi do kroku 8.

**7a. Reakcja przez kolizję.** Odbiorca gry steruje obiektem gry tak, że zachodzi kolizja z innym obiektem gry, a System wykonuje program z klocków przypisany do zdarzenia „kolizja”; scenariusz przechodzi do kroku 8.

## Wyjątki

**W1. Plik nie otwiera się (krok 1; P-02, W-1).** Plik wyeksportowanej gry nie otwiera się na telefonie Odbiorcy gry, a gra nie zostaje uruchomiona (NFR-08); dalsze działanie Odbiorcy gry i Twórcy gier jest do ustalenia (zob. Otwarte kwestie, Q-13).

**W2. Próba zmiany programu z klocków (kroki 4–8; P-02, W-3).** Odbiorca gry próbuje zmienić program z klocków otrzymanej gry, a System nie pozwala na zmianę i gra pozostaje taka, jaką przygotował Twórca gier (BR-01); scenariusz wraca do kroku, w którym Odbiorca gry był przed próbą zmiany.

**W3. Gra poza sklepem z aplikacjami (krok 1).** Odbiorca gry szuka otrzymanej gry w sklepie z aplikacjami, a gra nie jest w nim publikowana (BR-04); Odbiorca gry może zagrać dopiero po otrzymaniu pliku wyeksportowanej gry od Twórcy gier, a scenariusz wraca do kroku 1.

## Warunki końcowe

**Sukces:** gra z otrzymanego pliku wyeksportowanej gry jest uruchomiona na telefonie Odbiorcy gry, Odbiorca gry steruje nią przez sterowanie dotykowe i widzi aktualną wartość zmiennej, np. wynik, a program z klocków pozostaje taki, jaki przygotował Twórca gier.

**Niepowodzenie:** plik wyeksportowanej gry nie otwiera się, a gra nie zostaje uruchomiona na telefonie Odbiorcy gry.

## Reguły biznesowe

| ID | Reguła | Wyjątek w scenariuszu |
|---|---|---|
| BR-01 | Odbiorca gry może tylko uruchomić wyeksportowaną grę, nie może jej zmieniać. | W2 |
| BR-04 | Odbiorca gry otrzymuje wyeksportowaną grę od Twórcy gier jako plik, bez publikacji w sklepach z aplikacjami. | W3 |

## Otwarte kwestie

1. Co musi mieć na telefonie kolega, aby otworzyć grę wysłaną przez ucznia (Q-13)? W warunkach początkowych przyjęto roboczo, że Odbiorca gry ma Modde (ADR-002); wymaga to potwierdzenia z klientem.
2. Co powinien zobaczyć kolega, który po raz pierwszy uruchamia czyjąś grę, żeby od razu wiedzieć, co ma robić (Q-09)? Potrzeba N-12 mówi o tym, co jest jego postacią, co dzieje się po dotknięciu ekranu i jaki ma wynik.
3. Co robi Odbiorca gry i co robi Twórca gier, gdy plik wyeksportowanej gry nie otwiera się (P-02, W-1; Q-13)?
4. Czy wynik jest widoczny, gdy Twórca gier nie wybrał żadnej zmiennej do wyświetlenia? FR-14 mówi o zmiennej wybranej przez Twórcę gier.
5. Wartości z NFR-01 (m.in. 100 ms oraz parametry telefonu) są wartościami założonymi przez zespół, do potwierdzenia.
6. W jaki sposób System operacyjny urządzenia przekazuje plik wyeksportowanej gry do Modde? ADR-002 mówi tylko, że plik otwiera się w Modde bezpośrednio z komunikatora.
7. Termin „tryb odtwarzania” pochodzi z ADR-002 i nie ma go w słowniku; czy dodać go do słownika?
