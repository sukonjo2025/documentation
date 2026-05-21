# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this repository is

This is the **Odoo user and developer documentation** (the source behind
`https://www.odoo.com/documentation`). It is a [Sphinx](https://www.sphinx-doc.org)
project: content is written in **reStructuredText (`.rst`)**, compiled to HTML by
`sphinx-build`. There is no application code here — the deliverable is documentation.

This checkout is the **18.0** branch (see `version`/`release` in `conf.py`). Each
Odoo version lives on its own long-lived branch (`16.0`, `17.0`, `18.0`, `master`,
`saas-*`). Changes are generally made against the relevant version branch.

## Repository layout

```
content/            All documentation source (.rst) — this is where edits happen
  applications/     End-user app docs (finance, sales, hr, inventory_and_mrp, ...)
  administration/   Install, deploy, maintain, upgrade Odoo
  developer/        Developer reference, tutorials, howtos, glossary
  contributing/     How to contribute (RST + content guidelines, git workflow)
  legal/            Legal pages
  index.rst         Documentation root toctree
conf.py             Sphinx configuration (version, extensions, intersphinx, theme opts)
Makefile            Build/test entry points
requirements.txt    Python build dependencies (pinned: sphinx 4.3.2, docutils 0.17.0, ...)
extensions/         Custom Sphinx extensions and the Odoo theme
  odoo_theme/       Theme: templates + SCSS (compiled to style.css at build time)
  cards/ spoilers/ embedded_video/ custom_admonitions/ redirects/ ...
redirects/          Per-version redirect rule files (NN.0.txt) + MANUAL.md
  MANUAL.md         How and when to write redirect rules
locale/             Translation catalogs (.po) — generated, do not hand-edit
static/             Global static assets (css, js, img, latex)
tests/              Documentation linters run by `make test`
commit_template.txt Commit message format and tag meanings
```

### Content/media file convention

Each `.rst` file that has images stores them in a sibling folder **with the same
name as the file** (minus the extension). For example `doc_filename.rst` keeps its
images in `doc_filename/`. A page (e.g. `sales.rst`) and its child-page directory
(`sales/`) commonly sit next to each other; the `.rst` holds the `toctree`.

## Build & test commands

Requires Python and the pinned deps: `pip install -r requirements.txt`.

```sh
make            # Full HTML build -> _build/html/index.html (default target)
make fast       # Faster HTML build with a shallow/collapsed menu
make clean      # Remove _build/
make test       # Run the documentation linters (RST style checks) — CI gate
make gettext    # Regenerate translation source catalogs into locale/sources
make latexpdf   # Build PDF (needs texlive packages)
```

- `make test` runs `tests/main.py` over `administration`, `applications`,
  `contributing`, `developer`, and `redirects`. It wraps **sphinxlint** plus the
  custom checkers in `tests/checkers/` (resource-file references, RST style,
  redirect rules). This is the check CI (`ci/documentation_guideline`) enforces —
  **run it before committing.**
- `make review` (manual, reviewers only) adds stricter checks: line length
  (default 100), early line breaks, image size/color-depth/naming.
- Building with the documented Python docstrings requires a local clone of
  `odoo/odoo` (and optionally `odoo/upgrade-util`) in the parent or root directory;
  without it, autodoc directives fall back to a placeholder (`autodoc_placeholder`).

## Writing conventions (must follow)

These come from `content/contributing/documentation/`. The most load-bearing rules:

- **Line length:** break lines before the **100th character**. RST line breaks
  don't force HTML line breaks, so break on any space (even inside `:menuselection:`
  or `:doc:` markup). External hyperlinks may exceed 100 if unbreakable.
- **Indentation:** spaces only, never tabs. Align continuation lines with the first
  character of the markup above (usually 3 spaces; 2 for bulleted lists).
- **Headings:** the underline/overline must be exactly as long as the heading text.
  Heading level is determined by the order symbols first appear, not the symbol
  itself; follow the existing order in a file.
- **Spelling:** American English throughout.
- **Tense:** present tense for descriptions/instructions.
- **Internal links:** use `:doc:` / `:ref:` and **relative file paths**, never
  absolute paths — keeps links valid across version/folder changes.
- **Descriptive link labels:** never "click here" / "this page".
- **Blank lines:** separate block elements (paragraphs, lists, directives) with a
  blank line for correct rendering.
- **Lists:** numbered when sequence matters, bulleted otherwise.
- **Images:** must illustrate, never replace text; always provide an ALT tag.

### Custom RST directives available

Beyond standard Sphinx/`sphinx-tabs`, these custom directives are provided by the
extensions and recognized by the linter: `card` / `cards`, `example`, `exercise`,
`spoiler`, plus `tab(s)` / `group-tab` / `code-tab`, and embedded video
(`youtube`, `vimeo`). See `extensions/` for implementations.

### Redirects — required when moving/renaming pages

If you **rename, move, or merge** a `.rst` source file, add a redirect rule in
`redirects/<version>.txt` (e.g. `redirects/18.0.txt`). One block per app/scope,
rules sorted alphabetically. Format:

```
path/to/old/file.rst path/to/new/file.rst  # optional comment
```

No rule is needed when deleting a page that has no replacement. Full details in
`redirects/MANUAL.md`. The redirect checker in `make test` validates these.

## Git & commit conventions

- Commit messages follow `commit_template.txt`:
  `[TAG] application/module: short description` where the subject completes the
  sentence "If merged, this commit will …". Tags:
  - `[ADD]` new content · `[IMP]` improvement · `[FIX]` content or RST fix
  - `[REM]` removal · `[REF]` refactoring · `[MOV]` move/rename
  - `[I18N]` is used by tooling for translation syncs.
- Explain the **why** in the body when it isn't obvious from the diff.
- Do not hand-edit `locale/` `.po`/`.mo` files or `.tx` config; translations are
  synced by automation.

### Branch / PR workflow for this environment

- Develop on the designated branch `claude/claude-md-docs-5GSc5`; create it locally
  if needed.
- Push with `git push -u origin <branch>`; retry transient network failures with
  exponential backoff.
- After pushing, open a **draft** pull request if one doesn't already exist.
- Use the GitHub MCP tools (`mcp__github__*`) for all GitHub interactions — the
  `gh` CLI is not available. Scope is limited to `sukonjo2025/documentation`.

## Notes for editing

- Match the surrounding file's existing style (heading symbols, link style) when it
  differs from the defaults above.
- After substantive content edits, run `make test` (and `make` to confirm it builds)
  before committing.
- Don't edit generated artifacts: `_build/`, `locale/` catalogs, compiled
  `style.css` (it's built from `extensions/odoo_theme/static/*.scss`).
