# Polityka danych

**Wersja:** 0.1 · **Powiązane:** BR-03, BR-06, BR-08, NFR-10, [schemat](schemat.md), [bezpieczeństwo](../06-architektura/bezpieczenstwo.md)

## Kategorie danych

| Kategoria | Dane (kolumny) | Cel | Podstawa przetwarzania | Retencja | Kto ma dostęp |
|---|---|---|---|---|---|
| Treść projektu gry | `projekt_gry` i tabele zagnieżdżone (sceny, obiekty gry, program z klocków, grafiki) | Tworzenie, zapisywanie i dalsza praca nad grą przez Twórcę gier. | Brak danych osobowych (BR-06). | Do usunięcia pliku projektu gry przez użytkownika. | Tylko użytkownik urządzenia, na którym zapisano plik (BR-03). |
| Wyeksportowana gra | `wyeksportowana_gra` | Przekazanie gry Odbiorcy gry do zagrania. | Brak danych osobowych (BR-06). | Do usunięcia pliku wyeksportowanej gry przez użytkownika. | Twórca gier oraz Odbiorca gry, któremu Twórca gier sam przesłał plik. |
| Podpis autora | `wyeksportowana_gra.podpis_autora`, `na_podstawie_gry` | Wskazanie autora gry oraz gry, z której powstał remiks. | Do potwierdzenia z IOD. | Do usunięcia pliku wyeksportowanej gry przez użytkownika. | Twórca gier oraz każdy, kto otrzyma plik wyeksportowanej gry. |

Podpis autora jest jedyną daną, która może wskazywać ucznia; jest nieobowiązkowy i wpisuje go sam Twórca gier (BR-08). Dane osobowe nie są zbierane (BR-06), a system nie wysyła żadnych danych poza urządzenie (NFR-10).

## Uwierzytelnianie i hasła

Modde nie ma kont użytkowników ani haseł (BR-03), więc nie stosuje hashowania haseł.

## Kopie zapasowe

System nie tworzy kopii zapasowych. Pliki projektu gry i wyeksportowanej gry są zapisywane lokalnie pod kontrolą użytkownika, na urządzeniu pracuje jeden użytkownik, a system nie przesyła plików. Kopię tworzy sam użytkownik, przenosząc plik (BR-03, P-03).

## Audyt zmian

System nie prowadzi audytu zmian. Pliki są lokalne i pod kontrolą użytkownika, na urządzeniu pracuje jeden użytkownik, a system nie przesyła danych (BR-03, NFR-10).

## Szyfrowanie

System nie szyfruje plików. Pliki są lokalne i pod kontrolą użytkownika, na urządzeniu pracuje jeden użytkownik, a system nie przesyła danych, więc nie ma transmisji do zabezpieczenia (BR-03, NFR-10).

## Usuwanie i anonimizacja

Dane znikają, gdy użytkownik usunie plik projektu gry lub plik wyeksportowanej gry; aplikacja nie przechowuje kopii. Podpisu autora w pliku wyeksportowanej gry, który został już wysłany innej osobie, nie da się wycofać (BR-08).

## Otwarte pytania

1. Jaka jest podstawa przetwarzania podpisu autora, gdy Twórcą gier jest niepełnoletni uczeń? Do potwierdzenia z IOD.
2. Co z urządzeniami szkolnymi współdzielonymi przez kilku uczniów, gdy inni uczniowie widzą pliki projektu gry na tym samym urządzeniu?
