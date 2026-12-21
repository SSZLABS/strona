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
- **Główny adres: https://sszlabs.com** (także https://www.sszlabs.com), na naszym VPS, z kłódką HTTPS
- Kopia do oglądania: https://sszlabs.github.io/strona/ (repozytorium SSZLABS/strona, gałąź main)
- Projekt w Claude Design: https://claude.ai/artifact/S15teja9F3o8JdJ57Mgc5P#play-Main

Te wersje nie zmieniają się same. Po poprawce w `index.html` trzeba zaktualizować wszystkie trzy.

## Jak strona działa na VPS
- Serwer: `187.7.67.2` (Ubuntu), logowanie tylko kluczem SSH `sszlabs_vps`
- Pliki strony leżą w `/var/www/ssz-labs`, pokazuje je program nginx
- Certyfikat HTTPS od Let's Encrypt odnawia się sam
- Baza danych nie jest potrzebna

## Jak zaktualizować stronę na VPS
Wejdź do folderu `strona-ssz-labs` i wyślij trzy pliki na serwer:

```
scp index.html sebastian.jpg referencja-studio.png root@187.7.67.2:/var/www/ssz-labs/
```

Odśwież https://sszlabs.com i gotowe.
