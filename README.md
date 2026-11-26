# Perrong website

Static one-page marketing site for Perrong (Swedish and English), no build step and no dependencies.

- `index.html` – the page. Every text exists twice: `class="sv"` and `class="en"`. The language is picked from `?lang=sv|en`, the saved choice, or the browser language (Swedish browser → Swedish, everything else → English).
- `style.css` – colours and layout, matching the app.
- `img/` – phone screens cropped from `appstore/screenshots/*/6.9-inch/`, the app icon and the social share image (from `appstore/header/header-A-*.png`).
- `fonts/` – Doto (OFL, licence included) for the LED text.

Preview locally:

```bash
python3 -m http.server 8765 --directory website
```

Then open http://localhost:8765.

## Publishing

The site is published from the public repo `chimoru/perrong-web` with GitHub Pages, at https://chimoru.dev/perrong-web/ (chimoru.dev is the custom domain of `chimoru.github.io`, so every Pages repo appears under it). That repo only holds the contents of this folder. To publish changes, commit them here and run from the repo root:

```bash
git push https://github.com/chimoru/perrong-web.git $(git subtree split --prefix=website):refs/heads/main
```
