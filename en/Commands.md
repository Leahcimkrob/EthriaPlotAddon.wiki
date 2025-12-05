# Commands

All available commands for EthriaPlotAddon in organized tables.

---

## 🎮 Player Commands

| Command | Description | Permission | Example |
|---------|-------------|------------|---------|
| `/plotaddon count <entity>` | Count specific entities | `ethriaplotaddon.count.*` | `/plotaddon count sheep` |
| `/plotcount <entity>` | Short alias for count | `ethriaplotaddon.count.*` | `/plotcount cow` |
| `/plotaddon check` | Plot owner information | `ethriaplotaddon.plotcheck.use` | `/plotaddon check` |
| `/plotaddon check -v` | Extended plot info | `ethriaplotaddon.plotcheck.use` | `/plotaddon check -v` |
| `/plotaddon help` | Show available commands | *none* | `/plotaddon help` |

---

## 👑 Admin Commands

| Command | Description | Permission | Example |
|---------|-------------|------------|---------|
| `/plotaddon count all` | Count all entity types | `ethriaplotaddon.admin` | `/plotaddon count all` |
| `/plotaddon reload` | Reload configuration | `ethriaplotaddon.count.reload` | `/plotaddon reload` |

---

## 📝 Notes

- **German/English Names**: Both work (e.g. `sheep` or `schaf`)
- **Tab-Completion**: Use Tab key for suggestions
- **Merged Plots**: Automatically included (configurable)
- **Aliases**: Can be defined in `config.yml`
