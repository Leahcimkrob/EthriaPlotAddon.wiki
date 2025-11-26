# Commands

Umfassende Übersicht aller verfügbaren Befehle und Aliases für EthriaPlotCount.

## 🎯 Haupt-Befehle

### `/plotcount <entity>`
**Beschreibung**: Zählt spezifische Entity-Typen auf dem aktuellen Plot  
**Berechtigung**: `ethriaplotcount.use`  
**Beispiele**:
```bash
/plotcount sheep       # Zählt Schafe
/plotcount cow         # Zählt Kühe  
/plotcount Schaf       # Deutsche Namen funktionieren auch
/plotcount armor_stand # Zählt Rüstungsständer
```

### `/plotcount all`
**Beschreibung**: Zählt alle Entity-Typen auf einmal (Admin)  
**Berechtigung**: `ethriaplotcount.admin`  
**Ausgabe**:
```
[EthriaCount] » === Entities auf diesem 4er Merge ===
[EthriaCount] » Schafe: 20
[EthriaCount] » Kühe: 8
[EthriaCount] » Rüstungsständer: 3
[EthriaCount] » === Gesamt: 31 Entities ===
```

### `/plotcount *`
**Beschreibung**: Alternative zu `/plotcount all`  
**Berechtigung**: `ethriaplotcount.admin`

### `/plotcount help`
**Beschreibung**: Zeigt Hilfe und verfügbare Entity-Typen  
**Berechtigung**: `ethriaplotcount.use`

### `/plotcount reload`
**Beschreibung**: Lädt Konfiguration neu  
**Berechtigung**: `ethriaplotcount.reload`

## 🔄 Command-Aliases

Das Plugin unterstützt konfigurierbare Aliases für bessere Benutzerfreundlichkeit:

### Standard-Aliases
| Alias | Beispiel | Beschreibung |
|-------|----------|--------------|
| `pc` | `/pc sheep` | Kurzer Alias |
| `count` | `/count cow` | Englischer Alias |
| `entitycount` | `/entitycount pig` | Beschreibender Alias |
| `zählen` | `/zählen Schaf` | Deutscher Alias |

### Alias-Konfiguration
```yaml
# config.yml
command_aliases:
  - pc
  - count
  - entitycount
  - zählen
  - myalias  # Eigene Aliases hinzufügen
```

## 📝 Entity-Namen

### Deutsche und englische Namen
Das Plugin akzeptiert sowohl deutsche als auch englische Entity-Namen:

```bash
# Beide funktionieren identisch:
/plotcount sheep  ↔  /plotcount Schaf
/plotcount cow    ↔  /plotcount Kuh
/plotcount pig    ↔  /plotcount Schwein
/plotcount horse  ↔  /plotcount Pferd
```

### Unterstützte Entity-Kategorien
- **Animals**: `sheep`, `cow`, `pig`, `chicken`, `horse`...
- **Mobs**: `zombie`, `skeleton`, `creeper`, `spider`...
- **Objects**: `armor_stand`, `item_frame`, `painting`...
- **Vehicles**: `boat`, `minecart`, `chest_boat`...
- **Items**: `item`, `experience_orb`...
- **Projectiles**: `arrow`, `snowball`, `potion`...

## ⌨️ Tab-Completion

### Intelligente Vorschläge
Tab-Completion zeigt nur Entities an, für die der Spieler Berechtigung hat:

```bash
/plotcount <TAB>
# Zeigt: sheep, cow, pig, help, reload (je nach Berechtigung)

/pc s<TAB>
# Zeigt: sheep, skeleton, slime, spider, Schaf, Skelett
```

### Permission-basierte Completion
- **Normale Spieler**: Nur `animals` → sheep, cow, pig
- **VIP**: Zusätzlich `entities` → armor_stand, item_frame  
- **Moderatoren**: Zusätzlich `mobs` → zombie, skeleton
- **Admins**: Alle Entities + `all`, `*`, `reload`

## 🔐 Permission-Requirements

### Basis-Berechtigungen pro Command
| Command | Mindest-Permission | Zusätzliche Requirements |
|---------|-------------------|-------------------------|
| `/plotcount <entity>` | `ethriaplotcount.use` | Entity-spezifische Permission |
| `/plotcount all` | `ethriaplotcount.admin` | - |
| `/plotcount help` | `ethriaplotcount.use` | - |
| `/plotcount reload` | `ethriaplotcount.reload` | - |

### Entity-spezifische Berechtigungen
```bash
# Gruppen-Berechtigungen
ethriaplotcount.group.animals    # Für alle Tier-Entities
ethriaplotcount.group.mobs       # Für alle Monster-Entities

# Spezifische Entity-Berechtigungen
ethriaplotcount.entity.sheep     # Nur für Schafe
ethriaplotcount.entity.cow       # Nur für Kühe
```

## 📊 Command-Output-Formate

### Normale Entity-Zählung
```
[EthriaCount] » Zähle Schafe auf diesem Plot...
[EthriaCount] » Ergebnis: 20 Schafe auf diesem Plot gefunden.
```

### Merge-Plot-Zählung
```
[EthriaCount] » Zähle Kühe auf diesem Plot...
[EthriaCount] » Ergebnis: 8 Kühe auf diesem 4er Merge gefunden.
```

### Detaillierte Zählung
```
[EthriaCount] » Ergebnis: 15 Rüstungsständer gefunden (Sichtbar: 12, Unsichtbar: 3, Fixiert: 8)
```

### Admin-Gesamt-Zählung
```
[EthriaCount] » === Entities auf diesem 3er Merge ===
[EthriaCount] » Schafe: 20
[EthriaCount] » Kühe: 8
[EthriaCount] » Schweine: 5
[EthriaCount] » Rüstungsständer: 12
[EthriaCount] » === Gesamt: 45 Entities ===
```

## ❗ Fehlermeldungen

### Häufige Fehlermeldungen
```bash
# Keine Berechtigung
[EthriaCount] » Du hast keine Berechtigung für diesen Befehl!

# Nicht auf Plot
[EthriaCount] » Du befindest dich nicht auf einem Plot!

# Unbekannter Entity-Typ
[EthriaCount] » Unbekannter Entity-Typ: unknownentity

# Plot-Zugriff verweigert
[EthriaCount] » Du hast keinen Zugriff auf diesen Plot!
```

## 🎨 Command-Anpassung

### Chat-Prefix anpassen
```yaml
# lang/de-de/messages.yml
prefix: "&8[&6MeinServer&8]&7 » "
```

### Nachrichten anpassen
```yaml
# Beispiel: Erfolgs-Nachricht
count_result: "&aPerfekt! &e{count} &a{entityName} gezählt."
```

### Neue Aliases hinzufügen
```yaml
# config.yml
command_aliases:
  - pc
  - count
  - entities
  - meincommand
```

---

**Alle Commands sind vollständig dokumentiert!** Für spezifische Entity-Listen siehe [[Entity-Categories]].
