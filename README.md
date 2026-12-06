# Saeed Jalilian — portfolio

Source code of my personal portfolio site, live at **[saeed-jalilian.ir](https://saeed-jalilian.ir)**.

A bilingual one-page site: Persian (right-to-left) at `/` and English at `/en`. It is built with Next.js (App Router) and Tailwind CSS v4 and is exported as plain static files, so there is no server-side code at runtime.

## Features

- Persian and English versions from one set of components, each with its own text direction and fonts
- Light and dark themes with a toggle, applied before first paint so the page doesn't flash
- Fully static export (`output: "export"`): HTML, CSS, a little client-side JavaScript and images, with no server
- Generated Open Graph image, sitemap, `robots.txt` and web app manifest

## Tech stack

- [Next.js](https://nextjs.org) 16 (App Router, static export)
- [React](https://react.dev) 19
- [Tailwind CSS](https://tailwindcss.com) v4
- TypeScript, ESLint, pnpm

## Getting started

Requirements: Node.js 20.9 or newer, and pnpm (the version pinned in `package.json` can be enabled with `corepack enable`).

```bash
pnpm install
pnpm dev                 # development server at http://localhost:3000
pnpm build               # static site written to out/
pnpm start               # serve out/ at http://localhost:4321 (needs python3)
pnpm lint
```

## Project structure

```
app/            routes: (fa)/ for Persian at /, (en)/en/ for English, plus icons, OG image, sitemap
components/     the landing page and its sections (components/landing/), logo, theme toggle
content/        all text and data, one file per language
lib/            fonts, metadata, theme script, small helpers
public/         static files: PWA icons and project screenshots
design/         brand kit (logos and usage rules) and the original landing-page mockup
ops/            deployment scripts for the production server (see ops/README.md)
```

## Editing content

- `content/fa.ts` and `content/en.ts` hold all copy, services, process steps and projects. Both follow the same typed shape from `content/types.ts`.
- `content/site.ts` holds the shared facts (name, domain, links, contact details). A value wrapped in `[brackets]` is a placeholder and stays hidden from the contact list until it is replaced.
- `content/images.ts` lists the project screenshots in `public/work/`.
- `app/globals.css` defines the theme colors (light and dark palettes as CSS variables).
- `design/brand/` is the brand kit. The site uses `components/Logo.tsx`, the icons in `app/` and `public/`, and `app/opengraph-image.tsx` for link previews.

## Deployment

The production site is built from this repository on a Linux server and served by Caddy. The scripts and the full guide are in [`ops/`](ops/README.md).

## License

The code is available under the [MIT License](LICENSE). The site's content and branding are not: the text and personal details, the name and logo, the brand kit, the icons and the project screenshots are all rights reserved. You're welcome to use the code for your own site, but please replace them with your own. See [LICENSE](LICENSE) for the exact list.
