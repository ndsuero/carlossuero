# Carlos Durán Suero — Portfolio

Live site: [carlossuero.com](https://carlossuero.com)

A single-page, bilingual (EN/ES) portfolio site for an IT Specialist working across help desk support, software development, AI-assisted engineering, and IoT/embedded systems. Built as a static site with no framework, no build step, and no dependencies — a single HTML file that can be deployed anywhere.

## Design

The site avoids typical "creative portfolio" template conventions (centered hero, symmetric grid, stock gradients) in favor of an editorial, dossier-style layout — asymmetric columns, marginalia, and a signature "service log" motif in the Experience section, where each past role is styled as a resolved/archived support ticket connected by a PCB-trace line. Education is presented as slightly rotated field notes / index cards. Typography pairs Instrument Serif (display), IBM Plex Mono (technical/data labels), and Inter (body copy).

## Features

- **Bilingual toggle (EN/ES)** — a flag-based language switch (US / Dominican Republic) translates the entire page contents client-side, no page reload, no external translation service.
- **Responsive, asymmetric editorial layout** — built with CSS Grid/Flexbox, no framework.
- **Scroll-triggered reveals** — sections and headings fade in on scroll via `IntersectionObserver`, respecting `prefers-reduced-motion`.
- **Work/Projects section** — pulls a real GitHub project (ManteniApp) into a case-style card, distinguishing shipped features from planned/in-progress ones.
- **Downloadable resume (PDF)** — linked directly from the hero section.
- **Open Graph / Twitter card support** — custom share image and meta tags for clean link previews when shared on LinkedIn, etc.
- **Custom favicon** — monogram mark matching the site's visual identity.
- **Zero dependencies** — no npm install, no build pipeline. Fonts load from Google Fonts CDN; everything else is inline HTML/CSS/JS in one file.

## Tech stack

- HTML5, CSS3 (custom properties, Grid, Flexbox)
- Vanilla JavaScript (no framework) — language toggle, scroll reveals, dynamic footer year
- Google Fonts: Instrument Serif, IBM Plex Mono, Inter

## File structure

```
.
├── index.html              # entire site — markup, styles, and script
├── favicon.ico
├── favicon-16.png
├── favicon-32.png
├── apple-touch-icon.png
├── og-image.png             # Open Graph / social share preview image
├── dr-flag.png               # Dominican Republic flag icon (language toggle)
└── Resume_Carlos_Duran_Suero.pdf   # downloadable resume
```

## Running locally

No build step required. Clone the repo and open `index.html` directly in a browser, or serve it with any static file server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

The site is deployed as static files — any static host works (Hostinger, Netlify, GitHub Pages, etc.). All files listed above must sit in the same top-level directory (e.g. `public_html`) since assets are referenced by relative path.

## Author

**Carlos Durán Suero**
[LinkedIn](https://www.linkedin.com/in/carlosduransuero) · [carlossuero.com](https://carlossuero.com) · Ndsuero@outlook.com

