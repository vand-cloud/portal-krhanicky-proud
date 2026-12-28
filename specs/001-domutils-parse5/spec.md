# 001: Opravené verze domutils a parse5

Dráha: malá (řádky v `overrides` a lockfile, žádná změna kódu ani nastavení brány; stejná změna jako u ostatních webů studia 23. 12. 2026). Kontrolor ji přesto čte.
Datum: 2026-12-28

## Zadání

Zadání přišlo z jiné session (28. 12. 2026): „Odstraň hlášky high u `domutils` (GHSA-42h4-gpjh-8xhf, GHSA-67qx-9g9r-35qr) a `parse5` (GHSA-wp8c-jm64-5g84).“

## Cíl

Z balíků s hláškou high v produkčních závislostech zůstane jen `tar`, na který platí výjimka do 31. 3. 2027.

## Dotčené soubory

- `package.json` (`overrides`: `domutils` ^4.1.2, pod `sanity` navíc `isomorphic-dompurify` ^2.36.0)
- `package-lock.json`
- `specs/001-domutils-parse5/spec.md` (nový)

## Kritéria

1. `npm audit --omit=dev`: jediný balík s hláškou high je `tar`, critical žádná.
2. Každý `domutils` je od 4.1.2 a každý `parse5` od 8.1.1.
3. `npm run verify` a `npm run build` projdou na čisté instalaci (`npm ci`).
4. `node-html-parser` 7 a `css-select` 5 nad `domutils` 4 vybírají prvky a vkládají HTML správně.
5. `/studio` se v prohlížeči vykreslí bez chyby.

## Mimo záběr

Nová hlavní verze `sanity`, změna `next`, `react` a `next-sanity`, hlášky moderate, nová výjimka z auditu, úpravy testů a kódu.

## Rozhodnutí

- `domutils` se používá jen v nástrojích Sanity (`@sanity/cli` > `@sanity/cli-build` > `node-html-parser` 7 > `css-select` 5), ne v běžícím webu. Opravená řada 3.x neexistuje, proto override na 4.
- `sanity` 5.31.2 je poslední vydání řady 5 a pevně žádá `isomorphic-dompurify` 2.26.0, ten vede přes `jsdom` 26 na `parse5` 7, který opravu nemá. Override drží stejnou hlavní verzi, kterou už ve stromu používá `@sanity/cli`. Zamítnuto: override `parse5` 8 pod `jsdom` 26, protože ho `jsdom` 26 nemá v povoleném rozsahu; přechod na `sanity` 6, velká změna kvůli nástrojům.
- `vite` (critical) a `dompurify` jdou na opravené vydání běžnou aktualizací v rozsahu, jinak by brána při pushi stála dál. `vite` 8.4.6 s sebou nese novější `rolldown` a balík `napi-windows-process-start-time` (jen pro Windows).
- `sanity build` a `sanity schema extract` na tomhle Macu nejdou pustit ani před změnou (lockfile nemá žádný balík `@rollup/rollup-*` pro konkrétní systém), takže nástroje Sanity po změně nejsou změřené. Web je při sestavení nepoužívá. Oprava lockfile je navazující práce.
- Jak vrátit: smazat přidané řádky v `overrides` a spustit `npm install`.
