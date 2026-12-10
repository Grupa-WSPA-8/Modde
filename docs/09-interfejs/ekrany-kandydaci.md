# Kandydaci na ekrany

**Wersja:** 0.1

Każdy krok „System wyświetla…” w scenariuszu przypadku użycia jest kandydatem na ekran, a dla przypadków użycia bez scenariusza szczegółowego ekran wynika z ich nazwy i wymagań z README.

| ID | Ekran | PU (krok) | Co widać na ekranie | Operacje (z operacje.md) |
|---|---|---|---|---|
| UI-01 | Start projektu gry | UC-01 (bez scenariusza szczegółowego; nazwa PU, FR-22, FR-20) | wybór między nowym projektem gry z pustą sceną a jednym z dwóch przykładowych projektów gry: grą z widokiem z góry lub prostą platformówką | utworzProjektGry, otworzPrzykladowyProjektGry |
| UI-02 | Wybór zapisanego projektu gry | UC-02 (bez scenariusza szczegółowego; nazwa PU, FR-16) | lista projektów gry zapisanych na urządzeniu Twórcy gier, z możliwością wybrania jednego z nich | wczytajProjektGry |
| UI-03 | Komunikat o niewczytanym projekcie gry | UC-02 (bez scenariusza szczegółowego; FR-23) | komunikat, że zapisany projekt gry nie daje się wczytać | wczytajProjektGry |
| UI-04 | Edytor sceny | UC-03 (bez scenariusza szczegółowego; nazwa PU, FR-08, FR-09) | scena z umieszczonymi obiektami gry i tłem, biblioteka grafik do wyboru grafiki obiektu lub tła | umiescObiektGry, wybierzGrafike |
| UI-05 | Edytor programu z klocków | UC-04 (kroki 1–6) | program z klocków wybranego obiektu gry, stały zestaw klocków do przeciągnięcia i upuszczenia, parametry klocków, lista zdarzeń do przypisania programu z klocków | dodajKlocek, ustawParametrKlocka, przypiszProgramDoZdarzenia |
| UI-06 | Uruchomiona gra w edytorze | UC-05 (kroki 2–5, 7); UC-04 (kroki 7–8) | scena z obiektami gry, aktualna wartość zmiennej wybranej przez Twórcę gier, przycisk „Stop”, reakcja obiektu gry na dotknięcie ekranu | uruchomGre, dotknijEkranu, zatrzymajGre |
| UI-07 | Komunikat o błędzie w programie z klocków | UC-05 (krok 2; wyjątek W1) | komunikat o błędzie ze wskazaniem klocka, którego błąd dotyczy | uruchomGre |
| UI-08 | Zapis projektu gry | UC-06 (bez scenariusza szczegółowego; nazwa PU, FR-15) | nazwa projektu gry i potwierdzenie zapisu na urządzeniu, bez prośby o konto użytkownika | zapiszProjektGry |
| UI-09 | Eksport gry | UC-07 (kroki 1 i 4) | wybrany projekt gry, wybór eksportu gry oraz informacja, że plik wyeksportowanej gry jest gotowy do przesłania | eksportujGre |
| UI-10 | Okno podpisu autora | UC-07 (krok 1; FR-26) | nieobowiązkowe pole podpisu autora, np. imię, ksywka lub numer z dziennika, wpisywane przed utworzeniem pliku wyeksportowanej gry | eksportujGre |
| UI-11 | Uruchomiona wyeksportowana gra | UC-08 (kroki 4–8) | scena z obiektami gry, aktualna wartość zmiennej wybranej przez Twórcę gier, brak możliwości zmiany programu z klocków, wybór wstrzymania gry | otworzWyeksportowanaGre, dotknijEkranu, wstrzymajGre |
| UI-12 | Podgląd programu z klocków wstrzymanej gry | UC-08 (scenariusz 8a, 8b); UC-09 (kroki 1–4) | program z klocków wstrzymanej gry tylko do odczytu, wybór powrotu do gry, wybór utworzenia remiksu; dla pliku wyeksportowanego przed zmianą CR-01 informacja, że podgląd jest niedostępny | wstrzymajGre, pokazProgramZKlockow, wznowGre |
| UI-13 | Remiks otwarty w edytorze | UC-09 (kroki 5–7) | nowy projekt gry będący kopią otrzymanej gry, z tym samym programem z klocków, który można zmieniać | utworzRemiks |
| UI-14 | Komunikat o niedostępnym remiksie | UC-09 (wyjątki W1, W2) | komunikat, że remiks nie powstał, bo na urządzeniu nie ma edytora Modde albo plik wyeksportowano przed zmianą CR-01 | utworzRemiks |

## Sprawdzenie

Każdy przypadek użycia od UC-01 do UC-09 ma co najmniej jeden ekran w tabeli, a każdy ekran ma co najmniej jedną operację z operacje.md.