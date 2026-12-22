# MCP-Setup (für Claude Code)

Diese Anleitung verbindet Claude Code mit dem **Implisense MCP-Server** — danach arbeiten die Skills mit Live-Daten zu **2,3 Millionen deutschen Unternehmen**.

> Du nutzt claude.ai im Browser oder die Claude-App? Dann füge den Server dort als Connector hinzu: **Customize → Connectors → Add custom connector**, URL `https://mcp.implisense.com/`, danach „Connect“ und deinen API-Key eingeben. Ohne API-Key kannst du die Skills in [`projects/`](projects/) mit Beispieldaten ausprobieren (siehe [README.md](README.md)).

## Voraussetzungen

- Claude Code installiert ([Anleitung](https://code.claude.com/docs))
- Ein Implisense-Konto und ein API-Key. Das Konto ist kostenlos (100 Implicents Startguthaben, keine Kreditkarte): [app.implisense.com](https://app.implisense.com) → Einstellungen → Entwickler → API-Keys.

## 1. MCP-Server registrieren

```bash
claude mcp add --transport http implisense https://mcp.implisense.com/
```

## 2. Anmelden

In einer Claude-Code-Sitzung:

```
/mcp
```

`implisense` auswählen und anmelden. Im Browser öffnet sich die Implisense-Seite „API-Zugang verbinden“ — dort deinen API-Key einfügen und „Verbinden“ klicken. Claude Code speichert die Anmeldung; der Key läuft nicht von selbst ab.

Alternativ ohne Browser, mit dem Key als Header:

```bash
claude mcp add --transport http implisense https://mcp.implisense.com/ \
  --header "Authorization: Bearer <DEIN_API_KEY>"
```

**Teile den Key nicht** und committe ihn nicht in ein Repo — er ist an dein Konto und dein Guthaben gebunden.

## 3. Verbindung prüfen

```bash
claude mcp list
```

`implisense` sollte als verbunden erscheinen. Test in einer Sitzung:

```
Zeig mir das Profil der SIM Automation GmbH in Heiligenstadt.
```

## 4. Skills installieren

```bash
curl -fsSL https://raw.githubusercontent.com/implisense/skills/main/claude/install.sh | bash
```

Das legt sechs Skills unter `~/.claude/skills/<name>/SKILL.md` an (Quelle: [`../plugin/skills/`](../plugin/skills/)):

| Skill | Was er tut |
|---|---|
| `company-researcher` | Strukturiertes Profil einer Firma: Stammdaten, Management, Finanzen, Änderungen |
| `portfolio-analyst` | Risiko-Check einer Firmenliste (Insolvenz, Liquidation, Verluste) |
| `lead-qualifier` | Zielfirmen zu einem Kundenprofil finden und priorisieren, inkl. Lookalikes |
| `contact-finder` | Ansprechpartner für eine Funktion (Vertrieb, Einkauf, IT, …) mit Quellen |
| `new-company-scout` | Neueintragungen nach Region und Branche, operative Neugründungen mit Gesprächsanlass |
| `succession-scout` | Mittelständler mit Geschäftsführung ab 60 und Familienhinweis als Übernahmekandidaten |

Beispiele:

```
Analysiere die SIM Automation GmbH in Heiligenstadt.
Prüfe diese Lieferanten auf Risiken: SIM Automation, URT Utz Ratio Technik, DFS Montageautomation.
Finde mittelständische Maschinenbauer in Thüringen, die zu folgendem Profil passen: ...
Wer ist für den Einkauf bei der SIM Automation GmbH zuständig?
Welche Baufirmen und Sicherheitsdienste wurden seit Anfang November in NRW neu eingetragen?
```

## Verfügbare MCP-Tools

| Tool | Wofür |
|---|---|
| `company_profile` | Firmenprofil (Stammdaten, Management, Finanzen, Bekanntmachungen) — per Implisense-ID, Name, Website, USt-ID, LEI oder Registernummer |
| `search_companies` | Firmensuche nach Name, Stichwort, Branche, Größe, Region, Alter, Kennzahlen, Altersband der Geschäftsführung |
| `similar_companies` | Ähnliche Firmen zu einer oder mehreren Vorlagen (Lookalikes, Wettbewerber) |
| `recent_changes` | Registeränderungen und Bekanntmachungen seit einem Datum |
| `new_registrations` | Neueintragungen im Handelsregister seit einem Datum, nach Region, Branche und Größe (1 Implicent je Aufruf) |
| `person_network` | Alle Firmen, in denen eine Person eine Rolle hat |
| `portfolio_risk` | Risiko-Flags für bis zu 100 Firmen auf einmal |
| `find_contacts` | Echtzeit-Recherche von Ansprechpartnern für bestimmte Funktionen, mit Quellen |
| `get_contact_results` | Ergebnis einer laufenden Kontaktsuche abholen |
| `find_website` | Offizielle Website einer Firma finden und gegen das Impressum prüfen, auch ohne Registereintrag (3 Implicents) |
| `shareholder_list` | Gesellschafterliste einer GmbH oder UG (25 Implicents, Kurzformat ohne Namen 10) |
| `shareholder_full_list` | Volle Liste zu einem Kurzformat nachkaufen (15 Implicents) |
| `register_extract` | Aktueller Handelsregisterauszug als PDF (30 Implicents) |
| `annual_report` | Letzter veröffentlichter Jahresabschluss als PDF (10 Implicents) |
| `get_document_results` | Ergebnis eines Dokument-Abrufs abholen |
| `dossier_create` | Dossier für bis zu 500 Firmen anlegen (Plus und Enterprise) |
| `get_dossier_results` | Ergebnis eines Dossiers abholen |
| `account_status` | Guthaben und Tarif |
| `ping` | Verbindungstest |

## Kosten

Aufrufe werden in Implicents aus deinem Guthaben abgerechnet — je nach Tool und angefragten Daten (z. B. kosten Finanzdaten extra, eine Kontaktsuche 3 Implicents, die bei einem Fehlschlag erstattet werden). `account_status` und `get_contact_results` sind kostenlos. Aktuelle Preise: [implisense.com/de/preise](https://implisense.com/de/preise).

## Troubleshooting

- **„Unauthorized“ / 401:** Key ungültig oder deaktiviert — in `/mcp` „Clear authentication“ wählen und neu anmelden, ggf. mit einem neuen Key.
- **Tool nicht gefunden:** `claude mcp list` prüfen, ob `implisense` verbunden ist; ggf. Claude Code neu starten.
- **„Insufficient Implicents“:** Guthaben aufgebraucht — auf [app.implisense.com](https://app.implisense.com) aufladen. Die Anfrage wurde dann nicht ausgeführt und nicht berechnet.
