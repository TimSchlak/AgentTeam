# Rollout: 7m-Agenten-Teams als Marketplace teilen

Diese Anleitung zeigt, wie ihr die Teams aus diesem Ordner organisationsweit verfügbar macht. Der Ordner ist bereits als **Marketplace** (`7m-teams`) aufgebaut und kann beliebig viele Teams (Plugins) bündeln.

## Struktur (bereits vorbereitet)

- `.claude-plugin/marketplace.json` – der Katalog `7m-teams`, listet alle Teams.
- `Teams/<Name>/` – je Team ein Plugin mit eigener `.claude-plugin/plugin.json` und `agents/`.
- Aktuell enthalten: **marketing-team** (`Teams/Marketing`).

## Warum ein Git-Repo und nicht nur der geteilte Ordner?

Ein geteilter Ordner (OneDrive/SharePoint) teilt nur die **Dateien**. Damit die Teams bei Kolleg:innen als aufrufbare Plugins **aktiv** werden, wird der Marketplace einmal hinzugefügt und die Teams installiert. Der saubere, wartbare Weg dafür ist ein privates Git-Repo: einmal hinzufügen, danach Updates per `git push`.

## Schritt 1 – Repo anlegen und pushen

In eurer Microsoft-/M365-Welt bietet sich **Azure DevOps** an (private Repos inklusive, Login über Microsoft); GitHub Enterprise / GitLab funktionieren genauso. Wichtig: **privates** Repo.

Im Terminal in diesem Ordner (`Claude_Spielwiese`):

```bash
git init
git add .
git commit -m "7m-teams Marketplace: Marketing-Team v1.0.0"

# Beispiel Azure DevOps:
git remote add origin https://dev.azure.com/7m-concepts/Claude/_git/7m-teams
git branch -M main
git push -u origin main

# Beispiel GitHub:
# git remote add origin git@github.com:7m-concepts/7m-teams.git
# git push -u origin main
```

## Schritt 2 – Kolleg:innen fügen den Marketplace hinzu

Einmalig pro Person:

```shell
# GitHub-Kurzform:
/plugin marketplace add 7m-concepts/7m-teams

# oder volle URL (Azure/GitLab/Bitbucket):
/plugin marketplace add https://dev.azure.com/7m-concepts/Claude/_git/7m-teams
```

Team installieren:

```shell
/plugin install marketing-team@7m-teams
```

Danach ist das Marketing-Team verfügbar – Einstieg immer über **Jürgen**.

## Schritt 3 – Updates verteilen

1. Änderungen vornehmen (Agenten, Briefing, neues Team …).
2. **Version hochzählen**: in `Teams/<Name>/.claude-plugin/plugin.json` **und** im passenden Eintrag in `.claude-plugin/marketplace.json`.
3. Pushen:

   ```bash
   git add .
   git commit -m "Update: <was> vX.Y.Z"
   git push
   ```

4. Kolleg:innen holen sich das Update:

   ```shell
   /plugin marketplace update
   ```

## Schritt 4 (optional) – Zentral für alle aktivieren

Für Team-/Enterprise-Organisationen lässt sich der Marketplace zentral vorkonfigurieren (Managed Settings), sodass die Teams bei allen automatisch geladen werden. Das übernimmt die Admin-/IT-Rolle.

## Neues Team ergänzen

Siehe `README.md` → „Neues Team hinzufügen". Kurz: Ordner unter `Teams/` anlegen, Plugin-Struktur erstellen, Eintrag in `marketplace.json` ergänzen, pushen.

## Team (Plugin) vs. Ergebnisse (Daten)

- Das **Repo** verteilt die Teams (Verhalten der Agenten).
- **Ergebnisse** (z. B. Posts in `Teams/Marketing/02_LinkedIn_Posts/`) könnt ihr entweder im Repo mitpflegen oder in einem gemeinsamen Arbeitsordner sammeln.
- Jede Person arbeitet in einer **eigenen Session** – gleiches Team, gleiches Wissen, getrennte Läufe.
