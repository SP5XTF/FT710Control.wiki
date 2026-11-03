# Profil stacji

*[English version](Station-profile)*

Okno **Profil stacji** otwiera się przy pierwszym uruchomieniu, a później z menu **FT710Control → Profil stacji…** (⇧⌘,).

- **Język** programu – Polski / English.
- **Twoja stacja:** znak, imię i nazwisko, QTH, lokator, kraj, DXCC / CQ / ITU.
- **Pobierz z QRZ** – po wpisaniu znaku wypełnia pozostałe pola danymi z QRZ.com. Jeśli konto QRZ nie jest jeszcze zapisane, można je podać w tym samym oknie (hasło trafia do pęku kluczy macOS).
- **HamQTH.com** (bezpłatnie) – darmowa baza znaków: imię, QTH, lokator, kraj i strefy. Działa sama (bez konta QRZ) albo razem z QRZ: gdy QRZ nie zna znaku albo bez subskrypcji XML nie podaje lokatora i adresu, braki uzupełnia HamQTH. Konto zakłada się na hamqth.com; hasło trafia do pęku kluczy. Z wyszukiwania korzysta cały program: dziennik, karta stacji, „Uzupełnij z QRZ”, zawody, panel zdalny.
- Mapka pokazuje położenie według lokatora – szybka kontrola, czy lokator jest poprawny.

### Gdzie program używa tych danych

- Dziennik: „Mój znak” i „Mój lokator” – odległości, azymuty, mapa trasy.
- Każda zapisana łączność (także z WSJT-X): pola ADIF `MY_NAME`, `MY_CITY`, `MY_COUNTRY`, `MY_DXCC`, `MY_CQ_ZONE`, `MY_ITU_ZONE` – trafiają do eksportu i usług online.
- DX Cluster: logowanie Twoim znakiem (gdy pole „Znak” w zakładce klastra jest puste).
- Usługi online: znak dla eQSL, HRDLog.net i Club Log, jeśli nie był jeszcze ustawiony.

---
← [Pierwsze kroki](PL-Pierwsze-kroki) · [Strona główna](Home) · [VFO i strojenie](PL-VFO-i-strojenie) →
