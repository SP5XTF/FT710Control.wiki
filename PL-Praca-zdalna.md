# Praca zdalna

*[English version](Remote-operation)*

Sterowanie radiem z przeglądarki (iPhone, iPad, dowolny komputer).

### Panel w przeglądarce

- **Układ**: na telefonie jedna kolumna; na iPadzie w poziomie i na komputerze skop szeroko po prawej, sterowanie po lewej.
- **Język PL / EN** – przycisk w rogu (zapamiętany w przeglądarce); domyślnie język programu.
- **Skop** ze strojeniem dotknięciem i **znakami stacji** z DX Cluster i POTA – te same kolory co na skopie w programie (obserwowany, nowy kraj, niepotwierdzony; POTA z zieloną obwódką); dotknięcie znaku stroi radio. Wyświetlanie zależy od przełączników „Stacje na skopie” w **Konfiguracja → Skop i wodospad**.
- **Pasma** pamiętają ostatnią częstotliwość i tryb (w tej przeglądarce); domyślnie fonia (LSB poniżej 10 MHz, USB powyżej), 30 m – CW.
- **Radio**: ATT, IPO, AGC, moc (suwak), w CW prędkość klucza radia (KS); zwijane sekcje **Odbiór** (AF, RF, SQL, NB i DNR z poziomami, DNF), **Filtr** (NAR, szerokość, przesunięcie IF, notch i contour z częstotliwością), **Nadawanie** (MIC, PROC z poziomem, AMC), **Tuner i pamięci** (tuner, strojenie TUNE, komunikaty z pamięci radia M1–M5). Przy częstotliwości: VFO B, **A=B**, **A↔B**, **SPLIT**.
- **Dziennik**: znak (dane z QRZ i „było: N QSO” jak w programie), RST (puste – domyślne dla trybu), imię, QTH, lokator, uwagi; częstotliwość i tryb z radia; zapis tą samą funkcją co w programie (wysyłka do serwisów według ustawień); lista ostatnich QSO.
- **FT8 / FT4**: tryb, dekodowanie, przyciski pasm (częstotliwości bieżącego trybu), Hound; lista ostatnich 40 komunikatów w kolorach jak na Macu („do mnie” wyróżnione). **Dotknięcie komunikatu** – wołanie stacji i włączenie TX (jak dwuklik na Macu). Nad skopem przełącznik **RF / FT8**: wybór pasma w panelu FT8 przełącza skop na **wodospad FT8** (0–3000 Hz, kolory jak na Macu, znaczniki RX i TX) – dotknięcie ustawia RX, a z przełącznikiem „Dotknięcie: TX” – TX (jak kliknięcie i Shift+kliknięcie na Macu); **CQ**, **Włącz/Wyłącz TX**, **STOP**; widać następny komunikat, stację QSO, TX/RX Hz i status. Dekodowanie i sygnał – na Macu (odsłuch w zakładce AUDIO musi działać). Nadawanie – te same warunki co PTT (zgoda zdalna zastępuje „Odblokuj TX”); po rozłączeniu przeglądarki TX FT8 się wyłącza.
- **CW** (w trybie CW): tekst z klawiatury i makra (CQ, 5NN, TU…; {MY} – Twój znak, {CALL} – znak z dziennika), STOP.
- **DX Cluster** i **Alerty**: listy z kolorami jak w programie; dotknięcie stroi radio i wpisuje znak do dziennika.
- **Nadawanie z przeglądarki** (PTT, CW, komunikaty z pamięci, TUNE) – te same warunki: „Pozwól na nadawanie zdalne” i połączenie szyfrowane (Tailscale/HTTPS); po rozłączeniu przeglądarki nadawanie CW i komunikatu jest przerywane.
- **Jak aplikacja**: na iPhonie Udostępnij → Do ekranu początkowego – ikona FT-710 i panel na całym ekranie.
- **Mikrofon (PTT)**: przeglądarka pyta o zgodę po dotknięciu „Włącz audio”. W Chrome na iPhonie potrzebna jest też zgoda systemowa: Ustawienia → Aplikacje → Chrome → Mikrofon; w Safari zgoda dla strony: „aA” → Ustawienia witryny → Mikrofon.
- Podpowiedzi i test dźwięku – zwinięte pod „Pomoc i test dźwięku”.

### Przez Tailscale (z nadawaniem)

1. **Konfiguracja (⌘,) → Praca zdalna**: ustaw hasło (min. 8 znaków; przechowywane w pęku kluczy macOS, jak pozostałe hasła programu) i włącz serwer. Stan przełączników (serwer, nadawanie zdalne, sieć domowa) jest zapamiętywany – po ponownym uruchomieniu serwer włącza się sam; jeśli zostawisz „Pozwól na nadawanie zdalne”, operator z hasłem może nadawać od razu po starcie programu.
2. Jednorazowo w Terminalu: `tailscale serve --bg 8710`. Jeśli Terminal odpowiada „command not found: tailscale”, aplikacja Tailscale nie dodała polecenia do ścieżki – użyj pełnej ścieżki: `/Applications/Tailscale.app/Contents/MacOS/Tailscale serve --bg 8710`, albo (wersja Standalone) zainstaluj polecenie w ustawieniach aplikacji Tailscale (integracja z wierszem poleceń), albo dodaj do `~/.zshrc` alias: `alias tailscale="/Applications/Tailscale.app/Contents/MacOS/Tailscale"`.
3. Na telefonie z Tailscale otwórz `https://<nazwa-maca>.<tailnet>.ts.net`, podaj hasło, dotknij „Włącz audio”.
4. Nadawanie wymaga na stacji zaznaczenia **Pozwól na nadawanie zdalne**.

**Przez internet bez Tailscale – tunel Cloudflare** (Konfiguracja → Praca zdalna)

- Telefon potrzebuje tylko przeglądarki (Safari) – bez aplikacji i konta. Na Macu jednorazowo w Terminalu: `brew install cloudflared` (bezpłatny program Cloudflare).
- Hasło pracy zdalnej musi mieć co najmniej **12 znaków** (adres jest publiczny). **Uruchom tunel** – po chwili pojawia się adres `https://….trycloudflare.com` z **kodem QR** (zeskanuj aparatem iPhone'a), **Kopiuj** i **Otwórz**. Opcja „Uruchamiaj razem z pracą zdalną”.
- Połączenie jest szyfrowane (HTTPS): działa mikrofon, PTT i nadawanie – na tych samych warunkach co przez Tailscale. Po 5 błędnych hasłach logowanie jest blokowane na 1 min, przy kolejnych seriach na 5 min, 15 min i 1 h.
- Adres zmienia się przy każdym uruchomieniu tunelu; **Zatrzymaj tunel**, wyłączenie pracy zdalnej albo zamknięcie programu kończy dostęp. Ruch przechodzi przez serwery Cloudflare, a tunel testowy nie ma gwarancji dostępności – do stałej, codziennej pracy wygodniejszy jest Tailscale. Obie drogi mogą działać jednocześnie.

### W sieci domowej (bez nadawania)

Przełącznik **Dostęp z sieci domowej** – adres `http://<adres-maca>:8710`: sterowanie, skop i odsłuch. Bez HTTPS przeglądarka nie udostępnia mikrofonu, a stacja odrzuca PTT.

**Bezpieczeństwo:** PTT działa tylko podczas trzymania przycisku; brak sygnału od przeglądarki przez 0,5 s wyłącza nadawanie na stacji. Jeden operator naraz; 5 błędnych haseł blokuje logowanie na minutę.

iPhone: jeśli nic nie słychać, sprawdź głośność; strona próbuje grać także w trybie cichym.

- **Układ na komputerze** (okno przeglądarki od ok. 1200 pikseli szerokości): jak program na Macu – po lewej pasma i tryby, w środku VFO, wskaźniki łukowe (S, PO, SWR, COMP, ALC, RX/TX) i duży skop, po prawej radio (sekcje rozwinięte) oraz audio i PTT; na dole zakładki **Dziennik, DX Cluster, FT8/FT4, CW, Alerty** (wybór zapamiętywany; skop FT8 otwiera zakładkę FT8). Na telefonie układ bez zmian – panele jeden pod drugim.

---
← [Audio USB](PL-Audio-USB) · [Strona główna](Home) · [Diagnostyka](PL-Diagnostyka) →
