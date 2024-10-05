# Natours – Landing Page

A responsive landing page for a fictional travel agency called **Natours**, built while following Jonas Schmedtmann’s *"Advanced CSS and Sass: Flexbox, Grid, Animations and More!"* course.

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Technologies](#technologies)
- [Setup & Usage](#setup--usage)
- [What I Learned](#what-i-learned)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

## Overview
Natours is a multi‑section website that showcases:
- A hero section with a call‑to‑action button.
- Feature cards using CSS Grid.
- Tours section with flexible layouts.
- Stories/testimonials with background‑blend modes.
- Booking form with custom styling.
- Footer with social icons.

The project focuses on **advanced CSS techniques** such as:
- **Sass** (variables, nesting, mixins, functions, inheritance).
- **CSS architecture** (7‑1 pattern, BEM‑like naming).
- **Responsive design** with media queries and flexible units.
- **CSS animations**, transitions, and keyframe animations.
- **Background‑blend modes**, gradients, clipping, and shapes.
- **SVG icons** and font‑icon handling.
- **Build workflow** with npm scripts (Sass compilation, autoprefixing, concatenation, compression).

## Features
- Fully responsive layout (mobile‑first breakpoints).
- Smooth scroll‑to‑section navigation.
- Hover/focus effects on buttons and links.
- Accessible colour contrast and focus outlines.
- Optimized CSS output (concatenated, prefixed, compressed).
- Live‑reload during development via `live-server` and Sass watcher.

## Technologies
| Category | Tool / Version (as of update) |
|----------|------------------------------|
| HTML5    | Semantic markup |
| CSS / Sass | Dart Sass 1.78.0 |
| PostCSS  | Autoprefixer 10.4.0 |
| Build    | npm‑run‑all 4.1.5, Live‑Server, Concat |
| Icons    | Font‑free SVG & inline icons |
| Package Manager | npm |

## Setup & Usage
1. **Clone / download** the repository.
2. Install dependencies:
   ```bash
   npm install
   ```
3. **Start the development server** (watches Sass and reloads the browser):
   ```bash
   npm start
   ```
   - `live-server` serves `index.html`.
   - Sass watches `sass/main.scss` → `css/style.css`.
4. **Build production CSS** (optional):
   ```bash
   npm run build:css
   ```
   This runs the full pipeline: compile → concat → autoprefix → compress.
5. Open `http://localhost:8080` (or the address shown by live‑server) in your browser.

## What I Learned
Completing this project as part of Jonas Schmedtmann’s Advanced CSS & Sass course solidified my understanding of modern front‑end workflows and deepened my CSS expertise. Key takeaways include:

- **Sass Mastery** – Leveraging variables, maps, mixins, functions, and inheritance to keep styles DRY and maintainable. The 7‑1 architecture taught me how to split concerns (base, layout, components, pages, themes, abstracts, vendors) without over‑engineering.
- **Advanced CSS Techniques** – Using CSS Grid for two‑dimensional layouts, Flexbox for one‑dimensional alignment, and combining them where appropriate. I also explored:
  - `clip-path` for custom shapes.
  - `mix-blend-mode` and `background-blend-mode` for creative visual effects.
  - CSS custom properties (via Sass) for theme‑like adjustments.
- **Responsive Design Workflow** – Mobile‑first media queries, using relative units (`rem`, `em`, `vh`, `vw`) and the `calc()` function to create fluid layouts that adapt gracefully across devices.
- **Animation & Interaction** – Creating performant animations with `@keyframes`, using `transition` for hover states, and leveraging the `will-change` property where beneficial.
- **Build Tooling** – Setting up a reusable npm script chain:
  - `node‑sass` → replaced with **Dart Sass** for better performance and future‑proofing.
  - `postcss-cli` + `autoprefixer` for vendor‑prefix handling.
  - `concat` for merging multiple CSS files.
  - `npm-run-all` to run scripts in parallel or sequentially.
  - `live-server` for instant browser reload.
- **Professional Practices** – Writing clean, BEM‑style class names, commenting complex sections, and keeping the CSS output optimized for production (concatenated, prefixed, compressed).
- **Problem‑Solving** – Debugging layout issues, understanding specificity wars, and learning how to structure CSS so that overrides are intentional and minimal.

Overall, the project transformed my CSS from “trial‑and‑error” to a **systematic, engineering‑driven** approach. I now feel confident building sophisticated, maintainable stylesheets for any future web application.

## License
See the accompanying `LICENSE` file for details on usage rights. In short, you are welcome to showcase this project in your portfolio **provided you built it yourself by following the course and understand the work**. Re‑creating the course content (videos, articles, tutorials) is not permitted.

## Acknowledgements
- **Jonas Schmedtmann** – For the excellent Advanced CSS & Sass course that guided the creation of this project.
- **Open‑source tools** – Sass, PostCSS, Autoprefixer, Live‑Server, npm‑run‑all, Concat.
- **Images & icons** – Used solely for educational purposes; all assets are from the course resources.

---

*Happy coding!* 🚀