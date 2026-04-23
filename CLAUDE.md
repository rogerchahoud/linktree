# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A static Linktree-style landing page for a fashion/clothing brand (`@labelle.modas`). No build system, no dependencies, no JavaScript — plain HTML and CSS only.

## Development

Open `index.html` directly in a browser or serve it with any static file server:

```bash
# Python
python -m http.server 8080

# Node (if available)
npx serve .
```

## Architecture

Two files do all the work:

- `index.html` — single-page layout: a `<main class="card">` wrapper containing a `<header>` (profile image + username) and a `<ul>` of external links (WhatsApp, Shopee)
- `index.css` — uses CSS custom properties (variables) for the pink/rose color scheme; all styling is scoped to the card layout

Links in the `<ul>` point to external platforms. To add a new link, add a new `<li>` inside that list following the existing pattern.

## Deployment

Push to GitHub — the repo remote is `https://github.com/rogerchahoud/linktree.git`. Host via GitHub Pages, Netlify, or any static host pointing at the root directory.
