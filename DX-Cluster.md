# DX Cluster

*[Wersja polska](PL-DX-Cluster)*

- **Nodes** menu – the Polish node **dxcluster.pl:7300** (default) and sample foreign nodes (CC Cluster, DXSpider, AR-Cluster, Reverse Beacon Network); any address and port can be entered.
- **Call** – empty = “My call” from the logbook window. Login is automatic.
- **Connect automatically** – connects at start-up and retries every 30 s after a dropped connection.
- **Password** – only for nodes that require one (Enter saves it in the Keychain). The program sends it after the “password:” prompt.
- **Recent spots after connecting** – after login the program sends `sh/dx 30`, so the table fills right away.
- The “X of Y spots” counter shows how many spots are visible after filters and how many were received – with the “my band” filter, spots from other bands are hidden.

### Spots

- **Log** column: **new** (not in the log), **other band**, **✓ band** (already worked on this band).
- **DXCC** column: the spot's entity on a background coloured as in FT8 – **magenta** new entity, **light pink** new on band, **purple** unconfirmed entity, **light purple** unconfirmed on this band; no background – confirmed on this band (tooltip on hover). Entity from cty.dat.
- **Clicking** a spot puts the call in the logbook form (without switching tabs), **double-click** tunes the radio (optionally sets the mode). For FT8/FT4 the radio goes to the standard frequency, e.g. 14.074.
- Filters: band (all / mine / selected), **mode**: CW, SSB, digital – all, FT8, FT4, RTTY, PSK, JS8, Q65, other digital (mode from the spot comment or the FT8 frequency), “Hide worked on this band”.
- Right-click: Tune / Open on QRZ.com.
- The node console accepts commands, e.g. `sh/dx 20`, `set/filter`.

Spots from the last 30 minutes also appear on the RF scope.

- **Arrow keys ↑↓** in the spot list tune the radio at once (as in POTA); a mouse click puts the call into the log, a double-click tunes.
- **Extra nodes** (the button with the nodes icon and the number connected, also Configuration → DX Cluster): up to 3 extra nodes at once (e.g. RBN CW, RBN FT8, another DXSpider) – each with its own address, call, password and connect-at-start. Spots go into one list without duplicates (same call ±1 kHz within 10 minutes); commands and the console use the main node.
- In a narrow window (e.g. the tab in a separate window) the connection and filter bars wrap to the next line, and the list gets a horizontal scroller instead of squeezed buttons.

---
← [Online services (LoTW, QRZ, eQSL, WRL…)](Online-services-LoTW-QRZ-eQSL-WRL) · [Home](Home) · [SSTV – images](SSTV-images) →
