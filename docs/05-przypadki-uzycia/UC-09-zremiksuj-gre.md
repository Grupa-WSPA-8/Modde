# UC-09: Zremiksuj grę

| Pole                | Wartość                                                                                                                                               |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| ID                  | UC-09                                                                                                                                                 |
| Nazwa               | Zremiksuj grę                                                                                                                                         |
| Aktor główny        | Odbiorca gry                                                                                                                                          |
| Aktorzy pomocniczy  | System operacyjny urządzenia                                                                                                                          |
| Wymagania           | FR-24, FR-25, FR-27, BR-07                                                                                                                            |
| Historyjki / proces | US-12                                                                                                                                                 |
| Warunki początkowe  | Odbiorca gry uruchomił otrzymaną grę z pliku wyeksportowanej gry utworzonej po zmianie CR-01 i ma aplikację Modde (edytor jest jej częścią, ADR-002). |
| Wyzwalacz           | Odbiorca gry chce zobaczyć, jak gra jest zrobiona, i zrobić własną kopię do przerabiania.                                                             |

## Scenariusz główny

1. Odbiorca gry wstrzymuje uruchomioną grę.
2. System pokazuje Odbiorcy gry program z klocków wstrzymanej gry (FR-24).
3. Odbiorca gry ogląda program z klocków, bez możliwości jego zmiany (BR-01).
4. Odbiorca gry wybiera utworzenie remiksu.
5. System tworzy nowy projekt gry jako kopię otrzymanej gry (FR-25).
6. System operacyjny urządzenia zapisuje nowy projekt gry na urządzeniu Odbiorcy gry (BR-03).
7. System otwiera nowy projekt gry w edytorze (FR-25).
8. Plik wyeksportowanej gry, z której powstał remiks, pozostaje bez zmian (BR-07). Przypadek użycia kończy się.

## Scenariusze alternatywne

**3a. Odbiorca gry rezygnuje z remiksu.** Odbiorca gry nie wybiera utworzenia remiksu i wznawia wstrzymaną grę; nowy projekt gry nie powstaje, a scenariusz wraca do przypadku użycia UC-08.

**8a. Ponowny eksport remiksu.** Odbiorca gry, który jako Twórca gier przerobił remiks, eksportuje go (UC-07), wpisując nieobowiązkowy podpis nowego autora. Plik wyeksportowanej gry zawiera podpis nowego autora i dopisek „na podstawie gry: …” z podpisem autora oryginału (FR-26, FR-27).

## Wyjątki

**W1. Brak edytora Modde na urządzeniu (krok 4).** Nie występuje: edytor jest częścią aplikacji Modde, którą Odbiorca gry ma już do grania (ADR-002).

**W2. Plik wyeksportowany przed zmianą CR-01 (kroki 2–4).** Otrzymana gra pochodzi z pliku wyeksportowanego przed zmianą CR-01, który nie ma podglądu klocków; remiks jest niedostępny, a Odbiorca gry może dalej tylko grać w otrzymaną grę (UC-08).

## Warunki końcowe

**Sukces:** na urządzeniu Odbiorcy gry istnieje nowy projekt gry będący kopią otrzymanej gry, otwarty w edytorze, a plik wyeksportowanej gry, z którego powstał, pozostaje bez zmian.

**Niepowodzenie:** nowy projekt gry nie powstaje, a plik wyeksportowanej gry i uruchomiona gra pozostają bez zmian.

## Reguły biznesowe

| ID | Reguła | Wyjątek w scenariuszu |
|---|---|---|
| BR-07 | Remiks powstaje jako kopia, a oryginał autora pozostaje nietknięty. | W1, W2 |
| BR-08 | Podpis autora jest nieobowiązkowy. | 8a |

## Otwarte kwestie

1. Wariant, w którym autor może zabronić remiksu swojej gry, jest poza zakresem tego przypadku użycia.
2. Co ma zawierać dopisek „na podstawie gry: …”, gdy autor oryginału nie wpisał podpisu? **Zamknięte:** dopisek zawiera wtedy tylko nazwę gry, np. „na podstawie gry: Las” (schemat.md, `na_podstawie_gry`).
3. Co musi mieć na telefonie kolega, aby otworzyć grę wysłaną przez ucznia (Q-13)? **Zamknięte (ADR-002):** Odbiorca gry ma aplikację Modde; do grania otwiera grę w trybie odtwarzania, a do remiksu korzysta z edytora, który jest częścią tej samej aplikacji.