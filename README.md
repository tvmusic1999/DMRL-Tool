# DMRL-Tool — Data Module Requirements List nach S1000D / S2000M

Browserbasiertes Tool zur Erstellung einer **Data Module Requirements List (DMRL)** gemäß
**S1000D Issue 2.3** und **S2000M Issue 4.0**, mit Fokus auf die nationalen
Bundeswehr-Sonderregelungen (**NSG 3.4**).

> **Live-Version:** https://tvmusic1999.github.io/DMRL-Tool/DMRL-Tool.html

## Funktionen

- **4-stufiger Wizard**: Projektdaten → System Breakdown List (SBL) → DMRL/DMSL → Übersicht & Export
- **Automatischer Datenmodulkode (DMC)** nach S1000D-Schema
  `DMC-<modelic>-<sdc>-<chapnum>-<section><subsect>-<subject>-<discode><discodev>-<incode><incodev>-<itemloc>`
- **Vollständige Information-Code-Liste** mit deutschen Bezeichnungen (581 ICs)
- **Information-Set-Modal** mit allen 103 IS-Codes
- **NSC-Materialklassen-Datenbank** (648 NATO Supply Classifications) für Auto-Suche
- **Auto-Datenmodulsuche**: Techname → Kategorisierung + IC-Vorschläge
  (4 100+ Stichwörter quer durch alle technischen Bereiche)
- **Schema-Auto-Setzung** nach NSG-3.4-Matrix (567 Mappings, Volltext: Descriptive, Proced, …)
- **NSG-3.4-Validierung**: einstelliger SDC bei V2.3/V4.0, type=new nur bei issno=000,
  dmentry-Konsistenz, Duplikat-DMC-Schutz
- **IC-Schnellzugriff** per Drag & Drop für die häufigsten Codes
- **Multi-Paste**: Spalten aus Excel/Word/PDF direkt in die SBL einfügen
- **NCAGE-Datenbank** (lokal, mit NSPA-Deeplink)
- **Zwei Excel-Exporte**:
  - Redaktionssystem-Import (DMSL_Temp-Format)
  - Team-Excel mit 4 Sheets, Auto-Filter, gefrorenen Headern
- **Virtual Scrolling** für sehr große DMRLs (>200 Module)
- **4 Themes**: Dark, Hell, Grün (taktisch), Braun (Sand)

## Datenschutz

- **Keine Persistenz im Browser** — keine Cookies, kein localStorage, kein sessionStorage
- **Kein Backend** — alle Daten bleiben im Speicher des aktiven Tabs
- **Keine Telemetrie / kein Tracking**
- **Speichern nur explizit als Datei** (JSON, CSV, XLSX) durch User-Aktion
- Beim Schließen ohne Speichern sind alle Eingaben weg — beforeunload-Warnung schützt davor

## Verwendung

1. **Lokal**: `DMRL-Tool.html` herunterladen → mit Doppelklick im Browser öffnen.
   Alles funktioniert vollständig offline (SheetJS, IC-Liste, NSC-DB usw. sind inline kompiliert).
2. **Online**: über die GitHub-Pages-URL direkt im Browser nutzen.

Single-File-Tool, ~1.1 MB, keine Installation, keine Server-Komponente.

## Datenquellen (nicht im Repo, urheberrechtlich geschützt)

Die im Tool eingebetteten Daten wurden aus folgenden Quellen extrahiert (nicht ins Repo
aufgenommen, da Drittanbieter-Copyright):

- IC-Liste, IS-Liste, NSG-3.4-Markierungen → `SBL_DMSL_000.01_de.xlsm` (Bundeswehr-Vorlage)
- NSC-Materialklassen → `VANK-NSC-Liste.xlsx`
- Schema-Matrix → `NSG_3.4_IncodeSchemaMatrix.xlsx`
- Spezifikationsverweise → `s1000d_Iss_2_3_v10.pdf` (ASD/AIA)

## Rechtliches

Werkzeug zur Unterstützung bei der DMRL-Erstellung. Keine Garantie für
S1000D-/S2000M-/NSG-Konformität — die Endverantwortung für die Korrektheit der erzeugten
Daten liegt beim Bearbeiter.

NSPA, S1000D, S2000M, Bundeswehr und alle weiteren Marken gehören ihren jeweiligen Eigentümern.

## Lizenz

MIT — siehe [LICENSE](LICENSE).
