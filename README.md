# 🦣 Mammouth API Model Explorer

([nichu42](https://codeberg.org/nichu42/mammouth-model-explorer) originated the project)

Browse the AI models available on [Mammouth AI API](https://mammouth-ai.codeberg.page/mammouth-model-explorer/), with live pricing and context window data.

## Dev

### Pull the upstream changes

Add the upstream repository with:

```bash
git remote add upstream https://codeberg.org/nichu42/mammouth-model-explorer.git
```

Create branch, then merge the new changes from upstream into `pages`:

```bash
git fetch # origin
git fetch upsteam
git checkout pages # origin
git merge upstream/pages
```

**Logos** — The Mammouth AI logos are used with kind permission from Mammouth AI.

## Technical Notes

This is a single self-contained HTML file with no build step, no dependencies,
and no tracking. It runs entirely in the browser.

## License

[AGPL-3.0-or-later](LICENSE)
