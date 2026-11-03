# VFO and tuning

*[Wersja polska](PL-VFO-i-strojenie)*

### VFO-A and VFO-B displays

- **Mouse wheel over a digit** changes that digit (over the hundreds of hertz – by 100 Hz, over kHz – by 1 kHz, etc.). Wheel up always increases the frequency.
- **Click a digit** to select it: **↑ / ↓** change it, **← / →** move to the neighbouring digit, **Esc** ends.
- **Field next to the mode** – type a frequency and press Enter: `7.074` (MHz), `7074` or `7074.5` (kHz), `7074000` or `7.074.000` (Hz); a unit may be added, e.g. `21.074MHz`.

### Information below the frequency

- VFO-A: mode, **RX BW** (filter width), **TX BW** (SSB transmit band from the radio menu), **AGC**, **STEP** (tuning step of the −/+ buttons), plus enabled functions: AMP1/AMP2, ATT, NB, DNR, NOTCH, DNF, CONT (highlighted).
- The second VFO (on the right): its mode (read about every 3 s; “–” if the radio does not report it), STEP and SPLIT when working split.

**Band change** – a band button sets the frequency and **SSB with the correct sideband**: LSB below 10 MHz (160/80/40 m), USB from 10 MHz up and on 60 m. Right-click the “Band” panel to change this: “only correct the sideband when in SSB” (CW and DATA stay) or “do not change the mode”.

### Buttons below the VFOs

- **− / +** – tune by the selected **STEP** (10 Hz … 10 kHz).
- **A/B** – switches which VFO the radio operates on (like the radio's A/B button); the A and B frequencies stay put. **The active VFO is always shown on the left as the main one** – after A/B the displays swap places – and its frequency and mode go to the log, scope, spots, memories, CAT Share and remote operation; the mode buttons (LSB, USB, CW…) change the active VFO's mode. Each VFO has its own mode, which travels with its frequency. The program reads the active VFO from the radio; if the radio did not answer that read, it only tracks its own A/B button (switches made on the radio panel would then not be visible).
- **A=B** – copy VFO-A to VFO-B (VFO-A unchanged), e.g. before setting SPLIT.
- **SPLIT** – receive on VFO-A, transmit on VFO-B. With SPLIT on, VFO-A is marked RX and VFO-B TX; while transmitting, VFO-B is lit red.

### Bands and modes (left column)

- A band button sets a typical frequency of that band.
- **CW** and **DATA** – clicking again switches the sideband (CW-U ↔ CW-L, DATA-U ↔ DATA-L).

---
← [Station profile](Station-profile) · [Home](Home) · [Filter, AGC and noise reduction](Filter-AGC-and-noise-reduction) →
