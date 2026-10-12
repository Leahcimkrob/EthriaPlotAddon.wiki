# Configuration

Vollständige Konfigurationsanleitung für EthriaPlotAddon mit allen verfügbaren Optionen.

## 📁 Konfigurationsstruktur

```
plugins/EthriaPlotAddon/
├── config.yml              # Haupt-Konfiguration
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

# Datenbank für Plot-Einträge
# Änderungen an Verbindungseinstellungen benötigen einen Serverneustart.
# SQLite verwendet den durch Paper bereitgestellten JDBC-Treiber.
database:
  server_id: auto # auto bezieht den Namen vom Server; alternativ eine feste ID eintragen
  type: sqlite # sqlite oder mysql
  sqlite:
    file: plot-data.db
  mysql:
    host: localhost
    port: 3306
    database: ethriaplotaddon
    username: ethriaplotaddon
    password: ""
    useSSL: false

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

## 🆕 Neues Feature: Plotinfo

Mit `/plotinfo` sehen Spieler die Einträge zum Plot, auf dem sie stehen. Editoren können zusätzlich Einträge verwalten und mit `/plotinfo list` alle gespeicherten Notizen auflisten. Nachrichten, Berechtigungen und Buchseiten sind in den sprachabhängigen Dateien unter `lang/<sprache>/` konfigurierbar.

## 🗺️ Plotinfo konfigurieren

Die Texte und Zeilen des Plotinfo-Befehls werden in **lang/<sprache>/messages.yml** gepflegt. Die Dateien **de-de/messages.yml** und **en-us/messages.yml** werden abhängig von der Sprache aus config.yml geladen. Für Plotinfo gibt es einen eigenen Prefix:

    messages:
      prefix_plotinfo: "<dark_gray>[<gold>PlotInfo</gold>]<gray> » "
      plotinfo_plot_count_command: "<green>Du hast <red><plotcount></red> von <gray><allowedcount></gray> Plots"

Die Plotinfo-Zeilen unterstützen MiniMessage und die vom Befehl bereitgestellten Platzhalter. Dazu gehören unter anderem plotinfo_header (<plotid>, <plotcount>), plotinfo_plot_count_command (<plotcount>, <allowedcount>), die Admin-Zeile (<spieler>, <plotcount>, <allowedcount>), die Offline-Admin-Zeile (<spieler>, <plotcount>) und die Listenausgabe (<spieler>, <world>, <count>, <plotid>, <number>, <location>, <note>, <date>). Für Klickaktionen werden außerdem {x}, {y}, {z} und {entryId} verwendet.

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
