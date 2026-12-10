# Diagram przepływu danych (DFD)

**Wersja:** 0.1

Diagram pokazuje, jakie dane przepływają między Modde, Twórcą gier, Odbiorcą gry i Komunikatorem oraz gdzie Modde je przechowuje, razem z remiksem ze zmiany CR-01.

## Poziom 0

```mermaid
flowchart LR
    T["Twórca gier"]
    O["Odbiorca gry"]
    K["Komunikator"]
    S0(("0. Modde"))

    T -->|dane projektu gry: wybór projektu gry, obiekty gry, klocki, zdarzenia, nazwa projektu gry, podpis autora| S0
    T -->|dane sterowania dotykowego| S0
    S0 -->|widok projektu gry, widok uruchomionej gry, komunikat o błędzie, potwierdzenie zapisu| T
    S0 -->|plik wyeksportowanej gry| T
    K -->|plik wyeksportowanej gry| S0
    O -->|dane sterowania dotykowego, wybór gry do remiksu| S0
    S0 -->|widok gry w trybie odtwarzania, program z klocków do podglądu| O
    S0 -->|remiks otwarty w edytorze| O
```

Komunikator nie odbiera danych od Modde: plik wyeksportowanej gry przesyła Twórca gier poza Modde (P-02.3), dlatego na poziomie 0 jest tylko przepływ z Komunikatora do Modde (FR-18, BR-04).

## Poziom 1

```mermaid
flowchart LR
    T["Twórca gier"]
    O["Odbiorca gry"]
    K["Komunikator"]

    P1(("1. Utwórz projekt gry"))
    P2(("2. Wczytaj projekt gry"))
    P3(("3. Zbuduj scenę gry"))
    P4(("4. Ułóż program z klocków"))
    P5(("5. Uruchom grę w edytorze"))
    P6(("6. Zapisz projekt gry"))
    P7(("7. Eksportuj grę"))
    P8(("8. Odtwórz wyeksportowaną grę"))
    P9(("9. Utwórz remiks"))

    D1[("D1 Projekty gry")]
    D2[("D2 Wyeksportowane gry")]
    D3[("D3 Zasoby wbudowane")]

    T -->|wybór nowego lub przykładowego projektu gry| P1
    D3 -->|przykładowy projekt gry| P1
    P1 -->|nowy projekt gry| P3

    T -->|wybór projektu gry| P2
    D1 -->|zapisany projekt gry| P2
    P2 -->|wczytany projekt gry| P3
    P2 -->|komunikat o błędzie wczytania| T

    T -->|obiekty gry, położenie, grafika obiektu, tło| P3
    P3 -->|projekt gry ze sceną| P4
    P3 -->|widok sceny| T

    T -->|klocki, parametry klocków, zdarzenie| P4
    P4 -->|widok programu z klocków| T
    P4 -->|projekt gry z programem z klocków| P5
    P4 -->|projekt gry z programem z klocków| P6
    P4 -->|projekt gry z programem z klocków| P7

    T -->|dane sterowania dotykowego| P5
    P5 -->|widok uruchomionej gry, wartość zmiennej, komunikat o błędzie| T

    T -->|nazwa projektu gry| P6
    P6 -->|zapisany projekt gry| D1
    P6 -->|potwierdzenie zapisu| T

    T -->|podpis autora| P7
    P7 -->|wyeksportowana gra z podpisem autora| D2
    P7 -->|plik wyeksportowanej gry| T

    K -->|plik wyeksportowanej gry| P8
    P8 -->|otrzymana wyeksportowana gra| D2
    D2 -->|zapisana wyeksportowana gra| P8
    O -->|dane sterowania dotykowego| P8
    P8 -->|widok gry w trybie odtwarzania, program z klocków do podglądu| O

    O -->|wybór gry do remiksu| P9
    D2 -->|wyeksportowana gra| P9
    P9 -->|remiks z odwołaniem do oryginału| D1
    P9 -->|remiks otwarty w edytorze| O
```

| Proces | PU | Wejście | Wyjście |
|---|---|---|---|
| 1. Utwórz projekt gry | UC-01 | wybór nowego lub przykładowego projektu gry, przykładowy projekt gry z D3 | nowy projekt gry (FR-22, FR-20) |
| 2. Wczytaj projekt gry | UC-02 | wybór projektu gry, zapisany projekt gry z D1 | wczytany projekt gry albo komunikat o błędzie wczytania (FR-16, FR-23) |
| 3. Zbuduj scenę gry | UC-03 | obiekty gry, położenie, grafika obiektu, tło | projekt gry ze sceną, widok sceny (FR-08, FR-09) |
| 4. Ułóż program z klocków | UC-04 | projekt gry ze sceną, klocki, parametry klocków, zdarzenie | projekt gry z programem z klocków, widok programu z klocków (FR-01–FR-07, BR-02, BR-05) |
| 5. Uruchom grę w edytorze | UC-05 | projekt gry z programem z klocków, dane sterowania dotykowego | widok uruchomionej gry, wartość zmiennej, komunikat o błędzie (FR-10–FR-14) |
| 6. Zapisz projekt gry | UC-06 | projekt gry z programem z klocków, nazwa projektu gry | zapisany projekt gry w D1, potwierdzenie zapisu (FR-15, BR-03) |
| 7. Eksportuj grę | UC-07 | projekt gry z programem z klocków, podpis autora | wyeksportowana gra z podpisem autora w D2, plik wyeksportowanej gry (FR-17, FR-26, FR-27, BR-08) |
| 8. Odtwórz wyeksportowaną grę | UC-08 | plik wyeksportowanej gry z Komunikatora, zapisana wyeksportowana gra z D2, dane sterowania dotykowego | widok gry w trybie odtwarzania, program z klocków do podglądu (FR-18, FR-19, FR-24, BR-01) |
| 9. Utwórz remiks | UC-09 | wybór gry do remiksu, wyeksportowana gra z D2 | remiks z odwołaniem do oryginału w D1, remiks otwarty w edytorze (FR-25, BR-07, CR-01) |

Uruchomiona gra nie jest magazynem: istnieje tylko w pamięci urządzenia w czasie gry i nie jest zapisywana (zob. erd.md), dlatego procesy 5 i 8 nie zapisują jej w żadnym magazynie. Plik wyeksportowanej gry, z którego powstał remiks, pozostaje w D2 bez zmian (BR-07).

## Magazyny a tabele

| Magazyn | Tabele (z erd.md) | Plik |
|---|---|---|
| D1 Projekty gry | `projekt_gry` i tabele w nim zagnieżdżone | plik projektu gry (ZIP + JSON) w pamięci urządzenia |
| D2 Wyeksportowane gry | `wyeksportowana_gra` | plik wyeksportowanej gry (osobne rozszerzenie, znacznik „tylko do odczytu”) |
| D3 Zasoby wbudowane | `projekt_gry` (przykładowe, tylko do odczytu) | przykładowe projekty gry dostarczane z aplikacją (UC-01, FR-20) |

## Sprawdzenie

Przepływy na granicy poziomu 1 (z Twórcą gier, Odbiorcą gry i Komunikatorem) są składowymi przepływów z poziomu 0, więc oba poziomy są zbilansowane. Każdy przypadek użycia UC-01–UC-09 ma na poziomie 1 swój proces, a każdy proces ma wejście i wyjście i łączy się z magazynem tylko przez siebie, nigdy bezpośrednio z terminatorem.
