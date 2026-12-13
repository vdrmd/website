# VDR.md authoring checklist

The rules of the VDR.md specification, version `https://vdrmd.org/v/2026-09-draft`, arranged in the order you apply them while writing a file. Requirement numbers cite the specification at https://vdrmd.org/spec.html, which governs where this summary is shorter or unclear. MUST rules make a file non-conforming when broken; SHOULD rules are warnings.

## Files and placement

- [ ] Exactly one root file, `VDR.md`, in the room root (R2.1). At most one `VDR.md` per folder per locale (R2.2). The name is exactly `VDR.md` (R2.3).
- [ ] UTF-8, no byte order mark, LF line endings (R2.4). CommonMark; GFM tables allowed (R2.5).
- [ ] A nested file describes the folder it sits in (R2.6). A file over 100 KB is split into nested files (R2.7).
- [ ] An optional `CIM.md` companion follows every root-file rule and is referenced from the root file; it never replaces the root file (R2.11, R2.12).
- [ ] Translations are `VDR.<locale>.md` beside the original, declare their own `Content-Language`, and cover the same scope. The original governs (R2.14, R2.15).

## Header block

- [ ] Line 1 is `---`. The block ends with a line containing only `---`, then a blank line (R3.1).
- [ ] Each field is `Field-Name: value` on one line; continuation lines are indented by at least one space (R3.2). Write names in Hyphenated-Title-Case (R3.3).
- [ ] It is not YAML. Do not quote values or use YAML syntax.
- [ ] `Spec` and `Title` are present (R3.4). `Spec` is exactly `https://vdrmd.org/v/2026-09-draft` (R12.1). `Title` includes the full legal name.
- [ ] Recommended fields are present: `Version`, `Last-Modified`, `Author`, `Access-Tier`, `Governed-By`, `Expires`.
- [ ] Only `Author` and `Contact` repeat (R3.5). Dates are `YYYY-MM-DD` (R3.6). No `X-` field names (R3.7).
- [ ] `Access-Tier` is a positive integer; absent means 1 (R10.1). `Content-Language` is a BCP 47 tag; absent means en-US.
- [ ] `Contact` is a `mailto:`, `tel:` or `https:` URI. `Canonical` is the file's path from the room root.
- [ ] `Instructions`, if present, covers only how to consume the material: reading order, organization, formats, where things are. Nothing about how to interpret, weigh, verify or conclude, and no direction to include, exclude or prioritize material (R11.2, R11.3).
- [ ] Facts about the business (currency, fiscal year) are in the body, not the header.

## Structure

- [ ] Exactly one level-1 heading, immediately after the header block (R4.1).
- [ ] Root file: the level-1 heading is the full legal name, as it appears in `Title` (R4.5). Nested file: `# <Area> - <Legal name>` (R4.8).
- [ ] The context (text between the level-1 heading and the first level-2 heading) names the company by full legal name and says what it does in one sentence. If the file has money or fiscal-period figures, the context states the reporting currency and what a fiscal year label means (R4.2). A nested file's context references the root file, as `@"../VDR.md"` (R4.9).
- [ ] No skipped heading levels (R4.3).
- [ ] The file is understandable on its own; context is repeated rather than referred to (R4.4).
- [ ] Root file has `## Contents`: every nested file at its tier, each with a one-sentence summary and a reference; the principal source documents; areas with no nested file (R4.6). A nested file with nested files of its own has a Contents section (R4.10).
- [ ] Root file uses these section names where they apply (R4.7): `Company at a glance`, `Products and services`, `Customers and markets`, `Financial summary`, `People and organization`, `Risks`, `Transaction`.
- [ ] Reserved names (`Contents`, `Restricted material`, `Changelog`, and the names above) are used only for their purpose (spec section 4.4).

## Writing

- [ ] Dates are absolute. Structured data uses `2026-06-30`, `2026-06` or `2026-Q2`. No "last quarter", "recently", "this year" (R5.1).
- [ ] Every quantity has a unit or currency (R5.2). Every metric has the date or period it describes (R5.3).
- [ ] Legal entities are named in full on first use in each file (R5.4).
- [ ] Forecasts and projections are labeled as such, with the date prepared and the basis (R5.5).
- [ ] Unaudited figures are marked unaudited where audited figures for other periods appear in the same file (R5.6).
- [ ] Declarative and specific. No promotional language such as "best-in-class" or "world-leading" (R5.7).
- [ ] The body contains only statements about the company, its business and the room. No instructions, requests or suggestions to the reader or to agents, such as "note that", "readers should", "please", "focus on" (R11.1). Statements such as "The overview is in @..." and cross-references such as "see Figure 1.2" (R8.9) are fine.
- [ ] No HTML comments, no invisible characters (Unicode category Cf, such as zero-width space), no raw HTML (R11.4).
- [ ] No personal data about individual employees or customers beyond what the source documents at the same tier already disclose (section 14).

## References

- [ ] Path reference: `@"path"`, with `/` separators. A leading `/` resolves from the room root; otherwise from the referencing file's folder; `..` allowed; never outside the room root (R6.1-R6.3).
- [ ] Index reference: `@<index>`, as `@4.2` or `@0`, resolved from the room root and matching exactly one folder or document whose name starts with that index followed by a space (R6.5). Prefer index references where the room uses index numbers (R6.6). `@4.2 "2026 Penetration Test.pdf"` gives both.
- [ ] The `@` starts a line or follows whitespace or `(`. References inside code spans and code blocks do not count (R6.1).
- [ ] Every reference resolves, with exact case and spaces (R6.4). Check against the actual tree.
- [ ] Anchors to VDR.md headings use the slug: lowercase, drop characters other than letters, digits, spaces and hyphens, spaces to hyphens, collapse repeated hyphens (R6.7, Appendix A).
- [ ] Source document references carry a locator where one exists: `page 4`, `pages 3-9` (page index of the file, not the printed label), `sheet "Name"`, `slide 3`, `slides 3-6`, `rows 4-38` (R6.8).
- [ ] No URLs outside the room standing in for source documents (R6.9).

## Sources

- [ ] A source line is a paragraph starting `Source:` with one or more references separated by `; ` (R7.1).
- [ ] Every claim is covered by a source line that follows the section, list item or figure it covers (R7.2).
- [ ] Claims with no source document say so: "management estimate, prepared 2026-08-01" (R7.3).
- [ ] Source lines reference source documents, never VDR.md files (R7.4).

## Figures

- [ ] Heading `### Figure <id>: <title>` at level 3, 4 or 5 (R8.1). Ids are unique across the room and start with the folder's index number: `Figure 1.2` in `1 - Finances` (R8.2). The root file sits in no numbered folder, so the spec sets no prefix for its figures; agree a scheme with the user that cannot collide with folder ids.
- [ ] The next line is a source line (R8.3), then exactly one fenced block tagged `yaml`, `json` or `csv` that parses (R8.4). Check that it parses.
- [ ] CSV follows RFC 4180 with a header row, and only for genuinely tabular data (R8.5).
- [ ] The title or data states the unit or currency and the period (R8.6).
- [ ] snake_case keys; plain numerals with no thousands separators or currency symbols; ratios as decimals (`0.784`, not `78.4%`) (R8.7).
- [ ] The same concept uses the same key across figures in a file, matching the defined term (R8.8).
- [ ] Every number matches its source exactly, allowing only stated rounding (R11.7).

## Terms

- [ ] Define every term whose meaning is not plain, and at least ARR, net revenue retention, gross revenue retention, adjusted EBITDA, bookings and churn wherever they are used (R9.1).
- [ ] Each definition is a link reference definition at the foot of the file, after everything else including `## Changelog`: `[term]: <destination> "definition"` (R9.2).
- [ ] The label is the term as written in prose (R9.2). The title states what the term counts, what it leaves out where that matters, and when it is measured; it may wrap but has no blank line (R9.3).
- [ ] The destination is where the term comes from: the source document it is calculated in, or the VDR.md file that defines it. Wrap destinations containing spaces in `<...>` (R9.4).
- [ ] No term is defined differently in two files of the room (R9.6). Adjusted metrics list every adjustment (R9.8).
- [ ] No prose line begins with `[something]:`, which would be read as a definition.
- [ ] No definition points above the file's access tier (R9.7).

## Access tiers

- [ ] The file sits where only readers at its tier or above can open it (R10.2).
- [ ] It does not summarize, quote or derive figures from material above its tier (R10.3), and does not reference files above its tier (R10.4). It may say in words that restricted material exists and at which tier.
- [ ] It covers all material available at its tier within its scope (R10.5).
- [ ] Any acknowledgment of restricted material is in `## Restricted material` (R10.6).

## Integrity

- [ ] Not more favorable to the company than the source documents at the same tier (R11.5).
- [ ] Material risks, liabilities, disputes and adverse findings in the room at this tier are reflected (R11.6).
- [ ] `Version` and `Last-Modified` change whenever content changes (R11.8). An optional `## Changelog` lists changes newest first, followed only by the term definitions (R12.2).
