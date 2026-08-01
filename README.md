# The Red Headed StepChild - Docs

Public documentation and privacy policies for The Red Headed StepChild's apps, served as a static site via GitHub Pages at [docs.trhsc.org](https://docs.trhsc.org).

## Structure

Each app gets its own top-level folder, named after the app (lowercase). Inside it, every doc page is its own folder with an `index.html` — this keeps URLs extension-less (`/wideopen/privacy-policy/` instead of `/wideopen/privacy-policy.html`), the same way `/wideopen/` itself resolves to `wideopen/index.html`.

- `index.html` — landing page linking to that app's docs
- `privacy-policy/index.html` — the app's privacy policy
- `help/index.html` — the app's help / user guide
- other pages as needed (e.g. `beta-testing/index.html`) — link them from that app's `index.html` and, if worth surfacing site-wide, from the root `index.html`'s app card too

All internal links (nav, cross-links, asset paths) use root-absolute paths (`/assets/style.css`, `/wideopen/help/`, etc.) rather than relative `../` chains — this is safe because the custom domain (`docs.trhsc.org`, set via `CNAME`) always serves the repo at the true root, and it avoids having to recompute relative depth every time a page moves or a new folder level gets added. `assets/style.css` at the repo root is shared across every app's pages — don't duplicate styles into a per-app folder.

```
trhsc-docs/
├── index.html                          (site homepage, links to each app)
├── assets/
│   ├── style.css                       (shared stylesheet)
│   ├── icons/                          (favicons + apple-touch-icons, per brand/app)
│   └── img/                            (compressed hero images used on landing pages)
├── originalResources/                  (gitignored — full-res source art, not shipped)
└── wideopen/
    ├── index.html
    ├── privacy-policy/index.html
    ├── help/index.html
    ├── beta-testing/index.html
    └── screenshots/                    (app screenshots: NN_name.png + NN_name_thumb.png)
```

Derived, web-sized art lives in `assets/icons/` (32/180/192px favicons + `.ico`) and `assets/img/` (compressed hero images, ~200-380px) — generated from full-resolution source art via ImageMagick (`convert -resize ... -strip`) plus a light PNG quantize pass to shrink file size (`PIL`'s `Image.quantize`, ~256 colors down to ~64-128 depending on how busy the image is). Full-resolution source art belongs in `originalResources/` (gitignored — never pushed) rather than loose in `assets/`; regenerate the derived files there whenever the source changes.

App screenshots follow the same two-tier pattern under each app's own `screenshots/` folder: a `NN_name.png` (capped at 720px wide, for the linked/full-size view) and a matching `NN_name_thumb.png` (capped at 320px wide, for inline display) for every screen. In a doc page, wrap the thumb in a link to the full image using the shared `.screens`/`.screen` gallery classes from `assets/style.css`:

```html
<div class="screens">
  <a class="screen" href="/wideopen/screenshots/01_main.png" target="_blank" rel="noopener">
    <img src="/wideopen/screenshots/01_main_thumb.png" alt="...">
    <span>Caption</span>
  </a>
</div>
```

When adding a new app, copy this pattern: a new top-level folder with its own `index.html`, `privacy-policy/index.html`, and `help/index.html`, linked from the root `index.html`'s app grid. Keep pages as plain, self-contained HTML (no build step) so GitHub Pages can serve them directly.

## Brand

Palette and type follow brand guidance provided separately (not stored in this repo). Two things from it are baked into `assets/style.css`:

- **Palette** — bone, black, deep reds, and muted gold, defined as CSS variables (`--bg`/`--card-bg` for bone, `--ink` for black, `--red`/`--red-deep` for the app's established brand red plus a higher-contrast link shade, `--gold`/`--gold-ink` for accents like the PRO badge and section labels). Reuse these variables rather than hardcoding new colors.
- **Type** — Bebas Neue for the brand wordmark and page `h1`s (bold, condensed, vintage-signage feel), Oswald for `h2`/`h3`, and the system sans stack for body copy so long-form docs (privacy policy, help guide) stay easy to read. Loaded from Google Fonts in each page's `<head>`.

The mascot is meant to "breathe" rather than sit inside a badge/patch frame — the header logo uses the unframed skull mark (`trhsc-mark-72.png`) for this reason. The app icon badges (favicons/touch-icons derived from `ic_wideopen.png`) are the one exception, since those are fixed Play Store assets, not new brand illustration.
