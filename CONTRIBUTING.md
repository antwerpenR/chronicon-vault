# Contributing to the Chronicon Vault

Thank you for helping improve this public chronology.

## Scope

This repository contains only the public-facing Markdown notes and Dataview dashboards derived from the *Chronicon*.

The following are intentionally **not** included and should not be committed:

- Source `.docx` or `.pdf` files
- Raw text extractions (`.txt`) from the source
- Python generation scripts or virtual environment files

## How to contribute

- **Issues**: Use Issues to report errors in year notes, missing data, or dashboard problems.
- **Pull Requests**: Submit small, focused pull requests for corrections or additions.

## Editing year notes

Each year has one file in `notes_docx/`.

Guidelines:

- Keep the existing YAML frontmatter fields.
- Use `title` for the human-readable year name.
- Use `year_astronomical` as the canonical numeric year (negative for BCE).
- Update `previous` and `next` links when inserting or reordering years.
- Use tags consistently:
  - `#chronicon/year` on all year notes
  - `#chrono/ante-diluvian` for pre-Flood years
  - `#chrono/post-diluvian` for post-Flood years
  - `#chronicon/bce` for BCE years
  - `#chronicon/ce` for CE years

## Editing dashboards

Dashboards use Obsidian Dataview queries.

Guidelines:

- Wrap every query in a fenced `dataview` code block.
- Sort by `year_astronomical ASC`.
- Test the dashboard in Obsidian **Reading view** (`Ctrl+E` / `Cmd+E`) before submitting.

## YAML field reference

| Field | Type | Purpose |
|-------|------|---------|
| `title` | string | Human-readable year title |
| `year` | string | Display year string |
| `era` | string | `ante-diluvian`, `post-diluvian`, `bce`, or `ce` |
| `am` | number | Anno Mundi year |
| `year_astronomical` | number | Signed astronomical year |
| `year_bce` | number | Absolute BCE year |
| `year_ce` | number or null | Absolute CE year |
| `before_flood` | number or null | Years before the Flood |
| `after_flood` | number or null | Years after the Flood |
| `before_armageddon` | number or null | Years before Armageddon |
| `previous` | link | `[[Previous Year Title]]` |
| `next` | link | `[[Next Year Title]]` |

## Review checklist

Before submitting a pull request:

- [ ] Year notes render correctly in Obsidian.
- [ ] Dashboards render in Reading view.
- [ ] No source files, raw `.txt` files, or scripts were committed.
- [ ] `.gitignore` rules are respected.

## Source access

This repository does not contain the original *Chronicon* source. If you want to verify or extend a year note, please consult your own copy of the source work. A link is provided in [README.md](README.md) and in [Attribution and Sources.md](Attribution%20and%20Sources.md).