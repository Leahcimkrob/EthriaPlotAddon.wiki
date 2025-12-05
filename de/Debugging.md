# Debugging

Debug-System für EthriaPlotAddon.

---

## 🔧 Debug aktivieren

### In config.yml:
```yaml
debug_enabled: true
```

### Reload:
```bash
/plotcount reload
```

---

## 📋 Debug-Informationen

### Was wird geloggt:
- Permission-Checks
- Plot-Erkennungen  
- Entity-Zählungen
- Performance-Daten

### Log-Ausgabe:
```
[DEBUG] Permission-Check für Spieler 'TestUser':
[DEBUG] - ethriaplotaddon.use: true ✅
[DEBUG] - Plot gefunden: plot_1_2
[DEBUG] - Entities gefunden: 15 sheep
```

---

## ⚠️ Häufige Probleme

**Plugin startet nicht:**
- Java 21+ installiert?
- PlotSquared verfügbar?

**Keine Berechtigung:**
- `ethriaplotaddon.count.use` vergeben?
- Entity-spezifische Berechtigung?

**Keine Entities gefunden:**
- Auf einem Plot?
- Plot-Grenzen korrekt?
