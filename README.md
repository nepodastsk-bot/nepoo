# Nepo Das

A simple personal/portfolio website for Nepo Das, built with plain HTML, CSS, and JavaScript — no build tooling or frameworks required.

## Structure

- `index.html` — page markup (profile, gallery, contact form)
- `style.css` — all styling
- `script.js` — small interactive behaviors (footer year, contact form feedback)
- `assets/` — images referenced by the site (`profile.jpg`, `gallery1.jpg`, `gallery2.jpg`, `logo.png`)

## Running locally

Since this is a static site, you can open `index.html` directly in a browser, or serve it locally:

```bash
npx serve .
```

Or with the Netlify CLI:

```bash
netlify dev
```

## Notes

If any image in `assets/` is missing, the corresponding element falls back to a styled placeholder instead of showing a broken image icon.
