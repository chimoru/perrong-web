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
