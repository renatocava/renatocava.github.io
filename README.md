# Tresdes · Data-Driven Discovery

Bilingual (English / Español) website built with [Quarto](https://quarto.org), published with GitHub Pages.

## Structure

```
_quarto.yml        site settings, navbar, footer
index.qmd          sends visitors to /en/ or /es/ (browser language or last choice)
en/                English pages
es/                Spanish pages (same file names as en/)
assets/            logo, styles (styles.scss) and the language button script (lang.html)
docs/              rendered site, the folder GitHub Pages serves
```

The **EN / ES** button swaps `/en/` and `/es/` in the address, so every page in `en/`
must have a page with the same file name in `es/`.

## Edit

- Text: edit the `.qmd` files in `en/` and `es/`.
- Fill in the placeholders in `[brackets]` in `projects.qmd` (both languages), then enable the page in `_quarto.yml`.
- Colours and fonts: `assets/styles.scss`.

Then render:

```bash
quarto render
```

## Publish on GitHub Pages

1. Create a public repository named **`renatocava.github.io`**.
2. Upload all these files (including the `docs/` folder and `.nojekyll`).
3. In the repository: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/docs** → Save.
4. After a minute the site is live at **https://renatocava.github.io**.

Every time you change something: run `quarto render`, then commit and push.

## Custom domain (optional)

Buy a domain (e.g. `tresdes.com`), add it in **Settings → Pages → Custom domain**,
and point the domain's DNS to GitHub Pages as GitHub explains on that screen.
Then change `site-url` in `_quarto.yml`.
