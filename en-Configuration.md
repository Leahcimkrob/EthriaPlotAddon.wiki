# Configuration

Configuration of EthriaPlotAddon.

---

## 📁 Files

```
plugins/EthriaPlotAddon/
├── config.yml              # Main configuration
├── database/
│   ├── plotinfo_db.yml        # Plot Info database settings
│   ├── plotcheck_db.yml       # Plot Check database settings
│   ├── plotcheck_imported.yml # Tracks Paper history imports
│   ├── plotinfo-data.db       # Default SQLite file
│   └── plotcheck-data.db      # Default SQLite file
└── lang/
    ├── de-de/
    │   ├── messages.yml     # German messages
    │   ├── book.yml         # German Plot Info book
    │   └── entities.yml     # German entity names
    └── en-us/
        ├── messages.yml     # English messages
        ├── book.yml         # English Plot Info book
        └── entities.yml     # English entity names
```

---

## ⚙️ config.yml

### Complete Example Configuration
```yaml
# EthriaPlotAddon Configuration
# Plugin for counting entities on plots

# Language for messages (de-de, en-us)
language: "en-us"


# Command aliases (alias -> subcommand)
# Format: alias: "subcommand"
command_aliases:
  plotcount: "count"
  count: "count"
  entitycount: "count"
  plotcheck: "check"
  plotinfo: "plotinfo"

# Advanced settings
settings:
  # Should invisible entities (e.g. invisible armor stands) be counted?
  count_invisible: true

  # Should fixed entities (e.g. fixed item frames) be counted?
  count_fixed: true

  # Should merged plots be included?
  include_merged_plots: true

  # Maximum entities to count at once (performance)
  max_count_limit: 1000

  # Should dropped items be counted?
  count_dropped_items: false

  # Enable debug mode (writes detailed information to debug.log)
  debug_enabled: true

  # Debug mode for detailed plot boundary information
  debug_boundaries: false

  # Action bar update interval in seconds (for live updates)
  actionbar_update_interval: 5

  # Automatically hide the action bar when a player leaves the plot
  actionbar_auto_hide: true
```

## 🗄️ Databases

Database settings are separate from `config.yml` and are stored in `plugins/EthriaPlotAddon/database/plotinfo_db.yml` and `plotcheck_db.yml`. Both files support `type: sqlite` or `type: mysql`; the database and tables are created automatically. Restart the server after changing connection settings.

Plot Info and Plot Check can be configured independently. The default SQLite files are `database/plotinfo-data.db` and `database/plotcheck-data.db`. Plot Info records are shared across servers when all servers use the same MySQL database.

Example for local Plot Check storage (`database/plotcheck_db.yml`):

```yaml
type: sqlite
server_name: auto
sqlite:
  file: database/plotcheck-data.db
```

For network-wide Plot Check, configure every Paper server to use the same MySQL database in `plotcheck_db.yml`. Set a unique network name for each server in `server_name`, such as `Citybuild` or `Event`. With `auto`, the plugin tries PlaceholderAPI's `%server_name%` placeholder and falls back to the Bukkit server name. SQLite shares status only on that server installation.

On first startup, Plot Check imports Paper's available player history from the last 365 days. `database/plotcheck_imported.yml` records which server names have already been imported.


## 🆕 New Feature: Plot Info

With `/plotinfo`, players can view the records for the plot they are standing on. Editors can also manage records and use `/plotinfo list` to list saved notes. Messages, permissions, and book pages are configured in the language-specific files under `lang/<language>/`.

---

## 🗺️ Plot Info Messages

Plot info text and row formats are configured in **lang/<language>/messages.yml**. The plugin loads **de-de/messages.yml** or **en-us/messages.yml** according to the language in config.yml. Plot info has its own prefix:

    messages:
      prefix_plotinfo: "<dark_gray>[<gold>PlotInfo</gold>]<gray> » "
      plotinfo_plot_count_command: "<green>You have <red><plotcount></red> of <gray><allowedcount></gray> plots"

Plot Check ActionBar messages are also configured here: `plotcheck_actionbar_not_on_plot`, `plotcheck_actionbar_no_owner`, `plotcheck_actionbar_online`, `plotcheck_actionbar_offline`, `plotcheck_actionbar_never`, and `plotcheck_actionbar_unknown`. Its prefix key is `prefix_plotcheck`. Plot info messages use MiniMessage and command-provided placeholders. These include plotinfo_header (<plotid>, <plotcount>), plotinfo_plot_count_command (<plotcount>, <allowedcount>), the admin count line (<spieler>, <plotcount>, <allowedcount>), the offline admin line (<spieler>, <plotcount>), and the list (<spieler>, <world>, <count>, <plotid>, <number>, <location>, <note>, <date>). Click actions also use {x}, {y}, {z}, and {entryId}.

Use plotinfo_entry and plotinfo_list_entry to format rows. plotinfo_entry_edit_controls configures the X and pencil actions shown to editors. Notes are shortened to 20 characters in the regular view and 15 in the list; the full note remains available in the book.

## 📖 Plot Info Book

Each language has its own **lang/<language>/book.yml** file. All fields support MiniMessage, with <owner>, <executor>, and <note> placeholders.

    book:
      title: "<gold>Plot info"
      author: "EthriaPlotAddon"
      details_page: |-
        <gold>Plot owner:</gold>
        <white><owner></white>
        <gold>Executor:</gold>
        <white><executor></white>
      note_page: |-
        <gold>Note:</gold>
        <black><note></black>
      note_continuation_page: "<white><note></white>"

The first book page combines details_page and note_page. Up to 160 note characters start on that first page; any remaining text continues on later pages.
## 🔄 Reload Configuration

```bash
/plotcount reload
```

Reloads all configuration files without server restart.
