# EthriaPlotCount — Configuration

## Deutsch

Einführung
Dieses Dokument beschreibt alle Konfigurationsoptionen (config.yml / config.json), Standardwerte und Beispiele. Alle Optionen sind selbsterklärend benannt; hier findest du detaillierte Beschreibungen und empfohlene Werte.

Beispiel (YAML)
```yaml
# EthriaPlotCount configuration
language: "de"                       # default language: "de" oder "en"
debug: false                         # aktiviert ausführliche Logs
check-interval-ticks: 1200          # wie oft automatische Count‑Durchläufe stattfinden (in Ticks) 20 ticks = 1s
save-interval-seconds: 300          # wie oft Zähler persistent gespeichert werden
count-mode: "async"                 # "async" | "sync" — async wird empfohlen
track-entities:
  enabled: true
  categories:
    passive: ["COW", "SHEEP", "PIG"]
    hostile: ["ZOMBIE", "SKELETON"]
    neutral: ["VILLAGER", "WOLF"]
    utility: ["MINECART", "BOAT"]
  exclude: []
exclude-worlds: ["lobby", "minigames"]
max-entities-per-plot:
  default: 100
  overrides:
    world_nether: 200
merged-plots:
  enabled: true
  merge-distance: 0         # PlotSquared merged plots werden automatisch erkannt; alternativ distance für eigene Regeln
  treat-as-single: true
permissions:
  admin: "ethriaplotcount.admin"
  commands:
    help: "ethriaplotcount.command.help"
    count: "ethriaplotcount.command.count"
    count-other: "ethriaplotcount.command.count.other"
    reload: "ethriaplotcount.command.reload"
tab-completion:
  enabled: true
  max-suggestions: 80
```

Wichtige Optionen erklärt
- language: Standardausgabe der Messages.
- check-interval-ticks: Bestimmt, wie häufig automatische Zählungen durchgeführt werden. Größere Intervalle sparen Performance.
- count-mode: "async" nutzt Scheduler/Threads um Hauptthread‑Lag zu vermeiden. Nur "sync" verwenden, wenn Drittplugins inkompatibel sind.
- exclude-worlds: Liste von Welten, in denen keine Entity‑Zählungen stattfinden sollen.
- max-entities-per-plot: Protektion gegen sehr hohe Zähler in großen Farmen.
- merged-plots: Verhalten wenn PlotSquared Plots zusammenführt (siehe Merged-Plots.md).
- permissions: Definiere Berechtigungsknoten, falls du eigene Namenskonventionen brauchst.

Konfigurationsänderungen anwenden
- Nach manueller Änderung: /epc reload oder Server‑Restart.
- Backup vor großen Änderungen empfohlen.

## English

Introduction
This file documents all configuration options (config.yml / config.json), defaults and examples.

Example (YAML)
```yaml
language: "en"
debug: false
check-interval-ticks: 1200
save-interval-seconds: 300
count-mode: "async" # "async" recommended
track-entities:
  enabled: true
  categories:
    passive: ["COW", "SHEEP", "PIG"]
    hostile: ["ZOMBIE", "SKELETON"]
exclude-worlds: ["lobby", "minigames"]
max-entities-per-plot:
  default: 100
merged-plots:
  enabled: true
  merge-distance: 0
permissions:
  admin: "ethriaplotcount.admin"
tab-completion:
  enabled: true
  max-suggestions: 80
```

Important options
- language: Default message language.
- check-interval-ticks: Frequency of automated counts (in server ticks).
- count-mode: Use "async" to avoid main‑thread lag when possible.
- exclude-worlds: Worlds that should be ignored.
- merged-plots: How the plugin treats plot merges (see Merged-Plots.md).
- permissions: Customize permission node names.

Reloading
- Use /epc reload or restart the server after changes.