# Nadawanie i bezpieczeństwo

*[English version](Transmitting-and-safety)*

Nadawanie z aplikacji jest celowo zabezpieczone – wszystkie elementy w bloku na dole prawej kolumny.

- **Odblokuj TX** – bez tej zgody PTT, TUNE i komunikaty są nieaktywne. Wyłączenie zgody zawsze kończy nadawanie.
- **Limit czasu** (1 / 3 / 5 min) – na kafelku RX/TX obok wskaźników: „limit TX: 3 min” na odbiorze, a przy nadawaniu czas i limit, np. „0:42 / 3:00” (ostatnie 30 s – pomarańczowo). Po upływie aplikacja sama wysyła TX0 i blokuje PTT do puszczenia przycisku. Obejmuje PTT z aplikacji, komunikaty z pamięci radia i TUNE (ręczny mikrofon przy radiu – nie).
- **PTT** – nadawanie tylko podczas trzymania przycisku myszą.
- **TUNE** – ON/OFF włącza tuner, przycisk TUNE uruchamia strojenie (radio nadaje nośną).
- **Komunikaty** (CQ, Call, …) – odtwarzają komunikaty nagrane w pamięci radia (fonia w SSB/AM/FM, CW w CW). Opis przycisku: prawy przycisk → „Zmień opis…”. **STOP** zatrzymuje komunikat i kończy nadawanie.

**Zawsze wysyłane jest TX0:** przy rozłączeniu, zamknięciu okna lub programu (także Ctrl+C w Terminalu), wyłączeniu zgody, upływie limitu.

**SSTV, CW i RTTY:** długość obrazu SSTV oraz tekstu CW i RTTY jest sprawdzana z limitem **przed** nadaniem; SSTV i RTTY kończą nadawanie, gdy radio przestanie nadawać, a cofnięcie zgody albo rozłączenie radia zatrzymuje je niezależnie od otwartej zakładki. CW kluczowane jest linią DTR/RTS drugiego portu radia – z pominięciem strażnika czasu CAT – dlatego STOP, cofnięcie zgody na TX albo rozłączenie radia natychmiast zwalnia klucz, niezależnie od otwartej zakładki.

Pierwsze próby nadawania rób na sztucznym obciążeniu, przy małej mocy, obserwując ALC i SWR.

---
← [Filtr, AGC i redukcja szumów](PL-Filtr-AGC-i-redukcja-szumow) · [Strona główna](Home) · [Skop RF i waterfall](PL-Skop-RF-i-waterfall) →
