# EthriaPlotCount — Zusammengeführte Plots (Merged Plots)

## Deutsch

Problemstellung
PlotSquared unterstützt zusammengeführte Plots (Merged Plots) oder Nachbarschaftsplots, die logisch eine Einheit bilden. EthriaPlotCount kann so konfiguriert werden, ob zusammengeführte Flächen als einzelner Plot behandelt werden sollen — wichtig für korrekte Zählung, Limits und Leaderboards.

Konfigurationsoptionen
```yaml
merged-plots:
  enabled: true         # Aktiviert Logik für zusammengeführte Plots
  merge-distance: 0     # Wenn >0: zusätzliche Distanzregel für "nahe" Plots
  treat-as-single: true # true: Summiere Entities über alle zusammengeführten Plots
```

Erklärungen
- treat-as-single = true
  - Entities aller zusammengeführten Plots werden addiert und als ein Plot in Statistiken und Limits behandelt.
- treat-as-single = false
  - Jeder Plot bleibt einzeln; es kann zu Verwirrung kommen, wenn Spieler große zusammenhängende Builds haben.

PlotSquared Integration
- EthriaPlotCount versucht automatisch, PlotSquareds API zu verwenden, um Group/Combined Plots zu identifizieren.
- Wenn PlotSquared keine Merged‑Metadaten liefert, kann die plugininterne merge-distance Option verwendet werden.

Permissions
- ethriaplotcount.merged.manage — spezielle Admin‑Berechtigung für manuelles Zusammenführen/Trennen (sofern das Plugin solches UI anbietet).

Beispiele
- Farm über 3 nebeneinanderliegende Plots:
  - treat-as-single = true => Limit 500 Entities Gesamt statt 166 pro Plot.
  - Leaderboard zeigt die kombinierte Entity‑Anzahl.

Edge Cases
- Temporäre Merge‑Änderungen (z. B. wenn ein Plot freigegeben/übernommen wird) werden beim nächsten Count erkannt.
- Bei Performanceproblemen: merged plots zählen kann teurer sein — erhöhe check-interval oder nutze async Mode.

## English

Problem
PlotSquared supports merged/grouped plots which should often be treated as a single logical plot. EthriaPlotCount can be configured to treat merged plots as one unit for counting, limits and leaderboards.

Config example
```yaml
merged-plots:
  enabled: true
  merge-distance: 0
  treat-as-single: true
```

Details
- treat-as-single = true sums entities across merged plots.
- If PlotSquared API provides merged group info, EPC uses it. Otherwise merge-distance can approximate adjacency.

Permissions
- ethriaplotcount.merged.manage — manage merged plots via admin tools (if provided).

Examples
- Farm spanning 3 plots:
  - treat-as-single true -> counts combined total for limits and rankings.

Edge cases
- Merged status changes are updated at next count.
- Merged counting may be more expensive; tune scheduling accordingly.