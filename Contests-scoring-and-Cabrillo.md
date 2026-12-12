# Contests – scoring and Cabrillo

*[Wersja polska](PL-Zawody-punktacja-i-Cabrillo)*

The **CONTEST** tab: fast QSO entry, live scoring and multipliers, Cabrillo export.

**Contest database:** CQ World Wide DX, CQ WPX, IARU HF Championship, SP DX Contest, ARRL International DX and a general contest (RST + serial). Each shows the dates, exchange, scoring and a link to the rules. In the SP DX Contest and ARRL DX the program detects by itself whether you are an SP / W/VE station or a foreign one.

**Country database (cty.dat):** scoring needs the cty.dat file (AD1C, country-files.com) – the **Update country database** button. Update it before major contests (new prefixes, special stations).

### Operating:

- **New contest…** – choose the contest and mode; serials start at 001, the score at zero.
- Type a call – you immediately see the country, continent and zones, **DUPE** (red), points and **NEW** multiplier (green). The CQ / ITU zone is suggested from the country database.
- **Enter** logs, **Esc** clears. A dupe is logged only after a second Enter (0 points).
- **My exchange** – zone, province letter (SP DX Contest), power or state; serials are counted by the program.
- **Score:** QSOs, points and multipliers per band, total score, rate (QSO/h).

**Contest log:** every contest has a **separate log** (a file per session) – QSOs do not go to the main logbook or to automatic uploads to services. The **CONTEST LOG** table shows all QSOs (newest at the top): **double-click** or the **Edit…** button – change the call, UTC time, band, mode, RST and exchanges; the **Delete…** button, the **Delete** key, right-click → **Remove from the contest log…** or **Delete QSO…** in the edit window – removal (score and Cabrillo are recalculated at once; the main logbook is unchanged). **Add to logbook…** – copies the contest QSOs to the main logbook with the standard ADIF contest fields (CONTEST_ID, STX/SRX, exchanges); those already there (same call, band, time ±2 min) are skipped; uploading to services afterwards, deliberately: Online services → Upload pending. Contest QSOs saved by earlier versions (in the logbook) are copied to the contest log on the first start.

**Previous contests…** – a list of all contest logs (name, QSO count, dates) with an **Open** button; contests from older versions saved only in the logbook are marked “in the logbook” and get their own log when opened. “New contest…” removes nothing – earlier ones can always be opened. Contest logs and settings are in the `~/Library/Application Support/FT710Control/Contests` folder; the program run from Xcode and the one installed from the DMG share the same logs but have separate settings – if one does not know the current contest, it opens the most recently used log.

**QRZ:** after entering a call, the name, QTH and locator from QRZ.com appear below the field; they are saved with the QSO (for a station operating away from home, e.g. P4/WE9V – only the name).

**Scope:** in the CONTEST tab, clicking a station (DX Cluster, POTA) on the scope tunes the radio and puts the call into the contest field – without switching to the LOG. **Worked in contest on the scope:** stations already worked in this contest on the band (per the contest’s dupe rules – in CQ WW call and band, in contests counted per mode also the spot’s mode) are **red** (default), **hidden** or unchanged – while the CONTEST tab is open.

**DX Cluster spot:** the **Spot** button next to the contest field spots the last logged station, and **Send a DX Cluster spot…** in a QSO’s menu in the contest log – the selected one. The window shows a ready command (“DX 14025.0 DL1ABC CQ WW DX”) that can be edited before sending; it needs a cluster connection.

**Cabrillo:** **Cabrillo header…** – categories (FT-710 power: LOW), club, address, soapbox; **Export Cabrillo…** saves the .log file to send to the organiser.

The rules were checked against the official rules (CQ WPX 2025, SP DX Contest 2023–2024, IARU HF, ARRL DX, CQ WW), but organisers sometimes change them – check the rules before a contest. The score shown is the claimed score; the organiser may adjust it after log checking.

### Weekly CW mini-contests

- **CWops Test (CWT)**, **K1USN Slow Speed Test (SST)**, **ICWC Medium Speed Test (MST)** and **Tuesday's Telegraphy Contest (TTC, SPCWC)** in *New contest…*.
- CWT / SST / MST: a **Name** field and an exchange without RST; my exchange with the name (by default from the station profile, remembered for the following weeks); MST – name + serial number. Cabrillo without RST (CWOPS-CWT, K1USN-SST, ICWC-MST).
- **Call history**: name and exchange from previous weeks fill in by themselves after typing the call.
- Scoring: 1 point per QSO (once per band); multiplier CWT / MST / TTC – distinct calls, SST – states, provinces and countries.
- TTC: dupes counted per band in each 15-minute stage (up to 8 QSOs with one station), 80 and 40 m, serial continuous through the round, the current stage and time to its end in the header; Cabrillo `TTC-SPCWC`.

---
← [Alerts](Alerts) · [Home](Home) · [CAT Share (WSJT-X, JTDX)](CAT-Share-WSJT-X-JTDX) →
