# Audio USB

*[English version](USB-audio)*

Zakładka **AUDIO**:

- **Z radia (RX)** – kodek USB radia (zwykle „USB Audio Device”), **Głośniki / słuchawki** – gdzie słuchać.
- **Włącz odsłuch** – dźwięk odbiornika na Macu; potrzebny też do zakładki WIDMO AUDIO.
- **Mikrofon (TX)** i **Do radia (TX)** – nadawanie fonią z mikrofonu Maca przez USB („Nadawaj audio z Maca przez USB”).

Mikrofon (TX) nie może być wejściem z radia – aplikacja odmówi nadawania, bo odbierany dźwięk trafiłby do nadajnika. W radiu źródło modulacji SSB musi być ustawione na USB.

macOS pyta o dostęp do mikrofonu przy pierwszym użyciu – zgoda jest potrzebna także do odczytu dźwięku z radia.

**Redukcja szumu (DSP na Macu)** – filtr między wyjściem audio radia a słuchawkami: oddziela mowę od szumu. Poziomy: **Lekki** i **Średni** (najlepsza zrozumiałość mowy), **Mocny** i **Maks.** (najwięcej ciszy między relacjami, mowa lekko przycięta). Program sam uczy się widma szumu w ok. 1 s.

- **Głos DX** – algorytm OM-LSA z dokładnym śledzeniem szumu (MCRA): dla każdego pasma ocenia prawdopodobieństwo obecności mowy – mowę zostawia, tło ścisza łagodnie, bez „ćwierkania”. **Najlepszy wybór dla słabych stacji DX**: w pomiarach stosunek mowy do tła lepszy o 2–3 dB niż poziom Średni we wszystkich próbach (także dla stacji pod szumem, SNR −6 dB).
- **AI** – sieć neuronowa RNNoise (Xiph): przy stacjach **dobrze słyszalnych** w hałaśliwym paśmie wycisza tło lepiej niż pozostałe poziomy (działa przy 48 kHz). **Słabe stacje DX** – na poziomie szumu albo pod nim – sieć uznaje za szum i wycina; pomiar: przy SNR −6 dB AI traci ok. 7 dB mowy, a poziom Średni daje lepszy stosunek mowy do tła. Dla słabych stacji wybierz **Głos DX**. Suwak **Siła AI** (30–100 %, domyślnie 70 %) miesza wynik sieci z oryginałem – mniejsza siła zostawia słabe sygnały słyszalne.
- **ANF – gwizdy** – automatycznie wycina gwizdy i nośne (np. stację strojącą obok, heterodyny); na czystej mowie lekko ją zmienia, więc włączaj przy gwizdach.
- **NB – trzaski** – wygasza trzaski i impulsy (wyładowania atmosferyczne, iskrzenie); mowy nie rusza.
- **APF (CW)** – wąski filtr szczytowy w słuchawkach (50 / 100 / 200 Hz); jego środek **podąża za tonem dekodera CW**, więc słyszysz tę stację, którą dekoder czyta. To samo ustawienie jest w zakładce CW. Przy CW nie włączaj ANF – wycina stałe tony, a więc także sygnał CW.
- **Korektor (EQ)** – 8 pasm dla odsłuchu SSB (200 Hz … 3,2 kHz) z wykresem charakterystyki. Gotowe ustawienia: **Płasko**, **DX – mowa** (mniej basu, wyraźniejsze 1,3–2,4 kHz, mniej syku – słaba stacja w szumie), **Wyraźność (zawody)** (mocniej to samo), **Ciepło (rozmowa)** (łagodniej przy długim QSO), **Mniej szumu** (tłumi syk powyżej pasma mowy). Ruszenie suwaka zmienia ustawienie na „Własne”; podwójne kliknięcie suwaka zeruje pasmo, kółko myszy zmienia o 0,5 dB. Całość jest ściszana o największe podbicie, więc korektor nie przesterowuje.
- Kolejność w łańcuchu: NB → ANF → redukcja szumu (AI albo Lekki…Maks.) → APF → pasmo głosu → korektor → wyrównanie głośności.
- **Pasmo głosu 250–2900 Hz** – wycina szum poza pasmem mowy.
- **Wyrównanie głośności** – redukcja szumu ścisza całość; to ją wyrównuje.
- Szybki wybór: panel **NR Mac** w lewej kolumnie – poziom (OFF / 1–4 / DX / AI) oraz ANF, NB i APF (działa przy włączonym odsłuchu).
- Filtr działa tylko na odsłuch; widmo, dekodery SSTV, CW i RTTY oraz praca zdalna dostają dźwięk bez zmian. Opóźnienie ok. 21 ms. Ustawienia zapisuje „Zapisz ustawienia”.
- To filtr na Macu, niezależny od DNR w radiu – można używać obu, ale zwykle wystarczy jeden.

**Zapisz ustawienia** zapamiętuje urządzenia (po stałym identyfikatorze), głośności, nadawanie przez USB i stan odsłuchu – program startuje z nimi do następnego zapisu. Napis „Zmiany niezapisane” oznacza, że bieżące ustawienia różnią się od zapisanych.

- **Pasek stanu** (na dole okna): ikona głośnika wycisza i odcisza odsłuch (poziom zostaje zapamiętany), suwak to ta sama głośność co w zakładce AUDIO; głośność jest zapamiętywana między uruchomieniami.
- **Korektor nadawania (TX)** – 12 pasm (60, 100, 160, 250, 400, 630 Hz, 1; 1,4; 1,8; 2,3; 2,8; 3,3 kHz), ±12 dB, dla mikrofonu Maca i mikrofonu panelu zdalnego (dźwięk przez USB do radia). Gotowe ustawienia: **Płasko**, **DX – przebicie** (obcięte niskie, podbite 1,4–2,8 kHz – czytelność w szumie i pile-upie), **Rozmowa – pełny głos**, **Zawody**; ruszenie suwaka – „Własne”. Korektor zmienia barwę, nie głośność (całość ściszana o największe podbicie – nie przesteruje toru); poziom ustaw MIC GAIN w radiu. FT-710 ma własny korektor mikrofonu – na początek ustaw go płasko, żeby oba się nie sumowały. Sprawdzaj ALC i najlepiej odsłuch na drugim odbiorniku albo WebSDR.
- **Samoczynne wznowienie odsłuchu:** gdy macOS zatrzyma dźwięk (np. po uśpieniu monitora z głośnikami, wybudzeniu Maca albo zmianie urządzeń audio), program sam uruchamia odsłuch od nowa – a z nim widmo audio i wodospad FT8, które karmi ten sam dźwięk. Dodatkowo co 5 s sprawdza, czy dźwięk z radia płynie. Nie trzeba ręcznie wyłączać i włączać odsłuchu.
- **Odsłuch przy nadawaniu:** gdy radio nadaje (z mikrofonu radia, Maca, FT8, RTTY…), odsłuch i filtry (AI, redukcja szumu, wyrównanie głośności) są zamrożone. Po nadawaniu dźwięk najpierw przez chwilę przechodzi przez filtry bez wysyłania do słuchawek (radio przełącza się na odbiór), a potem płynnie narasta – bez głośnego „wybuchu” po puszczeniu PTT. W CW powrót jest krótszy (break-in).

**Filtr odsłuchu** (zakładka **WIDMO AUDIO**)

- **Filtr pasmowy na Macu:** stromy (od krawędzi do −85 dB w ok. 100 Hz), bez zniekształceń fazy, opóźnienie 16 ms. Działa tylko na to, co słychać – dekodery (FT8, PSK, RTTY, CW, SSTV) dostają pełny dźwięk.
- **Ustawienia:** SSB 300–2700 Hz, SSB wąskie 400–2400 Hz, CW 500 / 200 / 100 Hz (wokół tonu CW, tego samego co APF), Dane 200–3000 Hz. **Przeciągnij żółte krawędzie** na widmie, żeby dopasować pasmo – poza nim widmo jest przyciemnione.
- **Wycięcia:** **dwuklik** na widmie w miejscu gwizdu albo nośnej dodaje głębokie, wąskie (ok. 40 Hz) wycięcie – czerwona linia; ponowny dwuklik na niej usuwa wycięcie. Do 6 naraz; **Usuń wycięcia** – wszystkie.
- **Na skopie RF** (główny wodospad) pasmo filtra jest zaznaczone żółtym pasem, a wycięcia czerwonymi liniami – w miejscu, gdzie leżą w eterze: w USB/DATA-U powyżej VFO, w LSB/DATA-L poniżej, w CW wokół VFO (według tonu CW ustawionego w radiu). W AM, FM i RTTY pasma nie widać.
- Filtr pracuje przed redukcją szumu (NR Mac), więc ta działa już na oczyszczonym paśmie. Ustawienia są zapamiętywane.

---
← [CAT Share (WSJT-X, JTDX)](PL-CAT-Share-WSJT-X-JTDX) · [Strona główna](Home) · [Praca zdalna](PL-Praca-zdalna) →
