# KiteDocs

> Community-maintained tutorials, reference, and integration guides for building on Kite.

[![License: MIT](https://img.shields.io/badge/code-MIT-blue.svg)](./LICENSE)

> Not affiliated with the Kite Foundation. Official docs live at [docs.gokite.ai](https://docs.gokite.ai).

## Overview

KiteDocs is a static documentation site that collects community-written tutorials, reference material, and per-language integration guides for the Kite ecosystem. It is built with Astro and renders Markdown content collections into a fast, fully static site. The audience is developers building applications on Kite who want practical, working examples alongside copy-ready reference details.

## Features

- Three content collections — Tutorials, Reference, and Guides — defined as typed Astro content collections with a shared frontmatter schema (`title`, `description`, `order`, `last_updated`, `authors`, `preview`).
- A landing page that lists each collection, plus an index page per collection and a rendered page per document.
- Syntax-highlighted code blocks via Shiki (configured for TypeScript, JavaScript, Python, Bash, JSON, Solidity, and TSX).
- A `preview` flag on any document to mark content that references features that are not yet live; previewed docs get a badge in the UI.
- "Edit this page on GitHub" links generated automatically from each document's collection and slug.
- A warm, custom Tailwind color palette with shared header, footer, and sidebar components.

## Tech stack

- [Astro 5](https://astro.build) — static site framework and content collections
- [Tailwind CSS v3](https://tailwindcss.com) via `@astrojs/tailwind`
- [MDX](https://mdxjs.com) via `@astrojs/mdx`
- [Shiki](https://shiki.style) for code highlighting (built into Astro's Markdown pipeline)
- TypeScript (Astro strict config)

## Getting started

### Prerequisites

- Node.js 18.20.8+ / 20.3.0+ / 22+ (as required by Astro 5)
- npm (a `package-lock.json` is checked in)

### Installation

```bash
npm install
```

### Configuration

The site requires no environment variables. All content is sourced from Markdown files under `src/content/`.

### Running

```bash
npm run dev       # local dev server at http://localhost:3000
npm run build     # static output written to ./dist
npm run preview   # serve the production build locally
```

## Usage

Content is authored as Markdown files under `src/content/`, organized into three collections:

- `src/content/tutorials/` — step-by-step recipes with working code
- `src/content/reference/` — endpoints, contract addresses, chain IDs, glossary, FAQ
- `src/content/guides/` — per-language and per-framework integration walkthroughs

Each file must include the standard frontmatter defined in `src/content/config.ts`:

```yaml
---
title: Your First Transaction
description: Send a transaction on Kite from scratch.
order: 1
last_updated: 2026-05-23
preview: false
---
```

New documents are picked up automatically — the dynamic routes generate an index page per collection and a page per document at build time.

## Project structure

```
src/
  components/        Site header, footer, and sidebar
  content/
    config.ts        Collection definitions and frontmatter schema
    tutorials/       Tutorial Markdown files
    reference/       Reference Markdown files
    guides/          Guide Markdown files
  layouts/
    DocLayout.astro  Shared document layout
  pages/
    index.astro                  Home / collection overview
    [collection]/index.astro     Per-collection index
    [collection]/[...slug].astro Individual document pages
  styles/
    global.css
public/
  brand/             Logo assets
astro.config.mjs
tailwind.config.mjs
```

## Status

Active and community-maintained (version 0.1). The site builds to fully static output via `astro build` (`./dist`) and can be served by any static host. Some documents may carry a `preview: true` flag, indicating they reference Kite features that are not yet live; those are surfaced with a "Preview" badge in the UI.

## Contributing

PRs are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md) for the content style guide and submission rules.

## License

- Code: [MIT](./LICENSE)
- Content: CC-BY-4.0
