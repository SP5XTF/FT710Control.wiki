# O programie

*[English version](About)*

**FT-710 Control** – sterowanie Yaesu FT-710 na macOS.

Odczyt skopu FT-710 przez FT4222 opiera się na protokole z projektu **RigControl Web** (Jason Weisberger NT0Y, licencja Apache 2.0) – szczegóły w pliku `THIRD_PARTY_NOTICES.md`. Biblioteki FTDI (LibFT4222, D2XX) nie są dołączone i podlegają licencji FTDI.

Dekoder FT8/FT4: **ft8_lib** (Kārlis Goba YL3JG, licencja MIT; zawiera KISS FFT, Mark Borgerding, BSD). Protokoły FT8 i FT4: K1JT, K9AN, G4WJS (WSJT-X).

Mapy: Apple MapKit. Dane stacji: QRZ.com (interfejs XML, wymaga konta).

### Wersja beta, aktualizacje, licencja

- Program jest w publicznej wersji beta: https://github.com/sp5xtf/FT710Control – tam nowe wersje (Releases) i zgłaszanie błędów (Issues).
- **Aktualizacje:** program sprawdza nowe wersje na GitHub przy starcie i raz na dobę; gdy jest nowsza, na pasku stanu pojawia się pomarańczowy przycisk „Nowa wersja …”. Ręcznie: menu FT710Control → **Sprawdź aktualizacje…**.
- **Licencja:** GNU GPL v3.0 – program wolny i otwarty; składniki zewnętrzne i ich licencje – plik THIRD_PARTY_NOTICES.md.

**Kopia ustawień programu** (menu **Plik**)

- **Zapisz ustawienia programu…** – wszystkie ustawienia (profil stacji, porty, skop i ekran, FT8, makra, alerty, serwisy, praca zdalna, korektory…) do pliku `.ft710settings`. **Bez haseł** (QRZ, HamQTH, Club Log, LoTW, praca zdalna – po przywróceniu wpisz je ponownie) i **bez dziennika łączności** (ma własne kopie).
- **Przywróć ustawienia programu…** – wczytuje plik (pokazuje datę i wersję kopii), po potwierdzeniu zastępuje ustawienia i uruchamia program ponownie. Bieżące ustawienia zapisują się wcześniej automatycznie w ~/Library/Application Support/FT710Control/Settings backups – przywrócenie da się cofnąć.
- Przydatne przy przenosinach na nowego Maca i po ponownej instalacji.

---
← [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow) · [Strona główna](Home)
