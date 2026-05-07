# AGENTS.md

## Cursor Cloud specific instructions

This is a static HTML/CSS/JS demo repository ("每周一个前端动画" — Weekly Front-end Animation). There is **no build system, no package manager, no tests, and no linter** configured.

### Serving the demos

Start a static file server from the repo root:

```bash
python3 -m http.server 8080
```

Then browse to `http://localhost:8080/` and navigate to any demo (e.g. `week1/logo-anim.html`).

### Repository structure

- `week1/` through `week6/`, `week-delay/` — self-contained HTML animation demos (one per week)
- `demo/` — additional SVG and slider experiments
- `public/` — shared assets (`jquery-3.2.1.js`, `reset.css`)

Each HTML file is fully standalone and can be opened directly in a browser. Some demos reference `../public/jquery-3.2.1.js` and `../public/reset.css` via relative paths — the static server preserves these paths correctly.

### Notes

- `demo/slide/test.html` loads jQuery and a slider plugin from an external CDN (`cnblogs.com`); it requires internet access.
- There are no automated tests, no CI/CD, no linting, and no build step.
- `work7/` contains only an empty `index.html` placeholder.
