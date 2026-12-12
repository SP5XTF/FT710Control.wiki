# POTA – Parks on the Air

*[Wersja polska](PL-POTA-Parki-w-eterze)*

The **POTA** tab: activator spots from parks (Parks on the Air), user statistics and one-click park hunting.

### Statistics

- The call field is **editable** – when empty, the call from the station profile is used; you can type any call and click **Download**.
- Shown: activations (and attempts), parks and QSOs as an activator, parks and QSOs as a hunter, number of awards and endorsements. **Profile on pota.app** opens the full profile in the browser.
- The data is public – no pota.app login or password is needed.

### Spots

- The list of current activations (one row per activator and park), refreshed **every 60 s** – the POTA API is run by volunteers, so the program does not ask more often.
- **Ended activations** (the “QRT / ended” filter) – activations that dropped off the list or reported QRT stay visible for an hour (greyed, “ended”). The program only knows those it saw while it was running.
- **Filters as on pota.app** (remembered): **Band**, **Mode** (CW / phone / digital), **Program** (the program country from the park reference, e.g. US, SP, DL) – each option shows its number of spots; **Age** (5–60 min or all – by the activation’s latest spot); **QRT / ended** – show / hide; **Hidden** – activations hidden manually (right-click menu → **Hide this activation**, they come back after 24 h); **Hunted** – show / hide parks already in your log; **Highlight** – in which mode a “new park” is counted (mixed / phone / CW / digital: e.g. with CW a park worked only on phone is still new). **Sorting** – the picker or a click on a column header; bands from 160 m upwards. **⏸** – pause refreshing, next to it the countdown to the next refresh.
- **Colours**: park in **bold purple** – new, not in your log; **grey** row – the activation has ended or you already worked this activator in this park today on this band.

### Clicking a spot

- The radio tunes to the activator's frequency and mode: CW, LSB below 10 MHz / USB above, AM, FM, DATA-U for FT8/FT4 and other digital modes.
- The activator's call goes into the **LOG** form and the park reference is shown below it (“POTA: US-0062 – …”). When saved, the QSO gets the ADIF fields **SIG=POTA**, **SIG_INFO** and **POTA_REF** (and the comment “POTA US-0062” if the comment is empty) – POTA counts them once the log is uploaded. The park reference applies only to that activator's call; ✕ removes it.
- **Double-click** – the same and switch to the LOG tab. Right-click menu: park on pota.app, activator on QRZ.com.
- Hunted parks are read from the logbook (POTA_REF, or SIG_INFO with SIG=POTA), including QSOs imported from other programs.

The POTA API is unofficial and may change without notice – if spots stop appearing, the error message is in the top right corner of the tab.

- **Band tiles** above the list (as in DX Cluster): several bands at once (e.g. 20, 17 and 15 m), with the spot count next to each band; “All” – no filter. In a narrow window statistics and filters wrap to the next line.

---
← [Tools: SWR sweep and who hears me](Tools-SWR-sweep-and-who-hears-me) · [Home](Home) · [Alerts](Alerts) →
