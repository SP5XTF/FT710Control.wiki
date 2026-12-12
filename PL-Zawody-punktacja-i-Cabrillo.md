# Zawody – punktacja i Cabrillo

*[English version](Contests-scoring-and-Cabrillo)*

Zakładka **ZAWODY**: szybkie wpisywanie łączności, punktacja i mnożniki na żywo, eksport Cabrillo.

**Baza zawodów:** CQ World Wide DX, CQ WPX, IARU HF Championship, SP DX Contest, ARRL International DX oraz zawody ogólne (RST + numer). Przy każdych: termin, wymiana, punktacja i link do regulaminu. W SP DX Contest i ARRL DX program sam rozpoznaje, czy jesteś stacją SP / W/VE, czy zagraniczną.

**Baza krajów (cty.dat):** do punktów potrzebny jest plik cty.dat (AD1C, country-files.com) – przycisk **Aktualizuj bazę krajów**. Aktualizuj go przed dużymi zawodami (nowe prefiksy, stacje specjalne).

### Praca:

- **Nowe zawody…** – wybór zawodów i emisji; numeracja od 001, wynik od zera.
- Wpisz znak – od razu widać kraj, kontynent i strefy, **DUBEL** (czerwony), punkty i **NOWY** mnożnik (zielony). Strefa CQ / ITU podpowiada się z bazy krajów.
- **Enter** zapisuje, **Esc** czyści. Dubel zapisuje się dopiero po drugim Enter (0 punktów).
- **Moja wymiana** – strefa, litera województwa (SP DX Contest), moc albo stan; przy numerze program liczy go sam.
- **Wynik:** QSO, punkty i mnożniki na każdym paśmie, wynik całkowity, tempo (QSO/h).

**Log zawodów:** każde zawody mają **osobny log** (plik na sesję) – łączności nie trafiają do głównego dziennika ani do automatycznej wysyłki do serwisów. Tabela **LOG ZAWODÓW** pokazuje wszystkie łączności (najnowsze u góry): **dwuklik** albo przycisk **Edytuj…** – zmiana znaku, czasu UTC, pasma, trybu, RST i wymian; przycisk **Usuń…**, klawisz **Delete**, prawy przycisk → **Usuń z logu zawodów…** albo **Usuń łączność…** w oknie edycji – usunięcie (wynik i Cabrillo przeliczają się od razu; główny dziennik bez zmian). **Dodaj do dziennika…** – kopiuje łączności zawodów do głównego dziennika ze standardowymi polami ADIF zawodów (CONTEST_ID, STX/SRX, wymiany); te, które już tam są (ten sam znak, pasmo, czas ±2 min), są pomijane; wysyłka do serwisów potem świadomie: Usługi online → Wyślij zaległe. Łączności zawodów zapisane przez wcześniejsze wersje (w dzienniku) program przy pierwszym uruchomieniu kopiuje do logu zawodów.

**Poprzednie zawody…** – lista wszystkich logów zawodów (nazwa, liczba QSO, daty) z przyciskiem **Otwórz**; zawody ze starszych wersji zapisane tylko w dzienniku są oznaczone „w dzienniku” i po otwarciu dostają własny log. „Nowe zawody…” niczego nie usuwa – poprzednie zawsze można otworzyć. Logi i ustawienia zawodów są w folderze `~/Library/Application Support/FT710Control/Contests`; program uruchomiony z Xcode i zainstalowany z DMG korzystają z tych samych logów, ale mają osobne ustawienia – jeśli któryś nie zna bieżących zawodów, otwiera ostatnio używany log.

**QRZ:** po wpisaniu znaku pod polem pojawiają się imię, QTH i lokator z QRZ.com; zapisują się w łączności (dla stacji spoza swojego kraju, np. P4/WE9V – tylko imię).

**Skop:** w zakładce ZAWODY kliknięcie stacji (DX Cluster, POTA) na skopie stroi radio i wpisuje znak do pola zawodów – bez przechodzenia do DZIENNIKA. **Zrobione w zawodach na skopie:** stacje już zrobione w tych zawodach na danym paśmie (wg reguł dubli zawodów – w CQ WW znak i pasmo, w zawodach liczonych na emisje także emisja spotu) są **czerwone** (domyślnie), **ukryte** albo bez zmian – przy otwartej zakładce ZAWODY.

**Spot na DX Cluster:** przycisk **Spot** przy polu zawodów spotuje ostatnio zapisaną stację, a **Wyślij spot na DX Cluster…** w menu łączności w logu zawodów – wybraną. Okno pokazuje gotowe polecenie („DX 14025.0 DL1ABC CQ WW DX”), które można poprawić przed wysłaniem; wymaga połączenia z klastrem.

**Cabrillo:** **Nagłówek Cabrillo…** – kategorie (moc FT-710: LOW), klub, adres, soapbox; **Eksport Cabrillo…** zapisuje plik .log do wysłania organizatorowi.

Reguły zostały sprawdzone z regulaminami (CQ WPX 2025, SP DX Contest 2023–2024, IARU HF, ARRL DX, CQ WW), ale organizatorzy czasem je zmieniają – przed zawodami zajrzyj do regulaminu. Wynik w programie to wynik zgłaszany; organizator po sprawdzeniu logów może go skorygować.

### Cotygodniowe mini-zawody CW

- **CWops Test (CWT)**, **K1USN Slow Speed Test (SST)**, **ICWC Medium Speed Test (MST)** i **Tuesday's Telegraphy Contest (TTC, SPCWC)** w *Nowe zawody…*.
- CWT / SST / MST: pole **Imię** i wymiana bez RST; moja wymiana z imieniem (domyślnie z profilu stacji, zapamiętana na kolejne tygodnie); MST – imię + numer kolejny. Cabrillo bez RST (CWOPS-CWT, K1USN-SST, ICWC-MST).
- **Historia znaków**: imię i wymiana z poprzednich tygodni wpisują się same po wpisaniu znaku.
- Punktacja: 1 pkt za QSO (raz na pasmo); mnożnik CWT / MST / TTC – różne znaki, SST – stany, prowincje i kraje.
- TTC: dubel liczony na pasmo w każdym 15-minutowym etapie (do 8 QSO z jedną stacją), pasma 80 i 40 m, numer ciągły przez rundę, w nagłówku bieżący etap i czas do jego końca; Cabrillo `TTC-SPCWC`.

---
← [Alerty](PL-Alerty) · [Strona główna](Home) · [CAT Share (WSJT-X, JTDX)](PL-CAT-Share-WSJT-X-JTDX) →
