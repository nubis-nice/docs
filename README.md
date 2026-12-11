# Dokumentacja Slavic Adventure Booking

Strona dokumentacji Mintlify dla systemu Slavic Adventure Booking: planer Drawa Kayak osadzony w WordPressie oraz platforma rezerwacyjna Kajaks.

## Zawartość

- `docs.json` — konfiguracja strony (nazwa, kolory, nawigacja).
- `index.mdx` — wprowadzenie i status projektu.
- `quickstart.mdx` — lokalne uruchomienie planera z platformą Kajaks.
- `architecture.mdx` — przepływ rezerwacji, reguły gałęzi integracyjnych i planowane prace.

## Praca lokalna

Wymagany Node.js 20.17+ (sprawdzano na 24). Nie ma globalnej instalacji Mint — użyj `npx`:

```bash
npx --yes mint@4.3.165 dev --no-open --port 3000
npx --yes mint@4.3.165 validate
npx --yes mint@4.3.165 broken-links --check-redirects
```

Podgląd działa pod `http://localhost:3000`. GitHub Actions uruchamia walidację i kontrolę linków dla pull requestów oraz po zmianach na `main`.

## Publikacja

Mintlify czyta katalog główny repozytorium `nubis-nice/docs` z gałęzi `main`. Publikacja następuje po przekazaniu zmian na tę gałąź; uruchomienie lokalnych kontroli nie publikuje strony. Nie jest potrzebny osobny workflow wdrożeniowy.

## Zasady treści

- Piszesz po polsku, ton produktowy: zwięźle, konkretnie, bez języka marketingowego.
- Nie dokumentujesz danych testowych klientów, wewnętrznych endpointów ani sekretów.
- Nie deklarujesz gotowości produkcyjnej — gałęzie integracyjne mają stan opisany w `architecture.mdx`.

## Pomoc dla agentów

```bash
npx skills add https://mintlify.com/docs
```

Ta komenda instaluje skill Mintlify dla skonfigurowanych narzędzi AI. Bieżące wytyczne Mintlify pobierzesz przez `npx mint@latest instructions`.
