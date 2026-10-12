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

# Database for plot records
# Connection setting changes require a server restart.
# SQLite uses the JDBC driver provided by Paper.
database:
  server_id: auto # auto uses the server name; alternatively, enter a fixed ID
  type: sqlite # sqlite or mysql
  sqlite:
    file: plot-data.db
  mysql:
    host: localhost
    port: 3306
    database: ethriaplotaddon
    username: ethriaplotaddon
    password: ""
    useSSL: false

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

## 🆕 New Feature: Plot Info

With `/plotinfo`, players can view the records for the plot they are standing on. Editors can also manage records and use `/plotinfo list` to list saved notes. Messages, permissions, and book pages are configured in the language-specific files under `lang/<language>/`.

---

## 🗺️ Plot Info Messages

Plot info text and row formats are configured in **lang/<language>/messages.yml**. The plugin loads **de-de/messages.yml** or **en-us/messages.yml** according to the language in config.yml. Plot info has its own prefix:

    messages:
      prefix_plotinfo: "<dark_gray>[<gold>PlotInfo</gold>]<gray> » "
      plotinfo_plot_count_command: "<green>You have <red><plotcount></red> of <gray><allowedcount></gray> plots"

Plot info messages use MiniMessage and command-provided placeholders. These include plotinfo_header (<plotid>, <plotcount>), plotinfo_plot_count_command (<plotcount>, <allowedcount>), the admin count line (<spieler>, <plotcount>, <allowedcount>), the offline admin line (<spieler>, <plotcount>), and the list (<spieler>, <world>, <count>, <plotid>, <number>, <location>, <note>, <date>). Click actions also use {x}, {y}, {z}, and {entryId}.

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
