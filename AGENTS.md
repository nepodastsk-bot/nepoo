# AGENTS.md

## Project overview

Nepo Das is a static personal/portfolio site. No framework, no build step — plain HTML/CSS/JS served as-is.

## Architecture

- `index.html` — single-page layout with three sections: profile/about, gallery, contact form.
- `style.css` — single global stylesheet, uses CSS custom properties (`:root`) for the color palette.
- `script.js` — vanilla JS, no dependencies. Handles the footer year and a client-side-only contact form acknowledgement (no backend submission wired up).
- `assets/` — static images referenced by `index.html`. Missing images degrade gracefully via `onerror` handlers that add an `.img-fallback` class (gradient placeholder) instead of showing a broken image icon.

## Conventions

- Keep it dependency-free. Do not introduce a bundler or framework unless the scope of the site meaningfully grows (e.g. multiple pages, dynamic data).
- Any new image assets should go in `assets/` and be referenced with relative paths (`assets/filename.ext`).
- If the contact form needs to actually deliver messages, wire it up via Netlify Forms rather than adding a custom backend — see the `netlify-forms` skill.
