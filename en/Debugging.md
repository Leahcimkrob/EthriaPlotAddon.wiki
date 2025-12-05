# Debugging

Debug system for EthriaPlotAddon with extended functionality.

---

## 🔧 Enable Debug

### In config.yml:
```yaml
settings:
  debug_enabled: true
  debug_boundaries: true  # For plot boundary details
```

### Reload:
```bash
/plotaddon reload
```

---

## 📋 Debug Information

### What gets logged:
- Permission checks
- Plot detection  
- Entity counting
- Performance data

### Log output:
```
[DEBUG] Permission check for player 'TestUser':
[DEBUG] - ethriaplotaddon.use: true ✅
[DEBUG] - Plot found: plot_1_2
[DEBUG] - Entities found: 15 sheep
```

---

## ⚠️ Common Problems

**Plugin doesn't start:**
- Java 21+ installed?
- PlotSquared available?

**No permission:**
- `ethriaplotaddon.use` granted?
- Entity-specific permission?

**No entities found:**
- On a plot?
- Plot boundaries correct?
