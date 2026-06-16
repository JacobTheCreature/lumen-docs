# Lumen Docs

Self-hosted documentation for the **Lumen** project, built with [Quartz v5](https://quartz.jzhao.xyz/).
The Obsidian vault lives in [`content/`](./content) — open that folder as a vault in Obsidian.

## Edit locally

1. Open the `content/` folder as a vault in [Obsidian](https://obsidian.md).
2. Write Markdown notes; use `[[wikilinks]]` to cross-reference pages.

## Preview on localhost

```bash
npm ci                      # first time only
npx quartz plugin install   # first time only — fetches v5 plugins
npx quartz build --serve    # http://localhost:8080 (live reload)
```

## Deploy to GitHub Pages

Pushing to `main` triggers `.github/workflows/deploy.yaml`, which builds and
publishes to GitHub Pages. One-time setup: repo **Settings → Pages → Source = GitHub Actions**.

Site URL: https://jacobthecreature.github.io/lumen-docs

> If the repo name or owner changes, update `baseUrl` in `quartz.config.yaml` to match.

## Notes

- `.quartz/` (downloaded plugins) and `public/` (build output) are gitignored;
  CI regenerates them from `quartz.lock.json`.
- Config: `quartz.config.yaml` (overrides `quartz.config.default.yaml`).
