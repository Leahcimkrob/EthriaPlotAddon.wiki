# Debugging

Umfassende Anleitung zur Fehlerdiagnose und Problemlösung für EthriaPlotCount.

## 🐛 Debug-System

### Debug-Modi aktivieren
```yaml
# config.yml
settings:
  debug_enabled: true          # Allgemeine Debug-Informationen
  debug_boundaries: true       # Plot-Grenz-Debug (sehr detailliert)
```

### Debug-Output
Alle Debug-Informationen werden in `plugins/EthriaPlotCount/debug.log` geschrieben:
```
[2025-11-26 18:30:15] [DEBUG] === EthriaPlotCount Debug-Session gestartet ===
[2025-11-26 18:30:20] [DEBUG] Input: 'Schaf' -> Konvertiert zu: 'sheep'
[2025-11-26 18:30:20] [DEBUG] Prüfe Plot-Zugriff für Spieler: TestUser (Entity: sheep)
[2025-11-26 18:30:20] [DEBUG] Plot gefunden: 1;2 in Welt plotworld
[2025-11-26 18:30:21] [DEBUG] Zählstatistik: 4 Chunks geprüft, 127 Entities untersucht, 20 in Grenzen, 20 gezählt
```

### Debug-Log zurücksetzen
Das Debug-Log wird automatisch bei jedem Plugin-Start geleert.

## ❗ Häufige Probleme

### 1. Plugin lädt nicht
#### Symptome
- Plugin erscheint nicht in `/plugins`
- Fehlermeldungen beim Server-Start

#### Lösungen
```bash
# 1. Java-Version prüfen
java -version    # Mindestens Java 21

# 2. PlotSquared-Abhängigkeit prüfen
/plugins | grep -i plot

# 3. Server-Log kontrollieren
tail -f logs/latest.log
```

#### Häufige Fehlermeldungen
```
# Falsche Java-Version
"Unsupported class file major version"
→ Java auf Version 21+ aktualisieren

# PlotSquared fehlt
"Plugin PlotSquared not found"
→ PlotSquared installieren

# Beschädigte JAR
"Invalid plugin.yml"
→ Plugin-JAR erneut herunterladen
```

### 2. Berechtigung-Probleme
#### Symptome
```
[EthriaCount] » Du hast keine Berechtigung für diesen Befehl!
```

#### Debug-Schritte
```bash
# 1. Permission-Plugin prüfen
/lp user <spielername> permission check ethriaplotcount.use

# 2. Effektive Permissions anzeigen
/lp user <spielername> permission info

# 3. Plugin-eigene Permission-Checks
# Debug-Modus aktivieren für detaillierte Logs
```

#### Lösungen
```yaml
# Basis-Berechtigungen setzen
lp user <spielername> permission set ethriaplotcount.use true
lp user <spielername> permission set ethriaplotcount.own true
lp user <spielername> permission set ethriaplotcount.group.animals true
```

### 3. Entity-Zählung ungenau
#### Symptome
- Inkonsistente Zähl-Ergebnisse
- Entities am Plot-Rand werden nicht gezählt
- Zu viele/zu wenige Entities gefunden

#### Debug aktivieren
```yaml
# config.yml
settings:
  debug_boundaries: true    # Aktiviert detaillierte Plot-Grenz-Logs
```

#### Debug-Output analysieren
```
[DEBUG] Plot 1;2: Bounds[100,200,149,249] Chunks[6,12-9,15]
[DEBUG] Entity gefunden: SHEEP bei 149.95,65.00,230.12 auf Plot 1;2
[DEBUG] Zählstatistik: 4 Chunks geprüft, 127 Entities untersucht, 20 in Grenzen, 20 gezählt
```

#### Lösungen
```yaml
# 1. Merge-Plot-Einstellungen prüfen
settings:
  include_merged_plots: true    # Für korrekte Merge-Zählung

# 2. Entity-Limits anpassen
settings:
  max_count_limit: 2000        # Erhöhen bei großen Plots

# 3. Spezifische Entity-Filter
settings:
  count_invisible: true        # Unsichtbare Entities mitzählen
  count_fixed: true           # Fixierte Entities mitzählen
```

### 4. Plot-Erkennung funktioniert nicht
#### Symptome
```
[EthriaCount] » Du befindest dich nicht auf einem Plot!
```

#### Debug-Schritte
```bash
# 1. PlotSquared-Integration prüfen
/plot info              # Zeigt aktuelle Plot-Info

# 2. Welt-Unterstützung prüfen
/plotsquared version    # PlotSquared-Status

# 3. Plugin-Debug aktivieren
```

#### Lösungen
- PlotSquared korrekt konfiguriert?
- Plot-Welt richtig erstellt?
- Spieler steht wirklich auf einem Plot?

### 5. Sprachsystem-Probleme
#### Symptome
```
Message not found: invalid_entity_type
```

#### Debug-Schritte
```bash
# 1. Sprachdateien prüfen
ls plugins/EthriaPlotCount/lang/de-de/

# 2. YAML-Syntax validieren
# Online YAML-Validator verwenden

# 3. Plugin neu laden
/plotcount reload
```

#### Lösungen
```yaml
# 1. Sprache in config.yml prüfen
language: de-de    # Muss existierende Sprache sein

# 2. Sprachdateien reparieren
# Plugin löschen und neu installieren
# → Erstellt automatisch Standard-Sprachdateien
```

## 🔍 Erweiterte Debug-Techniken

### 1. Performance-Debugging
```yaml
# config.yml
settings:
  debug_enabled: true
  max_count_limit: 100    # Reduzieren für Tests
```

### 2. Entity-spezifisches Debugging
```bash
# 1. Alle Entities auf Plot anzeigen
/plotcount all

# 2. Spezifische Entity-Typen testen
/plotcount sheep
/plotcount armor_stand
/plotcount item
```

### 3. Permission-Debugging
```yaml
# Debug-Session für Permissions
# 1. Debug aktivieren
settings:
  debug_enabled: true

# 2. Verschiedene Permission-Szenarien testen
# 3. debug.log analysieren
```

### 4. Plot-Grenz-Debugging
```yaml
# Sehr detaillierte Plot-Grenz-Informationen
settings:
  debug_boundaries: true

# Zeigt:
# - Exakte Plot-Koordinaten
# - Chunk-Grenzen
# - Entity-Positionen
# - Grenzfall-Erkennung
```

## 📊 Log-Analyse

### Server-Logs
```bash
# Neueste Logs anzeigen
tail -f logs/latest.log | grep -i ethriaplotcount

# Nach Fehlern suchen
grep -i "error\|exception" logs/latest.log | grep -i ethriaplotcount
```

### Debug-Logs
```bash
# Debug-Log anzeigen
cat plugins/EthriaPlotCount/debug.log

# Nach spezifischen Problemen suchen
grep -i "fehler\|error" plugins/EthriaPlotCount/debug.log
```

### Wichtige Log-Pattern
```bash
# Plugin-Start-Probleme
grep "Plugin.*enabled" logs/latest.log

# Permission-Probleme
grep "Permission.*denied" plugins/EthriaPlotCount/debug.log

# Entity-Zähl-Probleme
grep "Zählstatistik" plugins/EthriaPlotCount/debug.log
```

## 🛠️ Problemlösungs-Workflow

### Standard-Debugging-Prozess
1. **Problem identifizieren**
   - Genaue Fehlerbeschreibung
   - Reproduzierbare Schritte

2. **Debug aktivieren**
   ```yaml
   settings:
     debug_enabled: true
   ```

3. **Problem reproduzieren**
   - Commands ausführen
   - Logs beobachten

4. **Logs analysieren**
   - debug.log prüfen
   - Server-Logs prüfen

5. **Lösung anwenden**
   - Config anpassen
   - Permissions korrigieren
   - Plugin neu starten

### Debug-Checkliste
- [ ] Java 21+ installiert?
- [ ] PlotSquared läuft?
- [ ] Plugin in `/plugins` Liste?
- [ ] Basis-Berechtigungen gesetzt?
- [ ] Spieler auf gültigem Plot?
- [ ] Config.yml Syntax korrekt?
- [ ] Sprachdateien vorhanden?

## 🆘 Support anfordern

### Informationen sammeln
Vor Support-Anfrage diese Informationen bereitstellen:

```bash
# 1. Server-Info
/version

# 2. Plugin-Info
/plugins | grep -i ethria

# 3. PlotSquared-Info
/plotsquared version

# 4. Relevante Config
cat plugins/EthriaPlotCount/config.yml

# 5. Debug-Log (letzten 50 Zeilen)
tail -50 plugins/EthriaPlotCount/debug.log

# 6. Server-Log-Ausschnitt
grep -i ethriaplotcount logs/latest.log | tail -20
```

### GitHub-Issue erstellen
1. Gehen Sie zu: https://github.com/Leahcimkrob/EthriaPlotCount/issues
2. Klicken Sie "New Issue"
3. Fügen Sie alle gesammelten Informationen hinzu
4. Beschreiben Sie das Problem detailliert

### Issue-Template
```markdown
## Problem-Beschreibung
[Genaue Beschreibung des Problems]

## Reproduktionsschritte
1. ...
2. ...
3. ...

## Erwartetes Verhalten
[Was sollte passieren]

## Aktuelles Verhalten
[Was passiert tatsächlich]

## System-Informationen
- Server-Software: [Paper/Spigot/etc.]
- Version: [z.B. 1.21.8]
- Java-Version: [z.B. 21]
- PlotSquared-Version: [z.B. 7.5.9]
- EthriaPlotCount-Version: [z.B. 1.0]

## Logs
```

---

**Debugging erfolgreich!** Bei weiteren Problemen: [GitHub Issues](https://github.com/Leahcimkrob/EthriaPlotCount/issues)
