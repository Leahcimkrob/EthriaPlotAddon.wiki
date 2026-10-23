# EthriaPlotAddon - English Documentation

A powerful Minecraft plugin for counting entities and managing plot information on PlotSquared servers.

[![Version](https://img.shields.io/badge/Version-1.6-brightgreen.svg)](https://github.com/Leahcimkrob/EthriaPlotAddon/releases)
[![Paper](https://img.shields.io/badge/Paper-26.2+-blue.svg)](https://papermc.io/)
[![PlotSquared](https://img.shields.io/badge/PlotSquared-7.6+-green.svg)](https://github.com/IntellectualSites/PlotSquared)

---

## 📋 Overview

**EthriaPlotAddon** extends PlotSquared with useful features:
- **Entity counting** on plots with granular permissions
- **Plot information** display (owner, online status)
- **Plot info records** with clickable entries, editor actions, and book details
- **SQLite and MySQL** storage for plot info records
- **Plot Check offline times** stored locally in SQLite or shared across servers with MySQL
- **Join notifications** for new or edited plot notes, grouped by world and shown once per change
- **Merged plot support** for large building projects
- **Multi-language** support (German/English)
- **Admin tools** for server management

---

## 🎮 Main Features

### Count System
```bash
/plotaddon count sheep     # Count sheep
/plotaddon count all       # All entities (Admin)
/plotcount cow             # Short alias for count
```

### Plot Check
```bash
/plotaddon check           # Plot owner info
/plotaddon check -v        # Extended information
```

### Administration
```bash
/plotaddon reload          # Reload configuration
/plotaddon help            # Dynamic help
```

---

## 🔐 Permissions

Granular control over all features:
- **Player permissions** for regular users
- **Admin permissions** for moderators
- **Group-based** for entity categories

👉 **[Full Permissions](en-PERMISSIONS)**

---

## 📖 Navigation

- **[Commands](en-Commands)** - All available commands
- **[Permissions](en-PERMISSIONS)** - Permission system
- **[Configuration](en-Configuration)** - Configuration
