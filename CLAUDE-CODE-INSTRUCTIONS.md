# Claude Code: @ekonavi/theme Migration Instructions

> **Purpose:** This document is a set of instructions for Claude Code (or any AI coding assistant) to follow when migrating an existing Ekonavi app to use the shared `@ekonavi/theme` package.
>
> **How to use:** Provide this file as context when running Claude Code on any Ekonavi app repo that needs to adopt the shared theme system.

---

## Context

Ekonavi has migrated from per-app CSS variable definitions to a centralized `@ekonavi/theme` npm package. This package ships raw CSS files containing:
- Design tokens (CSS custom properties) for colors, typography, spacing
- Theme variants: `.forest-light`, `.forest-dark`, `.earthy-light`, `.earthy-dark` (+ extras: air, sea, midnight)
- A `@theme inline` block for Tailwind CSS 4 integration
- shadcn/ui base layer styles
- Shared utility classes (scrollbar, radio chips, product grid, WCM overlay)

**No compiled Tailwind CSS is included.** The consuming app runs its own Tailwind 4 build, which resolves the CSS variables into utility classes.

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

The **target structure** for the app's CSS file should be:

```css
/* ---- Framework imports ---- */
@import "tailwindcss";
@import "tw-animate-css";

/* ---- Shared theme (replaces local tokens/themes/utilities) ---- */
@import "@ekonavi/theme";

/* ---- Tell Tailwind 4 to scan theme package for class usage ---- */
@source '../node_modules/@ekonavi/theme';

/* ---- Other Ekonavi packages (if used) ---- */
@import "@ekonavi/auth/styles";
@import "@ekonavi/forms/styles";

/* ---- App-specific imports (e.g., cert.css, admin.css) ---- */
@import "./cert.css";  /* only if this file exists */

/* ---- App-specific overrides below ---- */
/* (any CSS that is unique to this app and NOT in the theme package) */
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

## Common Issues

### "Unknown CSS variable" warnings in VS Code
Change the CSS file's language mode from "CSS" to "Tailwind CSS" in VS Code to suppress `@theme`, `@source`, `@custom-variant` warnings.

### Theme not applying
Ensure the theme class (e.g., `forest-light`) is on the `<html>` element, not `<body>`. CSS custom properties inherit from the element they're defined on.

### Colors look wrong after migration
Check that there are no leftover `:root` blocks in the app's CSS that override the theme package variables. The app's CSS loads after the theme import, so any local `:root` definitions will win.

### Tailwind classes not generating for theme utilities
Add the `@source` directive pointing to the theme package in node_modules. Without this, Tailwind 4 won't know about class names used in the theme files.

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
| `1.0.0` | Initial release: forest + earthy themes, all tokens, utilities, shadcn base |
