# EthriaPlotAddon - Deutsche Dokumentation

Ein leistungsstarkes Minecraft-Plugin zum Zählen von Entities und Verwalten von Plot-Informationen auf PlotSquared-Servern.

---

## 📋 Überblick

**EthriaPlotAddon** erweitert PlotSquared um nützliche Funktionen:
- **Entity-Zählung** auf Plots mit granularen Berechtigungen
- **Plot-Informationen** anzeigen (Besitzer, Online-Status)
- **Merge-Plot-Unterstützung** für große Bauprojekte
- **Mehrsprachigkeit** (Deutsch/Englisch)
- **Admin-Tools** für Serververwaltung

---

## 🎮 Hauptfunktionen

### Count-System
```bash
/plotaddon count schaf     # Zähle Schafe
/plotaddon count all       # Alle Entities (Admin)
/plotcount kuh             # Kurz-Alias für count
```

### Plot-Check
```bash
/plotaddon check           # Plot-Besitzer Info
/plotaddon check -v        # Erweiterte Informationen
```

### Administration
```bash
/plotaddon reload          # Konfiguration neu laden
/plotaddon help            # Dynamische Hilfe
```

---

## 🔐 Berechtigungen

Granulare Kontrolle über alle Funktionen:
- **Player-Berechtigungen** für normale Nutzer
- **Admin-Berechtigungen** für Moderatoren
- **Gruppe-basiert** für Entity-Kategorien

👉 **[Vollständige Berechtigungen](PERMISSIONS.md)**

---

## 📖 Navigation

- **[Commands](Commands.md)** - Alle verfügbaren Befehle
- **[Permissions](PERMISSIONS.md)** - Berechtigungssystem
- **[Configuration](Configuration.md)** - Konfiguration
