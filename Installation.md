# Installation

Schritt-für-Schritt-Anleitung zur Installation von EthriaPlotCount.

## 📋 Voraussetzungen

### System-Anforderungen
- **Java**: 21 oder höher
- **Server-Software**: Paper 1.21.8+ (empfohlen)
- **PlotSquared**: Version 7.5.9 oder höher
- **RAM**: Mindestens 512MB verfügbar

### Abhängigkeiten prüfen
```bash
# PlotSquared Version prüfen
/version PlotSquared

# Java Version prüfen  
java -version

# Server-Software prüfen
/version
```

## 🚀 Installation

### Schritt 1: Plugin herunterladen
1. Gehen Sie zu den [Releases](https://github.com/Leahcimkrob/EthriaPlotCount/releases)
2. Laden Sie die neueste `EthriaPlotCount-X.X.jar` herunter

### Schritt 2: Plugin installieren
```bash
# Plugin in den plugins/ Ordner kopieren
cp EthriaPlotCount-1.0.jar /server/plugins/

# Server neustarten
./restart.sh
```

### Schritt 3: Installation verifizieren
```bash
# Plugin-Liste prüfen
/plugins

# Plugin-Informationen anzeigen
/plotcount help
```

## ⚙️ Erste Konfiguration

### Automatische Konfigurationserstellung
Nach dem ersten Start erstellt das Plugin automatisch:
```
plugins/EthriaPlotCount/
├── config.yml
├── lang/
│   ├── de-de/
│   │   ├── messages.yml
│   │   └── entities.yml
│   └── en-us/
│       ├── messages.yml
│       └── entities.yml
└── debug.log (bei Bedarf)
```

### Basis-Konfiguration
```yaml
# config.yml
language: de-de  # oder en-us

command_aliases:
  - pc
  - count
  - entitycount
  - zählen

settings:
  include_merged_plots: true
  max_count_limit: 1000
  debug_enabled: false
```

## 🔐 Berechtigungen einrichten

### Grundlegende Berechtigungen
```yaml
# Für alle Spieler
ethriaplotcount.use: true
ethriaplotcount.own: true

# Basis-Entity-Gruppe
ethriaplotcount.group.animals: true
```

### LuckPerms-Beispiel
```bash
# Basis-Gruppe erstellen
lp creategroup plotcount_users

# Berechtigungen setzen
lp group plotcount_users permission set ethriaplotcount.use true
lp group plotcount_users permission set ethriaplotcount.own true
lp group plotcount_users permission set ethriaplotcount.group.animals true

# Spieler zur Gruppe hinzufügen
lp user <spielername> parent add plotcount_users
```

## ✅ Installation testen

### Test-Commands
```bash
# Hilfe anzeigen
/plotcount help

# Tab-Completion testen
/plotcount <TAB>

# Entity zählen (auf einem Plot)
/plotcount sheep
```

### Erwartete Ausgabe
```
[EthriaCount] » === PlotCount Hilfe ===
[EthriaCount] » /plotcount <typ> - Zählt Entities auf dem aktuellen Plot
[EthriaCount] » Tipp: Nutze Tab-Completion für Entity-Namen!
```

## ❗ Troubleshooting

### Plugin lädt nicht
1. Java-Version prüfen (mindestens 21)
2. PlotSquared-Abhängigkeit prüfen
3. Server-Logs kontrollieren

### Berechtigungsfehler
```bash
# Permission-Check
/lp user <spielername> permission check ethriaplotcount.use

# Debug-Modus aktivieren
# In config.yml: debug_enabled: true
```

### PlotSquared-Integration
```bash
# PlotSquared-Status prüfen
/plot version

# Plot-Berechtigung testen
/plot info
```

## 🔄 Update-Anleitung

### Plugin aktualisieren
1. Server stoppen
2. Alte JAR-Datei löschen
3. Neue JAR-Datei einfügen
4. Server starten
5. Config-Kompatibilität prüfen

### Config-Migration
Das Plugin migriert automatisch veraltete Konfigurationen. Bei größeren Änderungen werden neue Optionen mit Standardwerten hinzugefügt.

---

**Installation erfolgreich!** Bei Problemen erstellen Sie ein [GitHub Issue](https://github.com/Leahcimkrob/EthriaPlotCount/issues).
