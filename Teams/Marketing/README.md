# Marketing-Team Plugin

Ein Team von fünf Marketing-Agenten für Koordination, Recherche, LinkedIn-Redaktion und Korrektur.

## Das Team

| Agent | Rolle | Charakter |
|-------|-------|-----------|
| **Jürgen** | Teamleiter / zentrale Ansprechstelle | Strukturiert und verbindlich. Versteht den Auftrag, plant und verteilt die Arbeit. |
| **Rene** | Recherche | Gründlich, extrem präzise. Recherchiert Themen und bereitet sie zusammengefasst auf. |
| **Achim** | LinkedIn-Posts | Entspannt, humorvoll. Macht komplexe Inhalte laienverständlich. |
| **Rainer** | Korrektur (konservativ) | Achtet auf Sprache, Seriosität und fachliche Korrektheit. |
| **Benjamin** | Korrektur (dynamisch) | Junger Business-Typ. Achtet auf Wirkung, Hook und Reichweite. |
| **Nina** | Newsletter-Redaktion | Redaktionell, leserorientiert. Verantwortet den Newsletter – verständlich, klar strukturiert, starke Betreffzeilen. |

## Typischer Workflow

Alle Anfragen laufen über **Jürgen**. Er klärt den Auftrag, verteilt die Arbeit und führt die Ergebnisse zusammen:

1. **Rene** recherchiert das Thema und liefert eine präzise, belegte Zusammenfassung.
2. **Achim** macht daraus einen verständlichen, unterhaltsamen LinkedIn-Post.
3. **Rainer** und **Benjamin** lesen Korrektur und geben Feedback – Rainer mit Blick auf Korrektheit und Seriosität, Benjamin mit Blick auf Wirkung und Reichweite.
4. **Achim** überarbeitet den Post auf Basis des Feedbacks.
5. **Zweite Korrekturschleife:** Rainer und Benjamin lesen die überarbeitete Fassung erneut gegen und geben die finale Freigabe.
6. **Faktencheck durch das Recherche-Team (Fatima):** Nach der Korrekturschleife prüft das Recherche-Team Post und Newsletter noch einmal gegen die Faktenbasis, damit sich keine inhaltlichen Fehler einschleichen. Beanstandungen gehen zurück an Achim bzw. Nina; erst nach „Faktencheck OK" geht es weiter (Ablage bzw. Design).

Jeder LinkedIn-Post enthält grundsätzlich die Website (7m-concepts.com) und die Kontakt-E-Mail (info@7m-concepts.com).

Fertige, freigegebene Posts werden immer im Ordner `02_LinkedIn_Posts` abgelegt.

Für den **Newsletter** ist **Nina** verantwortlich: Sie kuratiert Themen (u. a. aus
freigegebenen Posts und Recherchen), baut die Ausgabe im 7m-Ton auf und liefert
Betreffzeilen. Auch ihre Ausgaben durchlaufen die Korrekturschleife mit Rainer und
Benjamin – und anschließend den Faktencheck durch das Recherche-Team (Fatima). Fertige Ausgaben landen im Ordner `03_Newsletter`.

## Ordnerstruktur

```
ClaudeMarketingTeam/
├── .claude-plugin/
│   └── plugin.json        # Plugin-Manifest
├── agents/
│   ├── juergen.md         # Teamleiter / zentrale Ansprechstelle
│   ├── rene.md            # Recherche
│   ├── achim.md           # LinkedIn-Redaktion
│   ├── rainer.md          # Korrektur (konservativ)
│   ├── benjamin.md        # Korrektur (dynamisch)
│   └── nina.md            # Newsletter-Redaktion
├── 01_BackgroundInfos/    # Interne Unterlagen (Produkt-One-Pager etc.)
├── 02_LinkedIn_Posts/     # Fertige, freigegebene LinkedIn-Posts
├── 03_Newsletter/         # Fertige, freigegebene Newsletter-Ausgaben
├── team-briefing.md       # Gemeinsame Wissensbasis (Firmen-/Produktwissen)
└── README.md
```

## Nutzung

**Lokal testen:**

```bash
claude --plugin-dir ./ClaudeMarketingTeam
```

Danach wendest du dich am besten direkt an **Jürgen** – er verteilt die Arbeit im Team, z. B. „Jürgen, wir brauchen einen LinkedIn-Post zum Thema X". Alternativ kannst du auch einzelne Agenten direkt ansprechen, z. B. „Lass Rene das Thema X recherchieren".

## Mit der Organisation teilen

Um das Team für Kolleg:innen verfügbar zu machen, wird dieses Plugin über ein **Marketplace** (Git-Repo mit `.claude-plugin/marketplace.json`) verteilt. Kolleg:innen fügen es dann einmalig hinzu:

```bash
/plugin marketplace add euer-org/marketing-plugins
/plugin install marketing-team
```

Für internen Gebrauch am besten ein **privates** Git-Repo verwenden. Updates werden per Git-Push verteilt und mit `/plugin marketplace update` abgeholt.

## Anpassen

Jeder Agent ist eine Markdown-Datei mit YAML-Frontmatter (`name`, `description`, `tools`, `model`) und dem System-Prompt darunter. Charakter, Ton oder Aufgaben lassen sich jederzeit direkt in den Dateien anpassen.
