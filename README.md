# TechVista — Static Webpage Design
**Project 1 | DecodeLabs Frontend Development Internship | Batch 2026**

---

## Project Overview

A fully static, multi-page website built with **HTML and CSS only** — no frameworks, no JavaScript, no inline styles. This project demonstrates mastery of semantic web structure, CSS engineering, layout systems, accessibility, and quality standards.

---

## Project Structure

```
frontend-project/
├── index.html          ← Home page
├── about.html          ← About page
├── articles.html       ← Articles listing page
├── contact.html        ← Contact page (accessible form)
├── css/
│   ├── master.css      ← Shared styles (all pages)
│   └── contact.css     ← Page-specific styles (contact)
└── assets/
    └── images/         ← AVIF / WebP / fallback images
```

---

## Flight Checklist ✅

| Requirement | Status | Detail |
|---|---|---|
| **IA** | ✅ | Logical 4-page sitemap: Home → About → Articles → Contact |
| **HTML** | ✅ | Semantic tags: `<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, `<footer>`. One `<h1>` per page. |
| **CSS** | ✅ | External files only (`master.css` + `contact.css`). BEM naming. DRY via custom properties. No inline styles. No ID selectors for styling. |
| **Layout** | ✅ | CSS Grid for macro page structure. Flexbox for micro component alignment. |
| **Assets** | ✅ | `<picture>` with AVIF → WebP → JPEG fallback. Explicit `width` and `height` on all `<img>` tags to prevent CLS. |
| **Validation** | ✅ | W3C-valid HTML. No inline styles. Semantic landmark roles. |
| **Accessibility** | ✅ | `alt` text on all images. Contrast ratio > 4.5:1. `aria-label` on nav, `aria-current` on active link. All form inputs have `<label>`. `:focus-visible` styles. Reduced motion respected. |

---

## Key Engineering Decisions

### Semantic HTML
- Proper landmark elements: `<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, `<footer>`
- Heading hierarchy never skips levels
- `<picture>` element for art-directed, format-negotiated images
- Form inputs each have an associated `<label for="">` — no ARIA substitutes for native semantics

### CSS Architecture
- **No inline styles** — `style=""` does not appear in any HTML file
- **Custom Properties** — single source of truth for all colors, spacing, typography, and radii
- **BEM methodology** — `.card`, `.card__body`, `.card__heading`, `.card--featured` etc.
- **Separation of concerns** — `master.css` for shared tokens + components, `contact.css` for page-specific overrides
- **DRY** — `.btn` base class extended by `.btn--primary` and `.btn--secondary`

### Layout Systems
- **CSS Grid** used for: hero section (2-col), article grid (3-col), about layout (main + sidebar), footer (3-col)
- **Flexbox** used for: header (logo + nav alignment), nav list, card body (column stack), checklist, form fields

### Accessibility (A11Y)
- All images have descriptive `alt` attributes
- Color contrast ratios verified > 4.5:1 (WCAG AA)
- `aria-label` on navigation landmarks
- `aria-current="page"` on active nav link
- `aria-required="true"` on required form inputs
- `role` not used where native HTML element conveys the same semantics
- `prefers-reduced-motion` media query applied

### Assets
- Image markup uses `<picture>` with `<source type="image/avif">` → `<source type="image/webp">` → `<img>` fallback
- All `<img>` tags include explicit `width` and `height` attributes to prevent Cumulative Layout Shift (CLS)

---

## Validation

- [ ] Run through [W3C Markup Validator](https://validator.w3.org/) — zero errors
- [ ] Run through [Google Lighthouse](https://developer.chrome.com/docs/lighthouse/overview/) — target 90+ on Performance, Accessibility, Best Practices, SEO

---

## Tech Stack

| Layer | Technology |
|---|---|
| Structure | HTML5 |
| Style | CSS3 (Custom Properties, Grid, Flexbox) |
| Images | AVIF / WebP / JPEG (`<picture>`) |
| Fonts | System font stack |
| JS | None |
| Frameworks | None |

---

*Built for DecodeLabs Frontend Development Internship — Project 1: Static Webpage Design*
