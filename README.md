# Retro-futurism UI kit

**Label:** Concept demo (sample content only)

## What it is

A small CSS design kit for a retro-futurism look: heavy-ink screen-print panels, poster frames, label tags, plus marks, barcode strips and mission-dashboard stats. The palette is cream, charcoal and orange only.

| Token | Hex | Use |
|---|---|---|
| Cream | `#F1EBDF` | Page background |
| Parchment | `#EAE2D3` | Panels and cards |
| Charcoal | `#2F2E2A` | Text and heavy ink |
| Graphite | `#514C43` | Secondary text |
| Orange | `#F65120` | Main accent |
| Rust | `#AC310D` | Backup accent only |

Files:

- `css/tokens.css`: colors, type, spacing and motion as CSS custom properties
- `css/components.css`: panels, tags, buttons, links, stats, progress bar, barcode strip
- `index.html`: a demo page that shows every component

Contrast was checked with the WCAG formula. Charcoal on cream is 11.45:1. Charcoal on orange is 3.96:1, so orange is kept for marks, borders and fills, not behind small text. Motion stays still by default and only moves on hover or focus, and it turns off for users who ask for reduced motion.

## How to run

Open `index.html` in a browser. To use the kit in your own page:

```html
<link rel="stylesheet" href="css/tokens.css">
<link rel="stylesheet" href="css/components.css">
<body class="rf-page"> ... </body>
```

The demo loads Courier Prime and Azeret Mono from Google Fonts. Without them it falls back to system monospace fonts.

## Screenshots

Screenshots coming soon.

---

Built by 48PEGASUS · [jgbrowning.com](https://jgbrowning.com)
