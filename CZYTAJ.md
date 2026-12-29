# Strona SSZ Labs

Gotowa strona wizytówka w 4 językach (DE, EN, PL, ID). Zwykłe pliki, bez instalowania i bez budowania.

## Pliki strony
- `index.html` – strona główna: wygląd, teksty i ceny
- `trading.html` – podstrona: trading i turniej botów (od 29.12.2026 osobno, żeby strona główna była krótsza)
- `sebastian.jpg` – portret w sekcji „Kim jestem” (tymczasowy, do podmiany)
- `referencja-studio.png` – zrzut strony Łukasza w referencjach

Te cztery pliki muszą leżeć w jednym folderze.

## Jak otworzyć
Kliknij dwa razy `index.html`. Strona otwiera się po niemiecku, język zmienisz przyciskiem u góry.

## Co jest na stronie (od góry)
- **Strzałka i pasek na telefonie** – strzałka pod hasłem prowadzi do pakietów; na telefonie na dole stale widać przyciski „Ceny” i „Kontakt”
- **Start** – hasło, animowany schemat „jak to działa” i tło z siecią neuronową, gwiazdami i spadającymi gwiazdami
- **Liczniki** – liczby, które same się odliczają (np. 2 h 45 min mniej pracy dziennie)
- **Usługi** i **Jarvis** – asystent AI w Telegramie: umawia spotkania, sprawdza faktury i opłaca je po Twoim zatwierdzeniu (szczegóły rozwijają się po kliknięciu przycisku)
- **Agent AI przy pracy** – terminal, w którym agent „na żywo” pisze, co robi z pocztą
- **E-commerce** – animowane zamówienie ze sklepu, które obsługuje się samo
- **Trading** – najpierw ostrzeżenie, potem wykres złota i EUR/USD z wejściem (LONG) i wyjściem
- **Turniej botów** – 20 botów walczy, co miesiąc słabsze odpadają, po 3 miesiącach zostaje zwycięzca
- **Globus w kosmosie** – napis SSZ LABS na kręcącym się globusie (Landquart, Polska, Indonezja)
- Pakiety z cenami, referencje, „Kim jestem”, FAQ i kontakt

- **Stopka** – data ostatniej aktualizacji i zielona migająca kropka „strona aktualizowana na bieżąco”

Kto ma w systemie włączone „ogranicz animacje”, zobaczy od razu gotowe wyniki, bez ruchu.

## Dane w tradingu i turnieju
- Wykres i turniej pokazują **prawdziwe notowania** z Yahoo Finance, nic nie jest wymyślone
- Wykres: 22.12.2025–21.12.2026, przykładowa strategia na średnich 20 i 50 dni
  - złoto: bot −6,06%, „kup i trzymaj” −18,68%
  - EUR/USD: bot −2,41%, „kup i trzymaj” −8,58%
- Turniej: 21.09–21.12.2026, 20 botów (10 strategii na złocie i 10 na EUR/USD), koszt 0,02% za każdą zmianę pozycji
  - wygrał Bot #01 (EMA 5/20 na złocie): +18,53%, a „kup i trzymaj złoto” −17,09%
- Przy obu jest ostrzeżenie: wyniki z przeszłości nie gwarantują zysków i to nie jest porada inwestycyjna. **Tego ostrzeżenia nie usuwamy.**
- Liczby są wpisane na stałe w `index.html`. Same się nie odświeżają – nowe dane trzeba policzyć i wstawić od nowa.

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
- Serwer stoi w Niemczech (UE) – tak też piszemy na stronie

## Jak zaktualizować stronę na VPS
Wejdź do folderu `strona-ssz-labs` i wyślij cztery pliki na serwer:

```
scp index.html trading.html sebastian.jpg referencja-studio.png root@187.7.67.2:/var/www/ssz-labs/
```

Odśwież https://sszlabs.com i gotowe.

## Data aktualizacji w stopce
- Data **ustawia się sama** – nie wpisuj jej ręcznie w `index.html`
- Strona pokazuje moment, w którym plik `index.html` ostatnio trafił na serwer (komendą `scp` powyżej)
- Na komputerze, po otwarciu pliku, zobaczysz datę ostatniego zapisu pliku
- Nie piszemy „aktualizacja co godzinę”, bo to nieprawda – strona zmienia się tylko wtedy, gdy coś poprawimy i wrzucimy
