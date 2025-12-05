# Merged Plots

Unterstützung für zusammengeführte Plots in EthriaPlotAddon.

---

## 🏘️ Was sind Merge-Plots?

Merge-Plots sind mehrere PlotSquared-Plots, die zu einem größeren Plot zusammengefasst wurden.

---

## 🔍 Erkennung

EthriaPlotAddon erkennt automatisch:
- Einzelne Plots
- 2er, 3er, 4er+ Merges
- Unregelmäßige Merge-Formen

### Ausgabe-Beispiele:
```
# Einzelplot
Ergebnis: 20 Schafe auf diesem Plot gefunden.

# Merge-Plot  
Ergebnis: 45 Schafe auf diesem 4er Merge gefunden.
```

---

## ⚙️ Funktionsweise

### Zählung:
1. Aktueller Plot wird erkannt
2. Alle verbundenen Plots werden gefunden
3. Entities werden auf allen Teilen gezählt
4. Ergebnis wird zusammengefasst

### Performance:
- Optimiert für große Merges
- Cache für Plot-Grenzen
- Asynchrone Berechnung
