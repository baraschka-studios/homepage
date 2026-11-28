# Baraschka Studios homepage

Static studio site for Baraschka Studios, makers of Crop Chop: a paper notice board where a pen draws each section
live. Plain HTML, CSS and JS, no build step. GSAP comes from a CDN.

## Run locally

```sh
python -m http.server 8765
```

Then open http://127.0.0.1:8765. Serve it over http: the pen sounds don't load from `file://`.

## Layout

- `index.html` - the whole site (markup, styles, pen engine, sound engine)
- `img/` - in-game frames used on the boards
- `audio/` - pen and paper sounds, origins in `audio/SOURCES.md`
- `PRODUCT.md` - what the site is for and which facts it may state
- `404.html` - page for unknown addresses
- `og-image.jpg`, `favicon.svg`, `*.png` icons, `site.webmanifest` - link previews and icons
- `robots.txt`, `sitemap.xml` - for search engines; update `lastmod` in the sitemap after real content changes
- `.impeccable/` - design direction for the page

Live at https://baraschka.studio (GitHub Pages from `main`, custom domain in `CNAME`).
