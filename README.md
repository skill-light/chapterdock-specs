# ChapterDock Specs

Remote source definitions (`sites.json`) and HTML extraction rules (`specs.json`) for **ChapterDock**.

## Files

- `sites.json` — List of supported source definitions, hosts, mirrors, and metadata.
- `specs.json` — Extraction selectors for title pages, chapter lists, search results, and readers.

## Syncing in ChapterDock

In **ChapterDock** -> **Settings** -> **Storage & Data** -> **Sync Source Specs**, enter either:

- **GitHub Releases (recommended):**
  - `https://github.com/<your-username>/chapterdock-specs/releases/latest/download/sites.json`
  - `https://github.com/<your-username>/chapterdock-specs/releases/latest/download/specs.json`

- **GitHub Raw (`main` branch):**
  - `https://raw.githubusercontent.com/<your-username>/chapterdock-specs/main/sites.json`
  - `https://raw.githubusercontent.com/<your-username>/chapterdock-specs/main/specs.json`

## Disclaimer

This repository only contains website metadata and CSS/DOM extraction selectors. It does not host, bundle, or distribute any media content.

## License

Licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](LICENSE) for details.

