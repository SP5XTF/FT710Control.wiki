# Dziennik, QRZ.com i mapa

*[English version](Logbook-QRZ-com-and-map)*

**Zapis łączności** (zakładka LOG)

- Wpisz znak – po chwili dane z QRZ uzupełnią puste pola (imię, QTH, lokator). Tryb dobiera się do trybu radia, RST do trybu.
- Enter, ⌘↩ albo **Zapisz**; **Esc** czyści formularz. Częstotliwość i pasmo pochodzą z radia, czas w UTC (początek = wpisanie pierwszej litery znaku; pole **Początek** można poprawić, ▶ ustawia „teraz”).
- **Czas trwania** liczy się na bieżąco; ■ zatrzymuje koniec QSO (zapisany zostanie ten czas), ↺ wznawia odliczanie. **Web** otwiera stronę stacji na QRZ.com.
- **Lista łączności pod formularzem** zawęża się do wpisywanego znaku (od 3 znaków): widać od razu wszystkie QSO z tą stacją i ich liczbę; wyczyszczenie znaku przywraca ostatnie łączności. Każde QSO dostaje w polu ADIF **MY_RIG** nazwę radia (FT-710); przy **Dodaj ręcznie…** – nazwę wpisaną w tym oknie (np. drugie radio na 2 m).
- Ramka po prawej: **flaga i kraj**, kontynent, strefy CQ i ITU, **odległość i azymut** (krótka i długa droga – z lokatora, z QRZ albo ze środka kraju, wtedy z „≈”), **czas lokalny stacji** oraz czy stacja była już w dzienniku („Nowa stacja” albo liczba QSO i ostatnie).
- Pod formularzem od razu widać, czy stacja już była: **NOWA STACJA**, **NOWE PASMO**, **NOWY TRYB** albo **ZROBIONE** (to pasmo i tryb), oraz ostatnie łączności z nią (data, pasmo, tryb, raporty). Znaki z dodatkami (`SP5XX/P`) są łączone ze znakiem podstawowym.
- **Wpisywane QSO nie ginie**: znak i pozostałe pola zostają po przejściu na inną zakładkę i powrocie. Gdy ta sama stacja zostanie zalogowana inną drogą (FT8 po RR73/73, łączność z WSJT-X, ZAWODY), formularz czyści się sam i pokazuje „Zapisano … o … UTC”; inny, właśnie wpisywany znak zostaje nietknięty.

**Karta stacji** (po prawej): miejsce, odległość (km/mi), azymut z kierunkiem świata i drogą długą (LP), mapa z trasą po kole wielkim (przybliżanie: przyciski + / − / ⟲, kółko myszy, szczypanie na gładziku), dane DXCC/CQ/ITU. Kliknięcie QSO w tabeli pokazuje jego stację. Znak w tabeli to link do QRZ.com.

**Okno dziennika** (przycisk „Otwórz dziennik”)

- **Mój znak** i **Mój lokator** – potrzebne do odległości i do pól ADIF.
- **QRZ.com** – użytkownik i hasło (hasło w pęku kluczy macOS). Pełne dane wymagają subskrypcji „XML Logbook Data”.
- **Edycja łączności:** podwójne kliknięcie QSO, przycisk **Edytuj…** albo prawy przycisk → „Edytuj…” (także w tabeli w zakładce LOG). Można zmienić znak, czas UTC, częstotliwość (zawsze w MHz, np. 144.176; można dopisać kHz albo GHz – dziennik obsługuje wszystkie pasma od 2200 m do 3 cm, także łączności z innych radiotelefonów), tryb, raporty, imię, QTH, lokator, kraj i uwagi; „Uzupełnij z QRZ” wypełnia puste pola. Pozostałe pola ADIF (np. potwierdzenia QSL z importu) zostają bez zmian.
- **Prawy przycisk na łączności** (okno dziennika i tabela w zakładce DZIENNIK):

– **Uzupełnij z QRZ.com** – dla jednej lub wielu zaznaczonych łączności wypełnia tylko puste pola (imię, QTH, lokator, kraj, DXCC, strefy CQ/ITU) i przelicza odległość; niczego nie nadpisuje. **Stacja spoza swojego kraju** (np. P4/WE9V z Aruby, FM/VE3DZ z Martyniki): QRZ opisuje jej dom, więc z QRZ brane jest tylko imię, a kraj, strefy i kontynent – z prefiksu przed ukośnikiem (cty.dat), tak jak w Club Log i LoTW; QTH, lokator i odległość z domowego adresu nie są wpisywane, a numer DXCC uzupełni potwierdzenie z LoTW. To samo dotyczy formularza wpisu i edycji QSO. /P, /M i zmiana okręgu (W1AW/4) to ten sam kraj.

– **Wyślij SPOT…** – przygotowuje komendę klastra, np. `DX 14025.0 DL1ABC CW 599 tnx QSO`, przełącza na zakładkę DX CLUSTER i wpisuje ją w pole komendy. Spot nie jest wysyłany automatycznie – popraw komentarz i kliknij „Wyślij”.

- **Usuń cały dziennik…** – wymaga wpisania słowa USUŃ; przed usunięciem program zapisuje kopię (`logbook-przed-usunieciem-….json` w katalogu danych).
- **Potwierdzenia QSL…** (okno dziennika) – pobiera potwierdzenia i oznacza nimi łączności:

– **LoTW** – login i hasło do **strony** lotw.arrl.org (nie hasło certyfikatu TQSL) w „Usługi online…” → LoTW. Pobierane są tylko nowe potwierdzenia od ostatniego razu, razem z danymi stacji potwierdzającej (kraj DXCC, strefy, lokator – uzupełniają puste pola).

– **eQSL** – skrzynka odbiorcza (eQSL od korespondentów); te same dane co do wysyłki. Gdy masz kilka QTH w eQSL, QTH Nickname musi się zgadzać.

– **QRZ Logbook** – łączności potwierdzone w QRZ (klucz API; pobieranie wymaga subskrypcji QRZ).

– **Club Log** – dopasowania dzienników: łączność jest potwierdzona, gdy korespondent też wysłał ją do Club Log (±15 min; te same dane co do wysyłki – hasło aplikacji i klucz API). Uznawane w dyplomach IOTA, **nie** w DXCC ARRL, więc nie wchodzą do statystyk. Przy okazji numer DXCC z mapowania Club Log uzupełnia puste pole łączności.

– **Import z pliku ADIF** – np. eksport z HRDLog.net (ten serwis nie ma interfejsu pobierania potwierdzeń), raport LoTW albo plik z innego programu; brane są pola LOTW_QSL_RCVD, EQSL_QSL_RCVD, APP_QRZLOG_STATUS.

– **Od początku** – wszystkie potwierdzenia, nie tylko nowe (pierwszy raz; LoTW przy dużym dzienniku nawet kilka minut).

– **Automatycznie raz dziennie** (domyślnie włączone): 2 minuty po starcie programu i potem co godzinę program pobiera nowe potwierdzenia z serwisów, z których ostatnie pobranie było ponad dobę temu, i daje znać alertem, np. „5 nowych potwierdzeń – LoTW · nowy potwierdzony kraj: Malawi” (kliknięcie otwiera okno dziennika). Przy każdym serwisie widać godzinę następnego pobrania.

Dopasowanie jak zaleca ARRL: znak (także z /P), pasmo i czas ±30 min; tryb rozstrzyga tylko przy kilku pasujących łącznościach. Potwierdzenia bez łączności w dzienniku są pokazane w osobnej liście.

- Kolumna **QSL** w tabeli: **L** – LoTW, **E** – eQSL, **Q** – QRZ, **C** – Club Log. Filtr **Wszystkie / Potwierdzone / Niepotwierdzone** obok wyszukiwania. Do dyplomu DXCC ARRL liczy się tylko LoTW – eQSL i QRZ można dołączyć do statystyk w oknie potwierdzeń („licz też…”). Potwierdzenia zaimportowane wcześniej z innego programu (te same pola ADIF) są rozpoznawane od razu.
- **Mapa łączności…** (okno dziennika) – Twoje łączności na **kuli ziemskiej 3D** (obraz satelitarny z rzeźbą terenu; po oddaleniu globus – na Macach z procesorem Apple, na Intel płaska mapa). Obracanie myszą lub gładzikiem, przybliżanie kółkiem, szczypaniem albo przyciskami + / − / ⟲. **Kolory**: pasmo (jak na mapie propagacji), emisja (CW, fonia, FT8, FT4, RTTY, inne cyfrowe) albo potwierdzenie (LoTW, opcjonalnie eQSL/QRZ). **Filtry**: pasmo, emisja, okres (cały okres, 24 godziny, 30 dni, 12 miesięcy, ten rok), kontynent, tylko potwierdzone. **Linie po kole wielkim** od Twojej stacji (przy wielu punktach warto zawęzić filtry). Położenie z lokatora, a bez niego – środek kraju z cty.dat (**punkty przybliżone**, półprzezroczyste; można je ukryć). Punkty są rysowane jedną warstwą, więc mapa działa płynnie także przy tysiącach łączności; gęste obszary rozdzielają się po przybliżeniu. Legenda z liczbami, na dole statystyka (QSO, kraje, kontynenty, najdalsza łączność); **kliknięcie punktu** (przy dowolnym przybliżeniu) – żółty znacznik z dymkiem, szczegóły na dole i **Edytuj…**.
- **Dyplomy…** (okno dziennika) – zakładki **DXCC**, **WAZ**, **WPX**, **VUCC**, **POTA**, wszystkie w tym samym układzie: podsumowanie u góry, tabela z kolumną dla każdego pasma (✓ – potwierdzone na paśmie, W – zrobione bez potwierdzenia; pozycja na pomarańczowo – bez żadnego potwierdzenia), wiersz „Razem”, filtr „Bez potwierdzenia”, wyszukiwanie, sortowanie (kolejność, nazwa, pierwsze QSO), **Eksport CSV**. Potwierdzenie: LoTW, a eQSL i QRZ – jeśli zaznaczysz „licz też…”.

– **DXCC** (ARRL) – kraje w kategoriach **mieszane**, **fonia** (SSB, AM, FM, SSTV), **CW**, **cyfrowe**; zrobione z wszystkich aktualnych jednostek, potwierdzone z najbliższym progiem (100, 150… Honor Roll), suma kraj-pasmo do **DXCC Challenge** (160–6 m). Kraj z cty.dat (także znaki przenośne; kraje WAE, np. IT9, liczone jak DXCC – Włochy).

– **WAZ** (CQ) – 40 stref CQ: zrobione i potwierdzone z 40, **lista brakujących stref** i stref bez potwierdzenia. Strefa z pola CQZ łączności, a gdy go brak – z cty.dat.

– **WPX** (CQ) – prefiksy znaków wg zasad WPX: SP5XTF → SP5, 3Z9X → 3Z9, S50A → S50, RAEM → RA0, W1AW/4 → W4, DL/SP5XTF → DL0; przyrostki /P /M /MM /QRP pomijane.

– **VUCC** (ARRL) – kwadraty lokatora (4 znaki) na pasmach od 6 m; przy każdym paśmie potwierdzone kwadraty i próg dyplomu (6 m i 2 m – 100, 1,25 m i 70 cm – 50, wyżej – 25).

– **POTA** – upolowane parki z dziennika (POTA_REF / SIG_INFO), z datą pierwszej łączności, stacją i pasmami; POTA nie wymaga potwierdzeń QSL.

– **IOTA** (RSGB) – wyspy z pola IOTA (np. EU-005), z potwierdzeniami; **SOTA** – szczyty (SOTA_REF), **WWFF** – obszary przyrodnicze (WWFF_REF) – liczone z dziennika; numery także z pól SIG/SIG_INFO zapisanych przez inne programy.

– **PGA** – polskie gminy: łączności z SP z kodem gminy w polu CNTY (wpisywanym w oknie edycji QSO → **Referencje dyplomów**).

- **Plik i kopie** (menu po prawej nad tabelą) – import i eksport ADIF, kopia w iCloud (włączenie, „Zrób kopię teraz”, „Pokaż w Finderze”), przywracanie z kopii i usuwanie całego dziennika. Nad tabelą zostają: wyszukiwanie i filtry (pierwszy wiersz) oraz Edytuj…, Usuń…, Statystyki…, Mapa łączności…, Dyplomy…, Potwierdzenia QSL… i Usługi online… (drugi wiersz).
- **Kopia w iCloud** (domyślnie włączona) – dodatkowa kopia poza Makiem, w iCloud Drive, folder **FT-710 Control/Kopie dziennika**: plik `dziennik-RRRR-MM-DD.json` z każdego dnia (30 ostatnich dni) i `dziennik-najnowszy.adi` z całym dziennikiem w formacie ADIF – otworzy go każdy program do logowania, także na innym komputerze. Kopia jest aktualizowana najwyżej co 10 minut po zmianach i przy zamykaniu programu; pusty dziennik nigdy nie nadpisuje kopii. Menu **iCloud**: stan ostatniej kopii, **Zrób kopię teraz**, **Pokaż w Finderze**. Wymaga włączonego iCloud Drive (Ustawienia systemowe → Apple ID → iCloud); przy pierwszej kopii macOS może zapytać o dostęp do iCloud Drive.
- **Przywróć z kopii…** – lista kopii (stan z ostatniego uruchomienia, sprzed usunięcia, sprzed przywrócenia, kopie dnia z iCloud Drive) z datą i liczbą QSO albo dowolny plik kopii. **Dołącz do dziennika** dodaje brakujące łączności (duplikaty są pomijane), **Zastąp dziennik…** podmienia cały dziennik po potwierdzeniu – wcześniej zapisując kopię bieżącego stanu.
- **Import ADIF** najpierw sprawdza plik i pokazuje podgląd: ile łączności jest nowych, ile to **duplikaty** (lista z łącznością, z którą się pokrywają) i ile rekordów jest błędnych. Zapisywane są tylko nowe, po kliknięciu „Importuj nowe”. Duplikat = ten sam znak, pasmo, tryb (SSB/USB/LSB traktowane jako SSB) i czas w odstępie do 10 minut; wykrywane są też rekordy powtórzone w samym pliku. Te same zasady obowiązują przy QSO z WSJT-X i przy dołączaniu kopii.
- **Usuwanie łączności:** zaznacz jedną albo kilka (⌘/⇧ + kliknięcie) i naciśnij **Delete**, przycisk **Usuń…** albo prawy przycisk → „Usuń…” – z potwierdzeniem; pojedynczą łączność można też usunąć w oknie edycji (**Usuń łączność…**). **Usuwanie w serwisach:** jeśli łączność była wysłana do **Club Log** albo **QRZ Logbook**, okno potwierdzenia ma zaznaczone „Usuń także w serwisach” – program usuwa ją tam od razu (Club Log: najwyżej 10 łączności naraz, więcej – ręcznie w Club Log; QRZ: numer łączności zapamiętany przy wysyłce, a dla starszych wyszukany w QRZ po znaku, paśmie i czasie). **LoTW** z zasady nie pozwala usuwać wysłanych łączności, a w **eQSL** i pozostałych serwisach trzeba je usunąć ręcznie na stronie – okno o tym przypomina. Odznaczenie pól usuwa łączność tylko z dziennika w programie. (Log zawodów ma osobne usuwanie – zakładka ZAWODY.)
- **Wyszukiwanie i filtry** nad tabelą: szukanie po znaku, kraju i imieniu; pasmo, emisja (CW, fonia, FT8, FT4, RTTY, inne cyfrowe), okres (24 godziny, 30 dni, 12 miesięcy, ten rok) i potwierdzenia – łączą się ze sobą. **Sortowanie** – kliknięcie nagłówka kolumny (data, znak, pasmo, częstotliwość, QSL, kraj, lokator, uwagi).
- **Statystyki…** – podsumowanie (łączności, różne stacje, kraje DXCC, dni z łącznościami, najlepszy dzień) i wykresy: łączności w latach, pasma, emisje, kontynenty, godziny UTC; wybór okresu.
- **Referencje dyplomów** w oknie edycji QSO: gmina (CNTY), IOTA, SOTA, WWFF, POTA – standardowe pola ADIF.
- **Import i eksport ADIF** (ADIF 3.1.4, z polami COUNTRY, DXCC, CQZ, ITUZ, DISTANCE).
- **Odbieraj QSO z WSJT-X / JTDX** – w WSJT-X: Settings → Reporting → UDP Server `127.0.0.1`, port `2237`. Łączność uzupełnia się zaraz po dodaniu danymi z QRZ/HamQTH (imię, QTH… – tylko puste pola; lokator z WSJT-X zostaje).

Dane: `~/Library/Application Support/FT710Control/logbook.json` (kopia przy każdym uruchomieniu).

- **Dane z QRZ przy wpisywaniu znaku** (formularz dziennika, „Dodaj QSO…”, SSTV/CW/RTTY, panel zdalny): imię, QTH i lokator wpisują się same. Po zmianie znaku (niepełny „SP5X”, poprawka ostatniej litery) dane poprzedniego znaku znikają, a wchodzą dane nowego – pola poprawione ręcznie zostają bez zmian.

**Ręczne dodanie QSO** (formularz dziennika na karcie głównej → **Dodaj ręcznie…**, z tym, co już wpisano w formularzu; albo okno dziennika → **Dodaj QSO…**)

- Np. łączności z drugiego radia na **2 m, 70 cm, 23 cm** (albo HF): znak z QRZ/HamQTH, **data i godzina UTC**, **pasmo** (160 m … 3 cm) z podpowiedzią typowej częstotliwości dla emisji (do zmiany; częstotliwość musi leżeć w paśmie), **emisja** (także MSK144 i Q65), RST, imię, QTH, **lokator** (z nim łączność liczy się do VUCC), uwagi.
- **Propagacja** (ADIF PROP_MODE): przemiennik, satelita (z nazwą, np. QO-100 – wymagane przez LoTW), tropo, sporadyczne E, meteor scatter, EME, zorza, F2. **Moje radio** i **moc** (MY_RIG, TX_PWR) – zapamiętywane, więc dla drugiego radia wpisujesz je raz.
- **Zapisz i następne** – zapisuje i czyści znak, a data, pasmo, emisja i radio zostają (wygodne przy dopisywaniu serii łączności). Zapis jak w dzienniku programu: kraj, strefy, odległość, wysyłka do serwisów.
- **Eksport ADIF zaznaczonych łączności**: przycisk **Eksportuj…** obok Edytuj / Usuń, pozycja *Eksportuj do ADIF…* w menu pod prawym przyciskiem, a w menu **Plik i kopie** – cały dziennik, zaznaczone albo widoczne wg filtra. Nazwa pliku z datą i liczbą QSO (jedna łączność – znak stacji).

---
← [Ekran – kolory i tryb 3D](PL-Ekran-kolory-i-tryb-3D) · [Strona główna](Home) · [Usługi online (LoTW, QRZ, eQSL, WRL…)](PL-Uslugi-online-LoTW-QRZ-eQSL-WRL) →
