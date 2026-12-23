# 🥐 Marrow & Wheat — Neighborhood Bakery

A warm landing page for a fictional neighborhood bakery and cafe, built with HTML, CSS and a few lines of JavaScript.

**Live site:** https://meghana-110403.github.io/cafe-bakery/

## Features

- **Sticky navigation bar** with smooth-scroll links, and a menu button on tablets and phones
- **Hero section** with a photo background and a staggered fade-in
- **Menu grid** with six items, each with a photo, price and badge, plus an allergen note
- **Our Story section** with a photo and the bakery's background
- **"How We Bake"** in four steps: Mix, Proof, Bake, Cool
- **Visit section** with opening hours, address, phone, email and a Google Maps directions link
- **Responsive layout** for desktop, tablet and phone
- **Accessibility** – readable text contrast, visible keyboard focus, image descriptions, and animations turned off for visitors who prefer reduced motion

## Tech Stack

- HTML5
- CSS3: custom properties, Grid, Flexbox, keyframe animations, media queries
- JavaScript, only for opening and closing the mobile menu
- [Google Fonts](https://fonts.google.com/): Lora, Work Sans and Caveat

## Project Structure

```
cafe-bakery/
├── index.html        # Page markup and the mobile menu script
├── style.css         # Colors, layout, animations and responsive styles
├── images/           # Photos
│   └── CREDITS.txt   # Photo sources and licences
└── README.md
```

## Getting Started

There is no build step and nothing to install.

```bash
git clone https://github.com/Meghana-110403/cafe-bakery.git
```

Then open `index.html` in your browser.

## Customization

- **Colors and fonts** – edit the custom properties in `:root` at the top of `style.css`.
- **Menu items** – edit or copy a `.menu-card` block in the `#menu` section of `index.html`.
- **Photos** – replace the files in `images/`, keeping the same names, and update the `alt` text.
- **Hours and contact details** – edit the `#visit` section and the footer.

## Photo Credits

Photos are from Wikimedia Commons and have been cropped and resized. Three require credit:

- [Rye loaf](https://commons.wikimedia.org/wiki/File:Sourdough_rye_with_walnuts.jpg) by Wu, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/)
- [Buns](https://commons.wikimedia.org/wiki/File:Cruffins.jpg) by AlphaLemur, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- [Financiers](https://commons.wikimedia.org/wiki/File:Financier_sur_une_grille_de_refroidissement_(19214843930).jpg) by Nicolas Buffler from Guilherand Granges, France, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/)

The rest are CC0. All sources are listed in [images/CREDITS.txt](images/CREDITS.txt).

## Notes

This is a practice project. The bakery, address, phone number and email are made up, so the directions link won't lead to a real place.
