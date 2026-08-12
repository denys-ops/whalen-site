# whalen.ai

The public one-page website for **Whalen** — the SaaS human-risk platform. A single static
`index.html` with inline CSS and a few lines of vanilla JS. No build, no dependencies, no backend.

## Local preview

```bash
python3 -m http.server 8099
# open http://127.0.0.1:8099/
```

(A server is needed so the relative `assets/` and fonts load.)

## Editing

Everything lives in `index.html` — copy, layout, and styling. Design tokens are CSS custom
properties at the top under `:root`; brand assets are in `assets/`.

**Brand tokens**

- Ground: deep navy `#0a0f1e` → `#0d1526` (deliberately dark-only).
- Ink: `#f4f7ff` (headings), `#97a4bd` (body), `#61708c` (captions).
- Accent gradient: blue `#5b8def` → violet `#8b7cf6` → pink `#ec6fa8`; green `#4ade80` for the status chip.
- Type: [Inter](https://fonts.google.com/specimen/Inter) (headings/body) + [Jost](https://fonts.google.com/specimen/Jost)
  (wordmark), loaded from Google Fonts with a system fallback.

## Deploy

Hosted on **GitHub Pages** with a custom domain (`CNAME` → `whalen.ai`):

1. Push to `main`.
2. Settings → Pages → Deploy from branch → `main` / root.
3. Point the domain's DNS at GitHub Pages and enable **Enforce HTTPS**.
