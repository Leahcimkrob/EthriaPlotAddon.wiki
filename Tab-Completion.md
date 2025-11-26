# EthriaPlotCount — Tab Completion

## Deutsch

Einführung
EthriaPlotCount bietet Tab‑Completion für alle relevanten Befehle (sofern der Server Tab‑Completion unterstützt und die Option in der Config aktiviert ist).

Aktivierung
In config.yml:
```yaml
tab-completion:
  enabled: true
  max-suggestions: 80
```

Verfügbare Vorschläge
- /epc -> help, count, top, reload, debug, reset, toggletracking
- /epc count -> player, plot, all
- /epc count player -> Liste der online Spieler oder getrackte Spieler
- /epc count plot -> Liste der zuletzt verwendeten Plot‑IDs
- /epc top -> categories (z. B. passive, hostile, items)

Verhalten & Limits
- max-suggestions begrenzt die Anzahl der Vorschläge vom Plugin.
- Lege tab-completion nur aktiv, wenn Performance okay ist — beim Ermitteln sehr langer Player/Plot Listen kann dies Latenz erzeugen.

Sicherheitsaspekt
- Tab Completion zeigt Namen und Plot‑IDs. Falls deine Serverkonfiguration sensibel ist, prüfe Berechtigungen bevor du sensible Daten via Autocomplete bereitstellst (z. B. nur Admins Vorschläge zu /epc count all).

Fehlerbehebung
- Tab Completion funktioniert nicht:
  - Prüfe, ob tab-completion in der Config aktiviert ist.
  - Stelle sicher, dass die Plugin API (Spigot/Paper) Tab‑Completion unterstützt.
  - /epc reload ausführen oder Server neu starten nach Config‑Änderung.

## English

Introduction
EthriaPlotCount provides tab completion for commands if the server supports it and it's enabled in the config.

Enable
```yaml
tab-completion:
  enabled: true
  max-suggestions: 80
```

Available completions
- /epc -> help, count, top, reload, debug, reset, toggletracking
- /epc count -> player, plot, all
- /epc count player -> online player names or tracked players
- /epc count plot -> recently used plot IDs
- /epc top -> categories (passive, hostile, items, ...)

Behavior & limits
- max-suggestions controls how many suggestions the plugin will offer.
- Autocomplete for large lists may affect performance.

Security
- Autocomplete can reveal player names and plot IDs. Restrict sensitive autocompletions to permitted users if needed.

Troubleshooting
- If tab completion does not work:
  - Check config.
  - Ensure the server supports command completion.
  - Run /epc reload or restart after changes.