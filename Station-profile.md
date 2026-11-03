# Station profile

*[Wersja polska](PL-Profil-stacji)*

The **Station profile** window opens on first launch, and later from the **FT710Control → Station profile…** menu (⇧⌘,).

- Program **language** – Polski / English.
- **Your station:** call sign, name, QTH, grid, country, DXCC / CQ / ITU.
- **Fetch from QRZ** – after entering your call, fills the other fields from QRZ.com. If no QRZ account is saved yet, it can be entered in the same window (the password goes to the macOS Keychain).
- **HamQTH.com** (free) – a free callbook: name, QTH, locator, country and zones. Works on its own (no QRZ account) or together with QRZ: when QRZ does not know a call or (without an XML subscription) gives no locator and address, HamQTH fills the gaps. Create an account at hamqth.com; the password goes to the keychain. The whole program uses the lookup: the log, the station card, “Fill from QRZ”, contests, the remote panel.
- The map shows the location from your grid – a quick check that the grid is correct.

### Where the program uses this data

- Logbook: “My call” and “My grid” – distances, bearings, path map.
- Every logged QSO (also from WSJT-X): ADIF fields `MY_NAME`, `MY_CITY`, `MY_COUNTRY`, `MY_DXCC`, `MY_CQ_ZONE`, `MY_ITU_ZONE` – included in exports and online services.
- DX Cluster: login with your call sign (when the “Call” field in the cluster tab is empty).
- Online services: call sign for eQSL, HRDLog.net and Club Log, if not set yet.

---
← [Getting started](Getting-started) · [Home](Home) · [VFO and tuning](VFO-and-tuning) →
