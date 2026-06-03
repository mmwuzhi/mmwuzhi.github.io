# Lacuna

Personal blog and homepage at [mmwuzhi.dev](https://mmwuzhi.dev) — trilingual (Chinese / English / Japanese).

![CI](https://github.com/mmwuzhi/mmwuzhi.github.io/actions/workflows/deploy.yml/badge.svg)

## Stack

- [Astro](https://astro.build) v6 — static site generation
- TypeScript (strict)
- Plain CSS, no framework
- [Pagefind](https://pagefind.app) — full-text search (post-build)
- [Giscus](https://giscus.app) — comments via GitHub Discussions
- PWA — installable, offline-ready
- GitHub Pages — hosting

## Features

- Trilingual content (zh / en / ja) with automatic language detection and redirect
- Blog with category filtering and prev/next navigation
- Digital garden with maturity stages (seedling → budding → evergreen), tag filtering, and backlinks
- Full-text search across all pages
- Dark/light mode with persistence
- Table of contents on long posts
- Reading time estimates
- RSS feed + sitemap

## Development

```bash
pnpm install
pnpm dev      # http://localhost:4321
pnpm build    # static build → dist/ + Pagefind search index
pnpm test     # unit tests (Vitest)
pnpm preview  # preview dist/ locally
```

> Search requires a built index — it won't work in `pnpm dev`. Use `pnpm build && pnpm preview` to test search locally.

## Content

All content lives in `src/content/`. Each file has a `lang` field (`zh` / `en` / `ja`).

```
src/content/
├── blog/       # *.zh.md / *.en.md / *.ja.md
├── garden/     # digital garden notes (*.zh.md etc.)
└── now/        # now page — one file per locale
```

See [CLAUDE.md](./CLAUDE.md) for full frontmatter schemas and contribution conventions.

## Deployment

Push to `main` — GitHub Actions runs tests, builds the site, and deploys to GitHub Pages automatically.
