# POTA – Parki w eterze

*[English version](POTA-Parks-on-the-Air)*

Zakładka **POTA**: spoty aktywatorów z parków (Parks on the Air), statystyki użytkownika i polowanie na parki jednym kliknięciem.

### Statystyki

- Pole znaku jest **edytowalne** – domyślnie (puste) używany jest znak z profilu stacji; można wpisać dowolny znak i kliknąć **Pobierz**.
- Pokazywane: aktywacje (i próby), parki i QSO jako aktywator, parki i QSO jako łowca, liczba dyplomów i wyróżnień. **Profil na pota.app** otwiera pełny profil w przeglądarce.
- Dane są publiczne – nie trzeba logować się na pota.app ani podawać hasła.

### Spoty

- Lista bieżących aktywacji (jedna pozycja na aktywatora i park), odświeżana **co 60 s** – API POTA utrzymują wolontariusze, więc program nie pyta częściej.
- **Zakończone aktywacje** (filtr „QRT / zakończone”) – aktywacje, które zniknęły z listy albo zgłosiły QRT, są pokazywane jeszcze przez godzinę (wyszarzone, „koniec”). Program zna tylko te, które widział, gdy był uruchomiony.
- **Filtry jak na pota.app** (zapamiętywane): **Pasmo**, **Emisja** (CW / fonia / cyfrowe), **Program** (kraj programu z numeru parku, np. US, SP, DL) – przy każdej opcji liczba spotów; **Wiek** (5–60 min albo wszystkie – według ostatniego spotu aktywacji); **QRT / zakończone** – pokaż / ukryj; **Ukryte** – aktywacje ukryte ręcznie (menu prawego przycisku → **Ukryj tę aktywację**, wracają po 24 h); **Upolowane** – pokaż / ukryj parki, które już masz w dzienniku; **Wyróżnianie** – w jakiej emisji liczyć „nowy park” (mieszane / fonia / CW / cyfrowe: np. przy CW park zrobiony tylko fonią nadal jest nowy). **Sortowanie** – lista wyboru albo kliknięcie nagłówka kolumny; pasma od 160 m w górę. **⏸** – wstrzymanie odświeżania, obok odliczanie do następnego.
- **Kolory**: park **fioletowy i pogrubiony** – nowy, nie ma go w Twoim dzienniku; wiersz **szary** – aktywacja zakończona albo ten aktywator z tym parkiem już zrobiony dziś na tym paśmie.

### Kliknięcie spotu

- Radio przestraja się na częstotliwość aktywatora z trybem: CW, LSB poniżej 10 MHz / USB powyżej, AM, FM, DATA-U dla FT8/FT4 i innych cyfrowych.
- Znak aktywatora trafia do formularza **DZIENNIK**, a numer parku pokazuje się pod nim („POTA: US-0062 – …”). Przy zapisie QSO dostaje pola ADIF **SIG=POTA**, **SIG_INFO** i **POTA_REF** (oraz uwagę „POTA US-0062”, jeśli pole uwag jest puste) – POTA liczy je po wysłaniu dziennika. Numer parku obowiązuje tylko dla znaku tego aktywatora; ✕ go usuwa.
- **Dwuklik** – to samo i przejście do zakładki DZIENNIK. Menu prawego przycisku: park na pota.app, aktywator na QRZ.com.
- Parki „upolowane” program odczytuje z dziennika (POTA_REF albo SIG_INFO przy SIG=POTA), także z łączności zaimportowanych z innych programów.

API POTA jest nieoficjalne i może się zmienić bez zapowiedzi – jeśli spoty przestaną się pojawiać, komunikat błędu jest w prawym górnym rogu zakładki.

- **Kafelki pasm** nad listą (jak w DX Cluster): kilka pasm naraz (np. 20, 17 i 15 m), przy paśmie liczba spotów; „Wszystkie” – bez filtra. W wąskim oknie statystyki i filtry przechodzą do kolejnego wiersza.

---
← [Narzędzia: pomiar SWR i kto mnie słyszy](PL-Narzedzia-pomiar-SWR-i-kto-mnie-slyszy) · [Strona główna](Home) · [Alerty](PL-Alerty) →
