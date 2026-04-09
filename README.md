# 🦣 Mammouth API Model Explorer

(courtesy of [nichu42](https://codeberg.org/nichu42/mammouth-model-explorer))

Browse the AI models available on [Mammouth AI API](https://mammouth.ai), with live pricing and context window data.

👉 **[Open the live app](https://mammouth-ai.codeberg.page/mammouth-model-explorer/)**

## Technical Notes

This is a single self-contained HTML file with no build step, no dependencies,
and no tracking. It runs entirely in the browser.

## Dev

### Pull the upstream changes

Add the upstream repository with:

```bash
git remote add upstream https://codeberg.org/nichu42/mammouth-model-explorer.git
git fetch upstream
```

Create branch, then merge the new changes:

```bash
git checkout -b update-from-upsteam
git merge upstream/pages
```

## License

[AGPL-3.0-or-later](LICENSE)
