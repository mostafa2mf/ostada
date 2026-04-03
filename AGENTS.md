# AGENTS.md

## Cursor Cloud specific instructions

This is a **static HTML/CSS/JS website** (Innova Nexus consulting site) with no build system, package manager, or external dependencies.

### Serving the site locally

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in a browser. Any static file server works.

### Key files

- `index.html` — single-page website entry point
- `styles.css` — full CSS (dark theme, gold accents, responsive grid)
- `script.js` — scroll-reveal animations (IntersectionObserver) + dynamic copyright year

### Notes

- There are no lint, test, or build commands — this is a zero-dependency static site.
- The contact form has no backend; form submission will result in a page reload or 405/501 depending on the server.
- CSS references `"Playfair Display"` font but no external font is loaded; headings fall back to `"Times New Roman", serif`.
