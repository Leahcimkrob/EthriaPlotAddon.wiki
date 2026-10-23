# Configuration

Vollständige Konfigurationsanleitung für EthriaPlotAddon mit allen verfügbaren Optionen.

## 📁 Konfigurationsstruktur

```
plugins/EthriaPlotAddon/
├── config.yml              # Haupt-Konfiguration
├── database/
│   ├── plotinfo_db.yml       # Datenbankeinstellungen für Plotinfo
│   ├── plotcheck_db.yml      # Datenbankeinstellungen für Plotcheck
│   ├── plotcheck_imported.yml # Merkt sich den Paper-Import
│   ├── plotinfo-data.db      # SQLite-Datei (Standard)
│   └── plotcheck-data.db     # SQLite-Datei (Standard)
├── lang/
│   ├── de-de/
│   │   ├── messages.yml     # Deutsche Nachrichten
│   │   ├── book.yml         # Deutsches Plotinfo-Buch
│   │   └── entities.yml     # Deutsche Entity-Namen
│   └── en-us/
│       ├── messages.yml     # Englische Nachrichten
│       ├── book.yml         # Englisches Plotinfo-Buch
│       └── entities.yml     # Englische Entity-Namen
└── debug.log                # Debug-Logs (bei Bedarf)
```

## ⚙️ config.yml

### Vollständige Beispiel-Konfiguration
```yaml
# EthriaPlotAddon Configuration
# Plugin zum Zählen von Entities auf Plots

# Sprache für Nachrichten (de-de, en-us)
language: "de-de"


# Command-Aliases (Alias -> Subcommand)
# Format: alias: "subcommand"
command_aliases:
  plotcount: "count"
  count: "count"
  entitycount: "count"
  plotcheck: "check"
  plotinfo: "plotinfo"

# Erweiterte Einstellungen
settings:
  # Sollen unsichtbare Entities (z.B. unsichtbare Rüstungsständer) gezählt werden?
  count_invisible: true

  # Sollen fixierte Entities (z.B. fixierte Itemframes) gezählt werden?
  count_fixed: true

  # Sollen auch gemergete Plots berücksichtigt werden?
  include_merged_plots: true

  # Maximale Anzahl Entities die auf einmal gezählt werden (Performance)
  max_count_limit: 1000

  # Sollen auch Items auf dem Boden gezählt werden?
  count_dropped_items: false

  # Debug-Modus aktivieren (schreibt detaillierte Informationen in debug.log)
  debug_enabled: true

  # Debug-Modus für detaillierte Plot-Grenz-Informationen
  debug_boundaries: false

  # ActionBar Update-Intervall in Sekunden (für Live-Updates)
  actionbar_update_interval: 5

  # ActionBar automatisch verstecken wenn Spieler das Plot verlässt
  actionbar_auto_hide: true
```

## 🗄️ Datenbanken

Die Datenbankeinstellungen liegen getrennt von der Hauptdatei in `plugins/EthriaPlotAddon/database/plotinfo_db.yml` und `plotcheck_db.yml`. Beide Dateien unterstützen `type: sqlite` oder `type: mysql`; Datenbank und Tabellen werden automatisch angelegt. Änderungen an den Verbindungseinstellungen benötigen einen Neustart.

Plotinfo und Plotcheck können unabhängig konfiguriert werden. Für SQLite zeigen die Standardpfade auf `database/plotinfo-data.db` und `database/plotcheck-data.db`. Plotinfo-Einträge werden über MySQL serverübergreifend geteilt, wenn alle Server dieselbe Datenbank verwenden.

Beispiel für eine lokale Plotcheck-Datenbank (`database/plotcheck_db.yml`):

```yaml
type: sqlite
server_name: auto
sqlite:
  file: database/plotcheck-data.db
```

Für einen serverübergreifenden Plotcheck müssen alle Paper-Server in `plotcheck_db.yml` dieselbe MySQL-Datenbank verwenden. Trage für `server_name` pro Server einen eindeutigen Netzwerknamen wie `Citybuild` oder `Event` ein. Bei `auto` wird `%server_name%` über PlaceholderAPI versucht; falls der Placeholder keinen Wert liefert, verwendet das Plugin den Bukkit-Servernamen. Mit SQLite ist der Status nur auf der jeweiligen Serverinstallation gemeinsam.

Beim ersten Start importiert Plotcheck Papers verfügbare Spielerhistorie der letzten 365 Tage. `database/plotcheck_imported.yml` speichert, für welche Server dieser Import bereits erfolgt ist.


## 🆕 Neues Feature: Plotinfo

Mit `/plotinfo` sehen Spieler die Einträge zum Plot, auf dem sie stehen. Editoren können zusätzlich Einträge verwalten und mit `/plotinfo list` alle gespeicherten Notizen auflisten. Nachrichten, Berechtigungen und Buchseiten sind in den sprachabhängigen Dateien unter `lang/<sprache>/` konfigurierbar.

## 🗺️ Plotinfo konfigurieren

Die Texte und Zeilen des Plotinfo-Befehls werden in **lang/<sprache>/messages.yml** gepflegt. Die Dateien **de-de/messages.yml** und **en-us/messages.yml** werden abhängig von der Sprache aus config.yml geladen. Für Plotinfo gibt es einen eigenen Prefix:

    messages:
      prefix_plotinfo: "<dark_gray>[<gold>PlotInfo</gold>]<gray> » "
      plotinfo_plot_count_command: "<green>Du hast <red><plotcount></red> von <gray><allowedcount></gray> Plots"

Plotcheck-ActionBar-Texte werden ebenfalls in dieser Datei angepasst: `plotcheck_actionbar_not_on_plot`, `plotcheck_actionbar_no_owner`, `plotcheck_actionbar_online`, `plotcheck_actionbar_offline`, `plotcheck_actionbar_never` und `plotcheck_actionbar_unknown`. Der Plotcheck-Prefix heißt `prefix_plotcheck`. Die Plotinfo-Zeilen unterstützen MiniMessage und die vom Befehl bereitgestellten Platzhalter. Dazu gehören unter anderem plotinfo_header (<plotid>, <plotcount>), plotinfo_plot_count_command (<plotcount>, <allowedcount>), die Admin-Zeile (<spieler>, <plotcount>, <allowedcount>), die Offline-Admin-Zeile (<spieler>, <plotcount>) und die Listenausgabe (<spieler>, <world>, <count>, <plotid>, <number>, <location>, <note>, <date>). Für Klickaktionen werden außerdem {x}, {y}, {z} und {entryId} verwendet.

Die Zeilenansicht wird über plotinfo_entry und plotinfo_list_entry festgelegt. plotinfo_entry_edit_controls konfiguriert die X- und Stift-Aktionen für Editoren. Die Note wird in der normalen Ansicht auf 20 und in der Listenausgabe auf 15 Zeichen gekürzt; die vollständige Bemerkung bleibt über das Buch lesbar.

## 📖 Plotinfo-Buch konfigurieren

Für jede Sprache gibt es eine eigene Datei **lang/<sprache>/book.yml**. Alle Textfelder unterstützen MiniMessage. Verfügbare Platzhalter sind <owner>, <executor> und <note>.

    book:
      title: "<gold>Plotinfo"
      author: "EthriaPlotAddon"
      details_page: |-
        <gold>Plotinhaber:</gold>
        <green><owner></green>
        <gold>Ausführender:</gold>
        <red><executor></red>
      note_page: |-
        <gold>Bemerkung:</gold>
        <black><note></black>
      note_continuation_page: "<white><note></white>"

Die erste Buchseite setzt details_page und note_page zusammen. Auf ihr beginnen bis zu 160 Zeichen der Bemerkung; längere Notizen werden auf Folgeseiten fortgesetzt.
## 🔧 Erweiterte Konfiguration

### Performance-Optimierung
```yaml
settings:
  max_count_limit: 2000        # Für große Server
  debug_enabled: false         # In Produktion deaktivieren
  count_invisible: false       # Performance-Boost
```

### Mehrsprachigkeit
```yaml
language: "en-us"              # Englisch
language: "de-de"              # Deutsch (Standard)
```

---

**Konfiguration vollständig!** Bei Problemen siehe [Debugging](Debugging.md) oder erstellen Sie ein [GitHub Issue](https://github.com/Leahcimkrob/EthriaPlotAddon/issues).
