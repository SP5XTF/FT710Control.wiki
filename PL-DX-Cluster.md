# DX Cluster

*[English version](DX-Cluster)*

- Menu **Węzły** – polski węzeł **dxcluster.pl:7300** (domyślny) i przykładowe węzły zagraniczne (CC Cluster, DXSpider, AR-Cluster, Reverse Beacon Network); można wpisać dowolny adres i port.
- **Znak** – pusty = „Mój znak” z okna dziennika. Logowanie odbywa się automatycznie.
- **Łącz automatycznie** – połączenie przy starcie i ponawianie co 30 s po zerwaniu.
- **Hasło** – tylko dla węzłów, które go wymagają (Enter zapisuje je w pęku kluczy). Program wysyła je po monicie „password:”.
- **Ostatnie spoty po połączeniu** – po zalogowaniu program wysyła `sh/dx 30`, więc tabela od razu się zapełnia.
- Licznik „X z Y spotów” pokazuje, ile spotów jest widocznych po filtrach, a ile odebrano – przy filtrze „moje pasmo” spoty z innych pasm są ukryte.

### Spoty

- Kolumna **Dziennik**: **nowy** (brak w logu), **inne pasmo**, **✓ pasmo** (już zrobiony na tym paśmie).
- Kolumna **DXCC**: kraj spotu na tle w kolorze jak w FT8 – **magenta** nowy kraj, **jasnoróżowy** nowy na paśmie, **fiolet** kraj niepotwierdzony, **jasny fiolet** niepotwierdzony na tym paśmie; bez tła – potwierdzony na tym paśmie (podpowiedź po najechaniu kursorem). Kraj z bazy cty.dat.
- **Kliknięcie** spotu wpisuje znak do formularza dziennika (bez zmiany zakładki), **podwójne kliknięcie** stroi radio (opcjonalnie ustawia tryb). Przy FT8/FT4 radio trafia na standardową częstotliwość, np. 14.074.
- Filtry: pasmo (wszystkie / moje / wybrane), **tryb**: CW, SSB, cyfrowe – wszystkie, FT8, FT4, RTTY, PSK, JS8, Q65, inne cyfrowe (emisja z komentarza spotu albo z częstotliwości FT8), „Ukryj zrobione na tym paśmie”.
- Prawy przycisk: Dostrój / Otwórz w QRZ.com.
- Konsola węzła przyjmuje komendy, np. `sh/dx 20`, `set/filter`.

Spoty z ostatnich 30 minut pojawiają się też na skopie RF.

- **Strzałki ↑↓** na liście spotów od razu stroją radio (jak w POTA); kliknięcie myszą wpisuje znak do dziennika, dwuklik stroi.
- **Dodatkowe węzły** (przycisk z ikoną węzłów i liczbą połączonych, także Konfiguracja → DX Cluster): do 3 dodatkowych węzłów naraz (np. RBN CW, RBN FT8, drugi DXSpider) – każdy z własnym adresem, znakiem, hasłem i łączeniem przy starcie. Spoty trafiają do jednej listy bez dubli (ten sam znak ±1 kHz w ciągu 10 minut); komendy i konsola – główny węzeł.
- W wąskim oknie (np. zakładka w osobnym oknie) paski połączenia i filtrów przechodzą do kolejnego wiersza, a lista ma suwak poziomy zamiast ściskania przycisków.

---
← [Usługi online (LoTW, QRZ, eQSL, WRL…)](PL-Uslugi-online-LoTW-QRZ-eQSL-WRL) · [Strona główna](Home) · [SSTV – obrazy](PL-SSTV-obrazy) →
