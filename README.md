# Forma Studio — HTML Template

A minimal, editorial corporate agency template built for creative studios, branding agencies, and digital consultancies.

---

## Features

- 7 fully designed HTML pages
- Custom animated cursor
- Scroll-reveal animations (vanilla JS, no dependencies)
- Marquee text ticker
- Filter buttons on Works page (JS)
- Contact form via Formspree (free tier available)
- SVG placeholder images included (no external image dependencies)
- Fully responsive (mobile, tablet, desktop)
- Google Fonts only external dependency
- Clean, commented HTML structure
- CSS custom properties (variables) for easy theming

---

## Pages Included

| File | Description |
|---|---|
| `index.html` | Home — Hero, About, Services, News, Careers, Contact CTA |
| `about.html` | About — Intro, Values, Team, Stats |
| `works.html` | Works — Filterable project grid |
| `services.html` | Services — Detailed list, Process, CTA |
| `news.html` | News — Full article list |
| `careers.html` | Careers — Perks, Open roles |
| `contact.html` | Contact — Split layout with enquiry form |

---

## File Structure

```
forma-template/
├── index.html
├── about.html
├── works.html
├── services.html
├── news.html
├── careers.html
├── contact.html
├── assets/
│   └── svg/
│       ├── work-01.svg
│       ├── work-02.svg
│       ├── work-03.svg
│       ├── work-04.svg
│       ├── work-05.svg
│       ├── work-06.svg
│       └── team-placeholder.svg
└── README.md
```

---

## Getting Started

### 1. Customise colours

All colours are defined as CSS custom properties in the `:root` block at the top of each HTML file:

```css
:root {
  --bg:     #F0EEE9;  /* Page background */
  --border: #D6D2CC;  /* Borders and dividers */
  --sub:    #8A8480;  /* Secondary text */
  --main:   #2C2A28;  /* Body text */
  --strong: #111010;  /* Headings and emphasis */
  --white:  #FDFCFB;  /* Card backgrounds */
}
```

Change these values to match your brand.

### 2. Replace placeholder images

SVG placeholders are located in `assets/svg/`. Replace them with your own images:

```html
<!-- Replace the src with your image path -->
<img src="assets/images/your-project.jpg" alt="Project name">
```

Recommended image sizes:
- Works (large, 21:9): 1400 × 600px
- Works (standard, 16:9): 800 × 450px
- Team photos (1:1): 600 × 600px

### 3. Set up the contact form

This template uses [Formspree](https://formspree.io) for form handling — no server required.

**Steps:**
1. Create a free account at [formspree.io](https://formspree.io)
2. Create a new form and copy your Form ID (e.g. `xpzgkrbd`)
3. Open `contact.html` and replace `YOUR_FORM_ID`:

```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

That's it. Form submissions will be sent to your email.

### 4. Update content

Find and replace the following placeholder content across all pages:

| Placeholder | Replace with |
|---|---|
| `Forma Studio` | Your studio / company name |
| `Forma.` | Your logo wordmark |
| `hello@formastudio.co` | Your email address |
| `London, United Kingdom` | Your location |
| `© 2026 Forma Studio` | Your copyright line |

---

## Typography

This template uses two Google Fonts:

- **DM Serif Display** — Display headings (serif, italic accents)
- **DM Sans** — Body text, UI elements (light weight 300)

Both are loaded from Google Fonts CDN via `<link>` in the `<head>` of each page.

---

## Browser Support

Tested and working in:
- Chrome 120+
- Firefox 120+
- Safari 17+
- Edge 120+

---

## Animations

All animations use native CSS and vanilla JavaScript — no third-party animation libraries required.

**Scroll reveal:** Elements with the `.reveal` class animate in when they enter the viewport using `IntersectionObserver`.

**Custom cursor:** Replaces the default browser cursor with a minimal dot + ring combination. Disabled automatically on touch devices (cursor is `auto` on mobile via media query).

**Hero animations:** CSS `@keyframes` with staggered `animation-delay`.

---

## Customisation Tips

**To change the marquee speed:**
```css
.marquee-track { animation: marquee 20s linear infinite; }
/* Decrease the value (e.g. 10s) to speed up */
```

**To disable the custom cursor:**
```css
body { cursor: auto; }
/* Also remove the .cursor and .cursor-ring elements from HTML */
```

**To add a new Works item:**
Copy an existing `.work-item` block in `works.html` and update the content. Use `.work-item.large` for full-width items.

---

## Credits

- Fonts: [DM Serif Display](https://fonts.google.com/specimen/DM+Serif+Display) + [DM Sans](https://fonts.google.com/specimen/DM+Sans) via Google Fonts
- Form handling: [Formspree](https://formspree.io)
- All other assets included in this template are original and royalty-free

---

## Support

If you have any questions or issues, please contact us via the ThemeForest support page. We respond to all enquiries within 24 hours.
