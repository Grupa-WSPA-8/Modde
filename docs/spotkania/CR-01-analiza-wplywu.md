# CR-01 — analiza wpływu

**Data rejestracji:** 2026-12-06
**Zgłaszający:** nauczyciel informatyki ze szkoły pilotażowej (klient)
**Powiązane zgłoszenie:** Issue `CR-01: Podgląd klocków, remiks i podpis autora wyeksportowanej gry` (etykieta `zmiana`, kamień milowy `M2`)
**Status:** przyjęta po negocjacji

**Zmiana:** Wprowadzenie możliwości podglądu programu z klocków wyeksportowanej gry po jej wstrzymaniu, utworzenia edytowalnej kopii (remiksu) w edytorze bez naruszania oryginału oraz dodawania nieobowiązkowego podpisu autora i odwołania do gry źródłowej przy eksporcie.

**Punkt wyjścia w macierzy:** BR-01, FR-17, FR-18, UC-07, UC-08.

## Opis zgłoszonej zmiany

**Treść zmiany w języku klienta:**
> „Uczniowie wysyłają sobie gry i to działa. Tylko że kolega widzi samą grę i nie ma pojęcia, jak ona jest zrobiona, a przecież o to chodzi w nauce. Chcę, żeby ten, kto dostał grę, mógł zajrzeć do jej klocków i zrobić sobie własną kopię do przerabiania, taki remiks. Oryginał autora ma zostać nietknięty. I żeby w grze było widać, kto ją zrobił, bo uczniowie oddają mi gry jako pracę domową i muszę wiedzieć, czyja jest która.”

**Uzasadnienie biznesowe:**
- uczniowie najszybciej uczą się z cudzych przykładów (N-01, N-05);
- obecnie wyeksportowana gra działa dla Odbiorcy gry bez wglądu w jej program z klocków;
- nauczyciel zbiera prace domowe jako pliki wyeksportowanej gry i potrzebuje sposobu na rozpoznanie ich autorów.

## Pytania do klienta

| Pytanie | Odpowiedź klienta |
|---|---|
| **Kontrolne:** „Kto zrobił grę” to dane osobowe ucznia, często niepełnoletniego. Nasze BR-06 i NFR-10 mówią, że ich nie zbieramy. Co dokładnie ma być zapisane? | Wystarczy podpis, który uczeń wpisze sam przy eksporcie: imię, ksywka albo numer z dziennika. Podpis nie jest obowiązkowy. Nie wysyłamy go nigdzie, siedzi tylko w pliku. |
| **Kontrolne:** Co z grami wyeksportowanymi **przed** zmianą? Mają się dalej otwierać? | Tak, muszą się otwierać. Mogą być bez podglądu klocków i bez podpisu. |
| Czy Odbiorca musi mieć zainstalowany edytor Modde, żeby zrobić remiks? (Łączy się z otwartym Q-13.) | Do grania nie. Do remiksu tak, bo przerabianie to praca w edytorze. |
| Czy podgląd klocków jest możliwy w trakcie gry? | Grę trzeba wstrzymać, popatrzeć na klocki i wrócić do gry. |
| Czy remiks można znowu wyeksportować? Czyj wtedy jest? | Tak. W remiksie widać podpis nowego autora i dopisek „na podstawie gry: …” z podpisem oryginału. |
| Czy autor może zabronić remiksu? | Na razie wszystkie gry są otwarte (wariant z blokadą remiksu pozostaje poza zakresem do czasu ewentualnego zgłoszenia przez klienta). |

**Wpływ na otwarte kwestie i ryzyka:** Odpowiedź klienta „Do grania nie” jednoznacznie zamyka otwarte pytanie **Q-13** (*„Co musi mieć na telefonie kolega, aby otworzyć grę wysłaną przez ucznia?”*), a wraz z nim zamyka powiązane ryzyko **R-07** w rejestrze ryzyk (`docs/13-ryzyka.md`).

## Analiza wpływu po macierzy śledzenia

| Artefakt | Element | Rodzaj zmiany | Właściciel |
|---|---|---|---|
| `docs/03-wymagania.md` | `BR-01` — zmiana brzmienia reguły: Odbiorca gry nie modyfikuje pliku oryginału w trybie odtwarzania, ale po wstrzymaniu gry może podejrzeć program z klocków oraz utworzyć w edytorze własną kopię (remiks), pozostawiając oryginał nietknięty | zmiana | Temirlan |
| `docs/03-wymagania.md` | `FR-24` (podgląd programu z klocków po wstrzymaniu wyeksportowanej gry), `FR-25` (utworzenie remiksu jako edytowalnej kopii projektu gry w edytorze), `FR-26` (dobrowolny podpis autora przy eksporcie), `FR-27` (dopisek „na podstawie gry: …” z podpisem oryginału przy eksporcie remiksu) | nowy | Daryna M. |
| `docs/03-wymagania.md` | `BR-07` (remiks stanowi niezależną kopię i nie zmienia pliku źródłowego), `BR-08` (podpis autora przy eksporcie jest nieobowiązkowy) | nowy | Temirlan |
| `docs/03-wymagania.md` | `US-11` (podgląd programu z klocków po wstrzymaniu gry), `US-12` (utworzenie remiksu wyeksportowanej gry w edytorze), `US-13` (dodanie podpisu autora i oznaczenia oryginału przy eksporcie) | nowy | Daryna M. |
| `docs/03-wymagania.md` | `BR-06` oraz `NFR-10` — weryfikacja zgodności: podpis autora wpisuje uczeń dobrowolnie, pole jest nieobowiązkowe i pozostaje wyłącznie lokalnie w pliku gry bez wysyłania poza urządzenie | sprawdzenie | Temirlan |
| `docs/03-wymagania.md` | `Q-13` — zamknięcie pytania otwartego po odpowiedzi klienta („do grania nie, do remiksu tak — wymagany jest edytor Modde”) | zmiana | Temirlan |
| `docs/02-slownik.md` | Nowe terminy `Remiks` oraz `Podpis autora` (definicje, synonimy, przykłady, powiązania); aktualizacja powiązań w terminach `Wyeksportowana gra` i `Odbiorca gry` | nowy | Daryna M. |
| `docs/04-procesy/P-02-eksport-i-przekazanie-gry.md` | Kroki `P-02.1`, `P-02.2`, `P-02.5`, wyjątek `W-3` oraz `Q-13` — uwzględnienie dobrowolnego podpisu autora przy eksporcie, zapisu odwołania do oryginału, wstrzymania gry w celu podglądu programu z klocków oraz przejścia do edytora w celu utworzenia remiksu | zmiana | Temirlan |
| `docs/05-przypadki-uzycia/UC-07-eksportuj-gre.md` | Wpisanie nieobowiązkowego podpisu autora przy eksporcie (`FR-26`, `BR-08`) i eksport remiksu z dopiskiem „na podstawie gry: …” (`FR-27`) | zmiana | Daryna K. |
| `docs/05-przypadki-uzycia/UC-08-zagraj-w-otrzymana-gre.md` | Scenariusz główny, scenariusze alternatywne, wyjątek `W2`, reguła `BR-01` oraz `Q-13` — dodanie wstrzymania gry i podglądu programu z klocków, obsługa plików wyeksportowanych przed zmianą (bez podpisu i podglądu) oraz przekierowanie do utworzenia remiksu | zmiana | Temirlan |
| `docs/05-przypadki-uzycia/UC-09-zremiksuj-gre.md` | Nowy przypadek użycia `UC-09: Zremiksuj grę` — otwarcie wyeksportowanej gry w edytorze jako nowej kopii projektu gry z zachowaniem odwołania do autora oryginału, bez naruszania pliku źródłowego | nowy | Daryna K. |
| `docs/05-przypadki-uzycia/README.md` | Sekcja aktorów, tabela przypadków użycia (dopisanie `UC-09`) oraz mapowanie historyjek `US-11`–`US-13` | zmiana | Daryna K. |
| `docs/05-przypadki-uzycia/diagram-pu.puml` i `diagram-pu.svg` | Diagram przypadków użycia — dodanie przypadku użycia `UC-09: Zremiksuj grę` i relacji z aktorem | zmiana | Daryna K. |
| `docs/07-model-dziedzinowy/` (`klasy.md`, `stany.md`, `sekwencje.md`, `operacje.md`) | Klasy (atrybuty podpisu autora i odwołania do gry źródłowej w klasie `Wyeksportowana gra`), diagram stanów (dodanie stanu `Wstrzymana` dla uruchomionej gry), diagramy sekwencji oraz operacje (podgląd klocków, utworzenie remiksu) | zmiana | Daryna K. (klasy), Daryna M. (stany i sekwencje), Bekzhigit (operacje) |
| `docs/06-architektura/kontenery.md` | Kontenery `Aplikacja Modde` i `Pliki projektu gry` — rozszerzenie trybu odtwarzania o wstrzymanie gry i podgląd programu z klocków tylko do odczytu, akcję utworzenia kopii projektu gry w edytorze oraz zgodność wsteczną plików sprzed zmiany | zmiana | Arsenii |
| `contract/` | Specyfikacja formatu pliku wyeksportowanej gry — dodanie opcjonalnych pól podpisu autora i odwołania „na podstawie gry: …”, aktualizacja wersji formatu oraz reguły odczytu plików wcześniejszych wersji | przyszły (zajęcia 12) | Arsenii (zmiany w `contract/` najpierw omawiamy na czacie, zob. `TEAM.md`) |
| `docs/adr/ADR-004` | Nowy rekord decyzji architektonicznej `ADR-004` — struktura metadanych podpisu autora i pochodzenia remiksu w pliku wyeksportowanej gry oraz kompatybilność wsteczna plików wyeksportowanych przed zmianą | nowy | Arsenii |
| `docs/13-ryzyka.md` | Rejestr ryzyk — zamknięcie ryzyka `R-07` po odpowiedzi na `Q-13` oraz przegląd wpływu zmiany formatu pliku na ryzyka `R-03` i `R-09` | zmiana | Temirlan |
| `docs/macierz-sledzenia.md` | Aktualizacja powiązań dla `BR-01`, `FR-17`, `FR-18`, `UC-07`, `UC-08` oraz dodanie wierszy dla `FR-24`–`FR-27`, `BR-07`–`BR-08`, `US-11`–`US-13` i `UC-09` | zmiana | Arsenii |
| `CHANGELOG.md` | Wpis dokumentujący zarejestrowanie i przyjęcie zmiany wymagań `CR-01` wraz z zakresem zmienianych artefaktów | nowy | Bekzhigit |
| `docs/09-interfejs.md` | Widok trybu odtwarzania (przycisk wstrzymania gry, podgląd programu z klocków, przycisk remiksu) oraz pole podpisu autora w widoku eksportu | przyszły | Daryna K. |
| `docs/11-plan-testow.md` | Przypadki testowe akceptacyjne i regresyjne dla podglądu klocków po wstrzymaniu gry, tworzenia i ponownego eksportu remiksu, podpisu autora oraz otwierania plików sprzed zmiany | przyszły | Daryna M. |

**Szacowany koszt:** 17 artefaktów (14 artefaktów bieżących do utworzenia lub aktualizacji w dokumentacji oraz 3 artefakty przyszłe: `contract/`, `docs/09-interfejs.md` i `docs/11-plan-testow.md`).
## Decyzja

**Decyzja: przyjęta po negocjacji**

- **Przyjęty zakres (zgodny z odpowiedziami klienta):**
  - Odbiorca gry może wstrzymać wyeksportowaną grę w trybie odtwarzania, podejrzeć jej program z klocków (bez edycji w trakcie grania) i wrócić do rozgrywki.
  - Odbiorca gry posiadający edytor Modde może utworzyć własną, edytowalną kopię projektu gry (remiks) na podstawie wyeksportowanej gry, przy czym plik oryginału pozostaje nietknięty. Do samego uruchomienia i zagrania w wyeksportowaną grę edytor Modde nie jest wymagany (zamyka to pytanie `Q-13` oraz ryzyko `R-07`).
  - Twórca gier może przy eksporcie wpisać nieobowiązkowy podpis autora (np. imię, ksywkę lub numer z dziennika), który jest zapisywany wyłącznie lokalnie w pliku wyeksportowanej gry (zgodnie z `BR-06` i `NFR-10`).
  - Remiks można ponownie wyeksportować; plik wyeksportowanego remiksu zawiera podpis nowego autora oraz dopisek „na podstawie gry: …” z podpisem autora oryginału.
  - Gry wyeksportowane przed wprowadzeniem zmiany otwierają się i uruchamiają poprawnie bez podglądu klocków oraz bez podpisu autora.
- **Poza zakresem:** „Wariant trudniejszy” (możliwość zablokowania remiksu przez autora przy eksporcie za pomocą atrybutu `zezwolenieNaRemiks`) pozostaje poza zakresem obecnej zmiany do czasu ewentualnego formalnego zgłoszenia przez klienta.
- **Priorytet MoSCoW:** **Should** (realizuje potrzeby `N-01` i `N-05`, przy jednoczesnym zachowaniu bezpiecznego udziału wymagań `Must` w semestrze 2 zgodnie z reakcją na ryzyko `R-01`).
- **Kto zdecydował:** zespół projektowy (Arsenii Liapin, Bekzhigit Kuatbek, Daryna Melnyk, Daryna Kotiash, Temirlan Kalibekov) w uzgodnieniu z klientem (nauczycielem informatyki ze szkoły pilotażowej).
- **Data decyzji:** 2026-12-06.
- **Status zgłoszenia w repozytorium:** ten sam wpis decyzji zostaje umieszczony w sekcji „Decyzja” zgłoszenia Issue `CR-01: Podgląd klocków, remiks i podpis autora wyeksportowanej gry`, które pozostaje otwarte i zostanie zamknięte dopiero przez ostatni PR realizujący zmianę `CR-01`.
