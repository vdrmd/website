# Templates

Skeletons for the two kinds of file. Replace everything in angle-bracket capitals (`<LEGAL NAME>`). Drop sections that do not apply to the company; do not leave empty headings or placeholder text in a finished file. Pied Piper, Inc. is the fictional company the specification uses for every example; complete samples are at https://vdrmd.org/samples.html.

## Root file (`VDR.md` in the room root)

````markdown
---
Spec: https://vdrmd.org/v/2026-09-draft
Title: <LEGAL NAME> - Data Room Overview
Version: v1.0
Last-Modified: <YYYY-MM-DD>
Author: <NAME> <<EMAIL>>
Contact: mailto:<PROCESS EMAIL>
Access-Tier: 1
Content-Language: en-US
Canonical: /VDR.md
Expires: <YYYY-MM-DD>
Instructions: Read this file first, then follow the references in
  Contents. Figures are YAML blocks; source documents are
  referenced with @.
Governed-By: <CONFIDENTIALITY TERMS, E.G. THE AGREEMENT EACH RECIPIENT
  SIGNED TO ENTER THIS DATA ROOM>
---

# <LEGAL NAME>

<LEGAL NAME> ("<SHORT NAME>") is a <JURISDICTION> <ENTITY TYPE>
headquartered in <CITY, COUNTRY>. <ONE SENTENCE ON WHAT IT DOES.>

This file is the entry point to the <SHORT NAME> data room. It
accompanies the confidential information memorandum and covers the
same scope in more detail. All figures are in <CURRENCY NAME>
(<ISO CODE>). The fiscal year ends <MONTH DAY>: "FY<YYYY>" means
<YYYY-MM-DD> through <YYYY-MM-DD>.

## Company at a glance

- Legal entity: <LEGAL NAME> (<JURISDICTION>, incorporated <YYYY-MM-DD>)
- Subsidiaries: <...>
- Headquarters: <...>
- Leadership: <ROLE>: <NAME>
- Employees: <N> full-time as of <YYYY-MM-DD>
- Customers: <N> <DEFINITION> as of <YYYY-MM-DD>
- <HEADLINE METRIC>: <VALUE AND UNIT> as of <YYYY-MM-DD>

Source: @<INDEX> pages <N-M>

## Products and services

- **<PRODUCT>**: <WHAT IT IS, WHO BUYS IT>. <SHARE OF REVENUE OR ARR,
  WITH DATE>.

Source: @<INDEX> <LOCATOR>

## Customers and markets

<CUSTOMER BASE, CONCENTRATION, SEGMENTS, GEOGRAPHIES, COMPETITION.>

Source: @<INDEX> <LOCATOR>

## Financial summary

<HEADLINE FIGURES WITH PERIODS, AUDITED OR NOT. THE DETAIL IS IN THE
FINANCE FILE: @"<N> - Finances/VDR.md">

### Figure <ID>: <TITLE>, <PERIOD> (<CURRENCY>)
Source: @<INDEX> sheet "<SHEET>"

```yaml
<snake_case_key>: <value>
```

## People and organization

<HEADCOUNT BY FUNCTION, LEADERSHIP, KEY-PERSON DEPENDENCIES.>

Source: @<INDEX> <LOCATOR>

## Risks

1. <RISK>: <FACTS, AMOUNTS, DATES, CURRENT STATUS.>
   Source: @<INDEX> <LOCATOR>

## Transaction

<WHAT IS BEING SOLD, THE PROCESS, THE PERIMETER, ANY CARVE-OUTS.>

Source: @<INDEX> <LOCATOR>

## Contents

- **<INDEX> - <DOCUMENT OR FOLDER NAME>**: <ONE-SENTENCE SUMMARY>.
  @<INDEX>
- **<INDEX> - <AREA>**: <ONE-SENTENCE SUMMARY>.
  @"<INDEX> - <AREA>/VDR.md"
- **<INDEX> - <AREA>** is available at access tier <N>.

[<TERM>]: <<DESTINATION>> "<DEFINITION: WHAT IT COUNTS, WHAT IT
  LEAVES OUT, WHEN IT IS MEASURED>"
````

Notes:

- `## Contents` may go anywhere among the level-2 sections. Putting it near the top helps a reader who only wants the map; the Pied Piper sample puts it after Products.
- Listing an area above the file's tier by name, without a reference, is allowed (R10.4). Whether to do so is the seller's choice.
- A root file that relies on a term defined in a nested file points the destination at that file: `[ARR]: <1 - Finances/VDR.md> "Annual recurring revenue, as defined in the Finances file"`.

## Nested file (`VDR.md` in a folder)

````markdown
---
Spec: https://vdrmd.org/v/2026-09-draft
Title: <LEGAL NAME> - <AREA>
Version: v1.0
Last-Modified: <YYYY-MM-DD>
Author: <NAME> <<EMAIL>>
Access-Tier: <N>
Canonical: /<INDEX> - <AREA>/VDR.md
Expires: <YYYY-MM-DD>
Governed-By: <CONFIDENTIALITY TERMS>
---

# <AREA> - <LEGAL NAME>

This file describes the <AREA, LOWERCASE> of <LEGAL NAME>, a
<JURISDICTION> <ENTITY TYPE> that <WHAT IT DOES>. It is part of the
<SHORT NAME> data room; the overview is in @"../VDR.md".
<IF FIGURES: All figures are in <CURRENCY> (<CODE>). The fiscal year
ends <MONTH DAY>. <WHICH PERIODS ARE AUDITED, BY WHOM; WHICH ARE
UNAUDITED.>>
<IF TIERED: This file is complete at access tier <N>.>

## Restricted material

<WHAT EXISTS ABOVE THIS TIER AND AT WHICH TIER, IN WORDS, WITH NO
CONTENT FROM IT. OMIT THE SECTION IF THE SELLER DOES NOT WANT TO
ACKNOWLEDGE IT.>

## Summary

- <KEY FACT WITH VALUE, UNIT AND DATE.>

Source: @<INDEX> <LOCATOR>

## <TOPIC>

<DECLARATIVE PROSE.>

Source: @<INDEX> <LOCATOR>

### Figure <INDEX>.<N>: <TITLE>, <PERIOD> (<UNIT OR CURRENCY>)
Source: @<INDEX> <LOCATOR>

```yaml
<snake_case_key>:
  - <key>: <value>
```

[<TERM>]: <<SOURCE DOCUMENT PATH, RELATIVE TO THIS FOLDER>> "<DEFINITION>"
````

Notes:

- Definition destinations follow the same resolution as path references: relative to the file's folder. In `1 - Finances/VDR.md`, the model in the same folder is `<1.1 - P&L.xlsx>` and the root file is `<../VDR.md>`.
- If the folder has subfolders with their own VDR.md files, add a `## Contents` section listing them (R4.10).

## Figure choices

- YAML for records and nested data (an income statement by year, pentest findings).
- CSV for genuinely tabular data with many rows and fixed columns (a customer cohort table).
- Put `currency`, `as_of` or `audited` inside the data when the title does not already settle it.
- Order time series consistently within a file, newest first or oldest first, and keep to it.
