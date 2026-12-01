# PRISMA 2020 Lite for Notion — build guide (about 20 minutes)

Notion imports CSV files as databases, but it does not import formulas or select options. This guide adds them. The free Excel/Google Sheets edition remains the reference version, because Notion cannot run the 10 cross-checks automatically.

## 1. Import the four CSV files

1. In Notion, create a page called **PRISMA 2020 Lite**.
2. Open its *⋯* menu, choose **Import → CSV**, and import, one at a time: `1_Search_Log.csv`, `2_Screening.csv`, `3_Full_Text.csv` and `4_PRISMA_2020_Checklist.csv`.
3. Delete the example row in each database.

## 2. Set the property types

| Database | Property | Type | Options |
|---|---|---|---|
| Search Log | Source type | Select | Database, Register, Website, Organisation, Citation searching, Other method |
| Search Log | Date searched | Date | |
| Search Log | Records retrieved | Number | |
| Screening | Reviewer 1, Reviewer 2, Consensus | Select | Include, Exclude, Maybe |
| Screening | Excluded by | Select | Human, Automation tool |
| Full Text | Route | Select | Databases/registers, Other methods |
| Full Text | Retrieved | Select | Yes, No |
| Full Text | Decision | Select | Include, Exclude |
| Full Text | Exclusion reason | Select | your reasons (e.g. Wrong population, Wrong study design...) |
| Checklist | Status | Select | Not started, Drafted, Done, Not applicable |

## 3. Add the decision formula (Screening)

Add a **Formula** property named *Final decision*:

```
if(!empty(prop("Consensus")), prop("Consensus"), if(prop("Reviewer 1") == prop("Reviewer 2"), prop("Reviewer 1"), "CONFLICT"))
```

With one reviewer, leave *Reviewer 2* identical to *Reviewer 1*, or edit the formula to `prop("Reviewer 1")`. Notion's formula language changes occasionally; if the formula shows an error, re-select the property names from the formula editor.

## 4. Get the PRISMA 2020 numbers

Use table views with **Calculate** (footer of each column):

| Flow-diagram box | Where | How |
|---|---|---|
| Records identified (databases, registers) | Search Log | Filter *Source type* = Database (then Register); *Records retrieved* → Calculate → **Sum** |
| Records screened | Screening | *Record ID* → Calculate → **Count all** |
| Records excluded | Screening | Filter *Final decision* = Exclude → Count all |
| Reports sought | Full Text | Filter *Route*; Count all |
| Reports not retrieved | Full Text | Filter *Retrieved* = No; Count all |
| Reports excluded, by reason | Full Text | Filter *Decision* = Exclude; **Group by** *Exclusion reason* |
| Studies included | Full Text | Filter *Decision* = Include; *Study ID* → Calculate → **Count unique values** |
| Reports of included studies | Full Text | Filter *Decision* = Include; Count all |

Check by hand that: records screened = identified − removed before screening, and reports assessed = sought − not retrieved. The Excel edition does these checks for you.

## 5. Draw the diagram

Copy the numbers into `flow_generator.html` (included in the free download), which works offline and exports SVG or PNG.

## Your copy stays private

The databases live in your own Notion workspace and stay private unless you share them yourself. CSV files and this guide: CC BY 4.0, AtioSci Lab.
