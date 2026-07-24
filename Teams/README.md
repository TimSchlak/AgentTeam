# Teams – Übersicht & Empfang

> Diese Datei ist der „Empfang". Sie zeigt, welches Team wofür zuständig ist –
> für Kolleg:innen zum Nachschlagen und für Claude zur Einordnung.
> Wenn unklar ist, wer zuständig ist: einfach fragen „Welches Team macht X?".

## Teams auf einen Blick

| Team | Zuständig für | Ansprache im Chat (Trigger) | Lead |
|------|---------------|-----------------------------|------|
| **Marketing** | LinkedIn-Posts, Content, Kampagnen, Produkt-/Markttexte | „Post", „LinkedIn", „Marketing", „Kampagne", „Text schreiben" | Jürgen (`marketing-lead`) |
| **Recherche/Wissen** | Markt-, Wettbewerbs- & Technologierecherche, Reports, Faktenchecks | „recherchiere", „finde heraus", „Studie", „Marktüberblick", „Quellen" | Rita (`research-lead`) |
| **Design** | Webdesign, E-Mail-/Newsletter-Design, Bild & Grafik, Corporate Design | „Design", „gestalten", „Layout", „Bild/Grafik", „Webseite bauen", „Mailing gestalten", „Visual" | Dennis (`design-lead`) |

## So funktioniert das Routing

Claude wählt das Team über das `description`-Feld im YAML-Frontmatter des jeweiligen
**Lead-Agenten**. Damit aus einem normalen Chat eindeutig ist, wer übernimmt:

- Jeder Lead hat eine **breite** Beschreibung mit klaren Trigger-Stichworten
  („Nutzen bei …") und einer **Abgrenzung** („NICHT für …").
- **Fachagenten** (z. B. Rene, Achim) haben **enge** Beschreibungen, damit sie nicht
  versehentlich direkt aus dem Chat gegriffen werden – sie werden vom Lead beauftragt.
- Alle `name`-Felder sind **teamübergreifend eindeutig** (keine Doppelungen).

## Gesamtprozess (End-to-End)

Die drei Teams greifen für Content-Kampagnen so ineinander:

1. **Recherche/Wissen (Rita)** recherchiert das Thema und liefert eine belegte,
   geprüfte Faktenbasis. → Ablage: `Recherche/Recherchen/JJJJ-MM-TT_thema.md`
2. **Marketing (Jürgen)** schreibt auf dieser Basis
   - den **LinkedIn-Post** (Achim) und
   - den **Newsletter** (Nina – zeichnet in ihrem eigenen Namen),
   jeweils mit Korrekturschleife durch Rainer & Benjamin.
   → Ablage: `Marketing/02_LinkedIn_Posts/` bzw. `Marketing/03_Newsletter/`
3. **Faktencheck durch Recherche/Wissen (Fatima)**: Nach der Korrekturschleife liest das
   Recherche-Team Post und Newsletter noch einmal gegen die Faktenbasis gegen, damit sich
   keine inhaltlichen Fehler einschleichen. Beanstandungen gehen zurück an Nina/Achim zur
   Korrektur; erst nach dem „Faktencheck OK" geht es weiter ins Design.
4. **Design (Dennis)** macht es hübsch: Visuals (Jonas), E-Mail-/Web-Layout (Mara/Paul),
   Marken-QS (Sophie), auf Basis der Vorgaben in `Design/00_Designvorgaben/`.
   → **Fertige Dateien ablegen** in `Design/04_Ergebnisse/` (nach Kanal).

Kurz: **Recherche → Text (Marketing) → Faktencheck (Recherche) → Gestaltung & Ablage
(Design)**. Jede Stufe übergibt ein klar benanntes Ergebnis an die nächste.

## Neues Team anlegen

1. Ordner `_Template/` kopieren und umbenennen (`Teams/<NeuesTeam>/`).
2. In allen Agenten-Dateien `name` und `description` anpassen – Trigger klar, Abgrenzung klar.
3. `team-briefing.md` mit dem Fach-/Firmenwissen des Teams füllen.
4. Diese Übersichtstabelle oben um eine Zeile ergänzen.

## Konventionen

- Ordner pro Team: `README.md`, `team-briefing.md`, `agents/`, plus Ausgabe-Ordner nach Bedarf.
- Lead-Name nach Muster `<team>-lead` (Persona-Name im Prompt frei wählbar).
- Deutsche Ansprache, „Sie" nach außen (siehe jeweiliges team-briefing).
