# VDR.md linter: implementation handoff

Updated: 2026-09-26
Package: `@vdrmd/lint`, MIT licence, GitHub org `vdrmd`
Spec targeted: `https://vdrmd.org/v/2026-09-draft` (Working Draft)

This brief is for an agent building the linter in a new repository. Everything below has been decided. Where you find a gap, choose the simplest deterministic behavior, record it in the new repo's `DECISIONS.md`, and carry on. Do not stop to ask.

## 0. Ground rules

- **The spec is the source of truth:** `/Users/nathangood/Code/vdrmd/site/spec.html`, on this machine. It is an HTML page. Read it by stripping tags (for example `sed -e 's/<[^>]*>//g'`). The sections that matter most are §2-§12 (the requirements), §13 Conformance, §14 Security considerations, Appendix A Grammar and Appendix C Lint rules. Where this brief and the spec disagree, the spec wins. Note the disagreement in `DECISIONS.md`.
- **Do not modify anything under `/Users/nathangood/Code/vdrmd`.** Treat it as read-only. If the spec looks wrong or ambiguous, write it up in `SPEC-ISSUES.md` in the new repo, with the requirement number, the problem and a suggested fix.
- **Do not publish** to npm, create remote repositories or push anywhere. Build locally and commit locally.
- **Never touch the network**, either at runtime or in tests.

## 1. What we are building

A command line tool that checks a data room against the spec. Every finding carries a rule id, a level (error or warning) and the requirement numbers it enforces.

The public site already promises the following, so treat these as commitments:

- `npx @vdrmd/lint <path>` runs with nothing to install.
- The tool is labeled **beta**, with general availability coming soon.
- Invalid (error) is kept separate from unwise (warning).

**Scope: all 35 rules in Appendix C.** Nine of them are marked "Heuristic" in the spec. Under §13 they always report warnings. Build the heuristic rules after the deterministic ones, and keep them conservative: a missed problem is better than a false alarm.

**Out of scope:** autofix, formatting, and reading the contents of source documents. R11.5 and R11.7 cannot be checked by software (§13). A formatter and a reference resolver are planned as separate `@vdrmd/*` packages later, so keep the parsing layer reusable, but do not build them.

## 2. Command line interface

```
npx @vdrmd/lint <path> [options]
```

`<path>` is a room root folder or a single VDR.md file.

- **Folder:** that folder is the room root. Lint every file matching `file-name-vdr` in Appendix A (`VDR.md`, `CIM.md` and locale variants) beneath it.
- **Single file:** find the room root, load the whole room (most rules are room-wide), and report findings for that file only. The root is found in this order:
  1. `--root <dir>`, if given.
  2. The file's `Canonical` header. For example, `Canonical: /1 - Finances/VDR.md` means the root is two levels up from the file.
  3. Otherwise, walk up from the file's folder for as long as the parent folder contains a `VDR.md`. The last folder reached is the root.

| Option | Purpose |
|---|---|
| `--root <dir>` | Set the room root explicitly. |
| `--format text\|json` | Output format. Default `text`. |
| `--tiers <file>` | A JSON map of path globs to access tiers for source documents, used by `tier-refs`. Without it, the source-document part of `tier-refs` is skipped and one info line says so. |
| `--today <YYYY-MM-DD>` | Today's date for the `expired` rule. Tests always pass this. |
| `--no-heuristics` | Skip every rule marked Heuristic. |
| `--quiet` | Print errors only. |

There is no config file in beta.

**Exit codes:** `0` means no errors (warnings allowed), `1` means one or more errors, `2` means a usage error or no room root was found.

## 3. Output

**Text format.** Group findings by file, in path order. For each file, print a summary line first, then its findings, then a total for the room:

```
@vdrmd/lint 0.1.0 · spec 2026-09-draft · 3 files

1 - Finances/VDR.md   tier 1 · 6 refs · 2 figures · 3 definitions
  14:1   warning  figure-units    Figure 1.1 title states no unit or period (R8.6)

1 problem: 0 errors, 1 warning
```

A clean file still gets its summary line, so a passing run shows what was checked. The website mock-ups (`site/tools.html`, and `lintReport()` in `site/index.html`) show the intended style. The wording does not have to match.

**JSON format.** A single object:

```json
{
  "version": "0.1.0",
  "spec": "https://vdrmd.org/v/2026-09-draft",
  "files": ["VDR.md", "1 - Finances/VDR.md"],
  "findings": [
    {"file": "1 - Finances/VDR.md", "line": 14, "column": 1, "level": "warning",
     "rule": "figure-units", "requirements": ["R8.6"], "message": "..."}
  ],
  "totals": {"errors": 0, "warnings": 1}
}
```

Keep the JSON schema stable, because CI users will parse it. Output must be deterministic. Sort findings by file, then line, then column, then rule id. Paths are relative to the room root and use `/`.

## 4. Architecture

Use Node and TypeScript, with ESM, Node 20 or later. Use a minimal set of runtime dependencies.

1. **Room scan.** Walk the root and record every file and folder with its exact path. Case and spaces are kept (R6.4). Build the index-number table using R6.5: a name's index number is the Appendix A `index` at the very start of the name, followed by a space. So `10 - Legal` has index 10, not 1.
2. **Per-file parse.**
   - Raw bytes: UTF-8 validity, BOM, size, and characters in Unicode general category Cf.
   - Header: a **hand-written parser** for the Appendix A grammar. It accepts both LF and CRLF line endings. It is never a YAML parser (§3 forbids that).
   - Body: a CommonMark parser that keeps source positions and exposes link reference definitions, for example `micromark`/`mdast-util-from-markdown` with GFM tables.
   - References: extract them from text nodes only, following the boundary rule in R6.1 (the `@` must be at the start of a line, or after whitespace or `(`). Nothing inside code spans or code blocks counts.
   - Source lines, figures, definitions, and heading slugs (the Appendix A algorithm, with Unicode letters kept).
3. **Room checks.** These need all files loaded: the root file exists, references resolve, figure ids are unique, terms don't conflict, nested files are listed, and tier checks.

Each rule is its own module, with metadata `{id, level, requirements, heuristic}` and a function that returns findings. Parse errors in a file become findings, never crashes.

Parsers for figure blocks:

- **yaml:** the `yaml` package in strict mode (only for figures).
- **json:** `JSON.parse`.
- **csv:** a strict RFC 4180 parser. It requires a header row and the same number of columns on every row.

## 5. Rule notes

Appendix C lists the rules. These notes settle details the spec leaves to the implementation.

- **`file-size`:** 100 KB means 100,000 bytes.
- **`file-name`:** `en-US` and `en_US` count as the same locale for "one per folder per locale". Report case variants such as `vdr.md` and `Vdr.md` under this rule, not as unrelated files.
- **`header-block`:** the only repeatable fields are Author and Contact. Validate `Content-Language` with a well-formedness check against the BCP 47 syntax. Don't use a registry lookup.
- **`spec-uri`:** compare against a list of published URIs bundled in the package. Today that list is just `https://vdrmd.org/v/2026-09-draft`. Compare using R12.4: scheme and host case-insensitive, trailing `/` ignored, nothing else normalized. Never fetch the URI (§14).
- **`h1-form`:** the "legal name" is the root file's H1. A nested H1 is `<Area> - <Legal name>` or `<Area> — <Legal name>`, and the legal name must equal the root's exactly.
- **`context`:** the text between the H1 and the first H2 contains the legal name, as an exact substring.
- **`nested-listed`:** every nested VDR.md whose `Access-Tier` is at or below the root file's tier is the target of a reference inside the root `## Contents` section.
- **`refs-resolve` and `index-ambiguous`:** index references resolve from the room root. `@4.2 "name"` must match on both the index and the file name. Anchors are only allowed on references to VDR.md files.
- **`source-lines`:** parse against `source-line` in Appendix A. A reference that resolves to any file matching `file-name-vdr` is an error.
- **`term-format`:** after the first definition, only definitions and blank lines may follow. `## Changelog` comes before the definitions.
- **`term-conflict`:** labels are matched the CommonMark way (case-folded, whitespace collapsed). Titles are compared after collapsing whitespace.
- **`hidden-content`:** HTML comments, and any Cf character other than a BOM at byte 0 (the `encoding` rule already reports that).
- **Heuristic rules:** these are `context-conventions`, `relative-dates`, `external-urls`, `sources-present`, `figure-units`, `term-defined`, `term-expected`, `instructions-placement` and `instructions-scope`. Keep their word lists in one data file per rule, so they can be tuned without touching the code. `external-urls` exempts the `Contact` and `Spec` headers.

## 6. Golden fixtures

**Build your own. Do not copy the Pied Piper sample** from the vdrmd site. Invent a fictional company (not from any TV show or film) and write a complete data room at `fixtures/golden/`.

**Source documents are plain `.md` or `.txt` files** with a line or two of placeholder content. For linting purposes, a file is a file. Name them the way a data room would, with index prefixes: `1.1 - Income Statement.txt`, `4.2 - Security Assessment.md`.

The golden room **must lint with zero errors and zero warnings** (run with a fixed `--today`). Between them, its files must use every feature below, so that every rule is exercised on valid input:

- [ ] A root `VDR.md`, and a `CIM.md` beside it that the root references
- [ ] At least three nested VDR.md files, one of them two levels deep, and one at a higher `Access-Tier` than the root
- [ ] A translation (for example `VDR.de-DE.md` and `VDR.en_GB.md`), including a non-ASCII heading that is the target of an anchor reference (`#übersicht`)
- [ ] Every header field in the §3 table, including a multi-line continuation value, `Instructions`, `Canonical` and `As-Of`
- [ ] All recommended root sections from §4.2, plus `## Contents` and `## Restricted material`
- [ ] Path references: absolute (`/…`), relative, `..`, with an `#anchor`, and to a folder
- [ ] Index references: plain (`@4.2`), with a file name (`@4.2 "…"`), a folder index, and indexes that could be confused with each other (`1`, `1.1`, `10` all present)
- [ ] Source lines with several sources separated by `;`, and each locator form (pages, sheet, slides, rows)
- [ ] Figures at heading levels 3, 4 and 5, in yaml, json and csv
- [ ] Definitions with multi-line titles and destinations in angle brackets. At least one term is defined in two files with identical text, and one nested file points its definition at another VDR.md file.
- [ ] A `## Changelog` followed by definitions
- [ ] An email address in the body (`name@example.com`) that must not be read as a reference
- [ ] `@` inside inline code and inside a fenced block, which must not be read as a reference
- [ ] File and folder names with spaces and `&`
- [ ] Both LF and CRLF files

**Failing fixtures:** for every rule, add `fixtures/fail/<rule-id>/`. This is the smallest room that triggers that rule **and no other**, with an `expected.json` snapshot of the JSON output. Heuristic rules also get `fixtures/pass/<rule-id>/`, containing text near the boundary that must not trigger them (for example `[sic]` in prose must not fail anything).

**Spec examples:** the Appendix B minimal file, with stubs for the documents it references, must produce no errors. Warnings for missing recommended fields are expected.

## 7. Definition of done (beta)

- [ ] All 35 Appendix C rules are implemented, with levels exactly as in Appendix C.
- [ ] The golden room is clean. Every `fail/` fixture matches its snapshot. Every `pass/` fixture is clean.
- [ ] Unit tests cover the header parser, the reference extractor, index matching, the slug algorithm and the CSV parser.
- [ ] `npx .` from the repo root works against `fixtures/golden`.
- [ ] Output is identical across runs.
- [ ] The README covers usage, a rule table generated from rule metadata (never hand-maintained), the exit codes and the beta notice.
- [ ] `DECISIONS.md` and `SPEC-ISSUES.md` are up to date.
- [ ] The package version is `0.1.0`, the licence is MIT, and nothing is published.

## 8. Known tradeoffs

These were accepted deliberately. Do not "fix" them.

- The `hidden-content` rule flags every Cf character. That includes the right-to-left marks (U+200E, U+200F) that Arabic or Hebrew text can legitimately use. If a real right-to-left room turns up, the spec will need an exception.
- For source documents, `tier-refs` only works with `--tiers`, because the room itself doesn't record their tiers.
