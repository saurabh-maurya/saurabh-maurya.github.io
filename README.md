# Saurabh Maurya — AI, Web & App Technology Consulting

A premium, brutalist + modern digital marketing site for Saurabh Maurya's technology
consulting practice offering AI, web, and mobile app consulting and development. Built
with plain HTML5, CSS3, and vanilla JavaScript. No frameworks, no build step.

> Before launch: review the draft `privacy.html` and `terms.html`.

## Structure

```text
index.html            Single-page site (semantic sections)
privacy.html          Privacy policy (draft, noindex)
terms.html            Terms (draft, noindex)
case-study.html       Redirect to the homepage
css/
  style.css           Design tokens, layout, components (light + dark)
  animations.css      Reveal states, marquee, reduced-motion overrides
js/
  main.js             Nav, mobile menu, theme toggle, reveals, counters, step tracking
  animations.js       Canvas visuals: hero network, signature orb, bento accent
  interactions.js     Pointer tracking + magnetic buttons
```

## Design

- **Language:** Brutalist + modern digital. Sharp containers, thin borders,
  oversized display type, asymmetric editorial layouts, high-contrast sections.
- **Type:** Space Grotesk (display), Space Mono (labels/numbers), Inter Tight (body).
- **Color:** Neutral paper/ink base with a single electric-blue accent. Light default,
  dark via `prefers-color-scheme`, plus a manual toggle (persisted in `localStorage`).
- **Motion:** IntersectionObserver scroll reveals, `requestAnimationFrame` canvas
  morphing visuals, magnetic buttons. All motion collapses under
  `prefers-reduced-motion: reduce`.

## Accessibility & performance

- Semantic HTML, skip link, keyboard-navigable, visible focus states.
- Canvas loops pause when offscreen or when the tab is hidden.
- Only `transform` / `opacity` are animated. No scroll-jank listeners drive animation.
- Fonts load with `display: swap`.

## Editing

- **Brand:** the site is branded "Saurabh Maurya" (nav, hero, footer, `<title>`, meta).
- **Booking:** every booking button links to https://calendly.com/saurabh-maurya/30min.
- **Contact:** the address is hello@mauryasaurabh.com (contact section, footer, JSON-LD, legal pages).
- **Accent color:** change `--accent` in `css/style.css` (light and dark blocks).

## Running

It is a static site. Open `index.html`, or serve locally:

```bash
python3 -m http.server 8000
```
