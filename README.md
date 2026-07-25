# rodrigoarismendi.github.io

Personal portfolio of **Rodrigo Arismendi Ribeiro** — Data Engineer building and
optimizing scalable ETL/ELT pipelines on Databricks and AWS.

🔗 **Live site:** https://rodrigoarismendi.github.io

## About this repo

This repository hosts the **built static site** served by GitHub Pages
(`index.html`, `main.web.bundle`, `static/`, résumé PDF). It is deployed from the
`main` branch root, with a `.nojekyll` file so GitHub Pages serves the assets as-is.

The site is built with **[Lynx.js](https://lynxjs.org) (ReactLynx + Rspeedy)** and
exported to plain static files. A ReactLynx app compiles to `main.web.bundle`, which
is mounted at runtime inside a `<lynx-view>` web component on the host page.

## Updating the site

The source project lives separately (in `lynx-portfolio`). To publish changes:

1. Edit the content/source there.
2. Run `npm run build` — this regenerates `build/client/`.
3. Copy the contents of `build/client/` into this repository (keeping `.nojekyll`).
4. Commit and push:

   ```bash
   git add -A
   git commit -m "Update portfolio"
   git push
   ```

GitHub Pages redeploys automatically within a minute.

## Tech

Lynx.js · ReactLynx · Rspeedy · Rsbuild — served free on GitHub Pages.
