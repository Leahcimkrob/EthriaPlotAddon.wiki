# Configuration

Vollständige Konfigurationsanleitung für EthriaPlotCount mit allen verfügbaren Optionen.

## 📁 Konfigurationsstruktur

```
plugins/EthriaPlotCount/
├── config.yml              # Haupt-Konfiguration
├── lang/
│   ├── de-de/
│   │   ├── messages.yml     # Deutsche Nachrichten
│   │   └── entities.yml     # Deutsche Entity-Namen
│   └── en-us/
│       ├── messages.yml     # Englische Nachrichten
│       └── entities.yml     # Englische Entity-Namen
└── debug.log                # Debug-Logs (bei Bedarf)
```

## ⚙️ config.yml

### Vollständige Beispiel-Konfiguration
```yaml
# EthriaPlotCount Configuration
# Plugin zum Zählen von Entities auf Plots

# Sprache für Nachrichten (de-de, en-us)
language: "de-de"

# Command-Aliases (zusätzlich zu /plotcount)
command_aliases:
  - "count"
  - "entitycount"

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
```


**Konfiguration vollständig!** Bei Problemen siehe [[Debugging]] oder erstellen Sie ein [GitHub Issue](https://github.com/Leahcimkrob/EthriaPlotCount/issues).
