# ScrapeLite Guardian

> [!WARNING]
> **This repository is archived and no longer maintained.**
> It is kept read-only for reference. No further updates, bug fixes, dependency upgrades or security patches will be made, and new issues and pull requests are not accepted. The final release is `v1.0.3`, which had no known `npm audit` vulnerabilities when the repository was archived (December 2026). The Guardian's markup can change at any time, so the scraper may stop returning results. Fork the project if you want to keep using or developing it.

ScrapeLite Guardian is a lightweight Node.js scraper for collecting article titles and links from The Guardian's international news page.

## Features

- Fetches Guardian International HTML with `axios`.
- Parses article data with `cheerio`.
- Starts a small Express server on port `8000`.
- Uses `nodemon` for local development reloads.

## Requirements

- Node.js `20.18.1` or newer
- npm

## Installation

```bash
git clone https://github.com/FahimFBA/scrapelite-guardian.git
cd scrapelite-guardian
npm install
```

## Usage

```bash
npm start
```

The scraper runs when the app starts and prints the collected articles to the terminal.

## Release Process

_Historical: no new releases will be published now that the repository is archived._

Releases were driven by `CHANGELOG.md`.

1. Update `package.json` with the new version.
2. Add a new topmost version section to `CHANGELOG.md`.
3. Push the changes to `main`.

The GitHub Action reads the newest changelog version, verifies it matches `package.json`, creates the matching `vX.Y.Z` tag, and publishes a GitHub release using that changelog section as the release notes. The workflow still works in a fork.

## Project Structure

```text
.
|-- .github/workflows/release.yml
|-- scripts/extract-latest-changelog.js
|-- CHANGELOG.md
|-- index.js
|-- package.json
`-- package-lock.json
```

## Notes

The Guardian changes its frontend markup over time. If the scraper starts returning no articles, update the selectors in `index.js` in your own fork.

The transitive dependencies `css-what`, `parse5`, `parse5-htmlparser2-tree-adapter`, `parse5-parser-stream`, `minimatch` and `picomatch` are pinned to patched versions through `overrides` in `package.json`. If you upgrade `cheerio` or `nodemon` in a fork, keep these overrides until those packages ship the fixes themselves.

## License

See [LICENSE](LICENSE).
