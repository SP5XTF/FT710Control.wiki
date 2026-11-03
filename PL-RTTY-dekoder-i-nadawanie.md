# RTTY – dekoder i nadawanie

*[English version](RTTY-decoder-and-sending)*

Zakładka **RTTY**: dalekopis (Baudot ITA2, standard 45,45 bodu, przesuw 170 Hz).

**Przyciski pasm** (panel strojenia, 160–10 m): radio w **DATA-L**, ustawione o 2,125 kHz powyżej środka aktywności RTTY (np. 14,085, 7,040, 3,590 MHz), więc sygnały wypadają na tonie mark 2125 Hz. Program pamięta ostatnią częstotliwość RTTY na każdym paśmie; prawy przycisk – powrót do domyślnej. Zmiana pasma przerywa nadawanie.

### Odbiór

- Wymaga włączonego **odsłuchu**. Radio może być w **DATA-L** albo **RTTY-L** (mark 2125 Hz).
- **AFC** sam znajduje parę tonów i dostraja się z dokładnością ułamka herca; można też kliknąć w widmo na ton **mark** stacji. Na widmie: **M** – mark, **S** – space.
- Dekoder pisze tylko, gdy w widmie jest para tonów RTTY – przy fonii i szumie milczy; początek transmisji nie ginie (ostatnie 1,5 s są odtwarzane).
- **Odwrócenie wg trybu radia**: w DATA-L/RTTY-L mark to niższy ton, w DATA-U/USB – wyższy; program ustawia to sam (można wyłączyć i użyć **REV**).
- **USOS** – po spacji powrót do liter (standard).
- Pomiar na nagraniach testowych: SNR 10 dB – 0 % błędów, 5 dB – 2 %, odstrojenie 40 Hz – 3 %, sam szum – brak fałszywych znaków.

### Nadawanie (AFSK)

- Radio w **DATA-L** (przycisk **Ustaw radio: DATA-L**), dźwięk przez USB – urządzenie „Do radia (TX)” w zakładce AUDIO.
- Program nadaje na tonach, na których odbiera – po dostrojeniu do stacji odpowiadasz na jej częstotliwości.
- Makra ({CALL} = Twój znak), tekst, **Poziom** – ustaw tak, żeby ALC ledwie się ruszało. RTTY to ciągła nośna: zmniejsz moc.
- Wymaga **Odblokuj TX**; czas tekstu jest sprawdzany z limitem nadawania; STOP, cofnięcie zgody albo rozłączenie radia kończy nadawanie.

**Dziennik** (kolumna po prawej)

- Znak z wyszukiwaniem w QRZ/HamQTH (imię, QTH i lokator uzupełniają się same; dla stacji spoza swojego kraju tylko imię), kraj i informacja „nowa stacja” albo „było: N QSO”.
- **RST** wysłany i odebrany – puste pola zapisują się jako 599.
- **Zapisz QSO** (albo ⌘↩) – tryb RTTY, częstotliwość z radia, zapis jak w dzienniku programu (kraj, strefy, odległość, wysyłka do serwisów).

---
← [Propagacja](PL-Propagacja) · [Strona główna](Home) · [FT8 i FT4](PL-FT8-i-FT4) →
