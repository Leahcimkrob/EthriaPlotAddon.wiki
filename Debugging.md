# EthriaPlotCount — Debugging

## Deutsch

Schnelles Debugging
1. Aktiviere Debugging:
   - config.yml: debug: true
   - Oder Ingame: /epc debug on
2. Beobachte Server‑Console und Logs (plugin/epc‑log).
3. Nutze /epc debug log für aktuelle Snapshot‑Informationen.

Wichtige Logs & Informationen
- Entity IDs: Logs zeigen die verwendeten Entity‑IDs.
- Plot IDs: Wenn Counts falsch werden, prüfe ob PlotSquared andere Plot‑IDs liefert.
- Timing: Latenz/Duration jeder Count‑Aufgabe wird geloggt.

Häufige Probleme & Lösungen
- Counts sind zu niedrig
  - Ursache: exclude-worlds listet die Welt.
  - Lösung: Konfiguration prüfen, Player‑/Plot‑Permissions prüfen.
- Counts sind zu hoch
  - Ursache: Item‑Entities oder projectiles werden mitgezählt.
  - Lösung: Kategorien anpassen (siehe Entity‑Categories.md), Items ausschließen.
- Performance‑Spikes bei /epc count all
  - Ursache: synchrone Verarbeitung großer Mengen.
  - Lösung: count-mode auf async setzen, check-interval erhöhen, /epc count all nur mit Admin‑Recht und außerhalb Spitzenzeiten.

Wie man reproduktionsfähige Fehlerberichte erstellt
1. Aktivieren: debug: true
2. Reproduktionsschritt notieren (z. B. "/epc count plot 12-8")
3. Sammle:
   - server.log / latest.log
   - epc Debug‑Ausgabe (Konsole)
   - config.yml
   - Installierte Versionen von PlotSquared und anderen relevanten Plugins
4. Füge Spielerkontext hinzu: GPS/Plot‑IDs, Spielzeit, Schritte zur Reproduktion.

Fehlerbehebungstools
- /epc debug snapshot — speichert aktuellen Status in Datei (falls vorhanden)
- Prüfe Kompatibilität mit Paper/Spigot und Versionen von PlotSquared

## English

Quick debugging
1. Enable debug:
   - config.yml: debug: true
   - Or in-game: /epc debug on
2. Check server console and plugin logs.
3. Use /epc debug log for current snapshot.

Important logs
- Entity IDs captured by the plugin.
- Plot IDs returned by PlotSquared API.
- Timing per counting task.

Common issues & fixes
- Counts are too low
  - Cause: world is excluded.
  - Fix: check config and permissions.
- Counts are too high
  - Cause: Items or projectiles counted.
  - Fix: adjust categories to exclude ITEM or projectiles.
- Performance spikes with /epc count all
  - Cause: synchronous processing of many entities.
  - Fix: switch to async mode, increase intervals, restrict global counts to admins.

Creating reproducible bug reports
1. Enable debug.
2. Record reproduction steps.
3. Collect:
   - server logs
   - EPC debug output
   - config.yml
   - Plugin versions
4. Provide plot/player context.

Tools
- /epc debug snapshot (if implemented) writes a state dump.
- Verify compatibility with Paper/Spigot and PlotSquared versions.