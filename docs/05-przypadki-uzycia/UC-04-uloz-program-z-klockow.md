# UC-04: Ułóż program z klocków

| Pole | Wartość |
|---|---|
| ID | UC-04 |
| Nazwa | Ułóż program z klocków |
| Aktor główny | Twórca gier |
| Aktorzy pomocniczy | — |
| Wymagania | FR-01–FR-07 |
| Historyjki / proces | US-01, US-02, US-03; P-01.4, P-01.5 |
| Warunki początkowe | Otwarty projekt gry z obiektem gry w scenie. |
| Wyzwalacz | Twórca gier chce, aby obiekt gry w scenie wykonywał zasady gry, i zaczyna układać program z klocków. |

## Scenariusz główny

1. Twórca gier otwiera program z klocków obiektu gry znajdującego się w scenie.
2. Twórca gier dodaje do programu z klocków klocek ze stałego zestawu klocków metodą „przeciągnij i upuść”.
3. Twórca gier dodaje kolejne klocki ze stałego zestawu klocków, m.in. klocek zmiany zmiennej i klocek zmiany położenia obiektu gry, i łączy je w program z klocków.
4. Twórca gier ustawia parametry dodanych klocków, np. wartość, o jaką zmienia się zmienna.
5. Twórca gier przypisuje program z klocków do zdarzenia.
6. System przypisuje program z klocków do wskazanego zdarzenia.
7. Twórca gier uruchamia grę w edytorze.
8. System wykonuje program z klocków obiektu gry dopiero wtedy, gdy wystąpi zdarzenie, do którego go przypisano.

## Scenariusze alternatywne

**3a. Użycie warunku.** Twórca gier dodaje klocek warunku, który wykonuje wskazane klocki tylko wtedy, gdy sprawdzane pytanie ma odpowiedź twierdzącą (FR-04, US-02); scenariusz wraca do kroku 3.

**3b. Użycie pętli.** Twórca gier dodaje klocek pętli, który powtarza wskazane klocki określoną liczbę razy lub dopóki warunek jest spełniony (FR-05, US-03); scenariusz wraca do kroku 3.

**3c. Sprawdzenie kolizji.** Twórca gier dodaje klocek, który sprawdza, czy obiekt gry ma kolizję z obiektem gry wskazanego typu (FR-07); scenariusz wraca do kroku 3.

**5a. Przypisanie programu z klocków do innego zdarzenia.** Twórca gier przypisuje program z klocków do innego zdarzenia niż początkowo wybrane, spośród zdarzeń: początek gry, każda klatka, dotknięcie ekranu, kolizja, upływ czasu (FR-02); scenariusz przechodzi do kroku 6.

## Wyjątki

**W1. Próba dodania własnego klocka (krok 2 lub 3; P-01, W-04).** Twórca gier próbuje dodać do programu z klocków własny klocek spoza stałego zestawu klocków, a program z klocków nie zawiera własnego klocka (BR-02); Twórca gier układa program wyłącznie ze stałego zestawu klocków i wraca do kroku 2.

**W2. Program z klocków bez przypisanego zdarzenia (krok 7 lub 8; P-01, W-03).** Twórca gier uruchamia grę, a program z klocków nie jest przypisany do żadnego zdarzenia, więc obiekt gry nie wykonuje programu z klocków (BR-05); Twórca gier wraca do kroku 5 i przypisuje program z klocków do zdarzenia.

## Warunki końcowe

**Sukces:** program z klocków obiektu gry składa się wyłącznie z klocków ze stałego zestawu klocków i jest przypisany do zdarzenia, a obiekt gry wykonuje ten program po wystąpieniu tego zdarzenia.

**Niepowodzenie:** program z klocków nie jest przypisany do żadnego zdarzenia, a obiekt gry go nie wykonuje; program z klocków nie zawiera własnych klocków.

## Reguły biznesowe

| ID | Reguła | Wyjątek w scenariuszu |
|---|---|---|
| BR-02 | Twórca gier układa program wyłącznie ze stałego zestawu klocków i nie może dodawać własnych. | W1 |
| BR-05 | Obiekt gry wykonuje przypisany mu program z klocków dopiero wtedy, gdy wystąpi zdarzenie, do którego ten program przypisano. | W2 |

## Otwarte kwestie

1. Czy Silnik ma ostrzegać Twórcę gier, gdy program z klocków nie ma przypisanego zdarzenia (P-01, pytanie 6)? Obecnie BR-05 mówi tylko, że program się nie wykonuje.
2. Jak Silnik reaguje na próbę dodania własnego klocka, np. czy wyświetla komunikat? Dokumenty mówią tylko, że program z klocków nie zawiera własnego klocka (BR-02).
3. Czy jeden program z klocków można przypisać do kilku zdarzeń jednocześnie? FR-02 mówi o przypisaniu do „jednego ze zdarzeń”.
4. Jaki wymóg opisuje wyzwalacz tego przypadku użycia? Wyzwalacz P-01 dotyczy otwarcia aplikacji Modde, a nie rozpoczęcia układania programu z klocków.
