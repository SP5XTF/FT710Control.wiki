# Rozwiązywanie problemów

*[English version](Troubleshooting)*

**„Brak odpowiedzi” po połączeniu** – wybierz drugi port z pary, sprawdź CAT RATE = 38400 w radiu i prędkość w pasku stanu.

**Skop: „Brak biblioteki FTDI do skopu (libft4222)”** – w programie z obrazu .dmg biblioteki są wbudowane: pobierz program ponownie z GitHuba. Przy programie zbudowanym ze źródeł zainstaluj obie biblioteki FTDI (libft4222 i libftd2xx) w `/usr/local/lib` i zdejmij kwarantannę (`xattr`). **„Nie można otworzyć FT4222”** – SCU-LAN10 = ON, ponowne podłączenie USB, żaden inny program nie używa skopu.

**macOS pyta o hasło do pęku kluczy (QRZ)** – kliknij „Zawsze pozwalaj”. Po każdej nowej kompilacji programu macOS pyta ponownie (traktuje ją jak nowy program).

**Kontrolka wyszarzona** – radio nie odpowiedziało na jej komendę; szczegóły w oknie Pomoc → Dziennik CAT.

**Brak dźwięku z radia** – zgoda na mikrofon dla programu (Ustawienia systemowe → Prywatność i ochrona → Mikrofon), właściwe urządzenie „Z radia (RX)”.

**Waterfall się zacina** – sprawdź liczniki w pasku stanu (temat „Diagnostyka”) i prześlij je przy zgłoszeniu.

**DX Cluster nie łączy** – spróbuj innego węzła z menu; komunikaty węzła widać w konsoli.

**Klucz CW nie nadaje** – sprawdź w radiu: tryb CW, BK-IN włączony, PC KEYING = DTR (albo RTS, zgodnie z wyborem w programie); w programie port klucza = drugi port radia (nie port CAT). „Nie można otworzyć portu klucza” – port zajęty przez inny program (np. WSJT-X ustawiony na PTT przez ten port).

**Dekoder CW pisze śmieci** – sprawdź SNR (pasek w zakładce CW) i wskaż stację kliknięciem w widmo; przy kilku stacjach blisko siebie zawęź filtr radia (RX BW).

**Odzyskanie dziennika** – w oknie dziennika kliknij **Przywróć z kopii…** i wybierz kopię. Ręcznie: kopie są w `~/Library/Application Support/FT710Control/` (`logbook-kopia.json`, `logbook-przed-….json`) – zamknij program, zmień nazwę wybranej kopii na `logbook.json` i uruchom program ponownie. Gdy dysk Maca uległ awarii: kopie dnia są w iCloud Drive (folder **FT-710 Control/Kopie dziennika**) – na nowym komputerze przywróć je przez **Przywróć z kopii…**, a plik `dziennik-najnowszy.adi` zaimportujesz do dowolnego programu.

**Raport diagnostyczny** (menu **Pomoc → Zapisz raport diagnostyczny…**)

- Jeden plik tekstowy do dołączenia do zgłoszenia błędu na GitHubie (Issues): wersja programu, macOS, model Maca, stan połączenia z radiem, ostatnie wpisy dziennika CAT i skopu, urządzenia dźwiękowe, stan FT8, pracy zdalnej i CAT Share oraz ustawienia – **bez haseł**. Zapisz go zaraz po wystąpieniu problemu, przed zamknięciem programu.

---
← [Skróty](PL-Skroty) · [Strona główna](Home) · [O programie](PL-O-programie) →
