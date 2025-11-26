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
# Spracheinstellung (de-de oder en-us)
language: de-de

# Command-Aliases (anpassbar)
command_aliases:
  - pc
  - count
  - entitycount
  - zählen

# Haupt-Einstellungen
settings:
  # Sollen unsichtbare Entities gezählt werden?
  count_invisible: true
  
  # Sollen fixierte Entities (z.B. fixierte Itemframes) gezählt werden?
  count_fixed: true
  
  # Sollen auch gemergete Plots berücksichtigt werden?
  include_merged_plots: true
  
  # Maximale Anzahl Entities die auf einmal gezählt werden (Performance)
  max_count_limit: 1000
  
  # Sollen auch Items auf dem Boden gezählt werden?
  count_dropped_items: false
  
  # Debug-Modus für allgemeine Plugin-Informationen
  debug_enabled: false
  
  # Debug-Modus für detaillierte Plot-Grenz-Informationen
  debug_boundaries: false
```

## 🌍 Sprach-Konfiguration

### Unterstützte Sprachen
- `de-de` - Deutsch
- `en-us` - Englisch

### Sprache wechseln
```yaml
# Auf Deutsch umstellen
language: de-de

# Auf Englisch umstellen  
language: en-us
```

Nach Sprachänderung: `/plotcount reload` oder Server-Neustart

## 🔄 Command-Aliases

### Standard-Aliases
```yaml
command_aliases:
  - pc           # Kurz und praktisch
  - count        # Englischer Alias
  - entitycount  # Beschreibend
  - zählen       # Deutscher Alias
```

### Eigene Aliases hinzufügen
```yaml
command_aliases:
  - pc
  - count
  - myplot       # Eigener Alias
  - entities     # Weiterer Alias
  - mob          # Kurzer Alias
```

### Aliases deaktivieren
```yaml
# Nur Haupt-Command verwenden
command_aliases: []
```

## ⚡ Performance-Einstellungen

### Entity-Zähl-Limits
```yaml
settings:
  # Maximale Entities pro Zählung
  max_count_limit: 1000      # Standard
  max_count_limit: 5000      # Für große Server
  max_count_limit: 500       # Für schwächere Server
```

### Merge-Plot-Verhalten
```yaml
settings:
  # Gemergete Plots einbeziehen
  include_merged_plots: true     # Empfohlen
  
  # Nur einzelne Plots zählen
  include_merged_plots: false    # Bessere Performance
```

## 🔍 Debug-Konfiguration

### Debug-Modi
```yaml
settings:
  # Allgemeine Debug-Informationen
  debug_enabled: false         # Standard: AUS
  
  # Plot-Grenz-Debug (sehr detailliert)
  debug_boundaries: false      # Standard: AUS
```

### Debug aktivieren für Troubleshooting
```yaml
settings:
  debug_enabled: true          # Aktiviert debug.log
  debug_boundaries: true       # Detaillierte Plot-Info
```

### Debug-Output in debug.log
```
[2025-11-26 18:30:15] [DEBUG] === EthriaPlotCount Debug-Session gestartet ===
[2025-11-26 18:30:20] [DEBUG] Input: 'Schaf' -> Konvertiert zu: 'sheep'
[2025-11-26 18:30:20] [DEBUG] Plot gefunden: 1;2 in Welt plotworld
[2025-11-26 18:30:21] [DEBUG] Zählstatistik: 4 Chunks geprüft, 127 Entities untersucht, 20 in Grenzen, 20 gezählt
```

## 🎨 Nachrichten anpassen

### messages.yml bearbeiten
```yaml
# lang/de-de/messages.yml
messages:
  prefix: "&8[&6MeinServer&8]&7 » "
  
  count_result: "&aPerfekt! &e{count} &a{entityName} auf diesem Plot."
  count_result_merged: "&aSuper! &e{count} &a{entityName} auf diesem {plotCount}er Merge."
  
  no_permission: "&cZugriff verweigert! Keine Berechtigung."
  not_on_plot: "&cDu musst auf einem Plot stehen!"
```

### Verfügbare Platzhalter
- `{count}` - Anzahl gefundener Entities
- `{entityName}` - Name des Entity-Typs
- `{plotCount}` - Anzahl gemergter Plots
- `{entityType}` - Entity-Typ (technisch)
- `{limit}` - Zähl-Limit

## 🐾 Entity-Konfiguration

### entities.yml bearbeiten
```yaml
# lang/de-de/entities.yml
animals:
  sheep: Schaf
  cow: Kuh
  pig: Schwein
  chicken: Huhn
  horse: Pferd
  my_custom_entity: Mein Entity

mobs:
  zombie: Zombie
  skeleton: Skelett
  creeper: Creeper
```

### Neue Entity-Kategorien hinzufügen
```yaml
# Eigene Kategorie erstellen
my_custom_group:
  custom_entity_1: Mein Entity 1
  custom_entity_2: Mein Entity 2
```

## 🔐 Permission-Integration

### Permission-Plugin-Kompatibilität
Das Plugin ist kompatibel mit:
- **LuckPerms** (empfohlen)
- **GroupManager**
- **PermissionsEx**
- **PowerRanks**

### Automatische Permission-Erkennung
```yaml
# Keine spezielle Konfiguration nötig
# Plugin erkennt automatisch das verwendete Permission-System
```

## 🔄 Konfiguration neu laden

### Reload-Command
```bash
/plotcount reload
```

### Was wird neu geladen
- ✅ config.yml
- ✅ Sprachdateien (messages.yml, entities.yml)
- ✅ Command-Aliases
- ✅ Debug-Einstellungen
- ❌ Plugin-Core (erfordert Server-Neustart)

## 📊 Erweiterte Einstellungen

### Entity-Filter-Konfiguration
```yaml
settings:
  # Unsichtbare Entities (Rüstungsständer, etc.)
  count_invisible: true        # Standard: JA
  
  # Fixierte Entities (fixierte Itemframes, etc.)  
  count_fixed: true           # Standard: JA
  
  # Items auf dem Boden
  count_dropped_items: false   # Standard: NEIN (Performance)
```

### Plot-Zugriff-Konfiguration
```yaml
# Wird über Permissions gesteuert, nicht über config.yml
# Siehe: ethriaplotcount.own / ethriaplotcount.other
```

## 🎯 Produktions-Konfiguration

### Empfohlene Server-Einstellungen
```yaml
# Für Produktions-Server
language: de-de
command_aliases:
  - pc
  - count

settings:
  include_merged_plots: true
  max_count_limit: 1000
  count_invisible: true
  count_fixed: true
  count_dropped_items: false
  debug_enabled: false        # Wichtig: AUS für Produktion
  debug_boundaries: false     # Wichtig: AUS für Produktion
```

### Empfohlene Test-Server-Einstellungen
```yaml
# Für Test/Development-Server
language: de-de
command_aliases:
  - pc
  - count
  - test
  - debug

settings:
  include_merged_plots: true
  max_count_limit: 500        # Niedriger für Tests
  count_invisible: true
  count_fixed: true
  count_dropped_items: true   # Aktiviert für Tests
  debug_enabled: true         # Aktiviert für Debugging
  debug_boundaries: true      # Aktiviert für Detail-Debugging
```

## ⚠️ Häufige Konfigurations-Probleme

### Plugin lädt Konfiguration nicht
**Lösung**: 
1. YAML-Syntax prüfen (Einrückung!)
2. `/plotcount reload` ausführen
3. Server-Log kontrollieren

### Aliases funktionieren nicht
**Lösung**:
```yaml
# Korrekte YAML-Liste-Syntax:
command_aliases:
  - pc        # Mit Bindestrich
  - count     # Richtige Einrückung
```

### Debug-Log wird nicht erstellt
**Lösung**:
```yaml
settings:
  debug_enabled: true    # Muss explizit aktiviert werden
```

---

**Konfiguration vollständig!** Bei Problemen siehe [[Debugging]] oder erstellen Sie ein [GitHub Issue](https://github.com/Leahcimkrob/EthriaPlotCount/issues).
