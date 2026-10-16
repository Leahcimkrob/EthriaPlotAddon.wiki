# 🏠 EthriaPlotAddon Wiki

[![Download](https://img.shields.io/badge/Version-1.5-brightgreen.svg)](https://github.com/Leahcimkrob/EthriaPlotAddon/releases)
[![Paper](https://img.shields.io/badge/Paper-26.2+-blue.svg)](https://papermc.io/)
[![PlotSquared](https://img.shields.io/badge/PlotSquared-7.6+-green.svg)](https://github.com/IntellectualSites/PlotSquared)

Willkommen zur Dokumentation von **EthriaPlotAddon** - dem modularen Minecraft-Plugin für PlotSquared-Server.

*Welcome to the documentation for **EthriaPlotAddon** - the modular Minecraft plugin for PlotSquared servers.*

---

## 🌍 Choose Language / Sprache wählen

<table style="width: 100%; border-spacing: 20px; margin: 20px 0;">
<tr>
<td style="width: 50%; padding: 20px; vertical-align: top; background-color: #f6f8fa; border-radius: 8px; border: none;">

### 🇩🇪 Deutsche Dokumentation
- **[🏠 Startseite](de-Home)** - Deutsche Dokumentation
- **[📋 Befehle](de-Commands)** - Alle verfügbaren Befehle
- **[🔐 Berechtigungen](de-PERMISSIONS)** - Berechtigungssystem
- **[⚙️ Konfiguration](de-Configuration)** - Setup & Einstellungen
- **[⚡ Installation](de-Installation)** - Schritt-für-Schritt Anleitung

</td>
<td style="width: 50%; padding: 20px; vertical-align: top; background-color: #f6f8fa; border-radius: 8px; border: none;">

### 🇬🇧 English Documentation  
- **[🏠 Home](en-Home)** - English Documentation
- **[📋 Commands](en-Commands)** - All available commands  
- **[🔐 Permissions](en-PERMISSIONS)** - Permission system
- **[⚙️ Configuration](en-Configuration)** - Setup & Settings
- **[⚡ Installation](en-Installation)** - Step-by-step guide

</td>
</tr>
</table>

---

## 🚀 Quick Start

### Installation (3 Schritte)
1. **Download** → [Latest Release](https://github.com/Leahcimkrob/EthriaPlotAddon/releases)
2. **Install** → JAR in `plugins/` folder, restart server
3. **Configure** → Set permissions, use `/plotaddon help`

### First Commands
```bash
/plotaddon help                 # Show available commands
/plotaddon count sheep          # Count entities  
/plotaddon check                # Plot information
/plotaddon check on             # Live ActionBar updates (NEW!)
```

---

## ✨ Features v1.5

| Feature | Command | Description |
|---------|---------|-------------|
| **Entity Counting** | `/plotaddon count <entity>` | Count entities with permissions |
| **Plot Check** | `/plotaddon check [-v]` | Show plot owner & online status |
| **Live ActionBar** 🆕 | `/plotaddon check on/off` | Real-time plot info in ActionBar |
| **Auto-Config Update** 🆕 | *Automatic* | Adds missing config values automatically |
| **Plot Info** 🆕 | `/plotinfo` | View and manage plot notes, with clickable entries and book details |
| **SQLite / MySQL** 🆕 | `config.yml` | Store plot info records in SQLite or MySQL |
| **Plot Info Change Notifications** 🆕 | On player join | Owners see new or edited plot notes, grouped by world; each change is notified once |
| **Live Reload** | `/plotaddon reload` | Reload config without restart |
| **Smart Help** | `/plotaddon help` | Dynamic help based on permissions |
| **Multi-Language** | `config.yml` | German & English support |

---

## 🔗 Zusätzliche Ressourcen / Additional Resources

- **[🐛 FAQ & Troubleshooting](de-FAQ)** / **[🐛 FAQ & Troubleshooting](en-FAQ)**
- **[🏘️ Merged Plots Guide](de-Merged-Plots)**  
- **[🌍 Multi-Language Setup](de-Multilanguage)**
- **[📦 Entity Categories](de-Entity-Categories)**
