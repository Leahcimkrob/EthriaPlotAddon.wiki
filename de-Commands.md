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
| `/plotaddon help` | Zeige verfügbare Befehle | *keine* | `/plotaddon help` |

---

## 👑 Admin-Befehle

| Befehl | Beschreibung | Permission | Beispiel |
|--------|--------------|------------|----------|
| `/plotaddon count all` | Zähle alle Entity-Typen | `ethriaplotaddon.admin` | `/plotaddon count all` |
| `/plotaddon reload` | Konfiguration neu laden | `ethriaplotaddon.count.reload` | `/plotaddon reload` |

---

## 📝 Hinweise

- **Deutsche/Englische Namen**: Beide funktionieren (z.B. `sheep` oder `schaf`)
- **Tab-Completion**: Nutze die Tab-Taste für Vorschläge
- **Merge-Plots**: Werden automatisch mit einbezogen (konfigurierbar)
- **Aliases**: Können in der `config.yml` definiert werden
