# Commands - Befehle

Alle verfügbaren Befehle von EthriaPlotAddon in übersichtlichen Tabellen.

---

## 🎮 Spieler-Befehle

| Befehl | Beschreibung | Permission | Beispiel |
|--------|--------------|------------|----------|
| `/plotaddon count <entity>` | Zähle spezifische Entities | `ethriaplotaddon.count.*` | `/plotaddon count sheep` |
| `/plotcount <entity>` | Kurz-Alias für count | `ethriaplotaddon.count.*` | `/plotcount kuh` |
| `/plotaddon check` | Plot-Besitzer Information | `ethriaplotaddon.plotcheck.use` | `/plotaddon check` |
| `/plotaddon check -v` | Erweiterte Plot-Info | `ethriaplotaddon.plotcheck.use` | `/plotaddon check -v` |
| `/plotaddon check on` / `off` | ActionBar-Liveanzeige aktivieren/deaktivieren (Admin) | `ethriaplotaddon.admin` | `/plotaddon check on` |
| `/plotaddon help` | Zeige verfügbare Befehle | *keine* | `/plotaddon help` |
| `/plotborder border` | Plotrand auswählen und setzen | `ethriaplotaddon.command.plotborder.border.use` | `/plotborder border` |
| `/plotborder wall` | Plotwand auswählen und setzen | `ethriaplotaddon.command.plotborder.wall.use` | `/plotborder wall` |

---

## 👑 Admin-Befehle

| Befehl | Beschreibung | Permission | Beispiel |
|--------|--------------|------------|----------|
| `/plotaddon count all` | Zähle alle Entity-Typen | `ethriaplotaddon.admin` | `/plotaddon count all` |
| `/plotaddon reload` | Konfiguration neu laden | `ethriaplotaddon.count.reload` | `/plotaddon reload` |
| `/plotaddon plotinfoimport <sqlite|mysql> <sqlite|mysql>` | Führt Plotinfo-Daten aus der Quelle ins Ziel zusammen | `ethriaplotaddon.admin.databaseimport` | `/plotaddon plotinfoimport sqlite mysql` |
| `/plotaddon plotcheckimport <sqlite|mysql> <sqlite|mysql>` | Führt Plotcheck-Daten zusammen; neuere Quelldaten aktualisieren das Ziel | `ethriaplotaddon.admin.databaseimport` | `/plotaddon plotcheckimport sqlite mysql` |
| `/plotaddon convert <sqlite|mysql> <sqlite|mysql>` | Überträgt Plotinfo-Daten zwischen Datenbanktypen | `ethriaplotaddon.admin.convert` | `/plotaddon convert sqlite mysql` |
| `/plotborder config border` | Öffnet die Konfiguration der Plotrand-Blöcke | `ethriaplotaddon.plotborder.config` | `/plotborder config border` |
| `/plotborder config wall` | Öffnet die Konfiguration der Plotwand-Blöcke | `ethriaplotaddon.plotborder.config` | `/plotborder config wall` |
| `/plotborder config permission border` | Konfiguriert Permissions für Plotrand-Blöcke | `ethriaplotaddon.plotborder.config` | `/plotborder config permission border` |
| `/plotborder config permission wall` | Konfiguriert Permissions für Plotwand-Blöcke | `ethriaplotaddon.plotborder.config` | `/plotborder config permission wall` |
| `/plotborder reload` | Lädt Plotborder-Konfigurationen und Sprachdateien neu | `ethriaplotaddon.plotborder.config` | `/plotborder reload` |
| `/plotborder convert <sqlite|mysql> <sqlite|mysql>` | Kopiert Plotborder-Daten zwischen Datenbanktypen | `ethriaplotaddon.plotborder.admin` | `/plotborder convert sqlite mysql` |
| `/plotborder clean-used` | Löscht verwendete Kaufdatensätze, die älter als 30 Tage sind | `ethriaplotaddon.plotborder.admin` | `/plotborder clean-used` |
| `/plotborder log <name> [seite]` | Zeigt Käufe und Nutzungen eines Spielers | `ethriaplotaddon.plotborder.log` | `/plotborder log Alex` |

---

## 🗺️ Plotinfo

| Befehl | Beschreibung | Permission | Beispiel |
|--------|--------------|------------|----------|
| `/plotaddon plotinfo` | Zeigt Plotinfos und Einträge des eigenen Plots | `ethriaplotaddon.plotinfo.view` | `/plotaddon plotinfo` |
| `/plotaddon plotinfo <x;y>` | Öffnet Plotinfos für eine Plot-ID in der aktuellen Welt (Editor) | `ethriaplotaddon.plotinfo.edit` | `/plotaddon plotinfo 2;3` |
| `/plotaddon plotinfo add` | Öffnet das Eingabefeld für eine Bemerkung (max. 256 Zeichen) | `ethriaplotaddon.plotinfo.edit` | `/plotaddon plotinfo add` |
| `/plotaddon plotinfo list <spieler>` | Listet Einträge mit Bemerkungen für einen Spieler auf | `ethriaplotaddon.plotinfo.list` | `/plotaddon plotinfo list Alex` |

Auf dem eigenen Plot zeigt `plotinfo` Header, Plotanzahl und Einträge. Außerhalb eines eigenen Plots wird nur die Plotanzahl angezeigt. Editoren sehen Einträge anderer Plots ebenfalls. Die Zeilen sind interaktiv: Die Position teleportiert, die Bemerkung öffnet das Buch, und Editoren können über ✎ eine Bemerkung ändern oder über X nach Bestätigung löschen.

Die Listenausgabe umfasst Einträge des aktuellen Servers und der aktuellen Welt, sortiert nach Plot-ID und Datum. Sie zeigt die Plot-ID vor der Position; Bemerkungen werden dort auf 15 Zeichen gekürzt. Beim erfolgreichen Löschen oder Leeren eines Plots entfernt PlotSquared die zugehörigen Plotinfo-Einträge automatisch.
## 📝 Hinweise

- **Deutsche/Englische Namen**: Beide funktionieren (z.B. `sheep` oder `schaf`)
- **Tab-Completion**: Nutze die Tab-Taste für Vorschläge
- **Merge-Plots**: Werden automatisch mit einbezogen (konfigurierbar)
- **Aliases**: Können in der `config.yml` definiert werden
