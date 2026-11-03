# Alerts

*[Wersja polska](PL-Alerty)*

**Alerts** tell you about interesting stations, also when you are looking at another tab or away from the computer. The bell in the tab bar (next to “USB diagnostics”) shows the number of unread alerts; clicking it opens the list.

**Kinds** (in order of importance – when several match, the alert gets the first ticked one):

- **Calling me (FT8)** – an FT8/FT4 message with your call as the addressee.
- **Watched call** – a call from your list (e.g. DXpeditions), from any source.
- **New DXCC**, **Unconfirmed DXCC**, **New DXCC on band**, **Unconfirmed DXCC on band** – like the FT8 colours and the DXCC column in the cluster (confirmations: LoTW, optionally eQSL and QRZ).
- **New POTA park** – an activation from a park not in your log.
- **New QSL confirmations** – the automatic (daily) download brought new confirmations; the text shows the number, the services and the entities that became confirmed. Clicking it opens the logbook window.

All are on by default except “unconfirmed on band” (there can be many on a busy band).

**Sources**: DX Cluster (new spots), FT8/FT4 (messages from every period, only CQs for the entity kinds), POTA (new activations). Each can be turned off; optionally only selected **bands**.

### Delivery

- **Sound** (selectable, “Play” button) and a **macOS notification** – clicking the notification opens the program and works like clicking the alert. Notifications work in the built app (build_app.sh / DMG); on the first alert macOS asks for permission (System Settings → Notifications → FT-710 Control).
- **No flooding**: the same call, kind and band – at most once per 30 minutes (an FT8 call to you – every 2 minutes); sound and notification at most every 5 s – during a burst the rest only goes to the list; spots sent in bulk right after connecting to the cluster and the first POTA list after start-up do not alert.

**Alert list**: UTC time, kind (colour), call, frequency, band, mode, source, entity / park / message text; a dot – unread. **Clicking** does the same as clicking in the source: DX Cluster – tune and call to the log; POTA – tune, call and park; FT8 – switch to the FT8/FT4 tab, receive on that station and call to the log. **Mark read**, **Clear**, ⚙ – settings. The list keeps the last 200 alerts (until the program quits).

---
← [POTA – Parks on the Air](POTA-Parks-on-the-Air) · [Home](Home) · [Contests – scoring and Cabrillo](Contests-scoring-and-Cabrillo) →
