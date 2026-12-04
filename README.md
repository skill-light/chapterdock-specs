# ChapterDock Specs

Remote source definitions (`sites.json`) and HTML extraction rules (`specs.json`) for **ChapterDock**.

## Files

- `sites.json` — Supported source definitions, hosts, mirrors, and metadata.
- `specs.json` — Extraction selectors for title pages, chapter lists, search results, and readers.

## Built-in Release Endpoints

ChapterDock automatically syncs from the latest release assets of this repository:

- `https://github.com/skill-light/chapterdock-specs/releases/latest/download/sites.json`
- `https://github.com/skill-light/chapterdock-specs/releases/latest/download/specs.json`

## Publishing a Release (`v1.0`+)

1. Commit and push updates to `sites.json` and/or `specs.json`.
2. On GitHub (`https://github.com/skill-light/chapterdock-specs/releases/new`), create a new release tag (e.g., `v1.0`).
3. Attach `sites.json` and `specs.json` as release binary assets and publish.

## Disclaimer

This repository only contains website metadata and CSS/DOM extraction selectors. It does not host, bundle, or distribute any media content.

## License

Licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](LICENSE) for details.
