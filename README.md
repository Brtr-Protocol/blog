# brtr blog

The official blog for [brtr](https://blog.brtr.gg) -- built with [Astro](https://astro.build), Tailwind CSS v4, and a Neon Brutalist Terminal design system.

## Tech Stack

- **Framework:** Astro 5
- **Styling:** Tailwind CSS 4
- **Content:** Markdown & MDX via Astro Content Collections
- **Features:** RSS feed, sitemap, syntax highlighting (GitHub Dark)

## Getting Started

```sh
bun install
bun dev        # Start dev server at localhost:4321
```

## Commands

| Command        | Action                                 |
| :------------- | :------------------------------------- |
| `bun install`  | Install dependencies                   |
| `bun dev`      | Start local dev server                 |
| `bun build`    | Build production site to `./dist/`     |
| `bun preview`  | Preview production build locally       |

## Project Structure

```
src/
├── components/    # Astro components (Header, Footer, etc.)
├── content/blog/  # Blog posts (Markdown & MDX)
├── layouts/       # Page layouts
├── pages/         # Route pages
├── utils/         # Utilities (reading time, etc.)
└── consts.ts      # Site-wide constants
```

## Links

- [Twitter](https://x.com/brtrworld)
- [GitHub](https://github.com/brtr-protocol)
- [Discord](https://discord.gg/NVAk2aVt)
