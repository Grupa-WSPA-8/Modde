# UC-07: Eksportuj grę

| Pole | Wartość |
|---|---|
| Aktor główny | Twórca gier |
| Aktorzy pomocniczy | System operacyjny urządzenia |
| Wymagania | FR-17, FR-26, FR-27, NFR-08, NFR-10, BR-08 |
| Historyjki / proces | US-08, US-13; P-02.1–P-02.3 |
| Warunki początkowe | Twórca gier ma zapisany projekt gry na urządzeniu. |
| Wyzwalacz | Twórca gier chce przekazać grę innej osobie. |

## Scenariusz główny

1. Twórca gier otwiera zapisany projekt gry i wybiera eksport gry (P-02.1).
2. Silnik tworzy plik wyeksportowanej gry z osobnym rozszerzeniem i znacznikiem „tylko do odczytu” (make-or-buy, FR-17).
3. System operacyjny urządzenia zapisuje plik wyeksportowanej gry na urządzeniu Twórcy gier (P-02.2).
4. Silnik pokazuje Twórcy gier, że plik wyeksportowanej gry jest gotowy.
5. Twórca gier przesyła plik Odbiorcy gry przez komunikator, poza Modde (P-02.3, NFR-10). Przypadek użycia kończy się.

## Scenariusze alternatywne

- **1a. Twórca gier rezygnuje z eksportu:** Twórca gier anuluje eksport przed krokiem 2. Plik wyeksportowanej gry nie powstaje, a projekt gry pozostaje bez zmian.
- **1b. Twórca gier wpisuje podpis autora:** Twórca gier wpisuje nieobowiązkowy podpis autora, np. imię lub numer z dziennika, przed utworzeniem pliku wyeksportowanej gry. Podpis jest zapisany tylko w pliku wyeksportowanej gry (FR-26, BR-08); scenariusz przechodzi do kroku 2.
- **1c. Twórca gier eksportuje remiks:** Twórca gier otwiera projekt gry utworzony jako remiks (UC-09) i wybiera eksport gry. Plik wyeksportowanej gry zawiera podpis nowego autora i dopisek „na podstawie gry: …” z podpisem autora oryginału (FR-27); scenariusz przechodzi do kroku 2.

## Wyjątki

- **2a. Program z klocków zawiera błąd:** Twórca gier eksportuje grę, w której program z klocków zawiera błąd. Reakcja Silnika nie jest ustalona (Q-12).
- **5a. Twórca gier chce przekazać grę inaczej niż jako plik (BR-04):** Silnik nie oferuje publikacji gry w sklepie z aplikacjami. Gra może zostać przekazana tylko jako plik wyeksportowanej gry.

## Warunki końcowe

- **Sukces:** Na urządzeniu Twórcy gier istnieje plik wyeksportowanej gry, który można przesłać Odbiorcy gry.
- **Niepowodzenie:** Plik wyeksportowanej gry nie powstaje, a zapisany projekt gry pozostaje bez zmian.

## Reguły biznesowe

- **BR-04:** Odbiorca gry otrzymuje wyeksportowaną grę od Twórcy gier jako plik, bez publikacji w sklepach z aplikacjami (wyjątek 5a).

## Otwarte kwestie

- **Q-12:** Co powinno się stać, gdy uczeń próbuje przekazać dalej grę, w której program zawiera błąd? (wyjątek 2a)
- **Q-13:** Co musi mieć na telefonie kolega, aby otworzyć grę wysłaną przez ucznia? (krok 5) **Zamknięte przez CR-01:** wyeksportowaną grę otwiera aplikacja Modde w trybie odtwarzania, a do grania Odbiorca gry nie korzysta z edytora (ADR-002).
