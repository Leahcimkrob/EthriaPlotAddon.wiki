# Entity Categories

# Entity Categories

Übersicht der unterstützten Entity-Typen in EthriaPlotAddon.

---

## 📊 Kategorien

| Kategorie | Permission | Beschreibung |
|-----------|------------|--------------|
| **Animals** | `ethriaplotaddon.count.group.animals` | Passive Tiere (Schafe, Kühe, etc.) |
| **Mobs** | `ethriaplotaddon.count.group.mobs` | Monster (Zombies, Skelette, etc.) |
| **Objects** | `ethriaplotaddon.count.group.entities` | Objekte (Rüstungsständer, Item Frames) |
| **Vehicles** | `ethriaplotaddon.count.group.vehicles` | Fahrzeuge (Boote, Loren) |
| **Items** | `ethriaplotaddon.count.group.items` | Items auf dem Boden |
| **Projectiles** | `ethriaplotaddon.count.group.projectiles` | Projektile (Pfeile, Schneebälle) |

---

## 📚 Vollständige Liste

Alle Entity-Namen finden Sie in der [Bukkit-Dokumentation](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/package-summary.html).

Deutsche Übersetzungen sind in den Sprachdateien (`lang/de-de/entities.yml`) konfiguriert.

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


## 📦 Items (Gegenstände)

### Übersicht
Gegenstände auf dem Boden und Erfahrung.

### Entities
| Englisch | Deutsch | Beschreibung |
|----------|---------|--------------|
| `item` | Gegenstand | Dropped Items |
| `experience_orb` | Erfahrungskugel | XP-Drops |
| `area_effect_cloud` | Effektwolke | Trank-Effekte |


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


**Alle 90+ Entity-Typen sind verfügbar!** Für Berechtigungen siehe [[Permissions]].
