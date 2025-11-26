# EthriaPlotCount — Commands

## Deutsch

Übersicht
Dieses Dokument listet alle verfügbaren Befehle des Plugins EthriaPlotCount, erklärt Parameter, Beispielverwendung und zugehörige Berechtigungen. Verwende /epc oder /ethriaplotcount als Präfix (Alias werden je nach Plugin‑Version registriert).

Befehlssyntax
- /epc help
  - Beschreibung: Zeigt die Hilfe/Übersicht an.

- /epc count [player|plot|all]
  - Beschreibung: Führt eine sofortige Zählung aus. Ohne Parameter wird die eigene Plot‑Zählung angezeigt (konfigurierbar).
  - Optionen:
    - player <Name> — Zähle Entities in allen Plots des Spielers.
    - plot <id> — Zähle Entities in einem bestimmten Plot.
    - all — Zähle für alle geladenen Plots (Admin-Operation).
  - Permission:
    - ethriaplotcount.command.count (für eigene Abfragen)
    - ethriaplotcount.command.count.other (für andere Spieler)
    - ethriaplotcount.command.count.all (für globale Abfragen)
  - Beispiele:
    - /epc count
    - /epc count player Notch
    - /epc count plot 45-12

- /epc top [category] [page]
  - Beschreibung: Zeigt ein Ranking der Plots/Spieler nach Anzahl bestimmter Entity‑Kategorie.
  - Optionen:
    - category — z. B. hostile, passive, items
    - page — Seitenzahl des Rankings
  - Permission: ethriaplotcount.command.top
  - Beispiel: /epc top hostile 2

- /epc toggletracking [on|off]
  - Beschreibung: Aktiviert/Deaktiviert die automatische Zählung für den aufrufenden Spieler (nützlich für Entwickler/Admins).
  - Permission: ethriaplotcount.command.toggletracking
  - Beispiel: /epc toggletracking off

- /epc reload
  - Beschreibung: Lädt die Konfiguration und Übersetzungen neu.
  - Permission: ethriaplotcount.command.reload
  - Beispiel: /epc reload

- /epc reset [plot|player] <id|name>
  - Beschreibung: Setzt die gespeicherten Zähler für Plot oder Spieler zurück.
  - Permission:
    - ethriaplotcount.command.reset
    - ethriaplotcount.command.reset.other
  - Beispiele:
    - /epc reset plot 12-8
    - /epc reset player Notch

- /epc debug [on|off|log]
  - Beschreibung: Schaltet Debug‑Modus ein/aus oder gibt aktuelle Debug‑Informationen aus.
  - Permission: ethriaplotcount.command.debug
  - Beispiel: /epc debug on

Hinweise
- Alle Befehle unterstützen Tab‑Completion (siehe Tab-Completion.md).
- Manche Befehle sind serverweit kostenintensiv (z. B. /epc count all). Nutze sie nur mit passenden Berechtigungen und ggf. außerhalb der Hauptspielzeiten.

## English

Overview
This page lists all EthriaPlotCount commands: syntax, parameters, examples and required permissions. Commands use the /epc or /ethriaplotcount prefix (aliases may vary by version).

Command Syntax
- /epc help
  - Description: Show help/overview.
  - Permission: ethriaplotcount.command.help

- /epc count [player|plot|all]
  - Description: Run an immediate count. Without args it shows the caller's plot counts (configurable).
  - Options:
    - player <name> — counts across a player's plots.
    - plot <id> — count a specific plot.
    - all — count all loaded plots (admin).
  - Permissions:
    - ethriaplotcount.command.count
    - ethriaplotcount.command.count.other
    - ethriaplotcount.command.count.all
  - Examples:
    - /epc count
    - /epc count player Notch
    - /epc count plot 45-12

- /epc top [category] [page]
  - Description: Show leaderboard by entity category.
  - Permission: ethriaplotcount.command.top

- /epc toggletracking [on|off]
  - Description: Toggle automatic counting for the caller.
  - Permission: ethriaplotcount.command.toggletracking

- /epc reload
  - Description: Reload config and language files.
  - Permission: ethriaplotcount.command.reload

- /epc reset [plot|player] <id|name>
  - Description: Reset saved counters.
  - Permission:
    - ethriaplotcount.command.reset

- /epc debug [on|off|log]
  - Description: Toggle debug mode or print debug info.
  - Permission: ethriaplotcount.command.debug

Notes
- Commands use tab completion if enabled.
- Expensive commands (like counting all plots) should be restricted to admins and used sparingly.