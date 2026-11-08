# About

*[Wersja polska](PL-O-programie)*

**FT-710 Control** – Yaesu FT-710 control for macOS.

Reading the FT-710 scope through the FT4222 is based on the protocol from the **RigControl Web** project (Jason Weisberger NT0Y, Apache 2.0 licence) – see `THIRD_PARTY_NOTICES.md`. The FTDI libraries (LibFT4222, D2XX) are not included and are subject to the FTDI licence.

FT8/FT4 decoder: **ft8_lib** (Kārlis Goba YL3JG, MIT licence; includes KISS FFT, Mark Borgerding, BSD). FT8 and FT4 protocols: K1JT, K9AN, G4WJS (WSJT-X).

Maps: Apple MapKit. Station data: QRZ.com (XML interface, account required).

### Beta, updates, licence

- The program is in public beta: https://github.com/sp5xtf/FT710Control – new versions (Releases) and bug reports (Issues).
- **Updates:** the program checks GitHub for new versions at start-up and once a day; when there is a newer one, an orange “New version …” button appears in the status bar. Manually: menu FT710Control → **Check for updates…**.
- **Licence:** GNU GPL v3.0 – free and open software; third-party components and their licences – the THIRD_PARTY_NOTICES.md file.

**Program settings backup** (menu **File**)

- **Save program settings…** – all settings (station profile, ports, scope and display, FT8, macros, alerts, services, remote operation, equalizers…) to an `.ft710settings` file. **Without passwords** (QRZ, HamQTH, Club Log, LoTW, remote operation – enter them again after restoring) and **without the logbook** (it has its own backups).
- **Restore program settings…** – reads the file (shows the backup's date and version), after confirmation replaces the settings and restarts the program. The current settings are saved automatically beforehand in ~/Library/Application Support/FT710Control/Settings backups – a restore can be undone.
- Useful when moving to a new Mac and after reinstalling.

---
← [Troubleshooting](Troubleshooting) · [Home](Home)
