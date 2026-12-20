# Strona SSZ Labs

Gotowa strona wizytówka w 4 językach (DE, EN, PL, ID). Zwykłe pliki, bez instalowania i bez budowania.

## Pliki strony
- `index.html` – cała strona: wygląd, teksty i ceny
- `sebastian.jpg` – portret w sekcji „Kim jestem” (tymczasowy, do podmiany)
- `referencja-studio.png` – zrzut strony Łukasza w referencjach

Te trzy pliki muszą leżeć w jednym folderze.

## Jak otworzyć
Kliknij dwa razy `index.html`.

## Gdzie strona jest w internecie
- Do oglądania: https://sszlabs.github.io/strona/ (repozytorium SSZLABS/strona, gałąź main)
- Projekt w Claude Design: https://claude.ai/artifact/S15teja9F3o8JdJ57Mgc5P#play-Main

Te wersje nie zmieniają się same. Po poprawce w `index.html` trzeba zaktualizować także je.

## Jak wrzucić na VPS
Skopiuj trzy pliki strony do folderu, który serwer WWW (np. nginx) pokazuje w internecie, zwykle `/var/www/...`. Potem podłącz domenę i włącz certyfikat SSL (HTTPS). Baza danych nie jest potrzebna.
