# Merged Plots

Umfassende Dokumentation der Merge-Plot-Unterstützung in EthriaPlotCount.

## 🏘️ Merge-Plot-Übersicht

EthriaPlotCount unterstützt vollständig PlotSquared-Merge-Funktionalität und kann Entities über alle gemergten Plot-Teile hinweg zählen.

## ⚙️ Merge-Plot-Konfiguration

### Aktivierung/Deaktivierung
```yaml
# config.yml
settings:
  include_merged_plots: true    # Standard: Merge-Plots berücksichtigen
  include_merged_plots: false   # Nur aktueller Plot-Teil
```

### Nach Änderung
```bash
/plotcount reload    # Konfiguration neu laden
```

## 📊 Merge-Plot-Erkennung

### Automatische Erkennung
Das Plugin erkennt automatisch:
- Ob der aktuelle Plot gemergt ist
- Wie viele Plot-Teile zusammengehören  
- Alle Koordinaten der gemergten Bereiche

### Debug-Information
```yaml
# config.yml - Debug aktivieren
settings:
  debug_enabled: true
```

Debug-Output:
```
[DEBUG] Plot gefunden: 1;2 in Welt plotworld
[DEBUG] Inklusive 3 gemergete(r) Plot(s)
[DEBUG] Plot 1;2: Bounds[100,200,149,249] 
[DEBUG] Plot 1;3: Bounds[100,250,149,299]
[DEBUG] Plot 2;2: Bounds[150,200,199,249]
[DEBUG] Plot 2;3: Bounds[150,250,199,299]
```

## 🎯 Zähl-Modi

### Modus 1: Mit Merge-Plots (Standard)
```yaml
settings:
  include_merged_plots: true
```

**Verhalten:**
```bash
Player> /plotcount sheep
Server> [EthriaCount] » Zähle Schafe auf diesem Plot...
Server> [EthriaCount] » Ergebnis: 45 Schafe auf diesem 4er Merge gefunden.
```

**Was wird gezählt:**
- Alle Entities auf dem aktuellen Plot-Teil
- Alle Entities auf allen gemergten Plot-Teilen
- Straßen zwischen den Plots (falls Teil des Merge)

### Modus 2: Nur aktueller Plot-Teil
```yaml
settings:
  include_merged_plots: false
```

**Verhalten:**
```bash
Player> /plotcount sheep
Server> [EthriaCount] » Zähle Schafe auf diesem Plot...  
Server> [EthriaCount] » Ergebnis: 12 Schafe auf diesem Plot gefunden.
```

**Was wird gezählt:**
- Nur Entities auf dem aktuellen Plot-Teil
- Merge-Status wird ignoriert

## 🔍 Merge-Plot-Grenzen

### Plot-Grenz-Berechnung
```
Original Plot (1;2): X[100-149] Z[200-249]
Merge mit (1;3):     X[100-149] Z[250-299]  
Merge mit (2;2):     X[150-199] Z[200-249]
Merge mit (2;3):     X[150-199] Z[250-299]

Gesamt-Merge-Bereich: X[100-199] Z[200-299]
```

### Straßen-Integration
PlotSquared-Merges schließen automatisch die Straßen zwischen Plots ein:
```
Plot  | Straße | Plot
[1;2] | ------ | [2;2]  
------|--------|------
      | Kreuzg |
------|--------|------
[1;3] | ------ | [2;3]
```

**Alle Bereiche werden in die Zählung einbezogen.**

## 📊 Ausgabe-Formate

### Einzelner Plot
```
[EthriaCount] » Ergebnis: 20 Schafe auf diesem Plot gefunden.
```

### 2er-Merge
```
[EthriaCount] » Ergebnis: 35 Schafe auf diesem 2er Merge gefunden.
```

### Großer Merge
```
[EthriaCount] » Ergebnis: 67 Kühe auf diesem 9er Merge gefunden.
```

### Admin-Zählung bei Merges
```
[EthriaCount] » === Entities auf diesem 4er Merge ===
[EthriaCount] » Schafe: 45
[EthriaCount] » Kühe: 23
[EthriaCount] » Rüstungsständer: 8
[EthriaCount] » === Gesamt: 76 Entities ===
```

## ⚡ Performance-Überlegungen

### Große Merges
```yaml
# Für sehr große Merge-Plots
settings:
  include_merged_plots: true
  max_count_limit: 2000        # Erhöhtes Limit
  debug_boundaries: false      # Debug aus für Performance
```

### Performance-Impact
| Merge-Größe | Chunks | Performance-Impact |
|-------------|--------|--------------------|
| Einzelplot | 1-4 | Minimal |
| 2er-Merge | 2-8 | Niedrig |
| 4er-Merge | 4-16 | Mittel |
| 9er-Merge | 9-36 | Hoch |

### Optimierung für große Merges
```bash
# Spezifische Entities statt "all" verwenden
/plotcount sheep        # Schneller
/plotcount all          # Langsamer bei großen Merges

# Merge-Modus temporär deaktivieren
# In config.yml: include_merged_plots: false
```

## 🔧 Merge-spezifische Features

### Doppelzählungs-Vermeidung
Das Plugin verhindert automatisch, dass Entities mehrfach gezählt werden:
```java
// Interne Logik
Set<Entity> alreadyCounted = new HashSet<>();
// Entity wird nur einmal gezählt, auch wenn sie in mehreren Chunks ist
```

### Chunk-optimierte Zählung
```
Plot-Merge über 6 Chunks:
Chunk[6,12] → 15 Entities gefunden
Chunk[6,13] → 8 Entities gefunden  
Chunk[7,12] → 23 Entities gefunden
Chunk[7,13] → 12 Entities gefunden
Chunk[8,12] → 7 Entities gefunden
Chunk[8,13] → 4 Entities gefunden
Gesamt: 69 Entities (keine Duplikate)
```

## 🎮 Benutzer-Workflows

### Plot-Owner mit Merge
```bash
# Spieler steht auf einem Teil des 4er-Merge
Player> /plotcount sheep
Server> Zähle Schafe auf diesem Plot...
Server> Ergebnis: 67 Schafe auf diesem 4er Merge gefunden.

# Alle Entities anzeigen
Player> /plotcount all
Server> === Entities auf diesem 4er Merge ===
Server> Schafe: 67
Server> Kühe: 23  
Server> Schweine: 12
Server> === Gesamt: 102 Entities ===
```

### Admin auf fremdem Merge
```bash
# Admin mit ethriaplotcount.admin Permission
Admin> /plotcount sheep
Server> Ergebnis: 67 Schafe auf diesem 4er Merge gefunden.

# Funktioniert auf jedem Plot, unabhängig vom Owner
```

### Moderator auf eigenem Teilbereich
```bash
# Merge-Plots deaktiviert (include_merged_plots: false)
Moderator> /plotcount sheep
Server> Ergebnis: 15 Schafe auf diesem Plot gefunden.

# Zählt nur den aktuellen Plot-Teil, nicht den ganzen Merge
```

## 📋 Merge-Plot-Debugging

### Debug-Informationen aktivieren
```yaml
# config.yml
settings:
  debug_enabled: true       # Allgemeine Merge-Info
  debug_boundaries: true    # Detaillierte Plot-Grenzen
```

### Typische Debug-Ausgabe
```
[DEBUG] Prüfe Plot-Zugriff für Spieler: TestUser (Entity: sheep)
[DEBUG] Plot gefunden: 1;2 in Welt plotworld  
[DEBUG] Inklusive 3 gemergete(r) Plot(s)
[DEBUG] Plot 1;2: Bounds[100,200,149,249] Chunks[6,12-9,15]
[DEBUG] Plot 1;3: Bounds[100,250,149,299] Chunks[6,15-9,18]
[DEBUG] Plot 2;2: Bounds[150,200,199,249] Chunks[9,12-12,15]
[DEBUG] Plot 2;3: Bounds[150,250,199,299] Chunks[9,15-12,18]
[DEBUG] Zählstatistik: 16 Chunks geprüft, 245 Entities untersucht, 67 in Grenzen, 67 gezählt
```

### Häufige Merge-Probleme

#### Problem: Entities an Merge-Grenzen werden nicht gezählt
**Debug aktivieren:**
```yaml
debug_boundaries: true
```

**Lösung:**
- Prüfen ob alle Plot-Teile korrekt erkannt werden
- `include_merged_plots: true` sicherstellen

#### Problem: Performance-Probleme bei großen Merges
**Lösungen:**
```yaml
# 1. Zähl-Limit reduzieren
max_count_limit: 500

# 2. Merge-Modus temporär deaktivieren  
include_merged_plots: false

# 3. Spezifische Entities statt "all"
```

#### Problem: Inkonsistente Zähl-Ergebnisse
**Debug-Schritte:**
1. `debug_boundaries: true` aktivieren
2. Mehrmals denselben Befehl ausführen
3. Debug-Log auf Chunk-Overlap prüfen
4. Doppelzählungs-Vermeidung verifizieren

## 🔗 PlotSquared-Integration

### Unterstützte PlotSquared-Features
- ✅ **Basis-Merges**: /plot merge
- ✅ **Richtungs-Merges**: /plot merge north/south/east/west  
- ✅ **Auto-Merges**: Automatische Merge-Erkennung
- ✅ **Unmerges**: /plot unmerge (Plugin erkennt Änderungen)

### PlotSquared-Kompatibilität
```bash
# PlotSquared-Version prüfen
/plotsquared version

# Empfohlene Version: 7.5.9+
# Getestete Versionen: 7.x.x Serie
```

## 🎯 Best Practices

### Für Server-Admins
```yaml
# Empfohlene Konfiguration
settings:
  include_merged_plots: true      # Standardmäßig aktiviert
  max_count_limit: 1000          # Angemessenes Limit
  debug_boundaries: false        # Nur bei Problemen aktivieren
```

### Für Plot-Owner
```bash
# Effiziente Entity-Zählung auf großen Merges
/plotcount sheep          # Spezifisch, schnell
/plotcount animals        # Gruppe, mittel
/plotcount all           # Alle, langsam bei großen Merges
```

### Für Plugin-Entwickler
- Merge-Plot-Support ist vollständig in die API integriert
- `PlotSquaredIntegration.getPlotsToCount()` liefert alle relevanten Plots
- Automatic chunk-based counting mit Duplikat-Vermeidung

---

**Merge-Plot-Unterstützung ist vollständig implementiert!** Für Performance-Tipps siehe [[Performance]].
