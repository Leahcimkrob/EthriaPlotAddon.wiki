# Entity Categories

Vollständige Übersicht aller unterstützten Entity-Typen und Kategorien in EthriaPlotCount.

## 📊 Kategorie-Übersicht

EthriaPlotCount organisiert alle Minecraft-Entities in 6 logische Hauptkategorien:

| Kategorie | Permission | Anzahl Entities | Beschreibung |
|-----------|------------|-----------------|--------------|
| **Animals** | `ethriaplotcount.group.animals` | ~25 | Passive Tiere und NPCs |
| **Mobs** | `ethriaplotcount.group.mobs` | ~35 | Feindliche und neutrale Monster |
| **Objects** | `ethriaplotcount.group.entities` | ~8 | Dekorative Objekte |
| **Vehicles** | `ethriaplotcount.group.vehicles` | ~10 | Fahrzeuge und Transport |
| **Items** | `ethriaplotcount.group.items` | ~3 | Items und Drops |
| **Projectiles** | `ethriaplotcount.group.projectiles` | ~15 | Projektile und Wurfgeschosse |

## 🐾 Animals (Tiere)

### Übersicht
Friedliche Tiere, Nutztiere und passive NPCs.

### Entities
| Englisch | Deutsch | Beschreibung |
|----------|---------|--------------|
| `sheep` | Schaf | Wollproduzierende Tiere |
| `cow` | Kuh | Milch- und Lederlieferanten |
| `pig` | Schwein | Fleischlieferanten |
| `chicken` | Huhn | Eier- und Federlieferanten |
| `horse` | Pferd | Reitbare Tiere |
| `donkey` | Esel | Transport-Tiere |
| `mule` | Maultier | Hybrid-Transport |
| `llama` | Lama | Wüsten-Transport |
| `cat` | Katze | Haustiere |
| `wolf` | Wolf/Hund | Zahme Wölfe |
| `parrot` | Papagei | Fliegende Haustiere |
| `rabbit` | Hase | Kleine Tiere |
| `fox` | Fuchs | Waldtiere |
| `bee` | Biene | Bestäubende Insekten |
| `turtle` | Schildkröte | Wassertiere |
| `panda` | Panda | Bambus-Tiere |
| `polar_bear` | Eisbär | Arktische Tiere |
| `villager` | Dorfbewohner | Handels-NPCs |
| `iron_golem` | Eisengolem | Dorf-Beschützer |
| `snow_golem` | Schneegolem | Gebaute Kreaturen |
| `axolotl` | Axolotl | Wasser-Haustiere |
| `goat` | Ziege | Bergbewohner |
| `frog` | Frosch | Sumpfbewohner |
| `allay` | Allay | Hilfs-Geister |

### Verwendung
```bash
/plotcount animals      # Alle Tiere zählen (falls implementiert)
/plotcount sheep        # Nur Schafe
/plotcount Kuh          # Deutsche Namen funktionieren
/pc horse               # Mit Alias
```

### Berechtigungen
```yaml
# Alle Tiere erlauben
ethriaplotcount.group.animals: true

# Spezifische Tiere
ethriaplotcount.entity.sheep: true
ethriaplotcount.entity.cow: true
```

## 👹 Mobs (Monster)

### Übersicht
Feindliche, neutrale und aggressive Kreaturen.

### Hostile Mobs
| Englisch | Deutsch | Spawn-Bedingung |
|----------|---------|-----------------|
| `zombie` | Zombie | Dunkelheit |
| `skeleton` | Skelett | Dunkelheit |
| `creeper` | Creeper | Dunkelheit |
| `spider` | Spinne | Dunkelheit |
| `enderman` | Enderman | Dunkelheit/End |
| `witch` | Hexe | Dunkelheit/Sumpf |
| `phantom` | Phantom | Schlafmangel |
| `drowned` | Ertrunkener | Wasser |
| `husk` | Wüstenzombie | Wüste |
| `stray` | Eiswanderer | Schnee |
| `wither_skeleton` | Witherskelett | Nether |
| `blaze` | Lohe | Nether |
| `ghast` | Ghast | Nether |
| `magma_cube` | Magmakubus | Nether |
| `shulker` | Shulker | End |

### Neutral Mobs
| Englisch | Deutsch | Verhalten |
|----------|---------|-----------|
| `zombified_piglin` | Zombie-Piglin | Neutral bis provoziert |
| `piglin` | Piglin | Handelt mit Gold |
| `hoglin` | Hoglin | Aggressiv in Overworld |
| `zoglin` | Zoglin | Immer aggressiv |
| `endermite` | Endermite | Spawnt von Enderperlen |
| `silverfish` | Silberfischchen | Versteckt in Steinen |

### Boss Mobs
| Englisch | Deutsch | Schwierigkeit |
|----------|---------|---------------|
| `wither` | Wither | Boss |
| `ender_dragon` | Enderdragon | Endboss |
| `elder_guardian` | Großer Wächter | Mini-Boss |
| `warden` | Warden | Stärkster Mob |

### Berechtigungen
```yaml
# Alle Monster
ethriaplotcount.group.mobs: true

# Nur bestimmte Monster
ethriaplotcount.entity.zombie: true
ethriaplotcount.entity.skeleton: true
```

## 🏗️ Objects (Objekte)

### Übersicht
Dekorative und funktionale Objekte, die von Spielern platziert werden.

### Entities
| Englisch | Deutsch | Funktion |
|----------|---------|----------|
| `armor_stand` | Rüstungsständer | Rüstungs-Display |
| `item_frame` | Rahmen | Item-Display |
| `glow_item_frame` | Leuchtender Rahmen | Leucht-Display |
| `painting` | Gemälde | Dekoration |
| `hanging_sign` | Hängendes Schild | Text-Display |
| `sign` | Schild | Text-Display (falls als Entity) |

### Besondere Properties
- **Invisible**: Können unsichtbar sein
- **Fixed**: Können fixiert sein (nicht entfernbar)
- **Rotatable**: Können gedreht werden

### Zähl-Optionen
```yaml
# config.yml
settings:
  count_invisible: true    # Unsichtbare Rüstungsständer mitzählen
  count_fixed: true       # Fixierte Objekte mitzählen
```

### Berechtigungen
```yaml
ethriaplotcount.group.entities: true
ethriaplotcount.entity.armor_stand: true
```

## 🚗 Vehicles (Fahrzeuge)

### Übersicht
Alle transportablen Fahrzeuge und Loren-Typen.

### Boot-Familie
| Englisch | Deutsch | Material |
|----------|---------|----------|
| `boat` | Boot | Holz-Varianten |
| `chest_boat` | Truhenboot | Mit Lagerung |

### Loren-Familie
| Englisch | Deutsch | Funktion |
|----------|---------|----------|
| `minecart` | Lore | Basis-Transport |
| `chest_minecart` | Güterlore | Mit Truhe |
| `furnace_minecart` | Antriebslore | Mit Ofen |
| `hopper_minecart` | Trichterlore | Automatisierung |
| `tnt_minecart` | TNT-Lore | Explosiv |
| `spawner_minecart` | Spawner-Lore | Monster-Spawn |
| `command_block_minecart` | Befehlsblock-Lore | Befehls-Ausführung |

### Verwendung
```bash
/plotcount vehicles     # Alle Fahrzeuge (falls implementiert)
/plotcount boat         # Nur Boote
/plotcount minecart     # Nur Loren
```

## 📦 Items (Gegenstände)

### Übersicht
Gegenstände auf dem Boden und Erfahrung.

### Entities
| Englisch | Deutsch | Beschreibung |
|----------|---------|--------------|
| `item` | Gegenstand | Dropped Items |
| `experience_orb` | Erfahrungskugel | XP-Drops |
| `area_effect_cloud` | Effektwolke | Trank-Effekte |

### Konfiguration
```yaml
# Normalerweise deaktiviert (Performance)
settings:
  count_dropped_items: false   # Standard
  count_dropped_items: true    # Für spezielle Anwendungen
```

### Berechtigungen
```yaml
ethriaplotcount.group.items: true
```

## 🏹 Projectiles (Projektile)

### Übersicht
Alle geworfenen, geschossenen oder fliegenden Objekte.

### Pfeil-Familie
| Englisch | Deutsch | Besonderheit |
|----------|---------|---------------|
| `arrow` | Pfeil | Standard-Projektil |
| `spectral_arrow` | Spektralpfeil | Leuchtender Pfeil |
| `tipped_arrow` | Trank-Pfeil | Mit Effekten |

### Wurf-Projektile
| Englisch | Deutsch | Werfer |
|----------|---------|--------|
| `snowball` | Schneeball | Spieler/Schneemann |
| `egg` | Ei | Spieler/Hühner |
| `ender_pearl` | Enderperle | Spieler |
| `potion` | Trank | Spieler/Hexen |
| `experience_bottle` | Erfahrungsflasche | Spieler |

### Feuer-Projektile
| Englisch | Deutsch | Quelle |
|----------|---------|--------|
| `fireball` | Feuerball | Ghasts |
| `small_fireball` | Kleiner Feuerball | Lohen |
| `dragon_fireball` | Drachen-Feuerball | Enderdrache |
| `wither_skull` | Witherschädel | Wither |

### Spezial-Projektile
| Englisch | Deutsch | Funktion |
|----------|---------|----------|
| `trident` | Dreizack | Wasser-Waffe |
| `shulker_bullet` | Shulker-Geschoss | Teleport-Projektil |
| `llama_spit` | Lama-Spucke | Lama-Angriff |

### Berechtigungen
```yaml
ethriaplotcount.group.projectiles: true
```

## 🔍 Entity-Suche und Debugging

### Unbekannte Entities finden
```bash
/plotcount all    # Zeigt alle gefundenen Entity-Typen
```

### Debug für spezifische Entities
```yaml
# config.yml
settings:
  debug_enabled: true
  debug_boundaries: true
```

### Custom Entity-Namen hinzufügen
```yaml
# entities.yml
animals:
  my_custom_mob: Mein Custom-Mob
```

## ⚡ Performance-Hinweise

### Große Entity-Zählungen
- `max_count_limit` in config.yml anpassen
- Spezifische Entities statt große Gruppen zählen
- Debug-Modus nur bei Bedarf aktivieren

### Memory-optimierte Entities
Items und Projektile können memory-intensiv sein:
```yaml
settings:
  count_dropped_items: false    # Empfohlung für große Server
```

---

**Alle 90+ Entity-Typen sind verfügbar!** Für Berechtigungen siehe [[Permissions]].
