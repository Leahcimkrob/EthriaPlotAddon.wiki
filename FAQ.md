# EthriaPlotCount — FAQ

## Deutsch

F: Warum stimmen die Zähler nicht mit dem Ingame‑Gefühl überein?
A: Mögliche Ursachen:
  - Items/XP oder projectiles werden mitgezählt — passe Kategorien an (Entity-Categories.md).
  - Die Welt ist in exclude-worlds gelistet.
  - Counts sind gecacht — Warte bis Cache abläuft oder nutze /epc count plot <id> für einen frischen Durchlauf.

F: Wie setze ich einen Plot‑Zähler zurück?
A: /epc reset plot <plot-id> (Benötigt ethriaplotcount.command.reset). Alternativ im Wiki/DB die gespeicherten Werte löschen.

F: Wie kann ich bestimmte Entities ausschließen?
A: Entferne sie aus track-entities.categories oder füge eine spezielle "exclude" Liste in config.yml hinzu:
```yaml
track-entities:
  exclude: ["ITEM","XP_ORB"]
```

F: Welche Permissions brauche ich für Admin‑Befehle?
A: Siehe Commands.md und Konfiguration permissions.*. Typische Admin‑Rechte: ethriaplotcount.admin, ethriaplotcount.command.reload, ethriaplotcount.command.count.all

F: Wie kann ich alte Daten wiederherstellen?
A: Wenn du ein Backup der Plugin‑Daten/DB hast, stelle die Dateien wieder her. Git/Manuelle Backups empfohlen.

F: Funktioniert das mit PlotSquared Version X.Y.Z?
A: EthriaPlotCount benötigt eine unterstützte PlotSquared API. Prüfe Plugin‑Seite oder Release Notes für Kompatibilitätsliste.

F: Count all ist sehr teuer — wie kann ich das schützen?
A: Beschränke die Permission ethriaplotcount.command.count.all auf Admins. Setze count-mode auf async und erhöhe interval.

## English

Q: Why don't counts match the in-game feeling?
A: Possible reasons:
  - Items/XP or projectiles are included — adjust categories.
  - The world is excluded.
  - Results are cached — wait or run /epc count plot <id>.

Q: How do I reset a plot counter?
A: /epc reset plot <plot-id> (requires ethriaplotcount.command.reset) or remove stored values from the data store.

Q: How to exclude specific entities?
A: Remove them from tracked categories or add an exclude list:
```yaml
track-entities:
  exclude: ["ITEM","XP_ORB"]
```

Q: Which permissions are required for admin?
A: See Commands.md. Typical: ethriaplotcount.admin, ethriaplotcount.command.reload

Q: How to restore old data?
A: Restore plugin data/DB from backups.

Q: Is it compatible with PlotSquared X.Y.Z?
A: Check plugin release notes for supported PlotSquared versions.

Q: /epc count all is expensive — how to protect it?
A: Restrict the permission, use async mode and longer intervals.