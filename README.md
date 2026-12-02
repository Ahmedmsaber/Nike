# Nike Landing Page

A modern, responsive Nike landing page built with React, Vite, and Tailwind CSS.

**Live demo:** https://nike-amber-sigma.vercel.app

![Project preview](./site.png)

## Overview

A single-page product showcase with a component-based structure. Page sections include:

- **Hero** — headline product presentation
- **Popular Products** — featured shoe grid
- **Super Quality** — product quality highlight section
- **Services** — service/offer highlights
- **Special Offers** — promotional section
- **Customer Reviews** — testimonial cards
- **Subscribe** — newsletter sign-up block
- **Footer**

## Tech stack

- React 18 + Vite 4
- Tailwind CSS 3 (with PostCSS/Autoprefixer)
- ESLint for code quality

## Project structure

```
src/
├── sections/     # Hero, PopularProducts, SuperQuality, Services,
│                 # SpecialOffers, CustomerReviews, Subscribe, Footer
├── components/   # Reusable UI components
├── constants/    # Section data (products, reviews, links)
├── assets/       # Images and icons
├── App.jsx
└── main.jsx
```

## Run locally

```bash
git clone https://github.com/Ahmedmsaber/Nike.git
cd Nike
npm install
npm run dev
```

Other scripts: `npm run build` (production build), `npm run preview`, `npm run lint`.
