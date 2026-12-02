# PRISMA 2020 Lite

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24692797.svg)](https://doi.org/10.5281/zenodo.24692797)

**Free PRISMA 2020 flow-diagram calculator and screening tracker** for systematic reviews. Excel, Google Sheets and LibreOffice workbook, plus an offline HTML flow-diagram generator. English and French.

**Calculateur gratuit de diagramme de flux PRISMA 2020 et outil de suivi de la sélection** pour revues systématiques. Classeur Excel, Google Sheets et LibreOffice, et générateur HTML hors ligne. Français et anglais.

## What it does

- Logs every search (PRISMA items 6–7), title/abstract screening and full-text decisions, with conflict detection for two reviewers.
- Calculates **every count of the PRISMA 2020 flow diagram**, keeping records, reports and studies apart, for new and updated reviews and for other identification methods.
- Runs **10 checks** that the numbers add up before you submit.
- Tracks the 42 rows of the PRISMA 2020 checklist and the 12 items of PRISMA 2020 for Abstracts.
- `flow_generator.html` draws the diagram in your browser (offline, nothing uploaded) and exports SVG or PNG.
- `notion_import_pack/` lets you build the same tracker in your own Notion workspace (about 20 minutes).

## Fonctions

- Consigne chaque recherche (items PRISMA 6–7), la sélection sur titre/résumé et les décisions en texte intégral, avec détection des conflits entre deux évaluateurs.
- Calcule **chaque effectif du diagramme de flux PRISMA 2020**, en distinguant documents, rapports et études, pour les nouvelles revues, les mises à jour et les autres méthodes d'identification.
- Lance **10 contrôles de cohérence** avant soumission.
- Suit les 42 lignes de la checklist PRISMA 2020 et les 12 items de PRISMA 2020 pour les résumés.
- `flow_generator.html` dessine le diagramme dans le navigateur (hors ligne, rien n'est envoyé) et l'exporte en SVG ou PNG.
- `notion_import_pack/` permet de construire le même suivi dans votre propre espace Notion (environ 20 minutes).

## Files / Fichiers

| File | Content |
|---|---|
| `PRISMA2020_Lite_EN.xlsx` | English workbook |
| `PRISMA2020_Lite_FR.xlsx` | Classeur français |
| `flow_generator.html` | Offline flow-diagram generator (EN/FR toggle) |
| `QUICKSTART_EN.pdf` / `DEMARRAGE_FR.pdf` | 2-page quick start / démarrage rapide |
| `notion_import_pack/en/`, `notion_import_pack/fr/` | Notion version: 4 CSV databases + build guide / version Notion : 4 bases CSV + guide |

## Changes / Nouveautés

- **1.1.1 (2026-12-02):** corrected the website address on the quick-start covers; no change to the tools. / adresse du site corrigée sur la couverture des guides ; outils inchangés.
- **1.1.0 (2026-12-01):** added the Notion import pack (EN/FR). / ajout du pack d'import Notion (FR/EN).
- **1.0.0 (2026-11-30):** first release. / première version.

## How to cite / Citer

See `CITATION.cff` (on GitHub: "Cite this repository"). The DOI below always points to the latest version.

AtioSci Lab (2026). *PRISMA 2020 Lite* (Version 1.1.1) [Software and templates]. Zenodo. https://doi.org/10.5281/zenodo.24692797

Please also cite / Citez aussi : Page MJ, McKenzie JE, Bossuyt PM, et al. The PRISMA 2020 statement: an updated guideline for reporting systematic reviews. *BMJ* 2021;372:n71. doi:10.1136/bmj.n71

## Licence

- Workbooks and guides: **CC BY 4.0** (`LICENSE`).
- `flow_generator.html`: **MIT** (`LICENSE-CODE`).
- PRISMA 2020 checklist text and flow-diagram structure are reproduced under CC BY 4.0 from Page MJ, et al. *BMJ* 2021;372:n71. The French PRISMA text is AtioSci Lab's unofficial translation; the official French translation (Cochrane France) is at prisma-statement.org/translations.

Not affiliated with or endorsed by the PRISMA Group or Cochrane. / Non affilié au PRISMA Group ni à Cochrane.

## Full system / Système complet

Search builder for 5 databases, data extraction, RoB 2 / ROBINS-I / Newcastle-Ottawa logs, GRADE certainty log, AI-disclosure log, IMRaD manuscript kit: **https://sci.atioou.com**
