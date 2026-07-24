# 7m.concepts – Claude Agenten-Teams

Gemeinsamer Arbeitsbereich für die Claude-Agenten-Teams von 7m.concepts. Dieser Ordner ist als **Marketplace** aufgebaut: Er bündelt mehrere Teams (Plugins), die sich organisationsweit installieren und aktualisieren lassen.

## Ordnerstruktur

```
Claude_Spielwiese/
├── .claude-plugin/
│   └── marketplace.json     # Katalog "7m-teams" – listet alle Teams
├── Teams/
│   └── Marketing/           # Team 1: Marketing (Plugin "marketing-team")
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── agents/          # Jürgen, Rene, Achim, Rainer, Benjamin
│       ├── team-briefing.md # Wissensbasis (Firmen-/Produktwissen)
│       ├── 01_BackgroundInfos/
│       ├── 02_LinkedIn_Posts/
│       └── README.md
├── ROLLOUT_ANLEITUNG.md     # So wird der Marketplace geteilt & installiert
└── README.md                # diese Datei
```

## Vorhandene Teams

| Team | Plugin | Zweck |
|------|--------|-------|
| **Marketing** | `marketing-team` | Recherche, LinkedIn-Redaktion und Korrektur rund um die 7m-Produkte. Einstieg über Teamleiter **Jürgen**. |

## Neues Team hinzufügen

1. Neuen Ordner unter `Teams/` anlegen, z. B. `Teams/Vertrieb/`.
2. Darin die Plugin-Struktur erstellen: `.claude-plugin/plugin.json` und `agents/` (plus optional Briefing/Unterordner).
3. In `.claude-plugin/marketplace.json` einen neuen Eintrag unter `plugins` ergänzen (`name`, `source: "./Teams/<Ordner>"`, `description`, `version`).
4. Änderungen committen/pushen (siehe `ROLLOUT_ANLEITUNG.md`).

So bleibt die Struktur sauber: **ein Marketplace, viele Teams**.

## Nutzung

Details zur Installation und Verteilung stehen in `ROLLOUT_ANLEITUNG.md`. Kurz:

```shell
/plugin marketplace add <euer-repo>
/plugin install marketing-team@7m-teams
```
