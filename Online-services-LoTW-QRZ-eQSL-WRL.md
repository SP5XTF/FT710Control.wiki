# Online services (LoTW, QRZ, eQSL, WRL…)

*[Wersja polska](PL-Uslugi-online-LoTW-QRZ-eQSL-WRL)*

Logbook window → **Online services…**. On the left, the list of services with their state (no credentials / auto-upload / last upload), on the right the settings of the selected service.

### Supported services

- **LoTW** – signing and upload with **TQSL** (ARRL). TQSL must be installed with a certificate and a station location; in the settings give the path to TQSL (default `/Applications/TrustedQSL/…`) and the station location name. **Certificate passphrase**: by default the program does not pass it – if the certificate has a passphrase, TQSL asks for it in its own window when signing (the passphrase does not pass through the program). The “Pass the certificate passphrase to TQSL automatically” switch is more convenient for automatic uploads, but TQSL accepts the passphrase only on the command line, so other programs on this Mac can see it while signing. **Downloading confirmations** also needs the login and password for the lotw.arrl.org **website** (not the certificate password) – the fields below the TQSL settings; downloading: logbook window → **QSL confirmations…**.
- **QRZ Logbook** – API key from QRZ: Logbook → Settings → API. Uploading requires a QRZ subscription.
- **eQSL** – user and password as on eqsl.cc, optionally the QTH Nickname.
- **Club Log** – e-mail, call sign, application password and an API key. The key identifies the program, not the user – request it once after logging in at clublog.org/requestapikey.php. Single QSOs go right after logging (realtime.php); **Upload pending** sends the backlog as one ADIF file (putlogs.php) – Club Log forbids serial uploads through realtime.php. After any error (HTTP code other than 200, wrong password, rejected key) automatic uploads to Club Log are **paused** – new QSOs do not retry, so the account is not locked; after fixing the settings click **Upload pending**.
- **HRDLog.net** – call sign and Upload Code from your hrdlog.net profile.
- **Cloudlog / Wavelog** – your server address, station profile ID and a read/write API key.
- **World Radio League** – API key from WRL (Integrations → Developer API). The logbook ID is optional: without it QSOs go to the default logbook; **Test** lists your logbooks with IDs if there is no default. WRL accepts at most 60 QSOs per minute – “Upload pending” sends one per second.

### Uploading

- **Upload automatically after logging a QSO** – a new QSO (logged manually or from WSJT-X) is sent to the enabled services right away. The result is shown under the form in the LOG tab, e.g. “SP5XX: LoTW ✓ · QRZ Logbook ✓”.
- **Importing an ADIF file uploads nothing** – so an old log is not sent again.
- **Upload pending (N)** – uploads QSOs not yet sent to that service (e.g. after an error or no internet).
- **Mark all as sent…** – when the log was already uploaded by another program.
- A duplicate reported by a service counts as “already sent”, not as an error.
- **Test** checks the credentials (Club Log and HRDLog.net have no test – they are checked on the first upload).

Each QSO's upload state is stored in standard ADIF fields (e.g. `LOTW_QSL_SENT`, `QRZCOM_QSO_UPLOAD_STATUS`, `EQSL_QSL_SENT`), so it carries over to exports; it is also shown in the QSO editor. Passwords and API keys are kept in the macOS Keychain.

Edits made after uploading are sent automatically only to **World Radio League** (the only service with an update interface). In the other services, correct the QSO on the service's website.

---
← [Logbook, QRZ.com and map](Logbook-QRZ-com-and-map) · [Home](Home) · [DX Cluster](DX-Cluster) →
