# Model dziedzinowy — diagram stanów

**Wersja:** 0.1

## Uruchomiona gra

Kluczowy obiekt z cyklem życia: gra uruchomiona przez Twórcę gier w edytorze (UC-05) albo przez Odbiorcę gry z pliku wyeksportowanej gry (UC-08).

```mermaid
stateDiagram-v2
    [*] --> Uruchomiona : uruchomienie w edytorze (FR-10)
    [*] --> Uruchomiona : uruchomienie wyeksportowanej gry [plik się otwiera] (FR-18)
    note right of Uruchomiona
        Przejścia wewnętrzne (bez zmiany stanu):
        przerwanie programu z klocków [pętla nie kończy się w ciągu jednej klatki] (FR-12),
        komunikat o błędzie [błąd w programie z klocków] (FR-13)
    end note
    Uruchomiona --> Zatrzymana : naciśnięcie przycisku „Stop” (FR-11, NFR-03)
    Zatrzymana --> Uruchomiona : ponowne uruchomienie w edytorze (FR-10)
    Zatrzymana --> [*] : powrót do programu z klocków
    Uruchomiona --> Wstrzymana : wstrzymanie wyeksportowanej gry [tryb odtwarzania] (US-11, FR-24)
    Wstrzymana --> Uruchomiona : powrót do gry (US-11)
    Wstrzymana --> [*] : utworzenie remiksu (FR-25, UC-09)
    note right of Wstrzymana
        Podgląd programu z klocków
        bez możliwości zmiany (BR-01)
    end note
```

| Z | Do | Zdarzenie | Warunek | Kto / co | Wymaganie |
|---|---|---|---|---|---|
| — | Uruchomiona | uruchomienie gry w edytorze | — | Twórca gier | FR-10, UC-05 (krok 1), P-01.6 |
| — | Uruchomiona | uruchomienie wyeksportowanej gry | plik wyeksportowanej gry się otwiera | Odbiorca gry | FR-18, UC-08 (kroki 1–4), BR-01, BR-04 |
| Uruchomiona | Uruchomiona | przerwanie wykonywania programu z klocków | pętla nie kończy się w ciągu jednej klatki | Silnik | FR-12, UC-05 (W2) |
| Uruchomiona | Uruchomiona | wyświetlenie komunikatu o błędzie ze wskazaniem klocka | błąd w programie z klocków | Silnik | FR-13, NFR-06, UC-05 (W1) |
| Uruchomiona | Zatrzymana | naciśnięcie przycisku „Stop” | — | Twórca gier | FR-11, NFR-03, UC-05 (kroki 6–7), P-01.10, P-01.11 |
| Zatrzymana | Uruchomiona | ponowne uruchomienie gry w edytorze | — | Twórca gier | FR-10, UC-05 (7a) |
| Zatrzymana | — | powrót do programu z klocków | — | Twórca gier | UC-05 (7a), P-01.4 |
| Uruchomiona | Wstrzymana | wstrzymanie wyeksportowanej gry | gra uruchomiona w trybie odtwarzania | Odbiorca gry | US-11, FR-24, BR-01, CR-01 |
| Wstrzymana | Uruchomiona | powrót do gry | — | Odbiorca gry | US-11, CR-01 |
| Wstrzymana | — | utworzenie remiksu | Odbiorca gry ma edytor Modde | Odbiorca gry | FR-25, BR-07, UC-09, CR-01 |

Przejścia z FR-12 i FR-13 są przejściami wewnętrznymi (pokazane w notatce na diagramie): nie zmieniają stanu, bo żaden dokument nie mówi, że po nich gra się zatrzymuje (zob. Otwarte kwestie).

## Decyzja projektowa

Stan „Wstrzymana” (pauza) wcześniej odrzuciliśmy, bo żadne FR ani historyjka nie mówiły o wstrzymaniu gry i wznowieniu jej od tego samego miejsca, a stan bez wymagania byłby podejrzany. Zmiana CR-01 wprowadziła takie wymaganie: Odbiorca gry wstrzymuje wyeksportowaną grę, aby podejrzeć jej program z klocków, i wraca do gry od miejsca wstrzymania (FR-24, US-11). Dlatego dodaliśmy stan „Wstrzymana”, ale tylko dla wyeksportowanej gry w trybie odtwarzania. W edytorze nadal jedynym sposobem przerwania gry jest przycisk „Stop” (FR-11), po którym gra jest zatrzymana, a nie wstrzymana.

## Otwarte kwestie

1. W jakim stanie powinna zostać gra po użyciu przycisku „Stop”: czy wraca do stanu początkowego, czy zostaje w stanie, w którym ją zatrzymano (Q-02)?
2. Czy po wyświetleniu komunikatu o błędzie (FR-13) gra jest zatrzymywana, czy działa dalej? Dokumenty tego nie określają.
3. Czy po przerwaniu programu z klocków z pętlą, która się nie kończy (FR-12), gra działa dalej, czy jest zatrzymywana?
4. Jak kończy się gra uruchomiona przez Odbiorcę gry i czy Odbiorca gry może użyć przycisku „Stop”? UC-08 tego nie opisuje.
