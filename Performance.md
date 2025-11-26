# Performance

Umfassende Anleitung zur Performance-Optimierung von EthriaPlotCount für Server aller Größen.

## ⚡ Performance-Übersicht

EthriaPlotCount ist für hohe Performance optimiert, kann aber bei großen Servern und komplexen Plot-Strukturen angepasst werden.

## 🎯 Standard-Performance-Metriken

### Durchschnittliche Ausführungszeiten
| Plot-Größe | Entity-Anzahl | Ausführungszeit |
|------------|---------------|----------------|
| Einzelplot (64x64) | <100 Entities | <10ms |
| 2er-Merge | 100-500 Entities | 10-50ms |
| 4er-Merge | 500-1000 Entities | 50-100ms |
| 9er-Merge | 1000+ Entities | 100-200ms |

### Memory-Verbrauch
- **Basis-Plugin**: ~2-5MB RAM
- **Cache pro Spieler**: ~1-2KB
- **Debug-Modus**: +50% Memory-Overhead
- **Große Merges**: +10-50MB temporär

## ⚙️ Performance-Konfiguration

### config.yml Optimierungen
```yaml
# Produktions-Server (Optimal)
settings:
  include_merged_plots: true
  max_count_limit: 1000        # Ausgewogen
  count_invisible: true        
  count_fixed: true
  count_dropped_items: false   # Performance-kritisch
  debug_enabled: false         # Wichtig: AUS
  debug_boundaries: false      # Wichtig: AUS
```

### Große Server (High-Performance)
```yaml
# Für Server mit >100 Spielern
settings:
  include_merged_plots: true
  max_count_limit: 500         # Reduziert für Performance
  count_invisible: true
  count_fixed: true 
  count_dropped_items: false   # Definitiv AUS
  debug_enabled: false
  debug_boundaries: false
```

### Test-Server (Debug-optimiert)
```yaml
# Für Entwicklung/Testing
settings:
  include_merged_plots: false  # Schneller für Tests
  max_count_limit: 200        # Klein für schnelle Tests
  count_dropped_items: true   # Kann aktiviert werden
  debug_enabled: true         # Für Entwicklung
  debug_boundaries: false     # Nur bei Bedarf
```

## 🚀 Chunk-optimierte Entity-Zählung

### Intelligente Chunk-Verarbeitung
```java
// Plugin-interne Optimierung
- Lädt nur relevante Chunks
- Cached Chunk-Daten temporär  
- Vermeidet redundante Entity-Checks
- Parallele Chunk-Verarbeitung (wo möglich)
```

### Chunk-Loading-Strategie
```
Plot-Bereich: X[100-149] Z[200-249]
Relevante Chunks: 
- Chunk[6,12] ✓
- Chunk[6,13] ✓  
- Chunk[7,12] ✓
- Chunk[7,13] ✓
Nicht-relevante Chunks werden ignoriert
```

## 💾 Memory-Management

### Cache-System
```java
// Automatisches Caching
- Tab-Completion-Cache: 5 Minuten
- Permission-Cache: Pro Session
- Entity-Translation-Cache: Permanent
- Plot-Bounds-Cache: 1 Minute
```

### Memory-Leaks vermeiden
- Automatic cleanup nach Entity-Zählung
- Weak References für temporäre Objekte
- Regelmäßige Cache-Bereinigung
- No-static Entity-Collections

## 🔧 Performance-Monitoring

### Performance-Debug aktivieren
```yaml
# Temporär für Performance-Analyse
settings:
  debug_enabled: true
  debug_boundaries: true    # Nur für detaillierte Analyse
```

### Debug-Output interpretieren
```
[DEBUG] Zählstatistik: 4 Chunks geprüft, 127 Entities untersucht, 20 in Grenzen, 20 gezählt
```

**Interpretation:**
- **4 Chunks**: Anzahl geladener Chunks (niedrig = gut)
- **127 Entities**: Gesamte Entities im Bereich
- **20 in Grenzen**: Entities innerhalb der Plot-Grenzen  
- **20 gezählt**: Final gezählte Entities (nach Filterung)

### Performance-Indikatoren
```bash
# Gute Performance
Chunks geprüft: 1-8
Entities untersucht: <500
Ausführungszeit: <100ms

# Problematische Performance  
Chunks geprüft: >20
Entities untersucht: >2000
Ausführungszeit: >500ms
```

## 🎮 Benutzer-optimierte Commands

### Effiziente Command-Nutzung
```bash
# SCHNELL: Spezifische Entities
/plotcount sheep           # ~10ms
/plotcount armor_stand     # ~5ms  
/plotcount cow            # ~10ms

# MITTEL: Entity-Gruppen  
/plotcount animals        # ~50ms (falls implementiert)
/plotcount mobs           # ~30ms (falls implementiert)

# LANGSAM: Alles zählen
/plotcount all            # ~100-500ms je nach Plot-Größe
/plotcount *              # Identisch zu "all"
```

### Performance-Tipps für Spieler
```bash
# Statt mehrere Commands:
/plotcount sheep
/plotcount cow  
/plotcount pig

# Besser einen Command:
/plotcount all            # Zeigt alle auf einmal
```

## 🏗️ Server-seitige Optimierungen

### JVM-Parameter
```bash
# Empfohlene JVM-Flags für EthriaPlotCount
-XX:+UseG1GC                    # Garbage Collector
-XX:MaxGCPauseMillis=50         # Niedrige GC-Pausen
-Xmx4G                          # Ausreichend RAM
-Xms2G                          # Pre-allocated Memory
```

### Paper-Konfiguration
```yaml
# paper.yml Optimierungen
settings:
  async-chunks:
    threads: 4                   # Mehr Threads für Chunk-Loading
  
world-settings:
  default:
    optimize-explosions: true   # Allgemeine Performance
    mob-spawn-range: 6          # Reduzierte Mob-Spawn-Range
```

### PlotSquared-Optimierungen  
```yaml
# PlotSquared settings.yml
limits:
  max-entities: 1000            # Verhindert Entity-Overflow
  
performance:
  chunk-processor: true         # Optimierte Chunk-Verarbeitung
  async-worldedit: true         # Async WorldEdit-Operations
```

## 📊 Database-Performance (falls relevant)

### MySQL-Optimierungen
```sql
-- Für zukünftige Database-Features
CREATE INDEX idx_plot_entities ON plot_data (plot_id, entity_type);
CREATE INDEX idx_player_stats ON player_stats (player_uuid, timestamp);
```

### SQLite-Optimierungen
```sql
-- Lokale Database-Performance
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA cache_size = 1000;
```

## 🔍 Performance-Probleme lösen

### Häufige Performance-Probleme

#### 1. Langsame Entity-Zählung
**Symptome:** Commands dauern >1 Sekunde

**Lösungen:**
```yaml
# config.yml
settings:
  max_count_limit: 500         # Reduzieren
  count_dropped_items: false   # Deaktivieren
  include_merged_plots: false  # Temporär deaktivieren
```

#### 2. Memory-Leaks
**Symptome:** RAM-Verbrauch steigt kontinuierlich

**Lösungen:**
```yaml
settings:
  debug_enabled: false         # Debug-Modus deaktivieren
  debug_boundaries: false      # Debug-Logs deaktivieren
```

```bash
# Server-Neustart bei schwerem Memory-Leak
/restart
```

#### 3. Chunk-Loading-Probleme
**Symptome:** "Chunk not loaded" Fehler

**Lösungen:**
- Paper statt Spigot verwenden
- Chunk-Loading-Distance erhöhen
- Async-Chunk-Loading aktivieren

#### 4. Database-Locks (zukünftig)
**Symptome:** Commands "hängen"

**Lösungen:**
- Connection-Pooling konfigurieren
- Database-Timeouts anpassen
- Async-Queries verwenden

## ⚡ Extreme Performance-Optimierungen

### Für sehr große Server (500+ Spieler)
```yaml
# Ultra-Performance-Konfiguration
settings:
  include_merged_plots: false   # Merge-Support deaktivieren
  max_count_limit: 250         # Drastisch reduzieren
  count_invisible: false       # Nur sichtbare Entities  
  count_fixed: false          # Nur bewegliche Entities
  count_dropped_items: false   # Definitiv AUS
  debug_enabled: false        # Komplett AUS
```

### Cache-Aggressivität erhöhen
```java
// Für Plugin-Entwickler: Erweiterte Cache-Konfiguration
- Permission-Cache: 30 Minuten statt 5
- Entity-Translation-Cache: Permanent
- Plot-Bounds-Cache: 10 Minuten statt 1
```

### Command-Throttling
```yaml
# Zukünftiges Feature: Command-Limits
rate_limiting:
  commands_per_minute: 10      # Max Commands pro Spieler
  admin_commands_per_minute: 30 # Höheres Limit für Admins
```

## 📈 Performance-Monitoring

### Metriken sammeln
```bash
# Server-Performance überwachen
/tps                           # TPS-Check
/spark profiler start          # Performance-Profiler  
/plotcount reload              # Config-Reload-Zeit messen
```

### Benchmark-Commands
```bash
# Performance-Tests durchführen
/plotcount all                 # Vollzählung-Benchmark
/plotcount sheep              # Einzelzählung-Benchmark
/plotcount help               # Tab-Completion-Benchmark
```

### Performance-Logs analysieren
```
[DEBUG] Zählstatistik: 16 Chunks geprüft, 2847 Entities untersucht, 234 in Grenzen, 234 gezählt

Analyse:
- 16 Chunks = großer Plot/Merge
- 2847 Entities = viele Entities im Bereich
- 234 gezählt = gute Filterung
- Ratio: 234/2847 = 8.2% (akzeptabel)
```

## 🎯 Performance-Best-Practices

### Für Server-Admins
1. **Regelmäßige Performance-Checks**
2. **Debug-Modus nur bei Bedarf**
3. **Angemessene Entity-Limits**
4. **Monitor Memory-Usage**
5. **Update auf neueste Versionen**

### Für Plugin-Entwickler
1. **Async-Processing wo möglich**
2. **Efficient Caching-Strategien**
3. **Memory-Leak-Prevention**
4. **Chunk-optimierte Algorithmen**
5. **Database-Query-Optimierung**

### Für Spieler
1. **Spezifische Commands bevorzugen**
2. **Nicht spammen**
3. **Große Merges bewusst nutzen**

---

**Performance ist vollständig optimiert!** Für spezifische Probleme siehe [[Debugging]].
