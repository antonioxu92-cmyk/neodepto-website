# Neodepto — Brand Design Guidelines for Web (HTML/CSS)

---

## CSS Custom Properties (Design Tokens)

```css
:root {
  /* Colors */
  --color-navy:       #0D1B2A;
  --color-teal:       #00C2A8;
  --color-slate:      #2D3E50;
  --color-green:      #1DDB8B;
  --color-offwhite:   #F5F7FA;
  --color-coolgray:   #8A9BB0;
  --color-charcoal:   #1E1E2E;
  --color-white:      #FFFFFF;

  /* Typography */
  --font-display:     'Space Grotesk', Arial, sans-serif;
  --font-body:        'DM Sans', Helvetica Neue, sans-serif;
  --font-data:        'Space Mono', Courier New, monospace;

  /* Font sizes */
  --text-hero:   56px;
  --text-h1:     40px;
  --text-h2:     32px;
  --text-h3:     24px;
  --text-body:   16px;
  --text-small:  13px;
  --text-data:   36px;

  /* Font weights */
  --weight-regular: 400;
  --weight-medium:  500;
  --weight-bold:    600;
  --weight-black:   700;

  /* Spacing */
  --space-xs:   4px;
  --space-sm:   8px;
  --space-md:   16px;
  --space-lg:   24px;
  --space-xl:   40px;
  --space-2xl:  64px;
  --space-3xl:  96px;

  /* Layout */
  --max-width:        1200px;
  --content-width:    800px;
  --radius-sm:        6px;
  --radius-md:        12px;
  --radius-lg:        20px;

  /* Transitions */
  --t-fast: 150ms ease;
  --t-base: 250ms ease;
}
```

---

## Google Fonts Import

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=DM+Sans:wght@400;500&family=Space+Mono:wght@400&display=swap" rel="stylesheet">
```

---

## Color Palette

| Token | Name | Hex | Usage |
|-------|------|-----|-------|
| `--color-navy` | Neodepto Navy | `#0D1B2A` | Dark backgrounds, hero, navbar, footer |
| `--color-teal` | Electric Teal | `#00C2A8` | CTAs, accent lines, key data — ONE per section |
| `--color-slate` | Urban Slate | `#2D3E50` | Cards, secondary sections |
| `--color-green` | Signal Green | `#1DDB8B` | Positive indicators, yield values |
| `--color-offwhite` | Off-White | `#F5F7FA` | Page background (light sections) |
| `--color-coolgray` | Cool Gray | `#8A9BB0` | Secondary text, captions, disclaimers |
| `--color-charcoal` | Charcoal | `#1E1E2E` | Body text on light backgrounds |
| `--color-white` | White | `#FFFFFF` | Cards, modals, content areas |

**Rules:**
- Dark sections (`--color-navy`): hero, navbar, footer, callouts
- Light sections (`--color-offwhite`): content, blog, FAQ
- Teal on exactly ONE element per section — never saturate
- Never use pure `#000000` as background or text

---

## Typography

| Role | Font | Weight | Size |
|------|------|--------|------|
| Hero headline | Space Grotesk | 700 | 56px |
| H1 | Space Grotesk | 700 | 40px |
| H2 | Space Grotesk | 600 | 32px |
| H3 | Space Grotesk | 600 | 24px |
| Body | DM Sans | 400 | 16px |
| Body medium | DM Sans | 500 | 16px |
| Data / KPI | Space Mono | 400 | 36px |
| Label / tag | Space Grotesk | 600 | 12px |
| Small / legal | DM Sans | 400 | 13px |

```css
h1, h2, h3, h4 {
  font-family: var(--font-display);
  line-height: 1.15;
}

p, li {
  font-family: var(--font-body);
  font-size: var(--text-body);
  line-height: 1.6;
  color: var(--color-charcoal);
}

.data-figure {
  font-family: var(--font-data);
  font-size: var(--text-data);
  color: var(--color-teal);
}
```

---

## Layout

```css
.container {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 var(--space-lg);
}

.content-narrow {
  max-width: var(--content-width);
  margin: 0 auto;
}

section { padding: var(--space-3xl) 0; }

.section--dark  { background: var(--color-navy);     color: var(--color-offwhite); }
.section--light { background: var(--color-offwhite); color: var(--color-charcoal); }
```

---

## Components

### Primary Button
```css
.btn-primary {
  display: inline-flex;
  align-items: center;
  gap: var(--space-sm);
  background: var(--color-teal);
  color: var(--color-navy);
  font-family: var(--font-display);
  font-size: 15px;
  font-weight: var(--weight-black);
  padding: 14px 28px;
  border-radius: var(--radius-sm);
  border: none;
  cursor: pointer;
  text-decoration: none;
  transition: opacity var(--t-fast);
}
.btn-primary:hover { opacity: 0.88; }
```

### Ghost Button
```css
.btn-ghost {
  display: inline-flex;
  align-items: center;
  background: transparent;
  color: var(--color-teal);
  font-family: var(--font-display);
  font-size: 15px;
  font-weight: var(--weight-black);
  padding: 13px 27px;
  border-radius: var(--radius-sm);
  border: 1.5px solid var(--color-teal);
  cursor: pointer;
  text-decoration: none;
  transition: background var(--t-fast), color var(--t-fast);
}
.btn-ghost:hover { background: var(--color-teal); color: var(--color-navy); }
```

### Data Card (KPI block)
```css
.card-data {
  background: var(--color-white);
  border-radius: var(--radius-md);
  padding: var(--space-xl);
  border-top: 3px solid var(--color-teal);
  box-shadow: 0 2px 16px rgba(0,0,0,0.06);
}
.card-data__figure {
  font-family: var(--font-data);
  font-size: 40px;
  color: var(--color-teal);
  display: block;
  margin-bottom: var(--space-sm);
}
.card-data__label {
  font-family: var(--font-display);
  font-size: 13px;
  font-weight: var(--weight-bold);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--color-coolgray);
}
```

### Content Card
```css
.card {
  background: var(--color-white);
  border-radius: var(--radius-md);
  padding: var(--space-xl);
  box-shadow: 0 2px 16px rgba(0,0,0,0.06);
  transition: transform var(--t-base), box-shadow var(--t-base);
}
.card:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 32px rgba(0,0,0,0.10);
}
```

### Teal Divider
```css
.divider-teal {
  width: 48px;
  height: 3px;
  background: var(--color-teal);
  border: none;
  margin: var(--space-md) 0;
}
```

### Tag / Pill
```css
.tag {
  display: inline-block;
  background: rgba(0,194,168,0.12);
  color: var(--color-teal);
  font-family: var(--font-display);
  font-size: 12px;
  font-weight: var(--weight-bold);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  padding: 4px 10px;
  border-radius: 100px;
}
```

### Eyebrow (label above headline)
```css
.eyebrow {
  font-family: var(--font-display);
  font-size: 12px;
  font-weight: var(--weight-bold);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--color-teal);
  display: block;
  margin-bottom: var(--space-sm);
}
```

---

## Navbar

```css
.navbar {
  background: var(--color-navy);
  padding: var(--space-md) var(--space-lg);
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: sticky;
  top: 0;
  z-index: 100;
  border-bottom: 1px solid rgba(0,194,168,0.2);
}
.navbar__logo {
  font-family: var(--font-display);
  font-size: 20px;
  font-weight: var(--weight-black);
  color: var(--color-offwhite);
  text-decoration: none;
  letter-spacing: -0.02em;
}
.navbar__link {
  font-family: var(--font-display);
  font-size: 14px;
  font-weight: var(--weight-medium);
  color: var(--color-coolgray);
  text-decoration: none;
  transition: color var(--t-fast);
}
.navbar__link:hover { color: var(--color-offwhite); }
```

---

## Footer

```css
.footer {
  background: var(--color-navy);
  color: var(--color-coolgray);
  padding: var(--space-3xl) 0 var(--space-xl);
  border-top: 1px solid rgba(0,194,168,0.15);
}
.footer__note {
  font-family: var(--font-data);
  font-size: 12px;
  color: var(--color-coolgray);
  letter-spacing: 0.04em;
}
```

---

## Section Templates

| Section | Background | Notes |
|---------|-----------|-------|
| Hero | `--color-navy` | Eyebrow + H1 (offwhite) + subhead (coolgray) + .btn-primary |
| Stats Row | `--color-slate` | 3–4 `.card-data` in a grid row |
| Content | `--color-offwhite` | Narrow width (800px), eyebrow + H2 + body |
| Feature Grid | `--color-white` | 3-col grid of `.card`, teal icon + H3 + paragraph |
| CTA Banner | `--color-navy` | Centered H2 + single `.btn-primary` |

---

## What the Site Should NOT Look Like

- ❌ Luxury real estate: marble textures, serif fonts, gold accents
- ❌ Generic agency: hero skyline photo with blue gradient overlay
- ❌ Over-designed: drop shadows everywhere, multiple competing accent colors
- ❌ Fonts: Lato, Raleway, Open Sans — generic startup aesthetic from 2015
- ❌ Animations that delay content — performance is part of the brand
- ❌ Full-width photos of buildings or happy families in front of a house