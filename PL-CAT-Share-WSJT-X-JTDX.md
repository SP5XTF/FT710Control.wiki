# CAT Share (WSJT-X, JTDX)

*[English version](CAT-Share-WSJT-X-JTDX)*

CAT Share pozwala innym programom sterować radiem przez tę aplikację (jedyny właściciel portu szeregowego).

1. **Konfiguracja (⌘,) → CAT Share** → włącz serwer rigctl `127.0.0.1:4532`. Stan przełączników (serwer, „Pozwól na PTT”) jest zapamiętywany – po ponownym uruchomieniu programu serwer włącza się sam.
2. W WSJT-X: Settings → Radio:
- Rig: **Hamlib NET rigctl**, Network Server: **127.0.0.1:4532**
- PTT Method: **CAT**, Mode: **Data/Pkt**, Split Operation: **Fake It** albo **Rig**
3. Audio w WSJT-X: wejście i wyjście **USB Audio Device** (kodek radia).
4. PTT z zewnętrznych programów wymaga zaznaczenia **Pozwól na PTT**.

Rozłączenie programu w trakcie nadawania zawsze wysyła TX0. Limit czasu nadawania obowiązuje także tutaj.

- **Inne programy (RUMlogNG, loggery):** w ustawieniach radia wybierz model **„Hamlib NET rigctl”**, host 127.0.0.1, port 4532 – **nie** „Yaesu FT-710” (ten model wysyła natywne komendy CAT radia, których serwer nie rozumie; log CAT Share pokaże wtedy wskazówkę). Odpytywanie co ok. 500 ms wystarczy.
- Obsługiwany jest też **rozszerzony format rigctld** (polecenia z przedrostkiem `+`, `;`, `|` albo `,`, np. `+f`), którego używają nowsze loggery Hamlib – odpowiedzi z nazwami pól jak w oryginalnym rigctld.

### Kilka programów naraz

- CAT Share nie ma limitu połączeń – np. WSJT-X, JTDX, program logujący i GridTracker mogą być podłączone jednocześnie. Wszystkie sterują tym samym radiem: zmiana pasma czy trybu w jednym zmienia je dla wszystkich.
- **PTT:** każdy program wyłącza tylko swoje nadawanie. Radio przestaje nadawać dopiero, gdy żaden podłączony program nie trzyma PTT – „PTT wyłącz” z innego programu nie przerwie nadawania (ani programu zewnętrznego, ani FT8, RTTY czy pomiaru SWR w FT-710 Control). Rozłączenie programu zwalnia jego PTT.

---
← [Zawody – punktacja i Cabrillo](PL-Zawody-punktacja-i-Cabrillo) · [Strona główna](Home) · [Audio USB](PL-Audio-USB) →
