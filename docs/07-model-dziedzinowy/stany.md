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

Przejścia z FR-12 i FR-13 są przejściami wewnętrznymi (pokazane w notatce na diagramie): nie zmieniają stanu, bo żaden dokument nie mówi, że po nich gra się zatrzymuje (zob. Otwarte kwestie).

## Decyzja projektowa

Stan „Wstrzymana” (pauza) odrzuciliśmy, bo żadne FR ani historyjka nie mówi o wstrzymaniu gry i wznowieniu jej od tego samego miejsca. Jedynym sposobem przerwania gry jest przycisk „Stop” (FR-11), po którym gra jest zatrzymana, a nie wstrzymana. Stan bez wymagania byłby podejrzany, dlatego dodamy go dopiero wtedy, gdy wymaga tego zmiana wymagań.

## Otwarte kwestie

1. W jakim stanie powinna zostać gra po użyciu przycisku „Stop”: czy wraca do stanu początkowego, czy zostaje w stanie, w którym ją zatrzymano (Q-02)?
2. Czy po wyświetleniu komunikatu o błędzie (FR-13) gra jest zatrzymywana, czy działa dalej? Dokumenty tego nie określają.
3. Czy po przerwaniu programu z klocków z pętlą, która się nie kończy (FR-12), gra działa dalej, czy jest zatrzymywana?
4. Jak kończy się gra uruchomiona przez Odbiorcę gry i czy Odbiorca gry może użyć przycisku „Stop”? UC-08 tego nie opisuje.
