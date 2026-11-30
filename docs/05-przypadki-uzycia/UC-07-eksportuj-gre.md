# UC-07: Eksportuj grę

| Pole | Wartość |
|---|---|
| Aktor główny | Twórca gier |
| Aktorzy pomocniczy | System operacyjny urządzenia |
| Wymagania | FR-17, NFR-08, NFR-10 |
| Historyjki / proces | US-08; P-02.1–P-02.3 |
| Warunki początkowe | Twórca gier ma zapisany projekt gry. |
| Wyzwalacz | Twórca gier chce przekazać grę. |

## Scenariusz główny

1. Twórca gier wybiera eksport zapisanego projektu gry (P-02.1, US-08).
2. Silnik tworzy plik wyeksportowanej gry (P-02.2, FR-17). Plik ma osobne rozszerzenie i znacznik „tylko do odczytu”, aby Odbiorca gry mógł grę tylko uruchomić, a nie zmienić (BR-01, BR-04). Taki osobny format jest kandydatem z dokumentu make-or-buy, a jego ostateczny kształt zależy od decyzji (zob. Otwarte kwestie).
3. System operacyjny urządzenia zapisuje plik wyeksportowanej gry na urządzeniu Twórcy gier.
4. Twórca gier przesyła plik wyeksportowanej gry przez komunikator (P-02.3, BR-04). Przesłanie pliku odbywa się poza Modde, a Silnik nie wysyła przy tym żadnych danych poza urządzenie (NFR-10).
5. Przesłanie pliku przez komunikator jest poza Modde i kończy przypadek użycia.

## Scenariusze alternatywne

**A1. Twórca gier rezygnuje z eksportu** (przy kroku 1)

1. Twórca gier rezygnuje z eksportu, zanim Silnik utworzy plik wyeksportowanej gry.
2. Plik wyeksportowanej gry nie powstaje, a projekt gry pozostaje zapisany bez zmian.
3. Przypadek użycia kończy się bez wyniku.

**A2. Twórca gier nie przesyła pliku** (przy kroku 4)

1. Twórca gier nie przesyła pliku Odbiorcy gry.
2. Plik wyeksportowanej gry pozostaje zapisany na urządzeniu Twórcy gier.
3. Przypadek użycia kończy się na kroku 3.

## Wyjątki

**E1. Eksport gry z błędem w programie z klocków** (przy kroku 1; P-02, W-2)

- Twórca gier eksportuje grę, w której program z klocków zawiera błąd.
- Nie wiadomo, czy Silnik pozwala na eksport takiej gry. Zachowanie Silnika jest do ustalenia z klientem (Q-12).

**E2. Przekazanie gry inaczej niż jako plik** (przy kroku 4; BR-04)

- Twórca gier chce przekazać grę w sposób inny niż plik, np. przez publikację w sklepie z aplikacjami.
- Modde przekazuje grę Odbiorcy gry wyłącznie jako plik wyeksportowanej gry, bez publikacji w sklepach z aplikacjami (BR-04).

**E3. Plik wyeksportowanej gry nie otwiera się na innym telefonie** (po kroku 5; P-02, W-1)

- Odbiorca gry nie może otworzyć otrzymanego pliku na swoim telefonie, a wymaganie NFR-08 zakłada 10 udanych uruchomień na 10 prób.
- Gra nie zostaje uruchomiona. Dalsze działanie Odbiorcy gry i Twórcy gier jest do ustalenia z klientem (Q-13).

## Warunki końcowe

- **Sukces:** na urządzeniu Twórcy gier jest zapisany plik wyeksportowanej gry, a projekt gry pozostaje zapisany. Twórca gier może przesłać plik Odbiorcy gry przez komunikator.
- **Rezygnacja (A1):** plik wyeksportowanej gry nie powstał, a projekt gry pozostał bez zmian.
- **Eksport gry z błędem (E1):** wynik do ustalenia z klientem (Q-12).

## Reguły biznesowe

- **BR-04:** Odbiorca gry otrzymuje wyeksportowaną grę od Twórcy gier jako plik, bez publikacji w sklepach z aplikacjami. Wyjątek: E2.

## Otwarte kwestie

- **Q-12:** Co powinno się stać, gdy uczeń próbuje przekazać dalej grę, w której program zawiera błąd? (US-08) Dotyczy wyjątku E1.
- **Q-13:** Co musi mieć na telefonie kolega, aby otworzyć grę wysłaną przez ucznia? (US-09) Dotyczy wyjątku E3.
- Format wyeksportowanej gry jest w dokumencie make-or-buy oznaczony jako „do decyzji”. Nie ustalono jeszcze, czy ma osobne rozszerzenie i znacznik „tylko do odczytu”, jak ma wyglądać nazwa pliku ani w którym miejscu na urządzeniu plik jest zapisywany. Rozstrzygnie to decyzja w ADR.