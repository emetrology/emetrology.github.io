# Emetrology

Personal site of Anna Fuks, metrology engineer. Static HTML and CSS, published with GitHub Pages from the `main` branch at [https://emetrology.github.io](https://emetrology.github.io).

There is no build step, no JavaScript, no analytics, no cookies, and no remote fonts. The pages use system fonts.

## How to edit the text

Russian is the master text: [`ru/index.html`](ru/index.html).

Change a sentence there first. Then update the same meaning in [`index.html`](index.html) (English) and [`he/index.html`](he/index.html) (Hebrew). Keep the section order identical:

1. Header, with the language switcher EN / RU / עב
2. Hero: name, tagline, the אמת → מת figure, brand story
3. About
4. Projects (ShiftTracker)
5. Notes
6. Contact

Where Anna speaks about herself, Russian and Hebrew stay in the feminine (`сама`, `уверена`, `בודקת`, `יודעת`, `בטוחה`, `שואפת`). English and Hebrew are written for their own readers, not as a word-for-word gloss of the Russian. Do not add employers, years, certifications, client names, or figures that are not already in the text.

`css/site.css` is shared. It has colors, layout, and the aleph animation. It has no sentences. Hebrew layout uses logical properties (`margin-inline`, `padding-inline`) plus `dir="rtl"` on `he/index.html`. The language switcher is `dir="ltr"` on every page so it always reads EN / RU / עב.

The aleph fades with CSS. Visitors who set `prefers-reduced-motion` see a still pair, אמת → מת, instead of the animation. Light and dark follow `prefers-color-scheme`.

## Files

| Path | Role |
| --- | --- |
| `index.html` | English, served at `/` |
| `ru/index.html` | Russian, served at `/ru/` |
| `he/index.html` | Hebrew, served at `/he/` |
| `404.html` | Unknown URLs, in all three languages |
| `css/site.css` | Shared styles |
| `favicon.svg` | Aleph mark |
| `img/og-en.png`, `img/og-ru.png`, `img/og-he.png` | Open Graph images |
| `.nojekyll` | Tells GitHub Pages not to run Jekyll |

Each language page has its own `<title>`, description, canonical URL, `hreflang` alternates, and Open Graph tags. Contact links are only [github.com/emetrology](https://github.com/emetrology) and [youtube.com/@emetrology](https://www.youtube.com/@emetrology).

## Preview

From the repository root:

```bash
python3 -m http.server 8000
```

Open `http://127.0.0.1:8000/`, `/ru/`, and `/he/`. Paths are root-absolute (`/css/site.css`), so open the site from the server root, not as a file on disk.

## GitHub Pages

Source: branch `main`, folder `/` (root). The live site is [https://emetrology.github.io](https://emetrology.github.io).

## Как править текст

Русский текст основной, он в `ru/index.html`. Сначала правьте его, потом тот же смысл в `index.html` и `he/index.html`. Порядок разделов один и тот же. Стили общие, в `css/site.css` нет фраз. О себе — в женском роде.

## איך עורכים

הטקסט הקובע הוא `ru/index.html`. אחרי שינוי שם מעדכנים את `index.html` ואת `he/index.html` באותו מובן ובאותו סדר. העיצוב משותף בקובץ `css/site.css`.
