# Wasmline documentation

Documentation site and technical notes for [Wasmline](https://github.com/wasm-dev/wasmline).

Published site: <https://wasm-dev.github.io/wasmline-docs/>

This repository was migrated from the documentation directories of the
`wasmline` repository at commit `12cf90bf`.

## Contents

| Path | What it contains |
| --- | --- |
| `fumadocs/` | Next.js and Fumadocs documentation site with English and Chinese pages |
| `icon.png` | Standalone 512×512 Wasmline icon extracted from the documentation site |
| `docs/` | Technical notes, IR test guidance, and the technical mind map source |
| `scripts/internal/python/render-mind-map.py` | Regenerates the mind map PNGs in `fumadocs/public/images/` |
| `.agents/skills/fumadocs/` | Agent guidance for maintaining the documentation site |
| `.github/workflows/deploy-docs.yml` | Builds the site and Dokka API reference, then deploys GitHub Pages |

## Run the site locally

Run commands from the repository root:

```bash
pnpm --dir fumadocs install
pnpm --dir fumadocs dev
```

Open <http://localhost:3000/wasmline-docs>. The AOT compatibility table reads
`aot-compatibility.json` from the Wasmline working copy at `../wasmline-repo` (used
by CI), `../aot-compatibility.json`, or the sibling `wasmline` working copy. See
[`fumadocs/README.md`](fumadocs/README.md) for page structure, localization,
Fumadocs updates, and static export notes.

## Deployment

Pushes to `main` that change `fumadocs/**` or the deployment workflow build the
static site and deploy it to
<https://wasm-dev.github.io/wasmline-docs/>. The build checks out
`wasm-dev/wasmline`, runs its `:dokkaGenerate` task, and copies the API
reference into the site's `/api-docs/` route.

Keep the site under the `/wasmline-docs` base path; plain HTML links and browser
redirects must include that prefix.
