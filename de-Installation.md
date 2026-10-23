# Installation

Schritt-für-Schritt-Anleitung zur Installation von EthriaPlotCount.

## 📋 Voraussetzungen

### System-Anforderungen
- **Java**: 25 oder höher
- **Server-Software**: Paper 26.2 oder höher
- **PlotSquared**: Version 7.6 oder höher
- **PlaceholderAPI**: erforderlich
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
1. Gehen Sie zu den [Releases](https://github.com/Leahcimkrob/EthriaPlotAddon/releases)
2. Laden Sie die neueste `EthriaPlotAddon-X.X.jar` herunter

### Schritt 2: Plugin installieren
```bash
# Plugin in den plugins/ Ordner kopieren
cp EthriaPlotAddon-1.1.jar /server/plugins/

# Server neustarten
./restart.sh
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

**Installation erfolgreich!** Bei Problemen erstellen Sie ein [GitHub Issue](https://github.com/Leahcimkrob/EthriaPlotAddon/issues).
