# Skop RF i waterfall

*[English version](RF-scope-and-waterfall)*

Skop pokazuje te same dane co wyświetlacz radia, odczytywane przez wbudowany mostek FTDI FT4222.

### Wymagania (jednorazowo)

1. W radiu: MENU → OPERATION SETTING → GENERAL → **SCU-LAN10 = ON**, potem odłącz i podłącz kabel USB. „Diagnostyka USB” musi pokazywać `0403:601C FT4222`.
2. Biblioteki FTDI (**libft4222** i **libftd2xx**) są **wbudowane w program** z obrazu .dmg – nic nie trzeba instalować. Program zbudowany samodzielnie ze źródeł szuka ich też w `/usr/local/lib`.
3. Skop może czytać tylko jeden program naraz.

### Obsługa

- **Włączony** – start/stop odczytu. Span i tryb CENTER/FIX ustawia się w radiu.
- Czerwona linia = VFO-A; najechanie pokazuje częstotliwość, **kliknięcie stroi VFO-A**.
- **Auto** dobiera tło do poziomu szumu; **Kontrast** i szybkość waterfalla – w pasku skopu.
- Znaki nad linią widma to **spoty z DX Cluster** i **aktywacje POTA** (rzędy dobierane tak, żeby się nie zasłaniały). **Tło znaku** jak kolory w FT8, kolumna DXCC i alerty: turkus – obserwowany znak, magenta – nowy kraj, jasnoróżowe – nowy kraj na paśmie, fiolet – kraj niepotwierdzony, jasny fiolet – niepotwierdzony na paśmie, **bursztyn** – nic z tych rzeczy. **POTA** ma zieloną kreskę i zieloną obwódkę (podpowiedź: park i jego nazwa; ten sam znak w klastrze i POTA – pokazany jako POTA). **Kliknięcie w znak albo jego kreskę** stroi radio dokładnie na stację, wpisuje znak (przy POTA także park) do formularza dziennika i otwiera zakładkę DZIENNIK; kliknięcie kolejnej stacji podmienia znak. Wyłączanie: **Konfiguracja (⌘,) → Skop i wodospad** → **Stacje na skopie**.
- **Przewijanie:** przeciągnij widmo myszą w lewo/prawo, przesuń dwoma palcami w bok na gładziku albo użyj Shift + kółko myszy. **Zwykłe kółko** nad skopem stroi radio krokiem STEP (jak gałka VFO). W trybie CENTER radio trzyma VFO w środku skopu, więc przewinięcie przestraja VFO, a obraz jedzie za nim; w trybie FIX zakres skopu stoi, a zmienia się tylko VFO.
- **Zapisz ramki** zapisuje surowe ramki na Biurko (do diagnozy), **Log** – przebieg połączenia z FT4222.
- **Odzyskiwanie połączenia:** gdy skop traci synchronizację z radiem (zakłócenia na USB, długa praca), program sam próbuje połączyć się ponownie – bez limitu prób, dopóki skop jest włączony: odstępy 1, 2, 5, 10, potem co 30 s, a co trzecia próba to sprzętowy reset układu FT4222 (odpowiednik restartu radia dla skopu). Stan widać w nagłówku skopu; szczegóły – przycisk **Log**. Restart radia nie powinien być już potrzebny.
- **Linię między widmem a waterfallem** (widok 2D) można przeciągać – kursor ↕; dwuklik przywraca domyślne 30%. Zakres jak suwak w Konfiguracji → Ekran (10–75%).
- Przełącznik **2D / 3D** jest na pasku skopu (obok prędkości waterfalla), a w widoku 3D obok niego suwak **perspektywy** (w lewo – linie równoległe, bez pochylenia). Wyczyszczenie waterfalla (np. zmiana spanu) czyści też widok 3D.

---
← [Nadawanie i bezpieczeństwo](PL-Nadawanie-i-bezpieczenstwo) · [Strona główna](Home) · [Ekran – kolory i tryb 3D](PL-Ekran-kolory-i-tryb-3D) →
