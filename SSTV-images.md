# SSTV – images

*[Wersja polska](PL-SSTV-obrazy)*

**SSTV** tab: receiving and sending images. The decoder and transmitter are part of the program (own code, no external programs).

**Band buttons** (tuning panel, 80–6 m): typical SSTV calling frequencies (3.733, 7.165, 14.230, 18.160, 21.340, 24.975, 28.680, 50.680 MHz); below 10 MHz **DATA-L**, above **DATA-U** – like phone. The program remembers the last SSTV frequency on each band; right-click – back to the default. Changing band stops transmitting.

**Modes:** Martin M1 and M2, Scottie S1 and S2, Robot 36, PD 90, PD 120, PD 180. The mode is detected automatically from the **VIS** header.

### Receiving

1. Radio in **USB** (or DATA-U), typical frequencies: 14.230 / 21.340 / 28.680 MHz.
2. Turn **monitoring** on (AUDIO tab or the button in the TUNING part) – the decoder uses the radio's audio.
3. The image is drawn line by line; when finished it goes to the **gallery** (`Pictures/FT710Control SSTV`, named with UTC date, mode and frequency).
- The decoder corrects **mistuning** up to about ±200 Hz and image **slant** (sound card clock differences) by itself.
- If a transmission stops halfway, the received part of the image is saved.
- **Tuning:** audio spectrum with markers SYNC (1200 Hz), 1500, VIS (1900 Hz) and 2300 Hz, plus a current tone indicator – the VIS header should fall at 1900 Hz.

**Log** (column on the right)

- Call with a QRZ/HamQTH lookup (name, QTH and locator fill in themselves; for a station away from home only the name), entity and “new station” or “worked: N QSOs”.
- **RSV** sent and received (595 by default): readability 1–5, strength 1–9, picture quality 1–5.
- The mode of the received picture (e.g. “SSTV Martin 1”) goes to the comment by itself.
- **Log QSO** (or ⌘↩) – SSTV mode, frequency from the radio, saved as in the program's log (entity, zones, distance, upload to services). For DXCC, SSTV counts as Phone (ARRL rules).

### Sending

- An image from a file (**Image…**), the **test pattern** or the received image (**Reply**). The image is scaled to the mode's resolution (cropped), with an overlay: your call at the top and your own text at the bottom (e.g. “UR 595 TNX”).
- **SEND** requires a radio connection, **Enable TX** and the “To radio (TX)” device chosen in the AUDIO tab. PTT is keyed and released automatically.
- The image duration is checked against the **transmit limit** – PD 180 (about 188 s) needs the 5 min limit.
- **STOP** or withdrawing TX consent ends transmission immediately; it also ends if the radio stops transmitting (e.g. after the time limit).
- SSTV is a **continuous carrier for 1–3 minutes** – reduce power (e.g. 25–50 W) and set the level so ALC barely moves.

---
← [DX Cluster](DX-Cluster) · [Home](Home) · [CW – decoder and sending](CW-decoder-and-sending) →
