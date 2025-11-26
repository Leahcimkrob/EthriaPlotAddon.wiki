# Multilanguage

Umfassende Anleitung zum mehrsprachigen System von EthriaPlotCount.

## 🌍 Unterstützte Sprachen

### Verfügbare Sprachen
- **🇩🇪 Deutsch (de-de)** - Vollständig übersetzt
- **🇺🇸 Englisch (en-us)** - Vollständig übersetzt

### Sprache einstellen
```yaml
# config.yml
language: de-de    # Für Deutsch
language: en-us    # Für Englisch
```

## 📁 Sprachsystem-Struktur

### Dateien-Organisation
```
plugins/EthriaPlotCount/lang/
├── de-de/
│   ├── messages.yml     # Deutsche Chat-Nachrichten
│   └── entities.yml     # Deutsche Entity-Namen
└── en-us/
    ├── messages.yml     # English chat messages
    └── entities.yml     # English entity names
```

## 💬 messages.yml

### Deutsche Nachrichten (de-de/messages.yml)
```yaml
messages:
  prefix: "&8[&6EthriaCount&8]&7 » "
  
  # Basis-Nachrichten
  no_permission: "Du hast keine Berechtigung für diesen Befehl!"
  not_on_plot: "Du befindest dich nicht auf einem Plot!"
  player_only: "Dieser Befehl kann nur von Spielern ausgeführt werden!"
  
  # Entity-Zählung
  counting_entities: "Zähle {entityType} auf diesem Plot..."
  count_result: "&aErgebnis: &e{count} &a{entityName} auf diesem Plot gefunden."
  count_result_merged: "&aErgebnis: &e{count} &a{entityName} auf diesem {plotCount}er Merge gefunden."
  
  # Hilfe
  help_header: "&6=== PlotCount Hilfe ==="
  help_count: "&e/plotcount <typ> &7- Zählt Entities auf dem aktuellen Plot"
  help_footer: "&7Verfügbare Entity-Typen: &e{types}"
```

### Englische Nachrichten (en-us/messages.yml)
```yaml
messages:
  prefix: "&8[&6EthriaCount&8]&7 » "
  
  # Basic messages
  no_permission: "You don't have permission to use this command!"
  not_on_plot: "You are not standing on a plot!"
  player_only: "This command can only be executed by players!"
  
  # Entity counting
  counting_entities: "Counting {entityType} on this plot..."
  count_result: "&aResult: &e{count} &a{entityName} found on this plot."
  count_result_merged: "&aResult: &e{count} &a{entityName} found on this {plotCount}-plot merge."
  
  # Help
  help_header: "&6=== PlotCount Help ==="
  help_count: "&e/plotcount <type> &7- Count entities on current plot"
  help_footer: "&7Available entity types: &e{types}"
```

## 🐾 entities.yml

### Deutsche Entity-Namen (de-de/entities.yml)
```yaml
# Tiere
animals:
  sheep: Schaf
  cow: Kuh
  pig: Schwein
  chicken: Huhn
  horse: Pferd
  donkey: Esel
  mule: Maultier
  llama: Lama
  cat: Katze
  wolf: Wolf
  parrot: Papagei
  rabbit: Hase
  fox: Fuchs
  bee: Biene
  turtle: Schildkröte
  panda: Panda
  polar_bear: Eisbär
  villager: Dorfbewohner
  iron_golem: Eisengolem
  snow_golem: Schneegolem

# Monster
mobs:
  zombie: Zombie
  skeleton: Skelett
  creeper: Creeper
  spider: Spinne
  enderman: Enderman
  witch: Hexe
  phantom: Phantom
  drowned: Ertrunkener
  husk: Wüstenzombie
  stray: Eiswanderer
  blaze: Lohe
  ghast: Ghast
  wither: Wither
  ender_dragon: Enderdrache

# Objekte
entities:
  armor_stand: Rüstungsständer
  item_frame: Rahmen
  glow_item_frame: Leuchtender Rahmen
  painting: Gemälde

# Fahrzeuge
vehicles:
  boat: Boot
  chest_boat: Truhenboot
  minecart: Lore
  chest_minecart: Güterlore
  furnace_minecart: Antriebslore
  hopper_minecart: Trichterlore
  tnt_minecart: TNT-Lore

# Gruppen
groups:
  animals: Tiere
  mobs: Monster
  entities: Objekte
  vehicles: Fahrzeuge
  items: Gegenstände
  projectiles: Projektile
```

### Englische Entity-Namen (en-us/entities.yml)
```yaml
# Animals
animals:
  sheep: Sheep
  cow: Cow
  pig: Pig
  chicken: Chicken
  horse: Horse
  donkey: Donkey
  mule: Mule
  llama: Llama
  cat: Cat
  wolf: Wolf
  parrot: Parrot
  rabbit: Rabbit
  fox: Fox
  bee: Bee
  turtle: Turtle
  panda: Panda
  polar_bear: Polar Bear
  villager: Villager
  iron_golem: Iron Golem
  snow_golem: Snow Golem

# Monsters
mobs:
  zombie: Zombie
  skeleton: Skeleton
  creeper: Creeper
  spider: Spider
  enderman: Enderman
  witch: Witch
  phantom: Phantom
  drowned: Drowned
  husk: Husk
  stray: Stray
  blaze: Blaze
  ghast: Ghast
  wither: Wither
  ender_dragon: Ender Dragon

# Objects
entities:
  armor_stand: Armor Stand
  item_frame: Item Frame
  glow_item_frame: Glow Item Frame
  painting: Painting

# Vehicles
vehicles:
  boat: Boat
  chest_boat: Chest Boat
  minecart: Minecart
  chest_minecart: Chest Minecart
  furnace_minecart: Furnace Minecart
  hopper_minecart: Hopper Minecart
  tnt_minecart: TNT Minecart

# Groups
groups:
  animals: Animals
  mobs: Mobs
  entities: Objects
  vehicles: Vehicles
  items: Items
  projectiles: Projectiles
```

## 🔄 Bidirektionale Übersetzung

### Deutsche Eingabe → Englische Verarbeitung
```bash
# Spieler kann deutsche Namen verwenden
/plotcount Schaf        # Input: "Schaf"
# Plugin konvertiert zu: "sheep"
# Ausgabe: "20 Schafe auf diesem Plot gefunden."
```

### Englische Eingabe → Deutsche Ausgabe
```bash
# Spieler kann englische Namen verwenden
/plotcount sheep        # Input: "sheep"
# Plugin übersetzt zu: "Schaf" (für Ausgabe)
# Ausgabe: "20 Schafe auf diesem Plot gefunden."
```

### Übersetzungs-Algorithmus
1. **Input-Verarbeitung**: `Schaf` oder `sheep`
2. **Normalisierung**: Konvertierung zu englischem Standard `sheep`
3. **Entity-Verarbeitung**: Plugin arbeitet mit `EntityType.SHEEP`
4. **Output-Übersetzung**: Rück-Übersetzung zu konfigurierter Sprache

## 🎨 Nachrichten anpassen

### Eigene Übersetzungen hinzufügen
```yaml
# de-de/entities.yml
animals:
  sheep: Mein Schaf        # Angepasster Name
  cow: Meine Kuh
  custom_entity: Mein Custom-Entity
```

### Chat-Prefix anpassen
```yaml
# messages.yml (beide Sprachen)
prefix: "&8[&6MeinServer&8]&7 » "
```

### Neue Nachrichten hinzufügen
```yaml
# messages.yml
messages:
  my_custom_message: "Meine eigene Nachricht mit {placeholder}"
```

## 🌐 Neue Sprachen hinzufügen

### 1. Sprach-Ordner erstellen
```bash
mkdir plugins/EthriaPlotCount/lang/fr-fr  # Französisch
mkdir plugins/EthriaPlotCount/lang/es-es  # Spanisch
```

### 2. Dateien kopieren und übersetzen
```bash
# Deutsche Dateien als Basis verwenden
cp lang/de-de/messages.yml lang/fr-fr/messages.yml
cp lang/de-de/entities.yml lang/fr-fr/entities.yml

# Dann französisch übersetzen
```

### 3. Config anpassen
```yaml
# config.yml
language: fr-fr    # Neue Sprache aktivieren
```

### 4. Plugin neu laden
```bash
/plotcount reload
```

## 🔤 Platzhalter-System

### Verfügbare Platzhalter
| Platzhalter | Beschreibung | Beispiel |
|-------------|--------------|----------|
| `{count}` | Anzahl Entities | 20 |
| `{entityName}` | Übersetzter Entity-Name | Schafe |
| `{entityType}` | Technischer Entity-Name | sheep |
| `{plotCount}` | Anzahl Merge-Plots | 4 |
| `{limit}` | Zähl-Limit | 1000 |
| `{world}` | Welt-Name | plotworld |
| `{plotId}` | Plot-ID | 1;2 |

### Platzhalter verwenden
```yaml
# messages.yml
count_result: "&aGefunden: &e{count}x {entityName} &7(Limit: {limit})"
# Ausgabe: "Gefunden: 20x Schafe (Limit: 1000)"
```

## 🎯 Best Practices

### 1. Konsistente Übersetzungen
```yaml
# Verwende ähnliche Formulierungen
count_result: "&aErgebnis: &e{count} &a{entityName} gefunden."
count_result_merged: "&aErgebnis: &e{count} &a{entityName} gefunden."
```

### 2. Farb-Codes beibehalten
```yaml
# Farb-Schema über alle Sprachen hinweg konsistent
no_permission: "&cKeine Berechtigung!"    # Rot für Fehler
count_result: "&aErgebnis: ..."           # Grün für Erfolg
```

### 3. Platzhalter-Reihenfolge
```yaml
# Deutsche Satzstruktur
count_result: "Auf diesem Plot wurden {count} {entityName} gefunden."

# Englische Satzstruktur  
count_result: "Found {count} {entityName} on this plot."
```

## 🛠️ Sprach-Debugging

### Übersetzung testen
```bash
# 1. Sprache umstellen
/plotcount reload

# 2. Verschiedene Entity-Namen testen
/plotcount sheep      # Englisch
/plotcount Schaf      # Deutsch

# 3. Ausgabe-Sprache prüfen
```

### Debug-Modus für Übersetzungen
```yaml
# config.yml
settings:
  debug_enabled: true
```

Debug-Output:
```
[DEBUG] Input: 'Schaf' -> Konvertiert zu: 'sheep'
[DEBUG] Übersetzung gefunden: sheep -> Schaf (Kategorie: animals)
```

## 🔄 Migration zwischen Sprachen

### Sprache wechseln
```yaml
# Vorher
language: en-us

# Nachher
language: de-de
```

### Nach Sprachwechsel
```bash
# Plugin neu laden
/plotcount reload

# Tab-Completion testen
/plotcount <TAB>    # Sollte deutsche Namen zeigen

# Hilfe anzeigen
/plotcount help     # Sollte deutsche Texte zeigen
```

---

**Das Mehrsprachen-System ist vollständig konfiguriert!** Für neue Entity-Namen siehe [[Entity-Categories]].
