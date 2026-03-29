# Roadmap: Acquire all Awesome Economics links (Markdown)

This roadmap turns the curated list in [`awesome-economics/readme.md`](awesome-economics/readme.md) into structured, reusable link collections in Markdown (and optional companion formats). Source repo: [antontarasenko/awesome-economics](https://github.com/antontarasenko/awesome-economics).

---

## Goal

- **Primary:** Produce one or more `.md` files listing every outbound URL from the awesome list, preserving section hierarchy and link titles where possible.
- **Stretch (optional):** Detect broken links, deduplicate URLs, export CSV/JSON for spreadsheets or scripts, or archive selected pages (HTML/PDF) offline.

---

## Scope

| Source file | What to extract |
|-------------|-----------------|
| `awesome-economics/readme.md` | All `http(s)://...` and `(...)` link targets from Markdown links and bare URLs; nested sub-bullets under Software, Discussions, Career, etc. |
| `awesome-economics/contributing.md` | Any additional links (usually fewer); same rules. |
| TOC only | The readme TOC lists [Literature by Field](#literature-by-field); if that heading is missing in the file, note it as a documentation gap and skip (no links to harvest there until upstream adds it). |

**Include:** Badge image URLs (Awesome banner, CC0 SVG) if you want a *complete* URL inventory; exclude them if you only care about economics resources.

**Relative links:** Resolve `contributing.md` to a full path or note it as `file://` / repo-relative for local use.

---

## Phase 0 — Define the output shape

Pick one (or combine):

1. **`links-flat.md`** — Numbered or bulleted list: `- [Title](url)` with a single `# Source: readme.md` header (flat, fast to scan).
2. **`links-by-section.md`** — Mirror readme headings (`## Studying`, `### Courses`, …) and paste the same bullet structure underneath (best for human browsing).
3. **`links-deduped.md`** — Same as (1) or (2) but each unique URL once, with a short note listing sections where it appeared (Julia and similar duplicates appear twice in the source).

**Optional:** `links.csv` (`url,title,section`) or `links.json` for automation.

**Done when:** You have a written one-paragraph spec in this folder (or a checklist) stating which files you will generate.

---

## Phase 1 — Inventory and extraction

1. **Manual pass (small list):** You can copy-paste from the readme; useful for learning the structure (~100+ distinct URLs including nested bullets).
2. **Semi-automatic (recommended):** Use a small script or one-off command to extract `()]()` patterns:
   - Regex for Markdown links: `\[[^\]]*\]\([^)]+\)` (tune for nested brackets if needed).
   - Collect bare `https?://` in prose separately if any exist outside `[]()`.
3. **Preserve context:** For each URL, store: **title** (link text), **parent heading path** (e.g. `Research > Data > Datasets`), **line number** (for diffing after upstream updates).

**Done when:** Every link target from `readme.md` appears in a single working list (spreadsheet or draft `.md`) with no obvious omissions.

---

## Phase 2 — Normalize and clean

1. **Normalize URLs:** Lowercase host if appropriate; strip trailing `?` fragments only if they are tracking-only (be careful with `...#sorting=` style URLs—keep full URL if the page needs it).
2. **Deduplicate:** Decide policy: keep first occurrence only, or keep all with cross-references.
3. **Tag link type (optional):** `portal`, `dataset`, `blog`, `github-user`, `github-repo`, `tool`, `job-board`, etc., for filtering later.

**Done when:** Output Markdown renders cleanly in your editor/viewer and URLs paste correctly into a browser.

---

## Phase 3 — Validate (optional but useful)

1. **HEAD/GET requests:** Script checks HTTP status (respect rate limits; add delays). Expect some 403/timeout on old or regional services.
2. **Manual spot-check:** Sample 10–15 critical links (FRED, RePEc, IDEAS, major blogs).
3. **Archives:** For dead or flaky URLs, consider noting a [Wayback Machine](https://web.archive.org/) snapshot (the readme already mentions archive.org for one data search link).

**Done when:** You have a short “known broken / redirected” subsection or a separate `links-report.md`.

---

## Phase 4 — Final Markdown deliverables

1. Write `links-by-section.md` (or your chosen primary file) under this project, e.g. [`video idea/exports/`](exports/) — create the folder if you use it.
2. Add a **header block**: date generated, git commit hash of `awesome-economics` (`git -C awesome-economics rev-parse --short HEAD`), and license note (upstream readme is CC0).
3. If you maintain a **GENERAL_IDEAS** or similar note file, add one line pointing to the export path.

**Done when:** Files are saved, readable, and reproducible (you can re-run extraction after `git pull` in `awesome-economics`).

---

## Phase 5 — Stay synced with upstream

1. Periodically: `git -C awesome-economics pull`.
2. Re-run extraction; **diff** old vs new `links-by-section.md` (or JSON) to see additions/removals.
3. Optional: subscribe to GitHub “Watch” or RSS on the upstream repo as the readme suggests.

---

## Tooling cheat sheet

| Approach | Pros | Cons |
|----------|------|------|
| Manual copy | No code | Error-prone, slow |
| `grep -oE` / `ripgrep` + regex | Quick | Easy to miss edge cases |
| Python + `markdown` / tree parse | Accurate section paths | Small setup |
| Pandoc AST (`pandoc -t json`) | Good for complex MD | Need to traverse JSON |

---

## Checklist (minimum viable)

- [ ] Choose output format: flat vs by-section vs deduped.
- [ ] Extract all URLs from `readme.md` (+ `contributing.md` if needed).
- [ ] Resolve relative `contributing.md` link explicitly.
- [ ] Generate the final `.md` file(s) and save with date + commit hash in the header.
- [ ] (Optional) Link-check and note failures.
- [ ] (Optional) `git pull` workflow documented for future updates.

---

## Related files in this workspace

- Cloned list: [`awesome-economics/readme.md`](awesome-economics/readme.md)
- Contributing: [`awesome-economics/contributing.md`](awesome-economics/contributing.md)

When you execute this roadmap, suggested output location: **`exports/links-by-section.md`** (create `exports/` as needed).
