# Multilanguage

Multi-language support in EthriaPlotAddon.

---

## 🌍 Supported Languages

- **German** (`de-de`)
- **English** (`en-us`)

---

## ⚙️ Language Settings

### In config.yml:
```yaml
language: "en-us"  # or "de-de"
```

### Reload:
```bash
/plotaddon reload
```

### Live Reload 🆕
With new v1.2, language can be changed without server restart!

---

## 📁 Language Files

```
lang/
├── de-de/
│   ├── messages.yml     # Messages
│   └── entities.yml     # Entity names
└── en-us/
    ├── messages.yml     
    └── entities.yml     
```

### Custom Translations
1. Create new folder (e.g. `fr-fr/`)
2. Copy files from `en-us/`
3. Translate texts
4. Adjust `config.yml`
