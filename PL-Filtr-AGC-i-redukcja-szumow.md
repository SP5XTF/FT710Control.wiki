# Filtr, AGC i redukcja szumów

*[English version](Filter-AGC-and-noise-reduction)*

**RX DSP / Filtr** (lewa kolumna)

- Wykres pokazuje pasmo przepustowe w zakresie audio 0–4 kHz: trapez = szerokość i SHIFT, czerwone wcięcie = NOTCH, bursztynowe przegięcie = CONTOUR, znacznik DNF.
- **RX BW** – szerokość filtra (obok opisu indeks zgłoszony przez radio). W AM/FM szerokość jest stała.
- **SHIFT** – przesunięcie pasma (krok 20 Hz), przycisk **0** zeruje.
- **NOTCH** (ręczny) z częstotliwością, **DNF** (automatyczny notch), **CONTOUR** z częstotliwością.
- **AGC**: FAST / MID / SLOW / AUTO.

### Prawa kolumna

- **AF, SQL, RF** – głośność, blokada szumów, wzmocnienie w.cz.; **TX** – moc nadajnika.
- **IPO / AMP1 / AMP2** – przedwzmacniacz, **ATT** – tłumik.
- **DNR, NB, PROC** – jak w radiu: **przycisk** włącza i wyłącza, **suwak** obok (odpowiednik pokrętła) zmienia poziom zapamiętany w radiu – także przy wyłączonej funkcji (suwak przygaszony); ponowne włączenie wraca do tego poziomu.
- **MIC, AMC** – poziom mikrofonu i automatycznej kontroli mocy.

Ustawienia są odczytywane z radia po połączeniu i co ok. 3 s, więc zmiany gałkami na radiu też są widoczne. Kontrolka wyszarzona = radio nie odpowiedziało na jej komendę (lista w oknie **Pomoc → Dziennik CAT**, ⌥⌘L).

- **NAR** – wąski filtr radia (przycisk w ramce „RX DSP / Filtr”, obok NOTCH, DNF i CONTOUR; także w panelu zdalnym, sekcja Filtr). Szerokość RX BW zmienia się wtedy na zakres wąski radia. **DNR** – cyfrowa redukcja szumu radia (prawa kolumna: włączenie i poziom 1–15; w panelu zdalnym – sekcja Odbiór).

---
← [VFO i strojenie](PL-VFO-i-strojenie) · [Strona główna](Home) · [Nadawanie i bezpieczeństwo](PL-Nadawanie-i-bezpieczenstwo) →
