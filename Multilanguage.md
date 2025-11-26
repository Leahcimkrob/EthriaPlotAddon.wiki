# EthriaPlotCount — Mehrsprachigkeit / Multilanguage

## Deutsch

Übersicht
EthriaPlotCount unterstützt Deutsch (de) und Englisch (en) standardmäßig. Texte werden über Spracheinträge (locale files) geladen. Du kannst weitere Sprachen hinzufügen oder existierende Übersetzungen anpassen.

Dateistruktur
- locales/
  - messages_de.yml
  - messages_en.yml

Beispiel: messages_en.yml
```yaml
messages:
  prefix: "&7[&bEPC&7]"
  count-result: "{prefix} Plot {plot} enthält {count} Entitäten."
  error-no-permission: "{prefix} Du hast keine Berechtigung."
```

Konfiguration
- option: language — Standardausgabe (z. B. "de" oder "en").
- Spieler‑Sprache: Wenn enabled, kann die Sprache des Spielers (z. B. via Locale API) priorisiert werden. (Wenn nicht unterstützt: Fallback zur config Sprache.)

Wie füge ich eine Sprache hinzu?
1. Erstelle eine neue Datei locales/messages_xx.yml (xx = Sprachcode).
2. Kopiere das Template einer existierenden Datei (messages_en.yml).
3. Übersetze alle Schlüssel.
4. Reload: /epc reload

Platzhalter (Placeholders)
- {prefix} — Plugin Prefix
- {player} — Spielername
- {plot} — Plot ID
- {count} — Anzahl Entities
- {category} — Entity‑Kategorie

Best Practices
- Nutze vollständige Sätze und vermeide dynamisches HTML/Markdown in Messages.
- Prüfe Länge der Zeilen wegen Chat‑Layout.
- Halte Übersetzungen konsistent zwischen Sprachen.

## English

Overview
EthriaPlotCount ships with German (de) and English (en) locales. Texts are loaded from locale files. You can add new languages or edit existing ones.

Structure
- locales/
  - messages_de.yml
  - messages_en.yml

Example messages_en.yml
```yaml
messages:
  prefix: "&7[&bEPC&7]"
  count-result: "{prefix} Plot {plot} contains {count} entities."
  error-no-permission: "{prefix} You do not have permission."
```

Configuration
- language: default language (e.g. "de" or "en").
- player locale support: optionally prioritize player's client locale if available; fallback to config.

Add a language
1. Create locales/messages_xx.yml (xx = language code).
2. Copy template from messages_en.yml.
3. Translate keys.
4. Reload with /epc reload.

Placeholders
- {prefix}, {player}, {plot}, {count}, {category}

Best practices
- Keep messages concise.
- Ensure translations are consistent and test in-game.