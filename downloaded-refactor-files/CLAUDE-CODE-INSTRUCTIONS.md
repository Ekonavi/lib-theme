# Claude Code: @ekonavi/theme Migration Instructions

> **Purpose:** This document is a set of instructions for Claude Code (or any AI coding assistant) to follow when migrating an existing Ekonavi app to use the shared `@ekonavi/theme` package.
>
> **How to use:** Provide this file as context when running Claude Code on any Ekonavi app repo that needs to adopt the shared theme system.

---

## Context

Ekonavi uses a centralized `@ekonavi/theme` npm package for design tokens. **The default import is pure CSS** — it ships CSS custom properties that cascade to all page elements with zero framework dependency.

What the default `@ekonavi/theme` import provides (pure CSS, no Tailwind):
- Design tokens (CSS custom properties) for colors, typography, spacing, stacking layers
- Theme variants: `.forest-light`, `.forest-dark`, `.earthy-light`, `.earthy-dark` (+ extras: air, sea, midnight)
- Base element styles (body background/color, heading sizes, link cursor)

What is available as **opt-in add-ons** (require Tailwind):
- `@ekonavi/theme/tw4` — `@theme inline` block mapping CSS vars to Tailwind 4 utility classes
- `@ekonavi/theme/shadcn-base.css` — shadcn `@layer base` rules (any Tailwind version)
- `@ekonavi/theme/utilities.css` — shared utility classes using `@apply` (any Tailwind version)

**There is no `peerDependency` on Tailwind.** The package works with TW3, TW4, or no Tailwind at all.

---

## Step-by-Step Migration

### Step 1: Install the package

```bash
pnpm add @ekonavi/theme
```

### Step 2: Identify the app's main CSS file

Common locations:
- `src/index.css`
- `src/globals.css`
- `app/globals.css`
- `src/styles/globals.css`

### Step 3: Restructure the CSS file

The **target structure** depends on the app's Tailwind version:

**Any app (pure CSS, no Tailwind required):**

```css
/* Tokens + base styles cascade to all elements */
@import "@ekonavi/theme";

/* App-specific styles below */
```

**App using Tailwind 4 + shadcn (e.g., App Router):**

```css
/* ---- Framework imports ---- */
@import "tailwindcss";
@import "tw-animate-css";

/* ---- Pure CSS tokens + base ---- */
@import "@ekonavi/theme";

/* ---- TW4 add-on: maps vars → utility classes ---- */
@import "@ekonavi/theme/tw4";

/* ---- TW add-ons: shadcn base + shared utilities ---- */
@import "@ekonavi/theme/shadcn-base.css";
@import "@ekonavi/theme/utilities.css";

/* ---- Tell Tailwind 4 to scan theme package ---- */
@source '../node_modules/@ekonavi/theme';

/* ---- Other Ekonavi packages (if used) ---- */
@import "@ekonavi/auth/styles";
@import "@ekonavi/forms/styles";

/* ---- App-specific imports ---- */
@import "./cert.css";  /* only if this file exists */
```

**App using Tailwind 3 (e.g., Pages Router):**

```css
/* ---- Framework imports ---- */
@tailwind base;
@tailwind components;
@tailwind utilities;

/* ---- Pure CSS tokens + base ---- */
@import "@ekonavi/theme";

/* ---- TW add-ons (compatible with TW3) ---- */
@import "@ekonavi/theme/shadcn-base.css";
@import "@ekonavi/theme/utilities.css";

/* DO NOT import @ekonavi/theme/tw4 — that uses TW4-only directives */

/* ---- App-specific styles below ---- */
```

### Step 4: Remove duplicated content from the app's CSS

**Remove the following blocks** that are now provided by `@ekonavi/theme`:

1. **`:root` blocks** defining `--radius`, `--header-height`, `--footer-height`, `--color-*` variables → now in `tokens/colors.css` and `tokens/spacing.css`

2. **Theme class blocks** (`.forest-light`, `.forest-dark`, `.earthy-light`, `.earthy-dark`, `.air-light`, `.air-dark`, `.sea-light`, `.sea-dark`, `.midnight-light`, `.midnight-dark`) → now in `tokens/forest.css`, `tokens/earthy.css`, `tokens/extras.css`

3. **`@theme` or `@theme inline` blocks** mapping `--color-*` variables → now in `tailwind.css`

4. **`@custom-variant dark`** directive → now in `tailwind.css`

5. **`@layer base` blocks** with `* { border-color }`, `body { background-color; color }`, heading styles → now in `shadcn-base.css`

6. **Utility classes**: `.placeholder`, `.no-scrollbar`, `.thin-scrollbar`, `.med-scrollbar`, `.leve-border-bottom-*`, `.mobile-optimized`, `.no-tap-highlight`, `.text-justify-center` → now in `utilities.css`

7. **Radio chip styles**: `.radio-group-with-icons`, `.radio-chip`, `.radio-chip-selected`, `.radio-option-icon`, `.radio-option-label`, `.radio-item-container` selectors → now in `utilities.css`

8. **Product grid styles**: `.product-grid`, `.grid-images`, `.grid-details`, etc. → now in `utilities.css`

9. **WCM overlay**: `.wcm-overlay` → now in `utilities.css`

10. **Animation keyframes**: `scaleUp`, `gradient-border` → now in `tailwind.css`

11. **Hardcoded z-index values**: Replace all hardcoded `z-index` values (e.g., `z-50`, `z-[999]`, `z-[9999]`) with the stacking layer variables:
    - `z-50` → `z-[var(--layer-dropdown)]`
    - `z-[999]` or `z-[9999]` → use the appropriate `--layer-*` variable
    - Search for `z-index:` and `z-[` in the codebase and map each to the correct layer
    - Reference the layer scale: canvas(0) → scene(10) → hud(100) → sheet(200/201) → dropdown(300) → modal(400/401) → overlay(500/501) → floating(600) → debug(700) → toast(INT_MAX)

### Step 5: Keep app-specific CSS

**DO NOT remove** CSS that is specific to the app and not in the theme package. Examples:
- App-specific component overrides
- Page-specific layout rules
- Local `@import "./cert.css"` or similar app-specific stylesheets
- Custom `@source` directives pointing to app-local directories

### Step 6: Verify the `<html>` element has a theme class

Check the app's root layout (e.g., `app/layout.tsx`, `src/App.tsx`, `index.html`) and ensure the `<html>` element has one of these classes:
- `forest-light` (default for most Ekonavi apps)
- `forest-dark`
- `earthy-light`
- `earthy-dark`

If the app uses `next-themes`, verify the theme provider is configured with the correct theme names.

### Step 7: Verify `@source` directive

If the app uses any shadcn components or classes from `@ekonavi/theme`, ensure the CSS has:

```css
@source '../node_modules/@ekonavi/theme';
```

This tells Tailwind 4 to scan the theme package files for utility class usage.

### Step 8: Test

1. Run `pnpm dev` and verify the app renders correctly
2. Check all 4 theme variants visually (forest-light, forest-dark, earthy-light, earthy-dark)
3. Verify shadcn components (Button, Card, Dialog, etc.) use correct colors
4. Verify charts use the correct `chart-1` through `chart-5` colors
5. Verify custom utilities work (scrollbar, radio chips, product grid)
6. Check mobile view for `mobile-optimized` class behavior

---

## Z-Index / Stacking Layer Migration

This is a **separate pass** that should be run on every Ekonavi app after the theme import migration is complete. The goal is to eliminate all hardcoded `z-index` values and replace them with `--layer-*` CSS custom properties from `@ekonavi/theme`.

### Why

Hardcoded z-index values across apps cause stacking bugs — a modal in one app uses `z-50`, a dropdown in another uses `z-[999]`, a toast uses `z-[9999]`. There is no shared contract. The `--layer-*` system defines a single ascending scale that all apps share.

### The Layer Scale

```
--layer-canvas:           0       3D canvas / background
--layer-scene:            10      in-scene controls, absolute positioned UI
--layer-hud:              100     always-visible HUD chrome: version badge, theme toggle
--layer-sheet:            200     sheet/drawer backdrops
--layer-sheet-content:    201     sheet/drawer content panels
--layer-dropdown:         300     select menus, dropdown menus
--layer-modal:            400     dialog/alert-dialog backdrop
--layer-modal-content:    401     dialog/alert-dialog content
--layer-overlay:          500     full-screen AR / SIMS / ATO overlays
--layer-overlay-action:   501     close buttons etc. inside overlays
--layer-floating:         600     PIP windows, params widget, global loader
--layer-debug:            700     dev-only debug panels
--layer-toast:            2147483647  always on top — browser INT_MAX
```

### Step-by-Step

#### 1. Search for all z-index usage in the codebase

Run these searches across the entire app repo (`.tsx`, `.ts`, `.css`, `.jsx`, `.html`):

```bash
# Tailwind arbitrary z-index classes
grep -rn 'z-\[' --include='*.tsx' --include='*.ts' --include='*.jsx' --include='*.css' .

# Tailwind preset z-index classes (z-0, z-10, z-20, z-30, z-40, z-50)
grep -rn 'z-[0-9]' --include='*.tsx' --include='*.ts' --include='*.jsx' --include='*.css' .

# Inline style z-index
grep -rn 'z-index' --include='*.tsx' --include='*.ts' --include='*.jsx' --include='*.css' .

# zIndex in JS/TS objects (e.g., style={{ zIndex: 999 }})
grep -rn 'zIndex' --include='*.tsx' --include='*.ts' --include='*.jsx' .
```

#### 2. Map each occurrence to the correct layer

Use the component's purpose to decide which layer it belongs to:

| What you find | What it probably is | Replace with |
|---|---|---|
| `z-0` | Background / canvas | `z-[var(--layer-canvas)]` |
| `z-10` on positioned UI inside a scene | Scene controls | `z-[var(--layer-scene)]` |
| `z-10`, `z-20` on a fixed header/nav | HUD chrome | `z-[var(--layer-hud)]` |
| `z-40`, `z-50` on a Sheet/Drawer backdrop | Sheet | `z-[var(--layer-sheet)]` |
| `z-50` on a Sheet/Drawer content panel | Sheet content | `z-[var(--layer-sheet-content)]` |
| `z-50` on a Select, DropdownMenu, Popover | Dropdown | `z-[var(--layer-dropdown)]` |
| `z-50` on a Dialog/AlertDialog overlay | Modal backdrop | `z-[var(--layer-modal)]` |
| `z-50` on Dialog content | Modal content | `z-[var(--layer-modal-content)]` |
| `z-[999]`, `z-[9999]` on a fullscreen overlay | Overlay | `z-[var(--layer-overlay)]` |
| `z-[999]` on close/action buttons in overlays | Overlay action | `z-[var(--layer-overlay-action)]` |
| `z-[9999]` on a loader or floating widget | Floating | `z-[var(--layer-floating)]` |
| `z-[99999]`, `z-[999999]` on toasts | Toast | `z-[var(--layer-toast)]` |
| `zIndex: 50` in inline styles | Same logic — check component purpose | `zIndex: 'var(--layer-dropdown)'` |

#### 3. Handle shadcn components

shadcn/ui components ship with hardcoded `z-50` in several places. These need updating:

```bash
# Find shadcn z-index usage
grep -rn 'z-50' src/components/ui/ .
```

Common shadcn components that use `z-50`:

| Component file | Default `z-50` maps to |
|---|---|
| `dialog.tsx` (DialogOverlay) | `z-[var(--layer-modal)]` |
| `dialog.tsx` (DialogContent) | `z-[var(--layer-modal-content)]` |
| `alert-dialog.tsx` (overlay) | `z-[var(--layer-modal)]` |
| `alert-dialog.tsx` (content) | `z-[var(--layer-modal-content)]` |
| `sheet.tsx` (SheetOverlay) | `z-[var(--layer-sheet)]` |
| `sheet.tsx` (SheetContent) | `z-[var(--layer-sheet-content)]` |
| `dropdown-menu.tsx` (content) | `z-[var(--layer-dropdown)]` |
| `select.tsx` (content) | `z-[var(--layer-dropdown)]` |
| `popover.tsx` (content) | `z-[var(--layer-dropdown)]` |
| `tooltip.tsx` (content) | `z-[var(--layer-dropdown)]` |
| `context-menu.tsx` (content) | `z-[var(--layer-dropdown)]` |
| `menubar.tsx` (content) | `z-[var(--layer-dropdown)]` |
| `navigation-menu.tsx` | `z-[var(--layer-dropdown)]` |
| `sonner` / toast provider | `z-[var(--layer-toast)]` |
| `drawer.tsx` (overlay) | `z-[var(--layer-sheet)]` |
| `drawer.tsx` (content) | `z-[var(--layer-sheet-content)]` |

#### 4. Handle inline styles in TypeScript/JSX

For `style={{ zIndex: N }}` patterns, replace with the CSS variable:

```tsx
// Before
<div style={{ zIndex: 9999 }}>

// After
<div style={{ zIndex: 'var(--layer-floating)' }}>
```

For cases where the z-index is used in JS logic (arithmetic, comparisons), keep the numeric value but reference the layer constant via a shared helper:

```ts
// If you need numeric values in JS, read from CSS:
const getLayer = (name: string) =>
  parseInt(getComputedStyle(document.documentElement).getPropertyValue(`--layer-${name}`));
```

#### 5. Handle CSS files

For raw CSS `z-index` declarations:

```css
/* Before */
.my-overlay {
  z-index: 9999;
}

/* After */
.my-overlay {
  z-index: var(--layer-overlay);
}
```

#### 6. Verify stacking order

After migration, manually test these scenarios:
- Open a Sheet → open a Dropdown inside it → dropdown should appear above sheet
- Open a Modal → it should appear above everything except toasts
- Trigger a toast → it should appear above modals
- Open the WalletConnect modal → should appear on top of everything (uses `--layer-toast`)
- Check the theme toggle / HUD elements stay visible during sheet/modal opens

#### 7. Rules for new code

Add these rules to the app's contribution guidelines:
- **NEVER** use hardcoded z-index values (`z-50`, `z-[999]`, `z-index: 100`)
- **ALWAYS** use `z-[var(--layer-*)]` in Tailwind classes
- **ALWAYS** use `var(--layer-*)` in CSS files
- If you need a new layer, add it to `@ekonavi/theme` — do not create local z-index values
- Backdrop and content pairs use consecutive values (e.g., `--layer-modal: 400` / `--layer-modal-content: 401`)

---

## Common Issues

### "Unknown CSS variable" warnings in VS Code
Change the CSS file's language mode from "CSS" to "Tailwind CSS" in VS Code to suppress `@theme`, `@source`, `@custom-variant` warnings.

### Theme not applying
Ensure the theme class (e.g., `forest-light`) is on the `<html>` element, not `<body>`. CSS custom properties inherit from the element they're defined on.

### Colors look wrong after migration
Check that there are no leftover `:root` blocks in the app's CSS that override the theme package variables. The app's CSS loads after the theme import, so any local `:root` definitions will win.

### Tailwind classes not generating for theme utilities
Add the `@source` directive pointing to the theme package in node_modules. Without this, Tailwind 4 won't know about class names used in the theme files.

### Dropdown appears behind a modal / stacking is wrong
Check that both elements use `--layer-*` variables and not hardcoded values. A `z-50` and a `z-[var(--layer-modal)]` (400) will conflict. Both must use the layer system. Run `grep -rn 'z-50\|z-\[' src/` to find remaining hardcoded values.

---

## Apps to Migrate

- [ ] `faz.ekonavi.com` (marketplace) — currently has the most complete theme in `index.css`
- [ ] `cert.ekonavi.com` (certification) — uses `@ekonavi/auth`, needs cert.css preserved
- [ ] `admin.ekonavi.com` (back office) — uses sidebar tokens
- [ ] `app.ekonavi.com` (front office) — uses product grid, WCM overlay
- [ ] Any future Ekonavi app

---

## Package Version History

| Version | Changes |
|---|---|
| `1.1.0` | Pure CSS default (no TW peer dep), TW4 as opt-in, stacking layers, base.css |
| `1.0.0` | Initial release: forest + earthy themes, all tokens, utilities, shadcn base |
