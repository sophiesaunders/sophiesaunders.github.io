# sophiesaunders.github.io

My personal website: [sophiesaunders.github.io](https://sophiesaunders.github.io).

A single static page built with [Astro](https://astro.build), deployed to GitHub Pages by the workflow in `.github/workflows/deploy.yml`.

## Working on it

```sh
npm install
npm run dev      # local dev server at http://localhost:4321
npm run build    # static output in dist/
npm run preview  # serve the built site
```

Requires Node 22.23.4 or later.

## Where things live

- `src/pages/index.astro`: all page content (projects, experience, links) as data at the top of the file.
- `src/styles/global.css`: layout, type and the light/dark colour tokens.
- `src/components/`: the theme toggle and the contact form.
- `src/assets/`: source images. Astro resizes them and converts them to WebP at build time.
- `public/`: files served as-is (favicons, resume PDF).

## Notes

- **Light and dark mode** follow the visitor's system setting; the header toggle overrides it and remembers the choice in `localStorage`.
- **Contact form** posts to [Formspree](https://formspree.io), so no email address appears on the page. With JavaScript it submits in place and shows a confirmation; without JavaScript it falls back to Formspree's own thank-you page. A hidden `_gotcha` field catches simple spam bots.
- **Fonts** are Geist and Geist Mono (SIL Open Font License), self-hosted through Fontsource. No requests go to Google Fonts.
- **GitHub Pages** must be set to deploy from GitHub Actions (Settings → Pages → Source: GitHub Actions).
