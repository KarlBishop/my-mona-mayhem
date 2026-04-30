# Mona Mayhem — Agent Instructions

A retro arcade-themed GitHub Contribution Battle Arena built with Astro v5. Users enter two GitHub usernames and the app compares their contribution graphs. This is a workshop starting point — the app is intentionally minimal and meant to be built out.

## Build & Dev Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Start dev server (SSR, localhost) |
| `npm run build` | Production build |
| `npm run preview` | Preview production build |

## Architecture

- **Framework**: Astro v5 with SSR (`output: 'server'`), Node.js standalone adapter
- **Pages**: `src/pages/` — `.astro` files for UI pages
- **API routes**: `src/pages/api/` — `.ts` files using Astro's `APIRoute` type; set `export const prerender = false` on all API routes
- **Public assets**: `public/`

Key files:
- [astro.config.mjs](astro.config.mjs) — Astro config (SSR + node adapter)
- [src/pages/index.astro](src/pages/index.astro) — Main page (largely empty, to be built)
- [src/pages/api/contributions/[username].ts](src/pages/api/contributions/%5Busername%5D.ts) — GitHub contribution API route stub

## Astro Conventions

- Use `.astro` components for pages and UI; use `.ts` for API endpoints
- Component script goes in the frontmatter fence (`---`), not in `<script>` tags, unless client-side interactivity is needed
- Prefer Astro's built-in SSR data fetching (`Astro.props`, `Astro.params`, `fetch`) over third-party data libraries
- Scoped styles go inside `<style>` in `.astro` files; global styles in `public/` or imported in the layout
- API routes export named handlers (`GET`, `POST`, etc.) typed as `APIRoute`
- The contribution endpoint fetches from `https://github.com/{username}.contribs`

## What's Not Here (by design)

The workshop intentionally leaves these unimplemented — don't add them unless asked:
- Contribution fetching logic in the API route
- Battle/comparison UI
- Styling beyond the skeleton
