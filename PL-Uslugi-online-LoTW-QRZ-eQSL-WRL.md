# Usługi online (LoTW, QRZ, eQSL, WRL…)

*[English version](Online-services-LoTW-QRZ-eQSL-WRL)*

Okno dziennika → **Usługi online…**. Po lewej lista usług ze stanem (brak danych logowania / wysyłka automatyczna / ostatnia wysyłka), po prawej ustawienia wybranej usługi.

### Obsługiwane usługi

- **LoTW** – podpis i wysyłka programem **TQSL** (ARRL). Potrzebny zainstalowany TQSL z certyfikatem i lokalizacją stacji; w ustawieniach podaj ścieżkę do TQSL (domyślnie `/Applications/TrustedQSL/…`) i nazwę lokalizacji stacji. **Hasło certyfikatu**: domyślnie program go nie przekazuje – jeśli certyfikat ma hasło, TQSL sam o nie zapyta w swoim okienku przy podpisywaniu (hasło nie przechodzi przez program). Przełącznik „Przekazuj hasło certyfikatu do TQSL automatycznie” jest wygodniejszy przy automatycznej wysyłce, ale TQSL przyjmuje hasło tylko w linii poleceń, więc na czas podpisywania widzą je inne programy na tym Macu. Do **pobierania potwierdzeń** potrzebne są też login i hasło do **strony** lotw.arrl.org (nie hasło certyfikatu) – pola pod ustawieniami TQSL; pobieranie: okno dziennika → **Potwierdzenia QSL…**.
- **QRZ Logbook** – klucz API z QRZ: Logbook → Settings → API. Wysyłka wymaga subskrypcji QRZ.
- **eQSL** – użytkownik i hasło jak na eqsl.cc, opcjonalnie QTH Nickname.
- **Club Log** – e-mail, znak, hasło aplikacji oraz klucz API. Klucz identyfikuje program, nie użytkownika – prosi się o niego raz, po zalogowaniu na clublog.org/requestapikey.php. Pojedyncze QSO idą od razu po zapisie (realtime.php); **Wyślij zaległe** wysyła zaległe jednym plikiem ADIF (putlogs.php) – Club Log zabrania seryjnej wysyłki przez realtime.php. Po każdym błędzie (kod HTTP inny niż 200, złe hasło, odrzucony klucz) automatyczna wysyłka do Club Log zostaje **wstrzymana** – kolejne QSO nie ponawiają prób, żeby nie zablokować konta; po poprawieniu ustawień kliknij **Wyślij zaległe**.
- **HRDLog.net** – znak i kod wysyłania (Upload Code) z profilu na hrdlog.net.
- **Cloudlog / Wavelog** – adres własnego serwera, ID profilu stacji i klucz API z prawem zapisu.
- **World Radio League** – klucz API z WRL (Integrations → Developer API). ID dziennika jest opcjonalne: bez niego łączności trafiają do dziennika domyślnego; **Test** pokaże listę dzienników z ID, jeśli domyślnego nie ma. WRL przyjmuje najwyżej 60 łączności na minutę – „Wyślij zaległe” wysyła je co sekundę.

### Wysyłka

- **Wysyłaj automatycznie po zapisaniu QSO** – nowa łączność (zapis ręczny albo z WSJT-X) od razu trafia do włączonych usług. Wynik widać pod formularzem w zakładce LOG, np. „SP5XX: LoTW ✓ · QRZ Logbook ✓”.
- **Import pliku ADIF niczego nie wysyła** – żeby nie wysłać ponownie starego dziennika.
- **Wyślij zaległe (N)** – wysyła łączności jeszcze niewysłane do tej usługi (np. po błędzie albo braku internetu).
- **Oznacz wszystkie jako wysłane…** – gdy dziennik był już wysłany innym programem.
- Duplikat zgłoszony przez usługę jest traktowany jak „już wysłane”, nie jak błąd.
- **Test** sprawdza dane logowania (Club Log i HRDLog.net nie mają testu – sprawdzenie następuje przy pierwszej wysyłce).

Stan wysyłki każdej łączności jest zapisywany w standardowych polach ADIF (np. `LOTW_QSL_SENT`, `QRZCOM_QSO_UPLOAD_STATUS`, `EQSL_QSL_SENT`), więc przechodzi do eksportu; widać go też w edycji łączności. Hasła i klucze API są w pęku kluczy macOS.

Poprawka łączności po wysłaniu jest automatycznie przesyłana tylko do **World Radio League** (jedyny serwis z interfejsem do poprawek). W pozostałych usługach popraw ją na stronie usługi.

---
← [Dziennik, QRZ.com i mapa](PL-Dziennik-QRZ-com-i-mapa) · [Strona główna](Home) · [DX Cluster](PL-DX-Cluster) →
