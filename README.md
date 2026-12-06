# Alzheimer's Lantern

The website at https://alzheimerslantern.com.

- `site/` is the live website. Netlify publishes this folder automatically on every change to `main`.
- `src/preview.html` is the single-page source. `src/build.py` turns it into the pages in `site/`.
- `src/hand-made/` holds files the build doesn't generate (site.js, logo, favicon, social card, robots.txt, _redirects). Copy them into `site/assets/` and `site/` after a rebuild.

Rebuild:

```
python3 src/build.py src/preview.html site
cp src/hand-made/{site.js,favicon.svg,logo.svg,social-card.png} site/assets/
cp src/hand-made/{robots.txt,_redirects} site/
```

Stylesheet (design): `site/assets/style.css` is built from `src/theme/lantern.css` with
[daisyUI](https://github.com/saadeghi/daisyui) on [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss), both MIT licensed
(license texts in `site/assets/third-party-licenses.txt`). The built file is committed, so Netlify needs no build step.
To change colors or styles, edit `src/theme/lantern.css`, then:

```
cd src/theme && npm install && npm run css
```

Then regenerate `site/sitemap.xml` with every page.

Member PDFs are deliberately not in this repository. Anything in `site/` is public.
