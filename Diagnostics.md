# Diagnostics

*[Wersja polska](PL-Diagnostyka)*

- **USB diagnostics** (button next to the tabs) – what macOS sees of the radio: CAT bridge (Silicon Labs), FT4222 scope bridge, audio codec. “Save state” + unplugging the cable shows which devices belong to the radio. “Copy report” – for problem reports.
- **CAT log** (menu **Help → CAT log**, ⌥⌘L – a separate window) – communication with the radio; this lists commands the radio did not answer (greyed-out controls) and rejected commands (“?”).
- **Status bar** – smoothness counters: how many times per second the window, scope panel, spectrum line and waterfall refresh, how many frames arrive from the radio, and the main-thread delay. Smooth: “trace” and “wf” equal “frames”, delay below about 30 ms.

---
← [Remote operation](Remote-operation) · [Home](Home) · [Shortcuts](Shortcuts) →
