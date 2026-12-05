# Permissions - Berechtigungen

Vollständige Übersicht über alle Berechtigungen von EthriaPlotAddon.

---

## 🎮 Spieler-Berechtigungen

| Permission | Beschreibung | Standard |
|------------|--------------|----------|
| `ethriaplotaddon.count.own` | Darf auf eigenen/trusted Plots zählen | `false` |
| `ethriaplotaddon.count.group.animals` | Darf Tiere zählen | `false` |
| `ethriaplotaddon.count.group.mobs` | Darf Monster zählen | `false` |
| `ethriaplotaddon.count.group.entities` | Darf technische Entities zählen | `false` |
| `ethriaplotaddon.count.group.vehicles` | Darf Fahrzeuge zählen | `false` |
| `ethriaplotaddon.count.group.items` | Darf Items zählen | `false` |
| `ethriaplotaddon.plotcheck.use` | Darf Plot-Informationen abrufen | `false` |
| `ethriaplotaddon.command.plotborder.border.use` | Darf `/plotborder border` verwenden | `false` |
| `ethriaplotaddon.command.plotborder.wall.use` | Darf `/plotborder wall` verwenden | `false` |
| `ethriaplotaddon.plotborder.use` | Legacy-Recht, das beide Plotborder-Befehle freischaltet | `false` |

---

## 👑 Admin-Berechtigungen

| Permission | Beschreibung | Standard |
|------------|--------------|----------|
| `ethriaplotaddon.admin` | Vollzugriff - alle Funktionen | `op` |
| `ethriaplotaddon.count.other` | Darf auf fremden Plots zählen | `op` |
| `ethriaplotaddon.count.reload` | Darf Konfiguration neu laden | `op` |
| `ethriaplotaddon.count.entity.*` | Darf alle Entity-Typen zählen | `op` |
| `ethriaplotaddon.count.group.*` | Darf alle Gruppen zählen | `op` |
| `ethriaplotaddon.admin.databaseimport` | Darf Plotinfo- und Plotcheck-Datenbanken zusammenführen | `op` |
| `ethriaplotaddon.admin.convert` | Darf Plotinfo zwischen SQLite und MySQL übertragen | `false` |
| `ethriaplotaddon.plotborder.config` | Darf Rand- und Wandblöcke konfigurieren | `false` |
| `ethriaplotaddon.plotborder.admin` | Darf Plotborder-Datenbankwartung ausführen | `op` |
| `ethriaplotaddon.plotborder.log` | Darf Plotborder-Kauf- und Nutzungslogs ansehen | `op` |

---

## 🗺️ Plotinfo-Berechtigungen

| Permission | Beschreibung | Standard |
|------------|--------------|----------|
| `ethriaplotaddon.plotinfo.view` | Darf Plotinfos des eigenen Plots ansehen | `false` |
| `ethriaplotaddon.plotinfo.edit` | Darf Plotinfos bearbeiten und fremde Plots ansehen | `op` |
| `ethriaplotaddon.plotinfo.list` | Darf `plotinfo list <spieler>` verwenden | `false` |
## 📝 Beispiel-Konfiguration

### LuckPerms
```bash
# Normale Spieler
/lp group default permission set ethriaplotaddon.count.own true
/lp group default permission set ethriaplotaddon.count.group.animals true
/lp group default permission set ethriaplotaddon.plotcheck.use true
/lp group default permission set ethriaplotaddon.command.plotborder.border.use true
/lp group default permission set ethriaplotaddon.command.plotborder.wall.use true

# Nur Rand, ohne Wand
/lp group default permission set ethriaplotaddon.command.plotborder.border.use true
/lp group default permission set ethriaplotaddon.command.plotborder.wall.use false

# VIP-Spieler  
/lp group vip permission set ethriaplotaddon.count.group.* true

# Moderatoren
/lp group mod permission set ethriaplotaddon.admin true
```

---

## 💡 Tipps

- **Admin-Berechtigung** überschreibt alle anderen
- **Gruppen-Permissions** sind effizienter als Einzel-Entities
- **Plot-Check** funktioniert auf jedem Plot
- **Eigene Plots** benötigen nur `count.own` Berechtigung
