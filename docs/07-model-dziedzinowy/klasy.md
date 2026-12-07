# Model dziedzinowy — klasy

**Wersja:** 0.1

## Kandydaci na klasy

|Kandydat|Decyzja|Uzasadnienie|
|---|---|---|
|Silnik|odrzucony|Pojęcie zbyt ogólne: oznacza całą aplikację Modde, czyli system, który modelujemy, a nie pojęcie, o którym system przechowuje dane.|
|Obiekt gry|klasa|Ma własne dane: grafikę obiektu, położenie x i y w scenie i własne zmienne (FR-06, FR-08); wykonuje przypisany program z klocków (BR-05).|
|Zdarzenie|klasa|Ma rodzaj (początek gry, każda klatka, dotknięcie ekranu, kolizja, upływ czasu) i przypisany program z klocków, który obiekt gry wykonuje dopiero po jego wystąpieniu (FR-02, BR-05).|
|Kolizja|atrybut (Zdarzenia)|Jedna z wartości rodzaju zdarzenia (FR-02); sprawdzenie kolizji klockiem (FR-07) to rodzaj klocka, a nie osobne dane.|
|Zmienna|klasa|Ma nazwę i wartość, którą Twórca gier zmienia klockiem i której wartość system wyświetla w trakcie gry (FR-03, FR-14).|
|Warunek|atrybut (Klocka)|Rodzaj klocka ze stałego zestawu klocków (FR-04, BR-02).|
|Twórca gier|odrzucony|Rola aktora: system nie przechowuje o nim danych, nie ma kont użytkowników i nie zbiera danych osobowych (BR-03, BR-06).|
|Odbiorca gry|odrzucony|Rola aktora: system nie przechowuje o nim danych, nie ma kont użytkowników i nie zbiera danych osobowych (BR-03, BR-06).|
|Klocek|klasa|Ma rodzaj ze stałego zestawu klocków i parametry, np. wartość, o jaką zmienia się zmienna (FR-01, BR-02, UC-04 krok 4).|
|Program z klocków|klasa|Układ połączonych klocków przypisany do zdarzenia; system go zapisuje, wykonuje i zachowuje bez zmian po zatrzymaniu gry (FR-02, FR-11, NFR-03).|
|Pętla|atrybut (Klocka)|Rodzaj klocka ze stałego zestawu klocków z parametrem liczby powtórzeń lub warunkiem (FR-05, BR-02).|
|Projekt gry|klasa|Ma nazwę, sceny, obiekty gry, program z klocków i ustawienia; system go tworzy, zapisuje i wczytuje (FR-15, FR-16, FR-22, BR-03).|
|Scena|klasa|Zawiera obiekty gry umieszczone przez Twórcę gier i ma tło (FR-08, FR-09).|
|Klatka|odrzucony|Element techniki: pojedynczy krok odświeżania gry, którego system nie przechowuje; „każda klatka” to wartość rodzaju zdarzenia (FR-02).|
|Sterowanie dotykowe|odrzucony|Element interfejsu: sposób interakcji z grą przez dotknięcie ekranu, który wywołuje zdarzenie (FR-19).|
|Wyeksportowana gra|klasa|Powstaje z projektu gry przy eksporcie, ma znacznik „tylko do odczytu” i jest uruchamiana przez Odbiorcę gry bez możliwości zmiany (FR-17, FR-18, BR-01, BR-04).|
|Postać|odrzucony|Rola obiektu gry w konkretnej grze: system przechowuje postać jako obiekt gry z grafiką obiektu, bez osobnych danych.|
|Tło|atrybut (Sceny)|Obraz sceny wybierany z biblioteki grafik (FR-09).|
|Grafika obiektu|atrybut (Obiektu gry)|Wygląd obiektu gry wybierany z biblioteki grafik; po jego zmianie zasady gry pozostają takie same (FR-09).|
|Biblioteka grafik|odrzucony|Element interfejsu lub techniki: gotowy zbiór obrazków dostarczany z aplikacją, z którego Twórca gier tylko wybiera grafikę obiektu lub tło (FR-09).|
|Uruchomiona gra|klasa|Ma cykl życia opisany w stany.md (stany „Uruchomiona” i „Zatrzymana”; FR-10, FR-11, FR-18).|
|przycisk „Stop”|odrzucony|Element interfejsu: naciśnięcie przycisku to zdarzenie zatrzymania uruchomionej gry (FR-11, NFR-03).|
|komunikat o błędzie|odrzucony|Wynik sprawdzenia: system wyświetla go po sprawdzeniu programu z klocków, ze wskazaniem klocka, i go nie przechowuje (FR-13, NFR-06).|
|edytor|odrzucony|Element techniki: moduł (komponent) Aplikacji Modde, a nie pojęcie dziedziny (kontenery.md, ADR-002).|
|plik|odrzucony|Element techniki: forma zapisu projektu gry lub wyeksportowanej gry na urządzeniu (ZIP + JSON, kontenery.md).|
|Komunikator|odrzucony|System zewnętrzny: dostarcza plik wyeksportowanej gry Odbiorcy gry poza Modde (BR-04, kontenery.md).|
|System operacyjny urządzenia|odrzucony|System zewnętrzny: zapisuje i udostępnia plik wyeksportowanej gry (UC-07 krok 3, kontenery.md).|

## Diagram klas

```mermaid
classDiagram
    direction LR

    class ProjektGry {
        nazwa : Tekst
        ustawienia : Tekst
    }
    class Scena {
        tło : Obraz
    }
    class ObiektGry {
        grafikaObiektu : Obraz
        położenieX : Liczba
        położenieY : Liczba
    }
    class Zmienna {
        nazwa : Tekst
        wartość : Liczba
    }
    class Zdarzenie {
        rodzaj : RodzajZdarzenia
    }
    class ProgramZKlockow
    class Klocek {
        rodzaj : RodzajKlocka
        parametry : Tekst
    }
    class WyeksportowanaGra {
        tylkoDoOdczytu : Tak lub nie
        podpisAutora : Tekst [0..1]
        naPodstawieGry : Tekst [0..1]
    }
    class UruchomionaGra {
        stan : StanGry
    }

    class RodzajZdarzenia {
        <<enumeration>>
        początekGry
        każdaKlatka
        dotknięcieEkranu
        kolizja
        upływCzasu
    }
    class RodzajKlocka {
        <<enumeration>>
        zmianaZmiennej
        zmianaPołożenia
        sprawdzenieKolizji
        warunek
        pętla
    }
    class StanGry {
        <<enumeration>>
        Uruchomiona
        Zatrzymana
        Wstrzymana
    }

    ProjektGry "1" *-- "1..*" Scena : składa się z
    Scena "1" *-- "0..*" ObiektGry : zawiera
    ObiektGry "1" --> "0..*" Zmienna : ma własne
    ObiektGry "1" --> "0..*" Zdarzenie : reaguje na
    Zdarzenie "1" --> "1" ProgramZKlockow : ma przypisany
    ProgramZKlockow "1" *-- "0..*" Klocek : składa się z
    WyeksportowanaGra "0..*" --> "1" ProjektGry : powstaje przy eksporcie z
    ProjektGry "0..*" --> "0..1" WyeksportowanaGra : powstał z
    UruchomionaGra "0..*" --> "0..1" ProjektGry : uruchomiona z edytora z
    UruchomionaGra "0..*" --> "0..1" WyeksportowanaGra : uruchomiona z

    note for WyeksportowanaGra "podpisAutora i naPodstawieGry są nieobowiązkowe (FR-26, FR-27, BR-08); gry wyeksportowane przed zmianą CR-01 nie mają żadnego z nich"
    note for UruchomionaGra "Uruchomiona gra pochodzi z dokładnie jednego źródła: z projektu gry albo z wyeksportowanej gry"
```

### Na co zwrócić uwagę

- **Dlaczego kompozycja:** Scena nie istnieje bez Projektu gry, Obiekt gry nie istnieje bez Sceny, a Klocek nie istnieje bez Programu z klocków. Po usunięciu całości znikają jej części, a nowy projekt gry zawsze zaczyna od pustej sceny (FR-22, FR-08, FR-01).
- **Dlaczego remiks to Projekt gry, a nie osobna klasa:** remiks to projekt gry, który Twórca gier może dalej zmieniać (słownik: Projekt gry), a nie nowy rodzaj danych. Odróżnia go tylko asocjacja „powstał z” o krotności 0..1 po stronie Wyeksportowanej gry: zwykły projekt nie ma oryginału, remiks ma jeden (FR-25, BR-07). Oryginał pozostaje nietknięty.
- **Dlaczego podpis i „na podstawie gry” są w Wyeksportowanej grze:** podpis wpisuje Twórca gier przy eksporcie i jest zapisany tylko w pliku, nie jest obowiązkowy, a stare gry otwierają się bez niego (FR-26, FR-27, BR-08, BR-06).
- **Dlaczego stan „Wstrzymana”:** zmiana CR-01 wymaga wstrzymania gry na czas podglądu klocków i powrotu do niej, więc stan, który odrzucono w stany.md, pojawia się w typie wyliczeniowym StanGry.