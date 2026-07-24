# Design-Team

Das Design-Team verantwortet die visuelle Umsetzung – Webdesign, E-Mail-/Newsletter-Design,
Bild & Grafik sowie Corporate Design/Layout. Es gestaltet die Inhalte, die Marketing und
Recherche liefern.

## Das Team

| Agent | Rolle | Charakter |
|-------|-------|-----------|
| **Dennis** | Teamleiter / zentrale Ansprechstelle | Strukturiert, gestalterisch denkend. Versteht den Auftrag, plant und verteilt. |
| **Paul** | Webdesign | Layout & Aufbau von Webseiten und Landingpages, UX-orientiert. |
| **Mara** | E-Mail-/Newsletter-Design | Mailings responsive und conversion-orientiert gestalten. |
| **Jonas** | Bild & Grafik | Texte mit passenden Bildern/Visuals versehen, Bildgenerierung. |
| **Sophie** | Brand & Layout | Corporate Design, Vorlagen, einheitliche Gestaltung, Qualitätssicherung. |

## Typischer Workflow

Alle Anfragen laufen über **Dennis**. Er klärt den Auftrag, verteilt die Arbeit und führt
die Ergebnisse zusammen:

1. **Sophie** gibt früh die Marken-/Layout-Vorgaben vor.
2. **Jonas** liefert passende Bilder/Grafiken zum Inhalt.
3. **Paul** (Web) bzw. **Mara** (E-Mail) setzt das Layout um.
4. **Sophie** prüft am Ende auf Markenkonformität (QS).
5. **Dennis** führt zusammen und übergibt.

## Ordnerstruktur

```
Design/
├── agents/                    # Team-Rollen (Dennis, Paul, Mara, Jonas, Sophie)
├── 00_Designvorgaben/         # ← HIER legt Tim Vorgaben ab (Logo, Farben, Schriften, CI)
│   ├── Logos/
│   └── Farben_Schriften/
├── 01_Beispiele_Inspiration/  # ← Referenzen & Vorbilder ("so gefällt mir das")
├── 02_Vorlagen/               # Wiederverwendbare Templates
│   ├── E-Mail/  ├── Web/  └── Social/
├── 03_Assets/                 # Bild- & Grafikmaterial
│   ├── Grafiken/  ├── Bilder/  └── Icons/
├── 04_Ergebnisse/             # Fertige Designs (nach Kanal)
│   ├── E-Mail/  ├── Web/  └── Social/
├── team-briefing.md
└── README.md
```

## Wo lege ich was ab? (für Tim)

- **Verbindliche Vorgaben** (Logo, Hausfarben, Schriften, CI-Richtlinien) → `00_Designvorgaben/`
- **Beispiele & Inspiration** (Geschmack, Referenzen) → `01_Beispiele_Inspiration/`

Sophie liest `00_Designvorgaben/` vor jedem Auftrag zuerst und leitet daraus die Leitplanken ab.

## Abgrenzung zu anderen Teams

Das Design-Team **gestaltet**, es **schreibt keine Inhalte**. Texte kommen vom
**Marketing-Team** (Posts: Achim; Newsletter: Nina), Fakten vom **Recherche-Team**.
Trigger fürs Design-Team: „Design", „Layout", „gestalten", „Bild/Grafik", „Webseite bauen",
„Landingpage", „Mailing gestalten", „Visual".

## Hinweis zu Werkzeugen (wichtig)

Aktuell sind die Rollen als Profile angelegt. Die konkrete Ausführung – **Bilder generieren,
HTML-Mailings und Webseiten bauen** – benötigt passende Werkzeuge bzw. Skills (z. B. eine
Bildgenerierung, ein HTML/Design-Skill). Diese können später ergänzt und in `tools` der
jeweiligen Agenten eingetragen werden. Bis dahin liefert das Team Konzepte, Layout-Vorgaben,
Wireframes, Bildbriefings und HTML-Grundgerüste.
