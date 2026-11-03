# SSTV – obrazy

*[English version](SSTV-images)*

Zakładka **SSTV**: odbiór i nadawanie obrazów. Dekoder i nadajnik są częścią programu (własny kod, bez zewnętrznych programów).

**Przyciski pasm** (panel strojenia, 80–6 m): typowe częstotliwości wywoławcze SSTV (3,733, 7,165, 14,230, 18,160, 21,340, 24,975, 28,680, 50,680 MHz); poniżej 10 MHz **DATA-L**, powyżej **DATA-U** – jak fonia. Program pamięta ostatnią częstotliwość SSTV na każdym paśmie; prawy przycisk – powrót do domyślnej. Zmiana pasma przerywa nadawanie.

**Tryby:** Martin M1 i M2, Scottie S1 i S2, Robot 36, PD 90, PD 120, PD 180. Tryb rozpoznawany jest automatycznie po nagłówku **VIS**.

### Odbiór

1. Radio w **USB** (albo DATA-U), typowe częstotliwości: 14,230 / 21,340 / 28,680 MHz.
2. Włącz **odsłuch** (zakładka AUDIO albo przycisk w części STROJENIE) – dekoder korzysta z dźwięku z radia.
3. Obraz rysuje się linia po linii; po zakończeniu trafia do **galerii** (`Obrazy/FT710Control SSTV`, nazwa z datą UTC, trybem i częstotliwością).
- Dekoder sam koryguje **rozstrojenie** do ok. ±200 Hz i **pochylenie** obrazu (różnice zegarów kart dźwiękowych).
- Gdy nadawanie urwie się w połowie, zostaje zapisana odebrana część obrazu.
- **Strojenie:** widmo audio ze znacznikami SYNC (1200 Hz), 1500, VIS (1900 Hz) i 2300 Hz oraz wskaźnik bieżącego tonu – nagłówek VIS powinien wypadać na 1900 Hz.

**Dziennik** (kolumna po prawej)

- Znak z wyszukiwaniem w QRZ/HamQTH (imię, QTH i lokator uzupełniają się same; dla stacji spoza swojego kraju tylko imię), kraj i informacja „nowa stacja” albo „było: N QSO”.
- **RSV** wysłany i odebrany (domyślnie 595): czytelność 1–5, siła 1–9, jakość obrazu 1–5.
- Tryb odebranego obrazka (np. „SSTV Martin 1”) trafia sam do uwag.
- **Zapisz QSO** (albo ⌘↩) – tryb SSTV, częstotliwość z radia, zapis jak w dzienniku programu (kraj, strefy, odległość, wysyłka do serwisów). Do DXCC SSTV liczy się jako Phone (zasady ARRL).

### Nadawanie

- Obraz z pliku (**Obraz…**), **plansza testowa** albo odebrany obraz (**Odeślij**). Obraz jest skalowany do rozdzielczości trybu (z przycięciem), z nakładką: Twój znak u góry i własny tekst u dołu (np. „UR 595 TNX”).
- **NADAJ** wymaga połączenia z radiem, zaznaczenia **Odblokuj TX** i wybranego urządzenia „Do radia (TX)” w zakładce AUDIO. PTT włącza się i wyłącza samo.
- Czas obrazu jest sprawdzany z **limitem nadawania** – PD 180 (ok. 188 s) wymaga limitu 5 min.
- **STOP** albo cofnięcie zgody na TX natychmiast kończy nadawanie; nadawanie kończy się też, gdy radio przestanie nadawać (np. po limicie czasu).
- SSTV to **ciągła nośna przez 1–3 minuty** – zmniejsz moc (np. 25–50 W) i ustaw poziom tak, żeby ALC ledwie się ruszało.

---
← [DX Cluster](PL-DX-Cluster) · [Strona główna](Home) · [CW – dekoder i nadawanie](PL-CW-dekoder-i-nadawanie) →
