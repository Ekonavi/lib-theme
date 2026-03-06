# @ekonavi/theme

Pure CSS design tokens and themes for all Ekonavi apps. **Zero framework dependency.**

## Overview

This package is **just CSS**. It ships CSS custom properties that cascade to all page elements. No build step, no Tailwind dependency, no compilation required.

It provides a single source of truth for:
- **Brand color palette** (greens, earths, neutrals)
- **Theme variants** (forest + earthy, each with light/dark modes)
- **Stacking layers** (managed z-index scale)
- **Typography & spacing tokens**
- **Base element styles** (body, headings, links)

Tailwind integration (v3 or v4) is **optional and separate**.

## Quick Start

### 1. Install

```bash
pnpm add @ekonavi/theme
```

### 2. Import in your app's CSS

```css
/* This is ALL you need. Pure CSS. Works with any framework, any Tailwind version, or no Tailwind. */
@import "@ekonavi/theme";
```

That's it. The CSS variables cascade to all elements on the page.

### 3. Apply a theme class

Add one of these classes to your `<html>` element:

| Class | Description |
|---|---|
| `forest-light` | Green dominant, light mode |
| `forest-dark` | Green dominant, dark mode |
| `earthy-light` | Brown/amber dominant, light mode |
| `earthy-dark` | Brown/amber dominant, dark mode |

```tsx
// Next.js example (App Router or Pages Router — doesn't matter)
<html className="forest-light">
  <body>{children}</body>
</html>
```

### 4. Optional: Tailwind add-ons

If your app uses Tailwind, you can opt into additional integrations:

```css
/* Your app's globals.css */
@import "tailwindcss";
@import "@ekonavi/theme";

/* ---- Pick what you need ---- */

/* TW4 only: maps CSS vars → Tailwind utility classes (bg-primary, text-foreground, etc.) */
@import "@ekonavi/theme/tw4";

/* Any TW version: shadcn @layer base rules */
@import "@ekonavi/theme/shadcn-base.css";

/* Any TW version: shared utility classes (@apply-based) */
@import "@ekonavi/theme/utilities.css";

/* TW4 only: tell Tailwind to scan the theme package */
@source '../node_modules/@ekonavi/theme';
```

### 5. Theme switching with next-themes

```tsx
import { ThemeProvider } from "next-themes";

// Map next-themes values to CSS classes
const themeMap = {
  "forest-light": "forest-light",
  "forest-dark": "forest-dark",
  "earthy-light": "earthy-light",
  "earthy-dark": "earthy-dark",
};

export function Providers({ children }) {
  return (
    <ThemeProvider
      attribute="class"
      themes={Object.keys(themeMap)}
      defaultTheme="forest-light"
    >
      {children}
    </ThemeProvider>
  );
}
```

## Available Exports

### Pure CSS (no Tailwind needed)

| Import Path | Contents |
|---|---|
| `@ekonavi/theme` | **Default** — all tokens + base element styles |
| `@ekonavi/theme/tokens` | All token files only (no base styles) |
| `@ekonavi/theme/tokens/colors` | Brand color palette only |
| `@ekonavi/theme/tokens/forest` | Forest theme vars only |
| `@ekonavi/theme/tokens/earthy` | Earthy theme vars only |
| `@ekonavi/theme/tokens/typography` | Font definitions only |
| `@ekonavi/theme/tokens/spacing` | Spacing, radius, stacking layers |
| `@ekonavi/theme/base` | Base element styles (body, headings, links) |
| `@ekonavi/theme/extras.css` | Air, Sea, Midnight themes |

### Tailwind add-ons (opt-in)

| Import Path | Requires | Contents |
|---|---|---|
| `@ekonavi/theme/tw4` | Tailwind 4 | `@theme inline` block + `@custom-variant dark` |
| `@ekonavi/theme/shadcn-base.css` | Any Tailwind | shadcn `@layer base` rules with `@apply` |
| `@ekonavi/theme/utilities.css` | Any Tailwind | Shared utility classes with `@apply` |

## Brand Palette Utilities

In addition to semantic colors (`bg-primary`, `text-foreground`, etc.), the theme exposes brand colors directly:

```html
<div class="bg-eko-sage text-eko-deep-green">Sage background</div>
<div class="bg-eko-amber text-white">Amber CTA</div>
<div class="border-eko-dark-teal">Teal border</div>
<div class="bg-eko-gold">Gold badge</div>
```

Available: `eko-sage`, `eko-deep-green`, `eko-dark-teal`, `eko-light-green`, `eko-dark-green-bg`, `eko-amber`, `eko-coral`, `eko-earth-brown`, `eko-cream`, `eko-gold`, `eko-warm-beige`

## Stacking Layers (z-index)

A managed z-index scale using CSS custom properties. Use via Tailwind arbitrary values:

```html
<div class="z-[var(--layer-modal)]">Dialog backdrop</div>
<div class="z-[var(--layer-modal-content)]">Dialog content</div>
<div class="z-[var(--layer-dropdown)]">Select menu</div>
```

| Layer | Value | Purpose |
|---|---|---|
| `--layer-canvas` | `0` | 3D canvas / background |
| `--layer-scene` | `10` | In-scene controls, absolute positioned UI |
| `--layer-hud` | `100` | Always-visible HUD: version badge, theme toggle |
| `--layer-sheet` | `200` | Sheet/drawer backdrops |
| `--layer-sheet-content` | `201` | Sheet/drawer content panels |
| `--layer-dropdown` | `300` | Select menus, dropdown menus |
| `--layer-modal` | `400` | Dialog/alert-dialog backdrop |
| `--layer-modal-content` | `401` | Dialog/alert-dialog content |
| `--layer-overlay` | `500` | Full-screen AR / SIMS / ATO overlays |
| `--layer-overlay-action` | `501` | Close buttons etc. inside overlays |
| `--layer-floating` | `600` | PIP windows, params widget, global loader |
| `--layer-debug` | `700` | Dev-only debug panels |
| `--layer-toast` | `2147483647` | Always on top (browser INT_MAX) |

**Rule:** Do not use hardcoded z-index values. Always reference `--layer-*` variables.

## Typography

Fonts are defined as CSS custom properties. Load them in your app:

```tsx
// Next.js app/layout.tsx
import { Josefin_Sans } from "next/font/google";

const josefin = Josefin_Sans({
  subsets: ["latin"],
  variable: "--font-josefin",
});

export default function RootLayout({ children }) {
  return (
    <html className={`forest-light ${josefin.variable}`}>
      <body>{children}</body>
    </html>
  );
}
```

## Fonts Reference

- **Body:** Josefin Sans (Google Fonts)
- **Display/Headings:** Bryndan Write (custom — load via `@font-face`)

## Local Development

When working on the theme package alongside an app:

```bash
# Option A: pnpm link
cd ekonavi-theme && pnpm link --global
cd ../your-app && pnpm link --global @ekonavi/theme

# Option B: yalc (more reliable)
cd ekonavi-theme && yalc publish
cd ../your-app && yalc add @ekonavi/theme
```

## File Structure

```
@ekonavi/theme/
├── src/
│   ├── tokens/                   ← PURE CSS (no framework)
│   │   ├── colors.css            ← brand palette (--eko-sage, --eko-amber, etc.)
│   │   ├── forest.css            ← .forest-light, .forest-dark
│   │   ├── earthy.css            ← .earthy-light, .earthy-dark
│   │   ├── extras.css            ← .air-*, .sea-*, .midnight-*
│   │   ├── typography.css        ← font families, sizes, weights
│   │   ├── spacing.css           ← radius, sidebar, stacking layers
│   │   └── index.css             ← imports all tokens
│   ├── base.css                  ← PURE CSS element styles (body, h1-h3, a)
│   ├── index.css                 ← DEFAULT ENTRY: tokens + base (pure CSS)
│   ├── tailwind.css              ← OPT-IN: @theme inline (Tailwind 4 only)
│   ├── shadcn-base.css           ← OPT-IN: @layer base with @apply (any TW)
│   └── utilities.css             ← OPT-IN: shared utility classes (any TW)
├── package.json
├── README.md
├── CLAUDE-CODE-INSTRUCTIONS.md
└── CHANGELOG.md
```
