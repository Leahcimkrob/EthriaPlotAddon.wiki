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
| `/plotaddon check on` / `off` | Toggle ActionBar live updates (admin) | `ethriaplotaddon.admin` | `/plotaddon check on` |
| `/plotaddon help` | Show available commands | *none* | `/plotaddon help` |
| `/plotborder border` | Select and apply a plot border | `ethriaplotaddon.command.plotborder.border.use` | `/plotborder border` |
| `/plotborder wall` | Select and apply a plot wall | `ethriaplotaddon.command.plotborder.wall.use` | `/plotborder wall` |

---

## 👑 Admin Commands

| Command | Description | Permission | Example |
|---------|-------------|------------|---------|
| `/plotaddon count all` | Count all entity types | `ethriaplotaddon.admin` | `/plotaddon count all` |
| `/plotaddon reload` | Reload configuration | `ethriaplotaddon.count.reload` | `/plotaddon reload` |
| `/plotaddon plotinfoimport <sqlite|mysql> <sqlite|mysql>` | Merge Plot Info from source into destination | `ethriaplotaddon.admin.databaseimport` | `/plotaddon plotinfoimport sqlite mysql` |
| `/plotaddon plotcheckimport <sqlite|mysql> <sqlite|mysql>` | Merge Plot Check data; newer source rows update the destination | `ethriaplotaddon.admin.databaseimport` | `/plotaddon plotcheckimport sqlite mysql` |
| `/plotaddon convert <sqlite|mysql> <sqlite|mysql>` | Transfer Plot Info data between database types | `ethriaplotaddon.admin.convert` | `/plotaddon convert sqlite mysql` |
| `/plotborder config border` | Open the plot border block configuration | `ethriaplotaddon.plotborder.config` | `/plotborder config border` |
| `/plotborder config wall` | Open the plot wall block configuration | `ethriaplotaddon.plotborder.config` | `/plotborder config wall` |
| `/plotborder config permission border` | Configure permissions for plot border blocks | `ethriaplotaddon.plotborder.config` | `/plotborder config permission border` |
| `/plotborder config permission wall` | Configure permissions for plot wall blocks | `ethriaplotaddon.plotborder.config` | `/plotborder config permission wall` |
| `/plotborder reload` | Reload PlotBorder configuration and language files | `ethriaplotaddon.plotborder.config` | `/plotborder reload` |
| `/plotborder convert <sqlite|mysql> <sqlite|mysql>` | Copy PlotBorder data between database types | `ethriaplotaddon.plotborder.admin` | `/plotborder convert sqlite mysql` |
| `/plotborder clean-used` | Delete used purchase records older than 30 days | `ethriaplotaddon.plotborder.admin` | `/plotborder clean-used` |
| `/plotborder log <name> [page]` | Show a player's purchases and usage history | `ethriaplotaddon.plotborder.log` | `/plotborder log Alex` |

---

## 🗺️ Plot info

| Command | Description | Permission | Example |
|---------|-------------|------------|---------|
| `/plotaddon plotinfo` | Shows plot info and entries for the player's own plot | `ethriaplotaddon.plotinfo.view` | `/plotaddon plotinfo` |
| `/plotaddon plotinfo <x;y>` | Opens plot info for a plot ID in the current world (editor) | `ethriaplotaddon.plotinfo.edit` | `/plotaddon plotinfo 2;3` |
| `/plotaddon plotinfo add` | Opens the note input dialog (up to 256 characters) | `ethriaplotaddon.plotinfo.edit` | `/plotaddon plotinfo add` |
| `/plotaddon plotinfo list <player>` | Lists entries with notes for a player | `ethriaplotaddon.plotinfo.list` | `/plotaddon plotinfo list Alex` |

On the player's own plot, `plotinfo` shows the header, plot count, and entries. Outside their own plot it shows only the plot count. Editors can also view entries on other plots. Entries are interactive: clicking a position teleports, clicking the note opens the book, and editors can use ✎ to edit a note or X to delete it after confirmation.

The list includes entries from the current server and world, ordered by plot ID and date. It shows the plot ID before the position and truncates notes to 15 characters. PlotSquared automatically removes associated plot info entries after a successful plot clear or deletion.
## 📝 Notes

- **German/English Names**: Both work (e.g. `sheep` or `schaf`)
- **Tab-Completion**: Use Tab key for suggestions
- **Merged Plots**: Automatically included (configurable)
- **Aliases**: Can be defined in `config.yml`
