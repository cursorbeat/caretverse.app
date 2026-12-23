# caretverse.app

The teaser page for CaretVerse, built with [Astro](https://astro.build) and [Tailwind CSS](https://tailwindcss.com) for GitHub Pages.

## Develop

```sh
nvm use          # Node version from .nvmrc
npm install
npm run dev      # http://localhost:4321
npm run build    # type check, then build to dist/
npm run preview
```

## Edit

- Name, tagline, description, email: `src/data/site.ts`
- Home page: `src/pages/index.astro`
- The interactive merge: `src/components/Merge.astro` (radio buttons and CSS, no JavaScript)
- Legal pages: `src/pages/impressum.astro`, `src/pages/privacy.astro`
- Colors and fonts: `src/styles/global.css`

The logo and touch icon come from `design/brand` in the CaretVerse app repository. The favicon is a simplified version for small sizes; after changing it, raise the `?v=` number in `src/layouts/Base.astro` so browsers reload it. In `src/assets/logo.svg` the wordmark is converted to outlines (Inter, weight 600). `public/og.png` is the link preview image.

## Deploy

Every push to `main` builds and publishes the site through `.github/workflows/deploy.yml`.
In the repository settings, Pages needs "GitHub Actions" as its source and `caretverse.app` as its custom domain.
