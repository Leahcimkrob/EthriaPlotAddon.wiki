# EthriaPlotCount — Performance

## Deutsch

Ziel
Zähle Entities zuverlässig, ohne den Server unnötig zu belasten. Hier sind Einstellungsoptionen, Strategien und Best Practices.

Konfigurationsempfehlungen
- count-mode: setze auf "async" wenn möglich.
- check-interval-ticks: Erhöhe z. B. auf 2400 (2 Minuten) für große Server.
- save-interval-seconds: Nicht zu klein setzen (z. B. 300 — 600).

Techniken
- Async Counting
  - Entlastet Main Thread. Bitte sicherstellen, dass Drittplugins keine synchrone API benötigen.
- Batching
  - Zähle Entities in Batches, besonders bei großen Welten.
- Caching
  - Kurzzeit‑Cache der letzten Zählergebnisse für häufige Abfragen (z. B. 30s TTL).
- Event‑basierte Updates
  - Statt vollständiger Scans kann das Plugin Events (EntitySpawn/EntityDeath) abonnieren und Zähler inkrementell aktualisieren. Diese Methode ist realtime‑freundlich, aber event‑sensitive und muss sorgfältig gefiltert werden (z. B. exclude-worlds).

Serverseitige Empfehlungen
- Verwende Paper statt Vanilla Spigot für bessere Performance und Entity‑API.
- Reduziere View‑Distance falls viele Entities geladen werden.
- Setze Entity‑activation range (Paper) für deaktivierte entities in fernen Chunks.

Limits/Schutz
- max-entities-per-plot: Schutz gegen Überläufe; konfiguriere vernünftig.
- exclude-worlds: Deaktiviere Counts in nicht relevanten Welten (z. B. Minigames, Lobby).
- throttle expensive commands: Beschränke /epc count all auf Admins oder hinterlege eine Rate Limit‑Logik.

Monitoring
- Aktiviere Metrics/Prometheus Exporter (falls implementiert) oder logs zum periodischen Monitoring.
- Sammle Timingdaten (z. B. avg-ms/counting-task) in Logs.

Beispiele für unterschiedliche Servergrößen
- Kleiner Server (bis 50 Spieler): check-interval 1200, async:true, cache TTL 30s.
- Mittel (50–200 Spieler): check-interval 2400, erhöhe batch size und max-suggestions niedriger.
- Groß (>200 Spieler): dedizierte Worker Threads, aggressive Caching, möglichst event‑basierte Aktualisierung.

## English

Goal
Count entities accurately with minimal server impact. Here are settings, techniques and best practices.

Recommendations
- Use async count-mode where possible.
- Increase check-interval-ticks for large servers (e.g. 2400).
- Use moderate save intervals (300–600 seconds).

Techniques
- Async counting to keep main thread free.
- Batch processing for very large areas.
- Caching recent counts (e.g. 30s TTL).
- Event‑driven updates using EntitySpawn/EntityDeath — lower overhead but requires careful filtering.

Server suggestions
- Use Paper for better entity handling.
- Adjust view-distance and entity activation ranges.

Protections
- Configure max-entities-per-plot.
- Exclude irrelevant worlds.
- Restrict expensive commands to admins.

Monitoring
- Export metrics or log timing data for counting tasks.

Server size examples
- Small (<=50 players): interval 1200, async true.
- Medium (50–200): interval 2400, bigger batches.
- Large (>200): worker threads, heavy caching, event approach.