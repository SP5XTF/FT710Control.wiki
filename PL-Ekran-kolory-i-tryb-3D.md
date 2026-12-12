# Ekran – kolory i tryb 3D

*[English version](Display-colours-and-3D-mode)*

**Konfiguracja (⌘,) → Skop i wodospad** zmienia wygląd skopu RF. Zmiany widać od razu na skopie i są zapamiętywane.

**Kolory waterfalla:** Klasyczna, **Turbo (SDR)** (granatowy szum, sygnały od zieleni do czerwieni – jak w nowoczesnych programach SDR), **Inferno** (fiolet → pomarańcz → biel), Ogień, Morska, Zielony fosfor, Tęcza, Skala szarości – kliknij podgląd palety. Zmiana przemalowuje od razu całą historię waterfalla. „Ta sama paleta dla widma audio” stosuje ją też w zakładce WIDMO AUDIO.

**Nowoczesny skop:** **Wypełnienie kolorami palety** (ramka Linia widma) – pod linią widma kolory palety waterfalla według poziomu, jak w programach SDR. **Peak hold** – cienka, jasna linia szczytów, powoli opadająca (ok. 6 s), od nowa po strojeniu i zmianie zakresu. W ramce **Na skopie**: **Skala dB** z lewej strony widma (0 dB = góra skali, kreski co 10 dB – względnie, bo radio nie podaje poziomów w dBm), **Znaczniki czasu (UTC)** na waterfallu co kilka sekund (odstęp dobierany do prędkości przesuwu) i **Plan pasma** – pasek pod waterfallem z odcinkami IARU Region 1: CW, cyfrowe, SSB, radiolatarnie, FT8 (+3 kHz od częstotliwości wybierania) oraz pasma radiofonii. Waterfall skopu RF ma pełną rozdzielczość radia (850 punktów) i dłuższą historię. Widok całego zakresu 0–64 MHz, jak w odbiornikach SDR, nie jest możliwy – FT-710 podaje tylko dane swojego skopu.

**Linia widma:** wysokość widma jako część skopu (reszta to waterfall), kolor linii, wypełnienie pod linią.

### Tryb wyświetlania

- **2D – waterfall** – linia widma i waterfall (jak dotąd).
- **Prędkość przesuwu** (szybko / średnio / wolno / bardzo wolno) – wspólna dla waterfalla 2D i widoku 3D, ta sama co przełącznik „Waterfall” w pasku skopu. Przy wolnym przesuwie każda linia jest maksimum z pominiętych ramek, więc krótkie sygnały (np. CW) nie znikają.
- **3D – perspektywa** – ostatnie linie widma ułożone w głąb, kolor według wysokości sygnału; widać, jak sygnały pojawiają się i znikają w czasie. Ustawienia: **głębia** (liczba linii), **wysokość szczytów**, **perspektywa** (zwężenie w głąb).
- W 3D strojenie kliknięciem i kursor częstotliwości działają według przedniej (najnowszej) linii; znaki spotów DX Cluster są u góry.
- Widok 3D jest rysowany w tle, najwyżej ok. 15 razy na sekundę – nie spowalnia programu. Przy słabszym komputerze zmniejsz głębię.

**Na skopie** – znaki nad widmem skopu RF: przełączniki **Spoty DX Cluster** i **Aktywacje POTA (zielona kreska)**. Tło znaku jak kolory w FT8 i alertach (obserwowany, nowy kraj, kraj niepotwierdzony), zwykły – bursztyn; stacja już zrobiona na tym paśmie – bez fioletu. Szczegóły: temat „Skop RF i waterfall”.

**Przywróć domyślne** – paleta klasyczna, tryb 2D, widmo 30% wysokości.

- Przycisk **Styl Yaesu**: paleta **Yaesu** (prawie czarne tło szumu, sygnały jasnoniebieskie → biel → żółć) i jasnoniebieska linia widma z wypełnieniem – jak na ekranie FT-710. Paletę Yaesu można też wybrać ręcznie z listy palet.

---
← [Skop RF i waterfall](PL-Skop-RF-i-waterfall) · [Strona główna](Home) · [Dziennik, QRZ.com i mapa](PL-Dziennik-QRZ-com-i-mapa) →
