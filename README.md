# Mama's Moon

**Live site:** [bruce12-glitch.github.io/Mama-s-Moon](https://bruce12-glitch.github.io/Mama-s-Moon/)

Mama's Moon is a small online storefront and coloring corner built for kids and the grown-ups who sit beside them at the kitchen table. Everything here revolves around four quiet little characters—**Miso**, **Pip**, **Plum**, and **Sprout**—and the kind of slow, cozy afternoon you get with a box of crayons and a warm mug.

## What's inside the site

- **Featured Storybooks & Hero Showcase** — A carousel up top with smooth fade-in transitions, woven scalloped trims that shift palette with each slide, a Winter Village editorial feature, and an integrated Grand Opening showcase for *The Little Moon Picnic*. Click any book to peek inside its pages before heading over to Amazon or Etsy.
- **Digital Combos & Printable PDFs** — Bite-sized 10-page *Little Cuddles* digital bundles alongside full 300 DPI printable coloring books formatted for both US Letter and A4 home printing.
- **Sticker Shop & Laptop Decals** — Die-cut matte vinyl packs, kiss-cut journal sheets, and holographic laptop decals you can filter by style, inspect up close, or drop straight into your Studio Bag. Fresh arrivals from the last 30 days automatically carry a small **New** tag.
- **Kids Bedding & Room Linens** — Organic cotton sheet sets, reversible quilts, and room bundles with quick bed-size pickers (*Toddler / Crib*, *Twin*, and *Full*).
- **Free Online Coloring Studio** — Kids can pick crayon colors and fill in a free page of Miso on the moon right in the browser, save their finished drawing as a PNG, or print a blank copy for the table.
- **Wishlist, Studio Bag & Forest Sound** — Save favorites to a persistent wishlist (stored locally in the browser), track items and free-shipping progress in the Studio Bag, and toggle a gentle ambient forest soundscape from the top bar.

## Built with

- **React 19 + TypeScript** on **Vite**
- **Tailwind CSS** plus custom storybook styling
- **Node's built-in test runner** (`node:test` via `tsx`) for catalog filters, bag totals, wishlist parsing, 30-day new arrival checks, and hero transition helpers

## Running it locally

Make sure you have Node.js installed, then grab the dependencies and start the dev server:

```bash
npm install
npm run dev
```

The site will open on `http://localhost:3000`.

### Useful scripts

```bash
# Type-check the codebase
npm run lint

# Run the unit test suite
npx tsx --test src/utils/moonMeshLogic.test.ts

# Build the static production bundle into dist/
npm run build
```

## Notes on deployment

The project builds with relative asset paths (`base: './'`) so images, fonts, PDFs, and videos work the same locally and when hosted on GitHub Pages under `/Mama-s-Moon/`.

---

Made for small hands, slow afternoons, and big imaginations.
