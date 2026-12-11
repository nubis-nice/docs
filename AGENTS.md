# Instrukcje projektu dokumentacji

## O projekcie

- Witryna dokumentacji zbudowana na [Mintlify](https://mintlify.com).
- Strony to pliki MDX z frontmatterem YAML (`title`, `description`).
- Konfiguracja strony znajduje się w `docs.json`.
- System opisywany w dokumentacji: planer Drawa Kayak (React/Vite/MapLibre, osadzony w WordPressie) oraz platforma Kajaks (`kajaks_v2/platform`: Fastify, Zod, PostgreSQL/PGlite, React).

## Język i słownictwo

- Pisz po polsku, ton produktowy: aktywnie, zwięźle, bez lania wody i bez języka marketingowego.
- Stosuj spójne określenia: **planer** lub **layout** dla frontendu Drawa Kayak, **platforma Kajaks** dla backendu i portalu, **portal** dla panelu organizatora i `/guest`, **wycena** dla `quote`, **rezerwacja** dla `booking`, **przydział** dla `allocation`, **dostępność** dla `availability`, **map-access** dla endpointu ograniczeń mapy w wtyczce, **grosze** dla kwot `*_cents`.
- Nagłówki pisz stylem sentence case. Bloki kodu zawsze z językiem (```bash, ```json).
- Odnośniki wewnętrzne są ścieżkami od roota bez rozszerzeń: `/quickstart`, `/architecture`.

## Zasady treści

- Nie dokumentuj domyślnie wewnętrznych endpointów, danych logowania, hostów produkcyjnych ani sekretów — opisuj kontrakty publiczne i zachowanie produktu.
- Nie umieszczaj danych testowych klientów ani prawdziwych danych osobowych.
- Nie deklaruj gotowości produkcyjnej ani wdrożenia, dopóki nie nastąpiło — gałęzie integracyjne opisuje `architecture.mdx`.
- Nowe strony dodawaj do `navigation.groups` w `docs.json`, inaczej nie pojawią się w sidebarze.
- Przed istotną pracą nad treścią sprawdź `AGENTS.md` i `README.md` w repozytorium drawa-kayak.

## Walidacja

```bash
npx --yes mint@4.3.165 validate
npx --yes mint@4.3.165 broken-links --check-redirects
```

Bieżące wytyczne Mintlify: `npx mint@latest instructions`. Edycje wykonuj lokalnie w plikach; publikacja następuje wyłącznie przez repozytorium Git.
