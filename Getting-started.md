# Getting started

*[Wersja polska](PL-Pierwsze-kroki)*

### Connecting to the radio

1. Connect the FT-710 with a USB cable (USB socket on the back of the radio) and turn the radio on.
2. On the radio set the CAT speed: MENU → OPERATION SETTING → GENERAL → **CAT RATE = 38400**.
3. In the status bar (bottom of the window) choose the port. The radio creates two ports with similar names (e.g. `…C0` and `…C1`) – CAT works on the **first** one.
4. Choose **38400** and click **Connect** (or press Enter).

Once connected, the frequency appears in the middle of the window and “Connected to FT-710” next to the tuning buttons. If you see “No response”, pick the other port of the pair or check CAT RATE.

**Remembering:** after a successful connection the program remembers the port and speed. With **Auto** checked (status bar) it connects by itself at start-up; if the radio is off, it waits and connects when the port appears. A manual “Disconnect” stops these attempts. The waterfall (RF scope) starts by default – if you turn it off, the program remembers that.

### Language

Polski / English is selected in the status bar. The change is immediate and does not disconnect the radio.

### Windows

- Main window – radio panel and tool tabs.
- Logbook – full QSO list, ADIF import/export, station and QRZ settings.
- Help – this window (⌘?).

### Window layout – smaller screens

- Change the **height of the bottom panel** (tabs) by dragging the handle above the tab bar – the height is remembered. **Double-click the handle** or **⌥⌘B** (View menu) collapses the panel to the tab bar alone; clicking a tab expands it again.
- **Tabs in separate windows**: the ⧉+ button next to the tabs opens the current tab (DX CLUSTER, FT8/FT4, CW, POTA, PROPAGATION, AUDIO SPECTRUM…) in a separate window – place it alongside or on a second display. A detached tab shows ↗ in the tab bar, and clicking it brings its window to the front. **To main window** in the tab window docks it back. The choice is remembered; the list of detached tabs is also in **Configuration → Program**. LOG and AUDIO always stay in the main window.
- **Window tabs**: the ⧉ button in a tab window or in the title bar of the Logbook, SWR sweep, Who hears me, CAT log, Configuration and Help windows adds that window as a **tab** to another one (e.g. DX Cluster + POTA in one window) and detaches it again. Windows never merge on their own.
- A window can also be **dragged by its tab** onto another window's tab bar (the tab bar is shown in tab and tool windows; to turn it off: *Window → Tab bar in panel windows*). *Window → Group all windows as tabs* (⌥⌘G) and *Separate all tabs*.
- **Window layouts** (*Window → Window layouts*): *Save current layout…* remembers which tabs are in separate windows, which windows are open, their position and size (also on a second display), tab groups and the main window (position, bottom panel height). Switch from the menu or with **⌥⌘1…⌥⌘9** – windows outside the layout close, missing ones open. *Restore the last layout at start-up* – the layout from quitting comes back after launch.
- Collapse the **left column boxes** (Band, Mode, RX DSP / Filter, AGC, NR Mac) by clicking their title – rarely used ones take no space; the state is remembered.
- When a column does not fit, a scroll bar is shown. In a low window the bottom panel gives room to the top by itself (VFO, meters, scope).
- **Narrow window** (from 1280 pt – fits a MacBook Air without an external monitor): VFO-B is shown as one row under VFO-A (frequency, mode, TX with SPLIT), and tabs that do not fit are in the **MORE ▾** menu at the end of the bar (the selected one shows its name there).

**Configuration** (program menu → **Configuration…**, ⌘,)

- All settings in one window, with a description of each section: **Station** (profile, QRZ/HamQTH accounts), **Radio and CAT** (port, speed, automatic connection, transmit time limit), **Scope and waterfall**, **DX Cluster** (node, login, filters), **FT8/FT4** (sequence options, PSKReporter), **CW – keying** (port line or the radio's keyer, radio check), **Log and services** (LoTW, eQSL, QRZ, Club Log, HRDLog, WRL), **Alerts**, **CAT Share**, **Remote operation** (with the Cloudflare tunnel) and **Program** (language, updates, settings backup, diagnostic report).
- The former DISPLAY, CAT SHARE and REMOTE tabs are now Configuration sections. Operating settings (e.g. FT8 options, CW keying, DSP filters) also stay in the tabs where they are needed while operating.

---
[Home](Home) · [Station profile](Station-profile) →
