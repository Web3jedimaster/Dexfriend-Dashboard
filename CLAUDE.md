# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Hey Rae** is a single-page marketing website for an AI phone receptionist product targeted at trade businesses (plumbing, HVAC, roofing, cleaning, electrical, landscaping, etc.). The design and functional scope is modelled after heyclara.com.

The entire site lives in **`index.html`** — one self-contained file with embedded CSS and JavaScript. There is no build step, no package manager, and no framework.

## Development

Open `index.html` directly in a browser. There is no dev server, bundler, or build command. Changes are immediately visible on reload.

To serve locally with live reload you can use any static server, e.g.:

```
npx serve .
# or
python3 -m http.server 8080
```

## Architecture

Everything is in `index.html` in this order:

1. **`<head>`** — Google Fonts (`Cormorant Garamond`, `Playfair Display`, `DM Sans`) + all CSS in a single `<style>` block.
2. **`<body>`** — Sections in page order, followed by a `<script>` block at the bottom.

### Page sections (in DOM order)

| Section | ID / class | Purpose |
|---|---|---|
| Nav | `nav` | Sticky header with logo + CTA |
| Hero | `.hero` | Headline, subtext, badge, dual CTAs |
| Phone demo | `.demo-section` | Animated mock call UI with live timer and chat |
| Marquee | `.marquee-section` | Auto-scrolling industry list |
| Stats | `.stats-section` | 4-up key metrics |
| What Rae Does | `.dark-section` | Dark bg, horizontally scrollable feature cards |
| How It Works | `#how` | 4-step numbered process |
| Integrations | `.int-section` | 3-col grid of integration pills |
| Testimonials | `.testi-section` | Alternating orange / light / dark quote cards |
| Pricing | `#pricing` | 3 plan cards (Starter / Pro / Enterprise) |
| FAQ | `.faq-section` | Accordion, JS-toggled |
| Final CTA | `#started` | Dark bg conversion section |
| Footer | `footer` | Logo, nav links, copyright |

### JavaScript (inline `<script>`)

- **Scroll fade-in** — `IntersectionObserver` adds `.visible` to `.fade-up` elements.
- **Call timer** — `setInterval` increments `#call-timer` every second.
- **Chat animation** — Each `.msg` inside `#phone-msgs` has a `data-delay` attribute (ms); `setTimeout` adds `.show` class to trigger CSS transition.
- **FAQ accordion** — `toggleFaq(btn)` opens the clicked item and closes any previously open one.

## Design Tokens (CSS custom properties)

```css
--cream:        #F9F0E7   /* page background */
--cream-dark:   #F0E4D5   /* alternate light sections */
--dark:         #170804   /* dark section backgrounds */
--dark2:        #230E07   /* dark card variant */
--orange:       #F26341   /* primary accent / CTA */
--orange-hover: #E0502E
--text:         #1C0A05   /* body text */
--muted:        #8A7168   /* secondary text */
--border:       rgba(28,10,5,0.11)
--card-border:  rgba(255,255,255,0.07)
```

## Typography

| Role | Font | Weight |
|---|---|---|
| Logo "hey" | Cormorant Garamond, italic | 500 |
| Display headlines | Playfair Display | 700 / 900 |
| Italic accent in headlines | Playfair Display, italic | 700 / 900 |
| All UI / body text | DM Sans | 300–700 |

Headline sizes use `clamp()` for fluid scaling, e.g. `clamp(52px, 12vw, 80px)`.

## Key Conventions

- **No build tooling** — keep the project as a single HTML file unless the scope expands significantly.
- **Mobile-first** — the design is laid out for mobile viewports; desktop breakpoints can be added with `@media (min-width: 768px)` if needed.
- **Marquee loop** — the `.marquee-track` contains every industry item **twice** so the CSS `translateX(-50%)` animation creates a seamless infinite scroll.
- **Testimonial card variants** — use class `.tcard.orange`, `.tcard.light`, or `.tcard.dark` to alternate card styles.
- **Pricing CTA buttons** — the featured (orange) card uses `.btn-white`; default cards use `.btn-outline-white` (both are white-text-friendly on dark backgrounds).
- **Feature cards** — all 9 feature cards in `.feat-track` are horizontally scrollable with `scroll-snap-type: x mandatory` and `scroll-snap-align: start`.
