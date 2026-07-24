# Cybersecurity für vernetzte Gebäudetechnik – Cyber Resilience Act & NIS2

_Recherche/Wissen-Team (Rita · Rene · Fatima · Sven). Stand: 20.07.2026._
_Live-Web-Recherche über verbundenen Browser. Primärquellen: EU-Kommission (Cyber
Resilience Act) und BSI (NIS-2). Gebäudetechnischer Bezug über mehrere Fachquellen
(KNX, Siemens, Sauter, BIG-EU) gegengeprüft. Nicht web-verifizierte oder auslegungs-
bedürftige Aussagen sind als solche gekennzeichnet._

---

## 1. Worum es geht

Moderne Gebäude sind vernetzte Gebäude: Heizung, Lüftung, Klima, Beleuchtung, Zutritt,
Zähler und Sensorik hängen an IP-Netzen, Gateways und Fernwartungszugängen. Mit der
Vernetzung wächst die Angriffsfläche – und die EU hat darauf mit zwei Rechtsakten
reagiert, die 2026/2027 scharf gestellt werden:

- Der **Cyber Resilience Act (CRA)** setzt auf **Produktebene** an: Hersteller vernetzter
  Produkte („Produkte mit digitalen Elementen") müssen Cybersicherheit über den gesamten
  Lebenszyklus gewährleisten.
- **NIS2** setzt auf **Organisationsebene** an: bestimmte Betreiber müssen
  Risikomanagement, Meldewege und Lieferkettensicherheit nachweisen – Cybersicherheit
  wird zur Chefsache.

**Warum jetzt relevant?** Der CRA hat einen **unmittelbar bevorstehenden Stichtag: die
Meldepflichten gelten ab dem 11. September 2026** – zum Redaktionsstand (20.07.2026)
also in weniger als zwei Monaten. Die NIS2-Registrierungsfrist beim BSI ist bereits
abgelaufen. Das Thema trifft den 7m-Grundwert **„Security-by-Design"** sowie die
Leistungsfelder Netzwerk-/IT-Security-Konzept (BSI-Standard), IoT-Plattform (Thing-it)
und Rechenzentren direkt.

---

## 2. Cyber Resilience Act (CRA) – belegt, Primärquelle EU-Kommission

Aus der offiziellen CRA-Seite der Europäischen Kommission (Stand der Seite: 22.06.2026):

- **Rechtsakt:** Verordnung (EU) 2024/2847 (Cyber Resilience Act).
- **In Kraft seit 10. Dezember 2024.**
- **Meldepflichten gelten ab 11. September 2026.** (aktiv ausgenutzte Schwachstellen und
  schwerwiegende Sicherheitsvorfälle sind zu melden)
- **Hauptpflichten gelten ab 11. Dezember 2027.**
- Der CRA führt **verpflichtende Cybersicherheitsanforderungen für Hersteller** ein –
  über **Planung, Design, Entwicklung und Wartung** von Produkten mit digitalen Elementen,
  entlang der **gesamten Wertschöpfungskette**.
- Hersteller müssen **Schwachstellen über den Produktlebenszyklus** behandeln (Vulnerability
  Handling, Sicherheitsupdates).
- Konforme Produkte tragen die **CE-Kennzeichnung**; nationale Marktüberwachungsbehörden
  setzen die Regeln durch.
- Für **besonders sicherheitsrelevante Produkte** kann eine **Konformitätsbewertung durch
  eine notifizierte Stelle** erforderlich sein.
- Der CRA **ergänzt ausdrücklich die NIS2-Richtlinie**.

> Gebäudebezug: KNX-, BACnet-, EnOcean- oder Controller-Komponenten sind „Produkte mit
> digitalen Elementen". Der CRA verpflichtet damit die **Hersteller** der Gebäudetechnik –
> für Planer und Betreiber heißt das: Sie müssen künftig auf CRA-konforme, updatefähige
> Komponenten und ein sauberes Schwachstellenmanagement achten.

## 3. NIS2 in Deutschland – belegt, Primärquelle BSI

Von der BSI-Seite „NIS-2-regulierte Unternehmen" (abgerufen 20.07.2026; Seite verweist auf
aktuelle BSI-Meldungen vom 11.06. und 24.06.2026):

- **Cybersicherheit ist Chefsache:** Geschäftsführungen betroffener Einrichtungen sind
  **gesetzlich verpflichtet**, Risikomanagementmaßnahmen umzusetzen, deren Umsetzung zu
  überwachen und sich zu Cyberrisiken **schulen zu lassen** (Zitat BSI-Präsidentin Claudia
  Plattner). Die Geschäftsleitung haftet.
- **Registrierungspflicht** betroffener Einrichtungen im BSI-Portal gemäß **§ 33 Abs. 6
  BSIG**; Registrierung über ELSTER-Organisationszertifikat. **Die gesetzliche
  Registrierungsfrist ist bereits abgelaufen** (Stand BSI, Mitte 2026) – nicht registrierte
  betroffene Einrichtungen sollen sich „umgehend" registrieren.
- Kernpflichten laut BSI-Infopaketen: **Meldepflicht** (Sicherheitsvorfälle),
  **Risikoanalyse/Risikomanagement** und **sichere Lieferkette**.

> Einordnung (auslegungsbedürftig, nicht als Einzelpflicht behauptet): NIS2 betrifft
> **nicht jedes Gebäude oder jeden Eigentümer**, sondern Einrichtungen bestimmter Sektoren
> ab bestimmten Größen-/Umsatzschwellen (wesentliche und wichtige Einrichtungen). Für die
> Gebäudetechnik ist die praktische Wirkung mittelbar aber real: Wer als betroffene
> Organisation Gebäude betreibt, muss auch die **OT/Gebäudeautomation** in sein
> Risikomanagement und in die Lieferkettensicherheit einbeziehen. _(Genaue deutsche
> Schwellenwerte/Sektorzuordnung hier nicht im Detail web-verifiziert – im Text daher
> vorsichtig als „bestimmte Betreiber" geführt.)_

## 4. Was das für die Gebäudetechnik bedeutet – belegt, mehrere Fachquellen

- **CRA fordert die Hersteller heraus.** Die KNX Association: „Der Cyber Resilience Act
  stellt die Hersteller vor konkrete Herausforderungen …" (KNX.org, 23.06.2026). ABB
  ordnet den CRA analog für i-bus KNX ein.
- **Sichere Protokolle statt offener Altsysteme.** Siemens empfiehlt, ältere Geräte auf
  **BACnet/SC** (Secure Connect) und **KNX Secure** zu modernisieren (Siemens Blog,
  27.05.2025). Das ist der praktische Hebel im Bestand.
- **Cybersicherheit wird verbindliche Betriebsvoraussetzung.** Sauter: „Mit Regelwerken wie
  der NIS2-Richtlinie und dem Cyber Resilience Act (CRA) macht die EU Cyber Security auch im
  Gebäudebetrieb zur verbindlichen Voraussetzung." (sauter-cumulus.de)
- **Neue Verantwortung für Planer/Betreiber.** BACnet-Gateways, Wartungsfernzugänge und
  Gebäudeautomation rücken in den Regulierungsfokus (metxme.ai, euro-security.de).
- **Branchen-Leitfaden vorhanden:** „Leitfaden Cybersicherheit in der Gebäudeautomation"
  (WG-FM 100, BIG-EU, 06.09.2024) – Rahmen für den sicheren Betrieb der GA.

> Zusammengefasst: Der CRA hebt das **Produkt-Sicherheitsniveau** an (Hersteller), NIS2 das
> **Organisations-Sicherheitsniveau** (Betreiber). Beide zusammen machen Cybersicherheit
> von der Kür zur Grundvoraussetzung – auch für Gebäude.

## 5. Relevanz für 7m.concepts

- **Grundwert „Security-by-Design":** exakt die Denkweise, die CRA (Produkt) und NIS2
  (Organisation) einfordern – 7m kann glaubwürdig als Orientierungsgeber auftreten.
- **Netzwerk-/IT-Security-Konzept nach BSI-Standard** (ab 9.999 €): direkter Portfolio-
  Treffer für ein sicheres, segmentiertes Gebäudetechniknetz.
- **Herstellerneutrale IoT-Plattform (Thing-it), BACnet/IP, KNX:** 7m kann auf sichere
  Varianten (BACnet/SC, KNX Secure), rollenbasierten Zugriff, Logging und gehärtete
  Fernwartung hinwirken.
- **Rechenzentren (Smart.Datacenter)** und **Betrieb/Data Analytics:** NIS2-nahe Themen
  (Monitoring, Meldewege, kontinuierlicher Betrieb).
- **Timing-Hebel:** CRA-Meldepflichten ab 11.09.2026, NIS2-Registrierung überfällig →
  konkreter, terminierter Handlungsanlass für Bestandshalter, Projektentwickler und Planer.

## 6. Kernaussagen für Newsletter & LinkedIn (belegte Faktenbasis)

- „Der Cyber Resilience Act (VO (EU) 2024/2847) ist seit 10.12.2024 in Kraft; die
  Meldepflichten greifen ab 11.09.2026, die Hauptpflichten ab 11.12.2027." (EU-Kommission)
- „Der CRA verpflichtet Hersteller zu Cybersicherheit über den gesamten Lebenszyklus –
  inkl. Schwachstellenmanagement, Updates und CE-Kennzeichnung." (EU-Kommission)
- „NIS2 macht Cybersicherheit zur Chefsache: Die Geschäftsführung betroffener Einrichtungen
  ist gesetzlich für Risikomanagement, Überwachung und Schulung verantwortlich; die
  BSI-Registrierungsfrist ist bereits abgelaufen." (BSI)
- „CRA und NIS2 machen Cybersicherheit auch im Gebäudebetrieb zur verbindlichen
  Voraussetzung – sichere Protokolle wie BACnet/SC und KNX Secure sind der praktische
  Hebel." (Sauter; Siemens; KNX)

---

## Faktencheck (Fatima)

| Aussage | Bewertung | Quelle |
|--------|-----------|--------|
| CRA = VO (EU) 2024/2847, in Kraft seit 10.12.2024 | **belegt (Primärquelle)** | EU-Kommission, CRA-Seite (Stand 22.06.2026) |
| CRA-Meldepflichten ab 11.09.2026 | **belegt (Primärquelle)** | EU-Kommission |
| CRA-Hauptpflichten ab 11.12.2027 | **belegt (Primärquelle)** | EU-Kommission |
| CRA: Herstellerpflichten über Lebenszyklus, CE, Vulnerability Handling | **belegt (Primärquelle)** | EU-Kommission |
| CRA ergänzt NIS2 | **belegt (Primärquelle)** | EU-Kommission |
| NIS2: Cybersicherheit ist Chefsache, GF-Pflichten/Schulung/Haftung | **belegt (Primärquelle)** | BSI |
| NIS2: Registrierungspflicht §33 Abs.6 BSIG, Frist abgelaufen | **belegt (Primärquelle)** | BSI (Stand Mitte 2026) |
| NIS2 betrifft nur bestimmte Einrichtungen (Sektoren/Schwellen) | **belegt (Grundsatz), Detailschwellen offen** | BSI (Betroffenheitsprüfung); Schwellen nicht im Detail verifiziert |
| Gebäudebezug: CRA fordert Hersteller heraus | **belegt (Sekundär)** | KNX.org 23.06.2026; ABB |
| Modernisierung auf BACnet/SC, KNX Secure | **belegt (Sekundär)** | Siemens Blog 27.05.2025 |
| CRA/NIS2 = verbindliche Voraussetzung im Gebäudebetrieb | **belegt (Sekundär)** | Sauter-Cumulus |
| 7m-Bezug (Security-by-Design, Netzwerkkonzept BSI, Thing-it, RZ) | **belegt (intern)** | team-briefing Marketing |

**Hinweis:** Die harten CRA-Fristen und NIS2-Grundpflichten sind **primärquellenbelegt**
(EU-Kommission, BSI). Der gebäudetechnische Bezug ist über **mehrere unabhängige
Fachquellen** belegt. Bewusst NICHT als harte Einzelpflicht behauptet: dass „jeder
Gebäudebetreiber" unter NIS2 fällt – NIS2 gilt nur für bestimmte Einrichtungen; die
Detailschwellen der deutschen Umsetzung wurden hier nicht abschließend web-verifiziert.

## Quellen

1. **Cyber Resilience Act** – Europäische Kommission (Shaping Europe's digital future),
   https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act (abgerufen
   20.07.2026; Seitenstand 22.06.2026)
2. **NIS-2-regulierte Unternehmen** – BSI,
   https://www.bsi.bund.de/DE/Themen/Regulierte-Wirtschaft/NIS-2-regulierte-Unternehmen/nis-2-regulierte-unternehmen_node.html
   (abgerufen 20.07.2026)
3. **Sicherheit in Smart Homes und Gebäuden** – KNX Association, knx.org, 23.06.2026
4. **Vier Schritte zur Verbesserung der Cybersicherheit** (BACnet/SC, KNX Secure) –
   Siemens Blog, 27.05.2025
5. **Connected Security / NIS2 & CRA im Gebäudebetrieb** – Sauter-Cumulus GmbH,
   sauter-cumulus.de
6. **Cybersecurity für intelligente Gebäude (i-bus KNX / CRA)** – ABB, new.abb.com
7. **Leitfaden Cybersicherheit in der Gebäudeautomation (WG-FM 100)** – BIG-EU, 06.09.2024
8. Intern: `Teams/Marketing/team-briefing.md` (7m-Produkt-/Firmenwissen, Werte, Referenzen).

## Priorisierungs-Empfehlung (Rene)

Stärkster Aufhänger ist die **CRA-Meldepflicht ab 11.09.2026** (harter, naher Stichtag) in
Kombination mit der **NIS2-„Chefsache"**-Botschaft (Haftung der Geschäftsführung). Beides
lässt sich sauber mit dem 7m-Grundwert „Security-by-Design" und dem Netzwerk-/IT-Security-
Konzept nach BSI-Standard verbinden.
