# Pierwsze kroki

*[English version](Getting-started)*

### Połączenie z radiem

1. Połącz FT-710 kablem USB (gniazdo USB z tyłu radia) i włącz radio.
2. W radiu ustaw prędkość CAT: MENU → OPERATION SETTING → GENERAL → **CAT RATE = 38400**.
3. W pasku stanu (dół okna) wybierz port. Radio tworzy dwa porty o podobnych nazwach (np. `…C0` i `…C1`) – CAT działa na **pierwszym** z pary.
4. Wybierz prędkość **38400** i kliknij **Połącz** (albo Enter).

Po połączeniu w środku okna pojawi się częstotliwość, a obok przycisków strojenia napis „Połączono z FT-710”. Jeśli widać „Brak odpowiedzi”, wybierz drugi port z pary albo sprawdź CAT RATE.

**Zapamiętywanie:** po udanym połączeniu program zapamiętuje port i prędkość. Przy zaznaczonym **Auto** (pasek stanu) łączy się sam przy starcie; gdy radio jest wyłączone, czeka i łączy się, gdy port się pojawi. Ręczne „Rozłącz” zatrzymuje te próby. Waterfall (skop RF) startuje domyślnie – jeśli go wyłączysz, program to zapamięta.

### Język

Polski / English wybierasz w pasku stanu. Zmiana działa od razu, bez rozłączania radia.

### Okna

- Główne okno – panel radia i zakładki narzędzi.
- Dziennik łączności – pełna lista QSO, import/eksport ADIF, ustawienia stacji i QRZ.
- Pomoc – to okno (⌘?).

### Układ okna – mniejsze ekrany

- **Wysokość dolnego panelu** (zakładki) zmieniasz, przeciągając uchwyt nad paskiem zakładek – wysokość jest zapamiętywana. **Dwuklik na uchwycie** albo **⌥⌘B** (menu Widok) zwija panel do samego paska zakładek; kliknięcie zakładki rozwija go z powrotem.
- **Zakładki w osobnych oknach**: przycisk ⧉+ obok zakładek otwiera bieżącą zakładkę (DX CLUSTER, FT8/FT4, CW, POTA, PROPAGACJA, WIDMO AUDIO…) w osobnym oknie – można je postawić obok albo na drugim monitorze. Odpięta zakładka ma na pasku znak ↗, a jej kliknięcie wyciąga okno na wierzch. **Do okna głównego** w oknie zakładki przypina ją z powrotem. Wybór jest zapamiętywany; listę zakładek w oknach znajdziesz też w **Konfiguracja → Program**. DZIENNIK i AUDIO zostają zawsze w oknie głównym.
- **Karty okien**: przycisk ⧉ w oknie zakładki albo na pasku okien Dziennika, Pomiaru SWR, Kto mnie słyszy, Dziennika CAT, Konfiguracji i Pomocy dołącza to okno jako **kartę** do innego (np. DX Cluster + POTA w jednym oknie) i odłącza je z powrotem. Okna same się nie łączą.
- Okno można też **przeciągnąć za kartę** na pasek kart innego okna (pasek kart jest widoczny w oknach zakładek i narzędzi; wyłączenie: *Okno → Pasek kart w oknach paneli*). *Okno → Zgrupuj wszystkie okna w karty* (⌥⌘G) i *Rozdziel wszystkie karty*.
- **Układy okien** (*Okno → Układy okien*): *Zapisz bieżący układ…* pamięta, które zakładki są w osobnych oknach, które okna są otwarte, ich położenie i wielkość (także na drugim monitorze), grupy kart oraz okno główne (położenie, wysokość dolnego panelu). Przełączanie z menu albo **⌥⌘1…⌥⌘9** – okna spoza układu się zamykają, brakujące otwierają. *Przy starcie przywracaj ostatni układ* – układ z zamknięcia programu wraca po uruchomieniu.
- **Ramki lewej kolumny** (Pasmo, Tryb, RX DSP / Filtr, AGC, NR Mac) zwijasz kliknięciem tytułu – rzadko używane nie zabierają miejsca; stan jest zapamiętywany.
- Gdy kolumna się nie mieści, widać pasek przewijania. Przy niskim oknie dolny panel sam oddaje miejsce górze (VFO, wskaźniki, skop).
- **Wąskie okno** (od 1280 pt – mieści się na MacBooku Air bez zewnętrznego monitora): VFO-B pokazuje się jednym wierszem pod VFO-A (częstotliwość, tryb, TX przy SPLIT), a zakładki, które się nie mieszczą, są w menu **WIĘCEJ ▾** na końcu paska (wybrana pokazuje tam swoją nazwę).

**Konfiguracja** (menu programu → **Konfiguracja…**, ⌘,)

- Wszystkie ustawienia w jednym oknie, z opisem każdego działu: **Stacja** (profil, konta QRZ/HamQTH), **Radio i CAT** (port, prędkość, automatyczne łączenie, limit czasu nadawania), **Skop i wodospad**, **DX Cluster** (węzeł, logowanie, filtry), **FT8/FT4** (opcje sekwencji, PSKReporter), **CW – kluczowanie** (linia portu albo klucz radia, sprawdzenie radia), **Dziennik i serwisy** (LoTW, eQSL, QRZ, Club Log, HRDLog, WRL), **Alerty**, **CAT Share**, **Praca zdalna** (z tunelem Cloudflare) i **Program** (język, aktualizacje, kopia ustawień, raport diagnostyczny).
- Dawne zakładki EKRAN, CAT SHARE i ZDALNIE są teraz działami Konfiguracji. Ustawienia pracy (np. opcje FT8, kluczowanie CW, filtry DSP) zostają też w zakładkach, gdzie są potrzebne przy pracy.

---
[Strona główna](Home) · [Profil stacji](PL-Profil-stacji) →
