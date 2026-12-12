# Narzędzia: pomiar SWR i kto mnie słyszy

*[English version](Tools-SWR-sweep-and-who-hears-me)*

**Pomiar SWR anteny** (menu **Okno → Pomiar SWR anteny…**, ⌥⌘S)

- Program przechodzi po paśmie (5–51 punktów) i na każdej częstotliwości nadaje krótką nośną (ton 1500 Hz w DATA-U przez dźwięk USB, ok. 0,5 s) na małej mocy (5–10 W), odczytuje SWR z radia i rysuje **krzywą SWR** z zaznaczonym minimum oraz liniami 1,5 i 2,0. Najechanie myszą na wykres pokazuje częstotliwość i SWR najbliższego punktu.
- Wymaga **Odblokuj TX**, połączenia z radiem, urządzenia „Do radia (TX)” i źródła modulacji DATA = USB w menu radia. Przed pomiarem pojawia się potwierdzenie – posłuchaj, czy częstotliwości są wolne.
- **Bezpieczeństwo:** tylko pasma amatorskie; przerwanie przy SWR > 5, przy braku mocy wyjściowej, przyciskiem STOP, po rozłączeniu radia albo cofnięciu „Odblokuj TX”. Częstotliwość zmienia się tylko na odbiorze. **Tuner wyłączony** (domyślnie) – mierzysz samą antenę. Po pomiarze wracają częstotliwość, tryb, moc i stan tunera.
- **Test nośnej (3 s)** – jedna nośna na środku pasma z odczytem mocy i SWR na żywo: sprawdzenie przed pomiarem. Gdy moc jest zerowa, komunikat mówi, czy radio w ogóle nadawało i jaki był odczyt – zwykle winne jest źródło modulacji DATA w menu radia (ma być USB/REAR) albo za cichy ton: suwak **Poziom tonu** (jak „Poziom TX” w FT8) i głośność urządzenia „Do radia (TX)” w macOS.
- Pomiary zapisują się (lista po prawej); prawy przycisk: **porównanie** z wybranym (szara linia – np. przed i po regulacji anteny), **CSV**, usunięcie.

**Kto mnie słyszy** (menu **Okno → Kto mnie słyszy…**, ⌥⌘K)

- Mapa stacji, które odebrały Twój sygnał (FT8, FT4, PSK, JS8…) według **PSKReporter.info** – kolor punktu i linii = pasmo, czerwony punkt = Twoja stacja (lokator z Profilu stacji).
- **Noc i linia dnia i nocy:** ciemna strona mapy to noc, pomarańczowa linia – terminator (grayline), wzdłuż którego na niższych pasmach często otwierają się trasy DX; odświeżane co minutę.
- **Okres** (15 min, 1 h, 6 h, 24 h) i **pasmo** – przełączanie natychmiast (pobierane jest ostatnie 24 h). Podsumowanie: liczba odbiorców, najdalszy, po nocnej stronie, liczba na pasmach; lista odbiorców od najdalszego (najechanie – lokator, emisja, czas).
- PSKReporter prosi o odpytywanie najwyżej co 5 minut – program tego pilnuje (opcja **co 5 min** odświeża sama). Raporty pojawiają się, gdy odbiorcy wysyłają je do PSKReporter (np. WSJT-X), zwykle z kilkuminutowym opóźnieniem.
- **RBN na żywo** w „Kto mnie słyszy”: obok PSKReporter spoty z Twoim znakiem ze skimmerów CW / RTTY Reverse Beacon Network (telnet.reversebeacon.net). Osobne przełączniki **PSKReporter** i **RBN** (z liczbą odbiorców) – mapa i lista pokazują wybrane źródła; na liście znacznik P / R. Położenie skimmera – środek kraju.

---
← [PSK31 i PSK63](PL-PSK31-i-PSK63) · [Strona główna](Home) · [POTA – Parki w eterze](PL-POTA-Parki-w-eterze) →
