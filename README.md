# Chronicon Obsidian Vault

A public, collaboration-friendly Obsidian vault presenting an atomic chronology of the *Chronicon*: one Markdown note per year, enriched with YAML metadata, cross-linked with previous/next navigation, and exposed through Dataview dashboards.

This repository contains only the derived Markdown notes and dashboards. Source documents, raw text extractions, and generation scripts are kept private and are not part of this repository.

## Attribution and source

This vault is a derived research project based on *Chronicon* by *Jason Breschears*. The original source document is **not included** in this repository.

If you want your own copy of the source material, please obtain it from an authorized source:

- **Author page**: https://archaix.com/books

This repository contains only original notes, metadata, and Dataview dashboards derived from private study of that work. All original source rights remain with the author and publisher.

## Quick start

1. Clone this repository.
2. Open the repository root as an Obsidian vault.
3. Install and enable the **Dataview** community plugin:
   - Settings → Community plugins → Turn off Restricted mode
   - Browse → Dataview → Install → Enable
   - Restart Obsidian
4. Open `Chronicon Master Index.md`.
5. Press `Ctrl+E` (Linux/Windows) or `Cmd+E` (macOS) to toggle to **Reading view**.

## What's included

| Folder / File | Contents |
|---------------|----------|
| `notes_docx/` | Atomic year notes, one Markdown file per year |
| `Chronicon Master Index.md` | Master dashboard of all years |
| `BCE years.md` | Dashboard of BCE years |
| `CE years.md` | Dashboard of CE years |
| `Chronicon before the flood.md` | Years before the Flood |
| `Chronicon after the flood.md` | Years after the Flood |
| `Chronicon Eras.md` | Era overview |
| `Chronicon flood boundary.md` | Flood-boundary research |
| `Chronicon Nemesis events.md` | Nemesis event research |
| `Nemesis events.md` | Nemesis reference |
| `_dashboard.md` | Compact dashboard |

## Conventions

- One note per year.
- All year notes include `tags: [chronicon/year]`.
- Chronological sorting uses `year_astronomical`.
- Era tags include `#chrono/ante-diluvian`, `#chrono/post-diluvian`, `#chronicon/bce`, and `#chronicon/ce`.
- Navigation links are stored in `previous` and `next` frontmatter fields.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

This repository is shared under [CC BY-SA 4.0](LICENSE).