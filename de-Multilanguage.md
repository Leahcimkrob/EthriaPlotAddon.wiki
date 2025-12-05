# Multilanguage

Mehrsprachen-Support in EthriaPlotAddon.

---

## 🌍 Unterstützte Sprachen

- **Deutsch** (`de-de`)
- **Englisch** (`en-us`)

---

## ⚙️ Spracheinstellung

### In config.yml:
```yaml
language: "de-de"  # oder "en-us"
```

### Reload:
```bash
/plotaddon reload
```

### Live-Reload 🆕
Mit der neuen v1.2 kann die Sprache ohne Server-Neustart geändert werden!

---

## 📁 Sprachdateien

```
lang/
├── de-de/
│   ├── messages.yml     # Nachrichten
│   └── entities.yml     # Entity-Namen
└── en-us/
    ├── messages.yml     
    └── entities.yml     
```

### Eigene Übersetzungen
1. Neuen Ordner erstellen (z.B. `fr-fr/`)
2. Dateien von `en-us/` kopieren
3. Texte übersetzen
4. `config.yml` anpassen
