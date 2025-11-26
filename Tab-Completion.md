# Tab Completion

Umfassende Dokumentation des intelligenten Tab-Completion-Systems von EthriaPlotCount.

## ⌨️ Tab-Completion-Übersicht

Das Plugin bietet intelligente Tab-Completion, die nur Entities und Befehle anzeigt, für die der Spieler Berechtigung hat.

### Basis-Funktionalität
```bash
/plotcount <TAB>        # Zeigt verfügbare Entities/Befehle
/pc <TAB>               # Funktioniert mit allen Aliases
/count s<TAB>           # Zeigt Entities die mit "s" beginnen
```

## 🔐 Permission-basierte Completion

### Normale Spieler
```bash
# Nur entities mit animals-Permission
/plotcount <TAB>
Vorschläge: sheep, cow, pig, chicken, horse, help

# Deutsche Namen werden auch vorgeschlagen
/plotcount s<TAB>
Vorschläge: sheep, Schaf
```

### VIP-Spieler
```bash
# animals + entities Permission
/plotcount <TAB>
Vorschläge: sheep, cow, pig, armor_stand, item_frame, help

/plotcount a<TAB>
Vorschläge: armor_stand
```

### Moderatoren
```bash
# animals + mobs + entities Permission
/plotcount <TAB>
Vorschläge: sheep, cow, zombie, skeleton, armor_stand, help

/plotcount z<TAB>
Vorschläge: zombie, zombified_piglin
```

### Administratoren
```bash
# Alle Permissions + Admin-Befehle
/plotcount <TAB>
Vorschläge: sheep, cow, zombie, skeleton, armor_stand, boat, all, *, reload, help

/plotcount a<TAB>
Vorschläge: armor_stand, arrow, all, axolotl
```

## 🌍 Mehrsprachige Completion

### Deutsche und englische Namen
Das System schlägt sowohl deutsche als auch englische Entity-Namen vor:

```bash
# Eingabe: s
/plotcount s<TAB>
Vorschläge:
- sheep (englisch)
- Schaf (deutsch)
- skeleton (englisch)  
- Skelett (deutsch)
- spider (englisch)
- Spinne (deutsch)
```

### Sprach-spezifische Sortierung
```bash
# Deutsche Sprache (language: de-de)
/plotcount <TAB>
Primäre Vorschläge: Schaf, Kuh, Schwein, Huhn
Sekundäre Vorschläge: sheep, cow, pig, chicken

# Englische Sprache (language: en-us)  
/plotcount <TAB>
Primäre Vorschläge: sheep, cow, pig, chicken
Sekundäre Vorschläge: Schaf, Kuh, Schwein, Huhn
```

## 🎯 Entity-Kategorien in Tab-Completion

### Nach Permission-Gruppen
```bash
# ethriaplotcount.group.animals
/plotcount <TAB>
Zeigt: sheep, cow, pig, chicken, horse, donkey, llama, cat, wolf...

# ethriaplotcount.group.mobs
/plotcount <TAB>
Zeigt zusätzlich: zombie, skeleton, creeper, spider, enderman...

# ethriaplotcount.group.entities  
/plotcount <TAB>
Zeigt zusätzlich: armor_stand, item_frame, painting...
```

### Spezifische Entity-Permissions
```bash
# Nur ethriaplotcount.entity.sheep
/plotcount <TAB>
Zeigt nur: sheep, Schaf, help

# ethriaplotcount.entity.* (alle Entities)
/plotcount <TAB>  
Zeigt: [alle 90+ Entity-Typen]
```

## 🔍 Intelligente Filterung

### Prefix-basierte Filterung
```bash
# Beginnt mit "sh"
/plotcount sh<TAB>
Vorschläge: sheep, Schaf, shulker, sheep

# Beginnt mit "sch"
/plotcount sch<TAB>
Vorschläge: Schaf, Schwein, Schildkröte

# Beginnt mit "armor"
/plotcount armor<TAB>
Vorschläge: armor_stand
```

### Fuzzy-Matching (Teilübereinstimmung)
```bash
# Enthält "golem"
/plotcount golem<TAB>
Vorschläge: iron_golem, snow_golem, Eisengolem, Schneegolem

# Enthält "cart"
/plotcount cart<TAB>
Vorschläge: minecart, chest_minecart, furnace_minecart...
```

## 🎨 Alias-Integration

### Tab-Completion mit allen Aliases
```yaml
# config.yml
command_aliases:
  - pc
  - count
  - entitycount  
  - zählen
```

Alle Aliases unterstützen Tab-Completion:
```bash
/pc <TAB>           # Identisch zu /plotcount
/count z<TAB>       # Zeigt zombie, zombified_piglin
/entitycount s<TAB> # Zeigt sheep, skeleton, spider
/zählen <TAB>       # Deutsche Namen bevorzugt
```

## 📊 Admin-spezifische Completion

### Admin-Befehle
```bash
# Mit ethriaplotcount.admin Permission
/plotcount <TAB>
Zusätzliche Vorschläge: all, *

/plotcount a<TAB>
Vorschläge: armor_stand, all, arrow, axolotl
```

### Reload-Permission
```bash
# Mit ethriaplotcount.reload Permission
/plotcount <TAB>
Zusätzlicher Vorschlag: reload

/plotcount r<TAB>
Vorschläge: rabbit, reload
```

## ⚙️ Completion-Konfiguration

### In der entities.yml anpassbar
```yaml
# Neue Entities hinzufügen
animals:
  custom_sheep: Mein Schaf
  special_cow: Besondere Kuh

# Werden automatisch in Tab-Completion aufgenommen
```

### Completion-Reihenfolge
1. **Häufig verwendete Entities** (animals zuerst)
2. **Alphabetische Sortierung** innerhalb der Kategorien
3. **Sprachpräferenz** (basierend auf config language)
4. **Admin-Befehle** (falls Berechtigung vorhanden)

## 🔧 Erweiterte Features

### Kontext-sensitive Completion
```bash
# Auf eigenem Plot
/plotcount <TAB>
Zeigt: [Alle berechtigten Entities]

# Auf fremdem Plot (ohne ethriaplotcount.other)
/plotcount <TAB>
Zeigt nur: help (da keine Zählung möglich)
```

### Performance-optimierte Completion
- **Caching**: Completion-Listen werden gecacht
- **Permission-Check**: Nur einmal pro Session
- **Lazy-Loading**: Entities werden bei Bedarf geladen

## 🎮 Benutzerfreundlichkeit

### Groß-/Kleinschreibung ignorieren
```bash
/plotcount SHEEP<TAB>   # Funktioniert
/plotcount sHeEp<TAB>   # Funktioniert  
/plotcount schaf<TAB>   # Funktioniert
```

### Leerzeichen-Behandlung
```bash
/plotcount iron <TAB>   # Zeigt: iron_golem
/plotcount chest <TAB>  # Zeigt: chest_boat, chest_minecart
```

### Fehlertoleranz
```bash
/plotcount shep<TAB>    # Schlägt "sheep" vor
/plotcount armr<TAB>    # Schlägt "armor_stand" vor
```

## 📋 Tab-Completion-Debugging

### Debug-Modus aktivieren
```yaml
# config.yml
settings:
  debug_enabled: true
```

### Debug-Output
```
[DEBUG] Tab-Completion für Spieler 'TestUser':
[DEBUG] Input: 'sh'
[DEBUG] Permissions: [animals, entities]  
[DEBUG] Gefilterte Entities: [sheep, Schaf, shulker]
[DEBUG] Finale Vorschläge: [sheep, Schaf]
```

### Permission-Testing
```bash
# Permission-Status prüfen
/lp user <spielername> permission check ethriaplotcount.group.animals

# Tab-Completion testen
/plotcount <TAB>
```

## ⚡ Performance-Tipten

### Große Server-Optimierung
```yaml
# Reduzierte Entity-Listen für bessere Performance
# Nur häufig verwendete Entities aktivieren
settings:
  max_count_limit: 500    # Beeinflusst auch Tab-Completion-Cache
```

### Memory-Optimierung
- Tab-Completion-Cache wird nach 5 Minuten Inaktivität geleert
- Permission-Checks werden gecacht
- Entity-Listen werden lazy-loaded

## 🎯 Beispiel-Sessions

### Neue Spieler-Session
```bash
Player> /plotcount <TAB>
Server> sheep, cow, pig, chicken, help

Player> /plotcount sh<TAB>
Server> sheep, Schaf

Player> /plotcount sheep
Server> [EthriaCount] » Ergebnis: 5 Schafe auf diesem Plot gefunden.
```

### Admin-Session
```bash
Admin> /plotcount <TAB>
Server> sheep, cow, zombie, skeleton, armor_stand, boat, all, *, reload, help

Admin> /plotcount a<TAB>
Server> armor_stand, arrow, all, axolotl, allay

Admin> /plotcount all
Server> [EthriaCount] » === Entities auf diesem Plot ===
```

---

**Tab-Completion ist vollständig konfiguriert!** Für spezifische Entity-Listen siehe [[Entity-Categories]].
