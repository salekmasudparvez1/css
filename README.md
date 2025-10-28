# CSS Pro Mastery Guide – Full Documentation

Audience: Frontend engineers, UI/UX developers, and designers who want a practical, modern, and deep understanding of CSS—complete with examples, patterns, and production tips.

Conventions used:
- Short HTML scaffolds are shown inline for context.
- Prefer modern CSS (custom properties, cascade layers, container queries, logical properties).
- Progressive enhancement: adopt modern features with graceful fallbacks.

---

## 1) Introduction to CSS

### What is CSS and how it works
CSS (Cascading Style Sheets) describes how HTML is presented. The browser computes a final style for each element using:
1) Origin and importance: user-agent < author < user; `!important` increases priority
2) Cascade order: specificity > source order
3) Inheritance: some properties inherit (color), others don’t (margin)

Key phases:
- Parse HTML → DOM
- Parse CSS → CSSOM
- Combine → Render tree
- Layout → Paint → Composite

### CSS syntax, selectors, and declarations
- Rule: `selector { property: value; }`
- Multiple declarations in a block. Properties can accept keywords, numbers, lengths, colors, functions, etc.

```css
.card {
  color: #222;            /* inherits to descendants unless overridden */
  background: #fff;
  padding: 1rem;
  border-radius: 8px;
}
```

### Inline, internal, and external CSS
- Inline: `style` attribute; highest specificity, harder to maintain.
- Internal: `<style>` in HTML head; good for demos or scoped pages.
- External: `.css` files via `<link>`; best for caching and scale.

```html
<link rel="stylesheet" href="/assets/styles.css">
```

### CSS specificity and inheritance
- Specificity weight: inline (1,0,0,0) > ID (0,1,0,0) > class/attr/pseudo-class (0,0,1,0) > element/pseudo-element (0,0,0,1)
- Ties resolved by source order.
- Avoid over-reliance on `!important`.

Example resolution:
```html
<button class="btn primary" id="cta">Buy</button>
```
```css
button { color: gray; }                 /* 0,0,0,1 */
.btn.primary { color: blue; }           /* 0,0,2,0 */
#cta { color: green; }                  /* 0,1,0,0 → wins */
```

---

## 2) CSS Selectors (Advanced)

### Attribute selectors
```css
/* Basic */
a[target="_blank"] { text-decoration: underline dotted; }

/* Presence, prefix, suffix, substring, case-insensitive */
input[required] { outline: 2px solid var(--accent); }
a[href^="https://"] { color: green; }
a[href$=".pdf"]::after { content: " (PDF)"; }
a[href*="github"] { color: #24292e; }
a[href$=".jpg" i] { /* case-insensitive */ }
```

### Pseudo-classes and pseudo-elements
- Pseudo-classes: stateful selectors
```css
button:hover { transform: translateY(-1px); }
input:focus-visible { outline: 3px solid var(--focus); }
li:nth-child(2n) { background: #f8f9fa; }
form:has(input:invalid) .error { display: block; }
```
- Pseudo-elements: virtual elements
```css
h2::before { content: "§ "; color: var(--muted); }
p::first-line { font-variant: small-caps; }
li::marker { color: var(--accent); }
```

### Combinators and nesting
```css
/* Descendant, child, adjacent sibling, general sibling */
.card .title {}
.card > .title {}
.title + .subtitle {}
.title ~ .note {}
```

Modern CSS Nesting (widely supported):
```css
.card {
  padding: 1rem;
  & > .title { font-weight: 700; }
  &:hover { box-shadow: 0 10px 30px rgb(0 0 0 / 10%); }
}
```

### :is(), :where(), and :has()
- `:is()` groups alternatives without raising specificity beyond the most specific in the list.
- `:where()` like `:is()` but zero specificity; great for reducing specificity wars.
- `:has()` selects a parent if it contains a selector (parent selector).

```css
/* Target multiple headings consistently */
:is(h1, h2, h3, h4, h5, h6) { line-height: 1.25; }

/* Zero specificity helpers */
:where(.btn) { font: inherit; }

/* Parent styling based on child state */
.card:has(img[loading="lazy"]) { contain: content; }

/* Focus ring only if interactive child is focused */
.field:has(:focus-visible) { outline: 3px solid var(--focus); }
```

---

## 3) CSS Units and Values

### Absolute vs relative units
- Absolute: px, cm, in (rarely use non-px on screens)
- Relative: em (to element’s font-size), rem (to root), ch (0 width of "0"), ex, lh/rlh
- Viewport: vw, vh, vmin, vmax; modern dynamic: dvh, dvw, svh, lvh
- Container query units: cqw, cqh, cqi, cqb, cqmin, cqmax

### calc(), min(), max(), clamp()
```css
/* Fluid typography */
:root { --step: clamp(1rem, 0.9rem + 1vw, 1.5rem); }
h1 { font-size: clamp(1.75rem, 1.5rem + 2vw, 3rem); }

/* Layout with min/max */
.card { width: min(100%, 70ch); }

/* calc for precise spacing */
.sidebar { width: calc(300px + 2rem); }
```

---

## 4) Colors, Gradients, and Backgrounds

### Color systems
- Hex: `#000`, `#000000`, `#00000080` (with alpha)
- RGB/HSL with modern syntax: `rgb(0 0 0 / 0.6)`, `hsl(210 10% 23% / 0.8)`
- Wide-gamut: `lch()`, `oklch()` (modern browsers), `color(display-p3 ...)`
- Color utilities: `color-mix(in oklch, var(--brand) 80%, white)`

```css
:root {
  --brand: oklch(60% 0.15 265);
  --brand-weak: color-mix(in oklch, var(--brand) 70%, white);
}
```

### Gradients
```css
/* Linear, radial, conic, repeating */
.hero {
  background:
    radial-gradient(80% 50% at 30% 20%, rgb(255 255 255 / 0.2), transparent),
    linear-gradient(135deg, #6d5dfc, #46c2ff);
}
.repeating-stripes {
  background: repeating-linear-gradient(45deg, #eee 0 10px, #ddd 10px 20px);
}
```

### Background images, overlays, blend modes
```css
.card {
  background:
    linear-gradient(rgb(0 0 0 / 0.4), rgb(0 0 0 / 0.4)),
    url(/img/cover.jpg) center/cover no-repeat;
  background-blend-mode: multiply;
}
.overlay {
  mix-blend-mode: multiply; /* blend with underlying content */
}
```

---

## 5) Typography and Text Effects

### Font properties and variable fonts
```css
@font-face {
  font-family: "InterVar";
  src: url("/fonts/Inter-roman.var.woff2") format("woff2-variations");
  font-weight: 100 900;
  font-display: swap;
}

:root { --body: "InterVar", system-ui, sans-serif; }

body { font-family: var(--body); line-height: 1.6; }
h1 { font-weight: 700; }
.condensed { font-stretch: 80%; }
```

Variable font axes:
```css
h2 {
  font-variation-settings: "wght" 650, "slnt" -5;
}
```

OpenType features:
```css
.code {
  font-feature-settings: "ss01", "zero";
}
```

### Text shadows, wrapping, truncation
```css
.title {
  text-shadow: 0 1px 2px rgb(0 0 0 / 0.3);
}
.copy {
  hyphens: auto;
  overflow-wrap: anywhere; /* breaks long words */
}
.ellipsis {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
/* Multi-line clamp */
.clamp-3 {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

### Responsive typography
Use `clamp()` and `rem`:
```css
html { font-size: 100%; } /* Usually 16px */
h1 { font-size: clamp(1.75rem, 1.2rem + 2.5vw, 3.25rem); }
```

---

## 6) Box Model and Visual Formatting

### Margin, border, padding, box-sizing
```css
*,
*::before,
*::after { box-sizing: border-box; } /* predictable sizing */

.card {
  padding: 1rem;
  border: 1px solid #e5e7eb;
  margin-block: 1rem;
}
```
Margin collapsing: adjacent block margins collapse; avoid surprises using padding or `overflow: auto` on parents.

### Display properties
- block, inline (no width/height), inline-block, flex, grid, table, contents.
- `display: contents` participates in layout without generating a box (careful: accessibility implications).

### Positioning
```css
.wrapper { position: relative; }
.badge {
  position: absolute;
  top: 0.5rem; inset-inline-end: 0.5rem; /* logical property */
}
.sticky-nav { position: sticky; top: 0; z-index: 10; }
.fixed-cta { position: fixed; bottom: 1rem; right: 1rem; }
```

### Stacking context and z-index
New stacking contexts are created by:
- position with non-`auto` z-index
- `opacity < 1`
- `transform`, `filter`, `will-change`, `mix-blend-mode`
- `isolation: isolate`
- `position: fixed`, `contain`, etc.

```css
.modal { position: fixed; inset: 0; z-index: 1000; isolation: isolate; }
.card { transform: translateZ(0); /* creates stacking context */ }
```

---

## 7) Flexbox (Layout System)

### Flex container and flex items
```css
.nav {
  display: flex;
  gap: 1rem;
}
.nav > a { padding: 0.5rem 0.75rem; }
```

### Main axis and cross axis
- `flex-direction: row | column`
- Main axis aligns/justifies; cross axis aligns items.

### Alignment, spacing, wrapping
```css
.toolbar {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between; /* main axis */
  align-items: center;            /* cross axis */
  gap: 0.5rem 1rem;               /* row gap, column gap */
}
```

### Useful item controls
```css
/* Grow to fill */
.fill { flex: 1 1 auto; }

/* Fixed basis with no grow */
.fixed { flex: 0 0 200px; }

/* Push left/right using auto margins */
.spacer { margin-inline-start: auto; }
```

### Real-world layout examples
- Centering
```css
.center {
  display: flex;
  align-items: center;
  justify-content: center;
}
```
- Equal-height cards
```css
.cards {
  display: flex;
  gap: 1rem;
}
.card { flex: 1 1 12rem; }
```
- Sticky footer
```css
.page {
  min-block-size: 100dvb;
  display: flex;
  flex-direction: column;
}
main { flex: 1; }
```

Pitfalls:
- `flex-basis` overrides `width` when both present.
- Set `min-width: 0;` on flex children to allow shrinking/truncation.

```css
.flex-child { min-width: 0; } /* enables text truncation */
```

---

## 8) CSS Grid (Layout System)

### Grid container and grid items
```css
.grid {
  display: grid;
  gap: 1rem;
  grid-template-columns: repeat(12, 1fr);
}
```

### Template areas, fr units, repeat()
```css
.layout {
  display: grid;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
  grid-template-columns: 16rem 1fr;
  grid-template-rows: auto 1fr auto;
}
.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.footer { grid-area: footer; }
```

### Auto-placement and responsive grids
```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(12rem, 1fr));
  gap: 1rem;
}
```

Advanced:
- `minmax(min, max)`, `fit-content()`
- Subgrid (supported in modern Firefox, Chromium-based recent versions)
```css
.parent {
  display: grid;
  grid-template-columns: 1fr 2fr;
}
.child {
  display: grid;
  grid-template-columns: subgrid;
  grid-column: 1 / -1;
}
```

---

## 9) Responsive Design

### Media queries (mobile-first & desktop-first)
Mobile-first example:
```css
.card { padding: 1rem; }
@media (min-width: 48rem) {
  .card { padding: 1.5rem; }
}
```

Useful features:
```css
@media (hover: hover) and (pointer: fine) { /* desktop-like */ }
@media (prefers-reduced-motion: reduce) { * { animation: none !important; } }
```

### Breakpoints and fluid layouts
- Prefer content-driven breakpoints rather than device lists.
- Combine `clamp()` with media queries sparingly.

### Container queries and responsive images
Container queries:
```css
.article {
  container-type: inline-size;
  container-name: article;
}
@container article (min-width: 40rem) {
  .article .aside { float: inline-end; width: 40%; }
}
```

Container query units:
```css
.card { padding: 4cqi; } /* 4% of container inline size */
```

Responsive images:
```html
<img
  src="/img/hero-800.jpg"
  srcset="/img/hero-800.jpg 800w, /img/hero-1600.jpg 1600w"
  sizes="(min-width: 60rem) 50vw, 90vw"
  alt="Hero"
/>
```
Object fit and aspect ratio:
```css
.thumb {
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
```

Mobile viewport units:
- Use `dvh/dvw` for dynamic viewport on mobile to avoid browser UI jumps.
```css
.hero { min-block-size: 100dvh; }
```

---

## 10) CSS Transitions and Animations

### Transitions
```css
.button {
  transition: transform 150ms ease, box-shadow 150ms ease;
}
.button:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgb(0 0 0 / 0.2);
}
```

### Keyframes and animation timing
```css
@keyframes float {
  from { transform: translateY(0); }
  to   { transform: translateY(-6px); }
}
.floating {
  animation: float 2s ease-in-out infinite alternate;
}
```
Use `cubic-bezier()` for custom easing.

### CSS transforms
```css
.card:hover {
  transform: translateY(-4px) scale(1.01) rotate(-0.25deg);
}
```

### Parallax and hover animations
Parallax-like effect (no JS):
```css
.scene { perspective: 800px; }
.layer {
  transform: translateZ(var(--z, 0)) scale(calc(1 + (var(--z, 0) * 0.001)));
  will-change: transform; /* use sparingly */
}
```

Performance tip: Animate opacity and transform for compositor-friendly animations; avoid layout-triggering animations (width/height/left/top) when possible.

---

## 11) CSS Architecture & Best Practices

### BEM (Block-Element-Modifier)
```css
/* Block: card; Element: __title; Modifier: --featured */
.card {}
.card__title {}
.card--featured {}
```
Benefits: predictable naming, low specificity, composable.

### DRY CSS (Don’t Repeat Yourself)
- Extract repeated values as custom properties
- Use utility classes and compose via class attributes

```css
:root { --radius: 12px; --space: 1rem; }
.u-rounded { border-radius: var(--radius); }
.u-pad { padding: var(--space); }
```

### CSS variables and custom properties
- Cascade-aware theme tokens
```css
:root {
  --bg: #fff; --fg: #111; --brand: #6d5dfc; --space-1: 0.5rem; --space-2: 1rem;
}
[data-theme="dark"] {
  --bg: #0b0b0f; --fg: #f2f3f7; --brand: #8da0ff;
}
body { background: var(--bg); color: var(--fg); }
```
Fallbacks:
```css
.button { color: var(--button-fg, var(--fg)); }
```

### Organizing large projects
- Layer your CSS for predictable cascade
```css
@layer reset, base, components, utilities;

@layer reset { /* normalize/reboot */ }
@layer base { /* typography, tokens */ }
@layer components { /* cards, modals */ }
@layer utilities { /* helpers like .u-hidden */ }
```

- File structure
  - tokens.css, base.css, components/*.css, utilities.css, pages/*.css
- Linting: stylelint, naming conventions, dead code checks

---

## 12) Modern CSS Tools & Techniques

### CSS preprocessors (Sass, Less)
- Sass features: variables, nesting, mixins, extends, loops
```scss
$brand: #6d5dfc;
@mixin btn { padding: 0.5rem 0.75rem; border-radius: 999px; }
.btn { @include btn; background: $brand; }
```

### PostCSS and Autoprefixer
- Autoprefixer for vendor prefixes
- PostCSS plugins for future syntax, minification, media query packing

### Utility-first approach (Tailwind conceptually)
- Pros: speed, consistency, small diffs
- Cons: semantic drift, learning curve, class churn
- Hybrid approach: utilities + components + variables

### CSS nesting and scoping
- Native Nesting (shown above)
- @scope for local cascade control:
```css
@scope (.dialog) {
  :scope { display: grid; gap: 1rem; }
  .title { font-weight: 700; }
}
```
- Shadow DOM for true encapsulation (Web Components)
- CSS Modules for build-time scoping

---

## 13) Advanced Topics

### CSS performance optimization
- Prefer transform/opacity animations
- Use `content-visibility: auto;` to skip rendering offscreen content
- Use `contain: content` or `contain: layout paint size` for isolation
- Minimize large blurs, heavy box-shadows, and filters
```css
.card { content-visibility: auto; contain-intrinsic-size: 300px 200px; }
```

### Accessibility and contrast
- Maintain color contrast ≥ 4.5:1 (normal text)
- Use `:focus-visible` for accessible focus rings
```css
a:focus-visible { outline: 3px solid var(--brand); outline-offset: 3px; }
```
- Respect high contrast modes:
```css
@media (forced-colors: active) {
  .btn { border: 1px solid ButtonText; background: ButtonFace; }
}
```
- `accent-color` to theme form controls
```css
input[type="checkbox"] { accent-color: var(--brand); }
```

### Dark mode and theming
```css
@media (prefers-color-scheme: dark) {
  :root { --bg: #0b0b0f; --fg: #f2f3f7; }
}
```
Manual toggle: `[data-theme="dark"]` pattern (see earlier).

### Motion design principles
- Prefer subtle scale/opacity
- Use consistent durations and easings
- Respect `prefers-reduced-motion`
```css
@media (prefers-reduced-motion: reduce) {
  * { animation-duration: 0.001ms !important; animation-iteration-count: 1 !important; transition-duration: 0.001ms !important; }
}
```

---

## 14) Real-world Projects

### Portfolio layout
```html
<section class="portfolio grid">
  <article class="hero card">...</article>
  <article class="project card">...</article>
  <article class="project card">...</article>
</section>
```
```css
.portfolio {
  --gap: 1rem;
  display: grid;
  gap: var(--gap);
  grid-template-columns: repeat(auto-fit, minmax(18rem, 1fr));
}
.card { padding: 1rem; border: 1px solid #e5e7eb; border-radius: 12px; }
.hero { grid-column: 1 / -1; min-block-size: 14rem; }
```

### Dashboard UI
```html
<div class="dashboard">
  <header class="dash__header">...</header>
  <aside class="dash__nav">...</aside>
  <main class="dash__main">
    <section class="panel">...</section>
    <section class="panel">...</section>
  </main>
  <footer class="dash__footer">...</footer>
</div>
```
```css
.dashboard {
  display: grid;
  grid-template:
    "header header" auto
    "nav    main" 1fr
    "footer footer" auto
    / 18rem 1fr;
  min-block-size: 100dvh;
  gap: 1rem;
}
.dash__header { grid-area: header; }
.dash__nav { grid-area: nav; position: sticky; top: 0; align-self: start; }
.dash__main { grid-area: main; display: grid; grid-template-columns: repeat(auto-fill, minmax(20rem, 1fr)); gap: 1rem; }
.dash__footer { grid-area: footer; }
.panel { background: var(--bg); border: 1px solid #e5e7eb; border-radius: 12px; padding: 1rem; }
```

### Animated landing page
```html
<header class="hero">
  <h1>Build faster</h1>
  <p class="lead">Ship delightful UI with modern CSS.</p>
  <a class="btn" href="#">Get started</a>
</header>
```
```css
.hero {
  display: grid; place-content: center; gap: 1rem;
  min-block-size: 100dvh;
  background:
    radial-gradient(60% 40% at 20% 20%, rgb(255 255 255 / 0.08), transparent),
    linear-gradient(135deg, #6d5dfc, #46c2ff);
  color: white;
  text-align: center;
}
.hero h1 { font-size: clamp(2rem, 1.5rem + 3vw, 4rem); }
.hero .btn {
  display: inline-block; padding: 0.75rem 1rem; border-radius: 999px;
  background: white; color: #1e293b; transform: translateY(0);
  transition: transform .2s ease, box-shadow .2s ease;
}
.hero .btn:hover { transform: translateY(-3px); box-shadow: 0 10px 25px rgb(0 0 0 / .2); }
```

### Printable certificate or PDF-ready design
```html
<article class="certificate">...</article>
```
```css
@media print {
  @page { size: A4 portrait; margin: 12mm; }
  .certificate {
    border: 2pt solid black; padding: 12mm; page-break-inside: avoid;
    print-color-adjust: exact; -webkit-print-color-adjust: exact;
  }
  a::after { content: " (" attr(href) ")"; } /* show URLs in print */
}
```

---

## 15) CSS Interview & Pro Tips

### Common questions & tricky topics
- Explain the cascade order (origin, importance, specificity, source order).
- Difference between `display: none` and `visibility: hidden`.
- How do stacking contexts work, and what creates them?
- Flex vs Grid: when to use each?
- How does `:has()` enable parent selection?
- Margin collapsing rules and how to prevent them.

### Debugging CSS
- Use DevTools: inspect computed styles, box model, layout overlay.
- Toggle individual properties to isolate issues.
- Add `outline: 1px solid red` to visualize boxes (never rely solely on `border` for debugging).
- Create minimal reproducible examples.

### Browser dev tools
- Grid and Flex overlays
- Performance panel for paint/layout costs
- Animations panel for keyframe timelines
- Emulate media features: prefers-reduced-motion, color schemes, viewport sizes

### Maintaining professional CSS standards
- Adopt tokens, layers, and naming conventions
- Keep specificity low; prefer `.class` over `#id`, avoid deep selector chains
- Use custom properties for theming and consistency
- Prefer container queries over global breakpoints for components
- Lint, test, and document your CSS
- Progressive enhancement with `@supports`
```css
@supports (container-type: inline-size) {
  /* enhanced responsive component */
}
```

---

## Bonus: Copy-ready Component Patterns

### Accessible button
```html
<button class="btn">Submit</button>
```
```css
.btn {
  --bg: var(--brand, #6d5dfc);
  --fg: white;
  padding: .625rem 1rem; border-radius: .75rem; border: 0;
  background: var(--bg); color: var(--fg);
  font: inherit; line-height: 1;
  transition: transform .15s ease, box-shadow .15s ease, background .15s;
}
.btn:hover { transform: translateY(-2px); box-shadow: 0 8px 16px rgb(0 0 0 / .2); }
.btn:active { transform: translateY(0); box-shadow: none; }
.btn:focus-visible { outline: 3px solid white; outline-offset: 2px; }
@media (prefers-reduced-motion: reduce) {
  .btn { transition: none; }
}
```

### Card with media
```html
<article class="media-card">
  <img src="/img/pic.jpg" alt="" class="media-card__img">
  <div class="media-card__body">
    <h3 class="media-card__title">Title</h3>
    <p>Text...</p>
  </div>
</article>
```
```css
.media-card {
  display: grid;
  grid-template-columns: 5rem 1fr;
  gap: 1rem;
  align-items: center;
  padding: 1rem;
  border: 1px solid #e5e7eb; border-radius: 12px;
}
.media-card__img { width: 5rem; aspect-ratio: 1; object-fit: cover; border-radius: 8px; }
@container (min-width: 32rem) {
  .media-card { grid-template-columns: 8rem 1fr; }
}
```

### App shell (flex + sticky header)
```html
<div class="app">
  <header class="app__bar">...</header>
  <main class="app__main">...</main>
</div>
```
```css
.app { min-block-size: 100dvh; display: flex; flex-direction: column; }
.app__bar { position: sticky; top: 0; background: var(--bg); z-index: 100; }
.app__main { flex: 1; }
```

---

## Checklist for Production CSS

- Use `@layer` to structure cascade: reset → base → components → utilities.
- Keep specificity low; avoid `!important`.
- Prefer component-level responsiveness with container queries.
- Use `clamp()` for fluid typography and spacing.
- Animate `transform` and `opacity` only.
- Respect `prefers-reduced-motion` and `prefers-color-scheme`.
- Use `content-visibility` and `contain` for performance.
- Test in multiple browsers, devices, and accessibility modes.
- Lint and bundle with PostCSS + Autoprefixer.

Build well-structured, accessible, and performant UI with confidence.
