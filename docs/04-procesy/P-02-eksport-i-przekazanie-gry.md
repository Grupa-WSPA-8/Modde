# P-02: Eksport i przekazanie gry (TO-BE)

**Wersja:** 0.1 · **Właściciel:** Temirlan · **Powiązane:** P-00 (AS-IS), P-01

## Cel procesu

Twórca gier przekazuje swoją grę innej osobie tak, aby Odbiorca gry mógł ją uruchomić i zagrać w nią na swoim telefonie, bez możliwości jej zmieniania i bez publikacji w sklepach z aplikacjami (N-11, N-12, BR-01, BR-04).

## Wyzwalacz (zdarzenie początkowe)

Twórca gier ma zapisany projekt gry i chce, aby inna osoba zagrała w jego grę na swoim telefonie (US-08).

## Uczestnicy (tory i pule)

- **Twórca gier** (tor) – eksportuje projekt gry i przesyła plik wyeksportowanej gry.
- **Silnik** (tor) – tworzy plik wyeksportowanej gry, a na telefonie Odbiorcy gry uruchamia grę i reaguje na dotknięcie ekranu.
- **Odbiorca gry** (tor) – otwiera otrzymany plik, uruchamia grę i steruje nią dotykiem.
- **Komunikator** (pula zewnętrzna, zwinięta) – przenosi plik między telefonami poza Silnikiem; jego działania nie opisujemy.

## Wyniki (zdarzenia końcowe)

- **Sukces:** Odbiorca gry uruchamia wyeksportowaną grę na swoim telefonie i steruje nią przez dotknięcie ekranu (FR-18, FR-19).
- **Gra nieuruchomiona:** plik wyeksportowanej gry nie otwiera się na telefonie Odbiorcy gry (zob. W-1).
- **Eksport gry z błędem:** wynik do ustalenia z klientem (zob. W-2, Q-12).

## Diagram

```mermaid
flowchart TD
    subgraph TW["Twórca gier"]
        A0(["Start: Twórca gier chce przekazać grę"])
        A1["P-02.1 Eksport projektu gry"]
        A3["P-02.3 Przesłanie pliku przez komunikator"]
    end
    subgraph SI["Silnik"]
        S2["P-02.2 Utworzenie pliku wyeksportowanej gry"]
        S5["P-02.5 Uruchomienie gry"]
        S7["P-02.7 Reakcja gry na dotknięcie ekranu"]
    end
    KOM[["Komunikator (pula zewnętrzna)"]]
    subgraph OD["Odbiorca gry"]
        O4["P-02.4 Otwarcie pliku wyeksportowanej gry"]
        G1{"Czy plik się otwiera?"}
        O6["P-02.6 Sterowanie dotykowe"]
        E1(["Koniec: Odbiorca gry gra w grę"])
        E2(["Koniec: gra nieuruchomiona"])
    end
    A0 --> A1 --> S2 --> A3
    A3 -.->|plik| KOM
    KOM -.->|plik| O4
    O4 --> G1
    G1 -->|tak| S5
    G1 -->|nie| E2
    S5 --> O6 --> S7 --> E1
```

## Kroki

| Krok | Tor | Typ zadania | Opis | Wymagania |
|---|---|---|---|---|
| P-02.1 | Twórca gier | użytkownika | Twórca gier wybiera eksport zapisanego projektu gry i może wpisać nieobowiązkowy podpis autora. | FR-17, FR-26, BR-08, US-08 |
| P-02.2 | Silnik | usługi | Silnik tworzy plik wyeksportowanej gry na urządzeniu Twórcy gier i zapisuje w nim podpis autora, a przy remiksie także „na podstawie gry: …”. | FR-17, FR-27, BR-04 |
| P-02.3 | Twórca gier | ręczne | Twórca gier przesyła plik wyeksportowanej gry Odbiorcy gry przez komunikator, poza Silnikiem. | BR-04, NFR-10, US-08 |
| P-02.4 | Odbiorca gry | użytkownika | Odbiorca gry otwiera otrzymany plik wyeksportowanej gry na swoim telefonie. | FR-18, NFR-08, US-09 |
| P-02.5 | Silnik | usługi | Silnik uruchamia wyeksportowaną grę bez możliwości zmiany programu z klocków. | FR-18, FR-24, BR-01, BR-04 |
| P-02.6 | Odbiorca gry | użytkownika | Odbiorca gry steruje grą przez sterowanie dotykowe. | FR-19 |
| P-02.7 | Silnik | usługi | Silnik pokazuje reakcję obiektu gry na dotknięcie ekranu oraz aktualny wynik. | FR-19, FR-14, NFR-01 |
| P-02.8 | Odbiorca gry | użytkownika | Odbiorca gry wstrzymuje grę i ogląda program z klocków. | FR-24, BR-01 |

## Wyjątki i ścieżki alternatywne

| ID | Przy kroku | Sytuacja | Co się dzieje | Wymagania |
|---|---|---|---|---|
| W-1 | P-02.4 | Plik wyeksportowanej gry nie otwiera się na innym telefonie. | Gra nie zostaje uruchomiona. | NFR-08 (Q-13 zamknięte w CR-01) |
| W-2 | P-02.1 | Twórca gier eksportuje grę, w której program z klocków zawiera błąd. | Nie wiadomo, czy Silnik pozwala na eksport takiej gry (zob. Q-12). | brak — pytanie do klienta (Q-12) |
| W-3 | P-02.5 | Odbiorca gry próbuje zmienić program z klocków otrzymanej gry. | Silnik nie pozwala na zmianę oryginału; Odbiorca gry może po wstrzymaniu podejrzeć program z klocków i utworzyć remiks, a gra pozostaje taka, jaką przygotował Twórca gier. | BR-01, FR-24, FR-25, US-09 |
| W-4 | P-02.5 | Plik wyeksportowany przed zmianą CR-01. | Gra otwiera się bez podglądu programu z klocków i bez podpisu autora. | CR-01, ADR-004 |

## Zmiany względem AS-IS

| Krok w P-00 | Stan obecny (AS-IS) | Zmiana w TO-BE |
|---|---|---|
| 7. Próba dokończenia pracy w domu | Uczeń wysyła plik pocztą lub komunikatorem, a plik często nie otwiera się tak, jak powinien (N-10, N-11). | P-02 przekazuje tylko wyeksportowaną grę do zagrania. Dalsza praca nad projektem gry na innym urządzeniu jest opisana w P-03. |
| 8. Pokazanie pracy koledze lub rodzinie | Uczeń woła kolegów do swojego ekranu albo wysyła plik, który nie zawsze się otwiera; kolega nie wie, co jest jego postacią (N-11, N-12). | Twórca gier przesyła plik wyeksportowanej gry, a Odbiorca gry uruchamia ją na swoim telefonie (FR-18, NFR-08) i od razu steruje nią przez dotknięcie ekranu (FR-19). |
| 9. Zbieranie gotowych projektów | Nauczyciel zbiera projekty na pendrive'ach lub przez pocztę, część prac się gubi lub nie otwiera. | P-02 nie zmienia sposobu zbierania prac. Czy Nauczyciel ma otrzymywać wyeksportowaną grę tą samą drogą: — (zbieranie prac przez Nauczyciela jest poza zakresem projektu, karta projektu „Zakres OUT”: panel nauczyciela i zarządzanie klasą). |

## Otwarte pytania

| Nr | Pytanie | Powiązanie |
|---|---|---|
| Q-12 | Co powinno się stać, gdy uczeń próbuje przekazać dalej grę, w której program zawiera błąd? (US-08) | W-2, P-02.1 |
| Q-13 | Co musi mieć na telefonie kolega, aby otworzyć grę wysłaną przez ucznia? (US-09) Zamknięte (CR-01: do grania edytor Modde nie jest potrzebny, do remiksu jest potrzebny). | W-1, P-02.4 |
