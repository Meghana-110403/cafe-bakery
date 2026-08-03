# 🥐 Marrow & Wheat — Neighborhood Bakery

A warm, editorial-style landing page for a neighborhood bakery and cafe. Built with plain HTML and CSS, featuring a sticky nav, animated hero, menu showcase, brand story, and visiting hours — all in a cozy espresso-and-cream palette.

## Features

- **Sticky, blurred navigation bar** with smooth-scroll anchor links
- **Animated hero section** with staggered fade-in text and a subtle rising "steam" animation
- **Today's menu grid** – cards for six bakery items with pricing and status badges (e.g. "Sells out by noon", "New")
- **Our Story section** – two-column layout with a stylized visual panel and brand narrative
- **"How We Bake" process timeline** – a numbered 4-step list (Mix → Proof → Bake → Cool)
- **Visit section** – hours of operation and a directions call-to-action, styled on a dark backdrop
- **Fully responsive** – adapts the menu grid, process list, and nav for tablet and mobile screens
- **Reduced-motion support** – animations are disabled for users with `prefers-reduced-motion` set

## Tech Stack

- HTML5 (semantic sectioned layout)
- CSS3 — custom properties (CSS variables) for theming, CSS Grid & Flexbox, keyframe animations, media queries
- [Google Fonts](https://fonts.google.com/): Lora (display serif), Work Sans (body), Caveat (script accents)

## Project Structure

```
marrow-and-wheat/
├── index.html    # Page markup: nav, hero, menu, story, process, visit, footer
└── style.css     # Theming, layout, animations, and responsive styles
```

## Getting Started

No build step or dependencies required.

1. Download `index.html` and `style.css` into the same folder.
2. Open `index.html` directly in your browser.

   Or serve it locally:

   ```bash
   npx serve .
   ```

## Customization

- **Colors & fonts** – all defined as CSS custom properties at the top of `style.css` (`:root`), under names like `--espresso`, `--cream`, `--jam`, `--butter`, and `--font-display`/`--font-body`/`--font-script`.
- **Menu items** – edit or duplicate `.menu-card` blocks inside the `#menu` section of `index.html`.
- **Hours & address** – update the `.hours-grid` items in the `#visit` section and the footer text.

## Notes

- This is a static front-end page only — there's no backend, ordering system, or form handling wired up. The "Order ahead" and "Get directions" buttons/links are placeholders to be connected to real destinations.
