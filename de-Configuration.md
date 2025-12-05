# Configuration

Vollständige Konfigurationsanleitung für EthriaPlotAddon mit allen verfügbaren Optionen.

## 📁 Konfigurationsstruktur

```
plugins/EthriaPlotAddon/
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
# EthriaPlotAddon Configuration
# Plugin zum Zählen von Entities auf Plots mit erweiterten Funktionen

# Sprache für Nachrichten (de-de, en-us)
language: "de-de"

# Command-Aliases (zusätzlich zu /plotcount)
command_aliases:
  plotcheck: "check"    # /plotcheck wird zu /plotaddon check
  count: "count"        # /count wird zu /plotaddon count
  entitycount: "count"  # /entitycount wird zu /plotaddon count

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

## 🆕 Neue Features (v1.2)

### Command Aliases
```yaml
command_aliases:
  plotcheck: "check"     # /plotcheck für Plot-Informationen
  pc: "count"            # /pc als kurzer Count-Alias
  plotinfo: "check"      # /plotinfo für Plot-Details
```

### Plot-Check Einstellungen
Das Plot-Check System ist standardmäßig aktiviert und benötigt keine weitere Konfiguration.

---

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
