# Configuration

Configuration of EthriaPlotAddon.

---

## 📁 Files

```
plugins/EthriaPlotAddon/
├── config.yml              # Main configuration
└── lang/
    ├── de-de/
    │   ├── messages.yml     # German messages
    │   └── entities.yml     # German entity names
    └── en-us/
        ├── messages.yml     # English messages
        └── entities.yml     # English entity names
```

---

## ⚙️ config.yml

### Example Configuration
```yaml
# Language (de-de, en-us)
language: "en-us"

# Debug mode
debug_enabled: false

# Performance settings
performance:
  async_counting: true
  cache_enabled: true
  
# Message format
message_format:
  prefix: "[EthriaCount]"
  colors: true
```

### Important Settings

| Option | Description | Default |
|--------|-------------|---------|
| `language` | Language for messages | `"de-de"` |
| `debug_enabled` | Enable debug mode | `false` |
| `async_counting` | Asynchronous counting | `true` |
| `cache_enabled` | Enable plot cache | `true` |

---

## 🔄 Reload Configuration

```bash
/plotcount reload
```

Reloads all configuration files without server restart.
