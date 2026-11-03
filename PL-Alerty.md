# Alerty

*[English version](Alerts)*

**Alerty** dają znać o ciekawych stacjach, także gdy patrzysz na inną zakładkę albo nie siedzisz przy komputerze. Dzwonek w pasku zakładek (obok „Diagnostyka USB”) pokazuje liczbę nieprzeczytanych; kliknięcie otwiera listę.

**Rodzaje** (w kolejności ważności – gdy pasuje kilka, alert dostaje pierwszy zaznaczony):

- **Ktoś mnie woła (FT8)** – komunikat FT8/FT4 z Twoim znakiem jako adresatem.
- **Obserwowany znak** – znak z Twojej listy (np. DXpedycje), z dowolnego źródła.
- **Nowy kraj DXCC**, **Kraj niepotwierdzony**, **Nowy kraj DXCC na paśmie**, **Kraj niepotwierdzony na paśmie** – jak kolory w FT8 i kolumna DXCC w klastrze (potwierdzenia: LoTW, opcjonalnie eQSL i QRZ).
- **Nowy park POTA** – aktywacja z parku, którego nie masz w dzienniku.
- **Nowe potwierdzenia QSL** – automatyczne pobieranie (raz dziennie) przyniosło nowe potwierdzenia; w treści liczba, serwisy i kraje, które stały się potwierdzone. Kliknięcie otwiera okno dziennika.

Domyślnie włączone wszystkie oprócz „niepotwierdzony na paśmie” (na zatłoczonym paśmie bywa go dużo).

**Źródła**: DX Cluster (nowe spoty), FT8/FT4 (komunikaty z każdego cyklu, tylko CQ dla kategorii krajów), POTA (nowe aktywacje). Każde można wyłączyć; opcjonalnie tylko wybrane **pasma**.

### Dostarczanie

- **Dźwięk** (do wyboru, przycisk „Odtwórz”) i **powiadomienie macOS** – kliknięcie powiadomienia otwiera program i działa jak kliknięcie alertu. Powiadomienia działają w zbudowanej aplikacji (build_app.sh / DMG); przy pierwszym alercie macOS zapyta o zgodę (Ustawienia systemowe → Powiadomienia → FT-710 Control).
- **Bez zalewu**: ten sam znak, rodzaj i pasmo – najwyżej raz na 30 minut (wywołanie w FT8 – co 2 minuty); dźwięk i powiadomienie najwyżej co 5 s – przy serii reszta trafia tylko na listę; spoty przysłane hurtem tuż po połączeniu z klastrem i pierwsza lista POTA po starcie nie alarmują.

**Lista alertów**: czas UTC, rodzaj (kolor), znak, częstotliwość, pasmo, tryb, źródło, kraj / park / treść komunikatu; kropka – nieprzeczytany. **Kliknięcie** robi to samo, co kliknięcie w źródle: DX Cluster – strojenie i znak do dziennika; POTA – strojenie, znak i park; FT8 – przejście do zakładki FT8/FT4, odbiór na tej stacji i znak do dziennika. **Przeczytane**, **Wyczyść**, ⚙ – ustawienia. Lista trzyma 200 ostatnich alertów (do zamknięcia programu).

---
← [POTA – Parki w eterze](PL-POTA-Parki-w-eterze) · [Strona główna](Home) · [Zawody – punktacja i Cabrillo](PL-Zawody-punktacja-i-Cabrillo) →
