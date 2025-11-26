# EthriaPlotCount — Entity Categories

## Deutsch

Zweck
EthriaPlotCount gruppiert Entities in Kategorien, damit du gezielt Limits, Anzeigen und Rankings pro Kategorie verwalten kannst. Kategorien sind konfigurierbar und können beliebige Entity‑IDs (vanilla/erweiterte) enthalten.

Vordefinierte Kategorien (Empfehlung)
- passive
  - Beispiel: COW, SHEEP, PIG, CHICKEN, HORSE
  - Verwendung: Tiere, die normalerweise friedlich sind.
- neutral
  - Beispiel: VILLAGER, WOLF, ENDERMAN (partiell)
- hostile
  - Beispiel: ZOMBIE, SKELETON, CREEPER, SPIDER
- utility
  - Beispiel: MINECART, BOAT, ARMOR_STAND
- items
  - Beispiel: ITEM, XP_ORB
- projectiles
  - Beispiel: ARROW, SNOWBALL, EGG
- misc
  - Beispiel: EXPERIENCE_ORB, FISHING_HOOK

Konfiguration: Mapping
Beispiel (config.yml):
```yaml
track-entities:
  categories:
    passive: ["COW","SHEEP","PIG","CHICKEN"]
    neutral: ["VILLAGER","WOLF"]
    hostile: ["ZOMBIE","SKELETON","CREEPER","SPIDER"]
    utility: ["MINECART","BOAT","ARMOR_STAND"]
    items: ["ITEM","XP_ORB"]
```

Tipps
- Benutze Großbuchstaben und exakte Entity‑IDs wie in Minecraft/Spigot.
- Drittanbieter‑Entities (z. B. aus Mods/Plugins) kannst du ebenfalls hinzufügen. Prüfe die tatsächlichen Entity‑IDs in Logs oder mit Debugging (siehe Debugging.md).
- Wenn eine Entity mehreren Kategorien zugeordnet wird, gilt die erste gefundene Kategorie (konfigurierbar).

Beispiele für Use‑Cases
- Limits pro Kategorie setzen (z. B. max 50 passive Tiere/Plot, max 10 hostile).
- Leaderboards nach Kategorie (z. B. Top 10 hostile).
- Alerts aktivieren wenn Kategorie‑Limits überschritten werden.

## English

Purpose
EthriaPlotCount groups entities into categories to manage limits, displays and leaderboards per category. Categories are configurable and accept any entity IDs.

Recommended categories
- passive: COW, SHEEP, PIG, CHICKEN, HORSE
- neutral: VILLAGER, WOLF, ENDERMAN
- hostile: ZOMBIE, SKELETON, CREEPER, SPIDER
- utility: MINECART, BOAT, ARMOR_STAND
- items: ITEM, XP_ORB
- projectiles: ARROW, SNOWBALL, EGG
- misc: EXPERIENCE_ORB, FISHING_HOOK

Configuration example
```yaml
track-entities:
  categories:
    passive: ["COW","SHEEP","PIG","CHICKEN"]
    hostile: ["ZOMBIE","SKELETON","CREEPER"]
```

Tips
- Use uppercase vanilla entity IDs.
- Add third‑party entity IDs when needed and verify them via debug logs.
- If an entity is in multiple categories, the plugin will apply the first matching rule (configurable).

Use cases
- Set per‑category limits.
- Create leaderboards for categories.
- Trigger alerts when limits exceeded.