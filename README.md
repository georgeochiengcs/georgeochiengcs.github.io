# George Ochieng — Portfolio

Personal portfolio for **George Ochieng**, a Computer Science student exploring cybersecurity, artificial intelligence and practical software engineering.

Live site: https://georgeochiengcs.github.io

## Built with

- [Astro](https://astro.build/) — static site generation
- GitHub Pages — hosting
- GitHub Actions — automated deployment

## Run locally

```bash
npm install
npm run dev
```

Build the production site:

```bash
npm run build
npm run preview
```

## Deployment

Every push to `main` triggers the GitHub Actions workflow in `.github/workflows/deploy.yml`.

In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.

## Structure

- `src/pages/` — Home, About, Projects and Contact pages
- `src/layouts/` — shared page layout and metadata
- `src/styles/` — global responsive styling
- `public/` — static assets and crawler directives

## SEO foundations

The site includes page-specific titles and descriptions, canonical URLs, Open Graph metadata, Person structured data, a generated XML sitemap and a robots.txt file.
