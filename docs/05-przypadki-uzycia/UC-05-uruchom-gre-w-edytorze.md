# UC-05: Uruchom grę w edytorze

| Pole | Wartość |
|---|---|
| ID | UC-05 |
| Nazwa | Uruchom grę w edytorze |
| Aktor główny | Twórca gier |
| Aktorzy pomocniczy | — |
| Wymagania | FR-10, FR-11, FR-12, FR-13, FR-14, NFR-03, NFR-06 |
| Historyjki / proces | US-05, US-06; P-01.6–P-01.11 |
| Warunki początkowe | Twórca gier ma otwarty projekt gry z obiektem gry w scenie, a obiekt gry ma program z klocków przypisany do zdarzenia. |
| Wyzwalacz | Twórca gier chce zobaczyć, jak program z klocków działa w prawdziwej grze, i uruchamia grę w edytorze. |

## Scenariusz główny

1. Twórca gier uruchamia grę bezpośrednio w edytorze (P-01.6, FR-10).
2. Silnik sprawdza program z klocków i wyświetla uruchomioną grę z obiektami gry w scenie (P-01.7, FR-10).
3. Silnik wyświetla w trakcie gry aktualną wartość zmiennej wybranej przez Twórcę gier, np. wynik (P-01.7, FR-14).
4. Twórca gier dotyka ekranu w uruchomionej grze, co wywołuje zdarzenie „dotknięcie ekranu” (P-01.8).
5. Obiekt gry wykonuje program z klocków przypisany do tego zdarzenia (P-01.9, BR-05).
6. Twórca gier naciska przycisk „Stop” (P-01.10, FR-11).
7. Silnik zatrzymuje grę nie później niż 1 sekundę po naciśnięciu przycisku „Stop” i zachowuje program z klocków bez zmian: liczba klocków jest równa liczbie sprzed uruchomienia gry, czyli 0 utraconych klocków (P-01.11, FR-11, NFR-03).

## Scenariusze alternatywne

**4a. Zdarzenie bez dotknięcia ekranu.** Program z klocków jest przypisany do zdarzenia „początek gry”, „każda klatka”, „kolizja” lub „upływ czasu” (P-01.5), więc zdarzenie występuje bez dotknięcia ekranu; scenariusz przechodzi do kroku 5.

**7a. Ponowne uruchomienie gry.** Po zatrzymaniu gry Twórca gier wraca do programu z klocków, zmienia go (P-01.4) i ponownie uruchamia grę w edytorze; scenariusz wraca do kroku 1.

## Wyjątki

**W1. Błąd w programie z klocków (krok 2; P-01, W-01).** Silnik wyświetla komunikat o błędzie ze wskazaniem klocka, którego błąd dotyczy, w ciągu 2 sekund od uruchomienia gry (FR-13, NFR-06); Twórca gier wraca do programu z klocków (P-01.4), poprawia go, a scenariusz wraca do kroku 1.

**W2. Pętla, która się nie kończy (krok 5; P-01, W-02).** Silnik przerywa wykonywanie programu z klocków, w którym pętla nie kończy się w ciągu jednej klatki, bez utraty projektu gry (FR-12); Twórca gier może też nacisnąć przycisk „Stop”, a gra zatrzymuje się nie później niż 1 sekundę po naciśnięciu przycisku, bez zmiany liczby klocków w programie z klocków (FR-11, NFR-03).

**W3. Program z klocków bez przypisanego zdarzenia (krok 5; P-01, W-03).** Obiekt gry nie wykonuje programu z klocków, bo nie wystąpiło zdarzenie, do którego go przypisano (BR-05); Twórca gier zatrzymuje grę przyciskiem „Stop”, wraca do programu z klocków i przypisuje go do zdarzenia (P-01.5), a scenariusz wraca do kroku 1.

## Warunki końcowe

**Sukces:** gra została uruchomiona w edytorze, obiekt gry wykonał program z klocków po wystąpieniu zdarzenia, a po naciśnięciu przycisku „Stop” gra jest zatrzymana i program z klocków zawiera tyle samo klocków co przed uruchomieniem gry (0 utraconych klocków, NFR-03).

**Niepowodzenie:** obiekt gry nie wykonał programu z klocków (błąd w programie z klocków, pętla, która się nie kończy, lub brak przypisanego zdarzenia), a Twórca gier wraca do programu z klocków; projekt gry nie zostaje utracony (FR-12).

## Reguły biznesowe

| ID | Reguła | Wyjątek w scenariuszu |
|---|---|---|
| BR-05 | Obiekt gry wykonuje przypisany mu program z klocków dopiero wtedy, gdy wystąpi zdarzenie, do którego ten program przypisano. | W3 |

## Otwarte kwestie

1. W jakim stanie powinna zostać gra po użyciu przycisku „Stop”: czy wraca do stanu początkowego, czy zostaje w stanie, w którym ją zatrzymano (Q-02)?
2. Czy po wyświetleniu komunikatu o błędzie (W1) gra jest zatrzymywana, czy działa dalej? Dokumenty tego nie określają.
3. Czy Silnik ma ostrzegać Twórcę gier, gdy program z klocków nie ma przypisanego zdarzenia (W3; P-01, pytanie 6)? Obecnie BR-05 mówi tylko, że program się nie wykonuje.
4. Wartości z NFR-03 (1 sekunda) i NFR-06 (2 sekundy) są wartościami założonymi przez zespół, do potwierdzenia.
