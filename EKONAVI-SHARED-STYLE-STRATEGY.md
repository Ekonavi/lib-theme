# Ekonavi Multi-App Shared Style System — Strategy Guide

> **Author:** CTO / Dev Team  
> **Date:** March 2026  
> **Stack:** React, Next.js, Tailwind CSS 4, shadcn/ui, pnpm, TypeScript  
> **Apps:** `app.ekonavi.com`, `cert.ekonavi.com`, `admin.ekonavi.com`, `faz.ekonavi.com`, + future services

---

## 1. The Problem

Ekonavi runs multiple web apps across subdomains, each with its own copy of CSS variables, theme definitions, Tailwind config, and shadcn component styles. This causes:

- **Style drift** — colors and spacing diverge across apps over time
- **Duplicated effort** — every new app re-implements the same theme CSS
- **Tailwind class collisions** — npm packages with pre-compiled CSS clash with consuming app styles
- **No single source of truth** — updating the brand (e.g., the Clara Goldenstein style refresh) requires touching every repo

The goal: **one canonical style package**, consumed by all apps, supporting the Ekonavi brand system (forest green + earthy brown themes, light/dark modes), fully compatible with shadcn/ui and Tailwind 4's CSS-first architecture.

---

## 2. Strategy Comparison — Top 5 Approaches

### Strategy A: Private NPM Package (CSS Tokens Only)

**How it works:** A standalone npm package (`@ekonavi/theme`) ships raw `.css` files containing CSS custom properties (design tokens), the `@theme inline` block for Tailwind 4, and optional utility classes. No compiled Tailwind output — consuming apps import the CSS and run their own Tailwind build, which picks up the variables.

**Package exports:**
```
@ekonavi/theme/tokens.css      → CSS variables (:root, .dark, .forest-light, .earthy-dark, etc.)
@ekonavi/theme/tailwind.css    → @theme inline block + @source directives
@ekonavi/theme/utilities.css   → shared custom utilities (scrollbar, radio-chip, etc.)
```

**Consumer usage:**
```css
/* app's globals.css */
@import "tailwindcss";
@import "tw-animate-css";
@import "@ekonavi/theme/tokens.css";
@import "@ekonavi/theme/tailwind.css";
@import "@ekonavi/theme/utilities.css";
```

**Pros:**
- Clean separation — tokens are pure CSS, no bundling issues
- Each app still owns its Tailwind build, so no class collisions
- Works with Tailwind 4's `@source` directive to scan components in node_modules
- Versioned with semver — apps can pin or upgrade independently
- Already fits the `@ekonavi/auth` and `@ekonavi/forms` pattern the team uses
- Easy to publish via GitHub Packages or npm with your existing CI

**Cons:**
- Requires `pnpm i` + version bump to propagate changes (not instant)
- Local development requires `pnpm link` or a tool like `yalc` for live iteration
- CSS-only — doesn't ship shared React components (would need a separate package)

**Best for:** Teams with separate repos that want controlled, versioned style updates.

---

### Strategy B: Git Submodule

**How it works:** A standalone Git repo (`ekonavi-theme`) is included as a submodule in each app repo. The consuming app's CSS imports files directly from the submodule directory path.

**Consumer usage:**
```css
@import "../../packages/ekonavi-theme/tokens.css";
@import "../../packages/ekonavi-theme/tailwind.css";
```

**Pros:**
- Instant file-level access — edit the theme and see changes immediately
- No build/publish step needed during development
- Developers can see exact diff of what changed in the submodule
- No npm registry dependency

**Cons:**
- Git submodules are notoriously error-prone (detached HEAD, forgotten updates, merge conflicts)
- Every developer must run `git submodule update --init --recursive` — new team members often forget
- No semver — easy to accidentally introduce breaking changes
- Path-based imports are fragile and vary across project structures
- CI/CD needs extra configuration to clone submodules
- Most tooling (VSCode, GitHub PRs) treats submodules as second-class

**Best for:** Small teams with 1–2 repos who want zero publish overhead and can tolerate git complexity.

---

### Strategy C: Monorepo (pnpm Workspaces / Turborepo)

**How it works:** All Ekonavi apps and the shared theme live in a single repository using pnpm workspaces. The theme is a `packages/theme` internal package. Apps reference it via `"@ekonavi/theme": "workspace:*"` in their `package.json`. pnpm symlinks the package automatically.

**Monorepo structure:**
```
ekonavi/
├── apps/
│   ├── app.ekonavi.com/
│   ├── cert.ekonavi.com/
│   ├── admin.ekonavi.com/
│   └── faz.ekonavi.com/
├── packages/
│   ├── theme/           ← design tokens, CSS, tailwind config
│   ├── ui/              ← shared shadcn components
│   ├── auth/            ← @ekonavi/auth
│   └── forms/           ← @ekonavi/forms
├── pnpm-workspace.yaml
└── turbo.json
```

**Pros:**
- **Zero publish friction** — `workspace:*` means all apps always use the latest
- **Atomic changes** — update theme + app code in a single commit/PR
- **Turborepo caching** — only rebuilds what changed
- shadcn/ui has an [official monorepo template](https://ui.shadcn.com/docs/monorepo) for exactly this pattern
- Tailwind 4 `@source` directives work naturally across workspace packages
- Shared TypeScript types, utilities, and components all benefit from the same structure

**Cons:**
- **Major migration** — all apps must move into one repo (significant upfront effort)
- Repo grows large over time; requires discipline around code organization
- CI/CD pipeline needs Turborepo or similar for efficient builds
- Not all team members may be comfortable with monorepo workflows
- External collaborators need access to the entire repo

**Best for:** Teams willing to consolidate repos and who want maximum velocity with shared code.

---

### Strategy D: NPM Package with Pre-compiled CSS + Components

**How it works:** Like Strategy A, but the package also ships pre-compiled Tailwind CSS and React components (buttons, cards, nav, etc.). Consuming apps import both the CSS and the components.

**Consumer usage:**
```tsx
import { Button, Card } from "@ekonavi/ui";
import "@ekonavi/ui/styles.css";
```

**Pros:**
- Apps get a full design system out of the box
- Ensures maximum visual consistency since components are centralized

**Cons:**
- **Tailwind class collisions** — the pre-compiled CSS from the package will overlap with the consuming app's Tailwind output, causing specificity and ordering bugs (this is the exact issue muad and Ishmael hit with the uploader component)
- Harder to customize — apps can't easily override component internals
- Bundle size increases since you ship duplicate Tailwind utilities
- Requires careful Tailwind `prefix` configuration (e.g., `ui:` prefix) to namespace classes, which is clunky

**Best for:** Design systems consumed by non-Tailwind apps, or when you need a fully self-contained widget library.

---

### Strategy E: Hybrid — NPM Token Package + shadcn Registry

**How it works:** Combines a lightweight NPM token package (Strategy A) with shadcn's component registry pattern. The tokens package ships CSS variables and Tailwind config. Shared components are distributed via a custom shadcn registry, so they're copied into each app (shadcn's philosophy) but styled by the shared tokens.

**Consumer setup:**
```json
// components.json in each app
{
  "registries": {
    "ekonavi": {
      "url": "https://ui.ekonavi.com/registry"
    }
  }
}
```
```bash
npx shadcn add ekonavi/button ekonavi/card
```

**Pros:**
- Components are owned by each app (no collision issues)
- Tokens ensure visual consistency across all apps
- Follows shadcn's intended architecture
- Apps can customize component behavior without forking

**Cons:**
- Requires maintaining a custom registry endpoint
- Component updates are manual per-app (re-run `shadcn add`)
- More infrastructure to set up and maintain
- Duplicated component code across repos

**Best for:** Teams heavily invested in shadcn who want token consistency but component flexibility.

---

## 3. Recommendation Matrix

| Factor | A: NPM Tokens | B: Git Sub | C: Monorepo | D: NPM+Compiled | E: Hybrid |
|---|---|---|---|---|---|
| **Setup effort** | Low | Low | High | Medium | Medium |
| **Style consistency** | ★★★★ | ★★★ | ★★★★★ | ★★★★★ | ★★★★ |
| **No class collisions** | ★★★★★ | ★★★★★ | ★★★★★ | ★★ | ★★★★★ |
| **Dev experience** | ★★★ | ★★ | ★★★★★ | ★★★ | ★★★ |
| **CI/CD simplicity** | ★★★★ | ★★ | ★★★ | ★★★★ | ★★★ |
| **Tailwind 4 native** | ★★★★★ | ★★★★ | ★★★★★ | ★★★ | ★★★★★ |
| **Team scalability** | ★★★★ | ★★ | ★★★★★ | ★★★ | ★★★★ |
| **Migration effort** | Low | Low | Very High | Medium | Medium |
| **Fits Ekonavi today** | ★★★★★ | ★★★ | ★★★ | ★★ | ★★★★ |

---

## 4. Our Recommendation: Strategy A (NPM Token Package)

**Why:** Given that Ekonavi already has separate repos per app, already uses private npm packages (`@ekonavi/auth`, `@ekonavi/forms`), and the team discussed this exact approach back in October 2025, Strategy A is the natural next step. It requires the least migration effort while solving the core problem.

**Future path:** Strategy A can evolve into Strategy C (monorepo) later if the team decides to consolidate. The token package structure stays the same — it just becomes a workspace package instead of a published npm package.

### Package Architecture: `@ekonavi/theme`

```
@ekonavi/theme/
├── src/
│   ├── tokens/
│   │   ├── colors.css          ← brand color palette (hex values from style guide)
│   │   ├── forest.css          ← .forest-light, .forest-dark theme vars
│   │   ├── earthy.css          ← .earthy-light, .earthy-dark theme vars
│   │   ├── typography.css      ← font families (Josefin Sans, Bryndan Write)
│   │   ├── spacing.css         ← shared spacing, radius, sizing
│   │   └── index.css           ← imports all tokens
│   ├── tailwind.css            ← @theme inline block mapping vars → Tailwind utilities
│   ├── utilities.css           ← shared utility classes (scrollbar, radio-chip, etc.)
│   ├── shadcn-base.css         ← shadcn @layer base rules
│   └── index.css               ← main entry: imports everything in correct order
├── package.json
├── README.md
└── CHANGELOG.md
```

### Key Files

**`src/index.css`** (main entry point):
```css
/* Design tokens (CSS variables) */
@import "./tokens/index.css";

/* Tailwind 4 theme integration */
@import "./tailwind.css";

/* shadcn base layer */
@import "./shadcn-base.css";

/* Shared utilities */
@import "./utilities.css";
```

**Consumer app `globals.css`**:
```css
@import "tailwindcss";
@import "tw-animate-css";
@import "@ekonavi/theme";
@import "@ekonavi/auth/styles";
@import "@ekonavi/forms/styles";

/* App-specific overrides below */
```

### Theme System (2 themes × 2 modes = 4 variants)

Derived from the Clara Goldenstein style guide:

| Theme | Light Class | Dark Class | Primary Colors |
|---|---|---|---|
| **Forest** | `.forest-light` | `.forest-dark` | `#2D502F` (deep green), `#A8C8B1` (sage), `#00634D` (teal) |
| **Earthy** | `.earthy-light` | `.earthy-dark` | `#E28509` (amber), `#9D4F14` (brown), `#FFDE59` (gold) |

Applied via a CSS class on `<html>` or `<body>`:
```html
<html class="forest-light">  <!-- or forest-dark, earthy-light, earthy-dark -->
```

Integrates with `next-themes` for automatic system preference detection.

---

## 5. Migration Checklist for Claude Code

When updating an existing Ekonavi app to use `@ekonavi/theme`, follow these steps:

### Step 1: Install the package
```bash
pnpm add @ekonavi/theme
```

### Step 2: Update the app's `globals.css`
- Remove all `:root` / `.dark` CSS variable definitions that are now in the theme package
- Remove all `@theme inline` blocks that are now in the theme package
- Remove all duplicated utility classes (scrollbar, radio-chip, etc.)
- Add `@import "@ekonavi/theme";` after the tailwindcss import
- Keep any app-specific overrides or additions below the import

### Step 3: Add `@source` directive
In the app's CSS, add a source directive so Tailwind 4 scans the theme package:
```css
@source '../node_modules/@ekonavi/theme';
```

### Step 4: Update `package.json`
Ensure `@ekonavi/theme` is in dependencies with a semver range:
```json
{
  "dependencies": {
    "@ekonavi/theme": "^1.0.0"
  }
}
```

### Step 5: Remove redundant files
- Delete any local `theme.css` or `tokens.css` that is now superseded
- Remove theme-related entries from any local `tailwind.config.ts` if present

### Step 6: Verify theme switching
- Confirm `forest-light`, `forest-dark`, `earthy-light`, `earthy-dark` classes work on `<html>`
- Confirm all shadcn components render correctly with both themes
- Confirm dark mode toggle works with `next-themes`

### Step 7: Test across apps
- Visual regression test: compare screenshots before/after migration
- Check that `@ekonavi/auth` and `@ekonavi/forms` styles still render correctly alongside the theme

---

## 6. Publishing Workflow

```bash
# In the @ekonavi/theme repo:
pnpm version patch   # or minor / major
pnpm publish         # publishes to npm (private)

# In consuming apps:
pnpm update @ekonavi/theme
```

For local development iteration, use:
```bash
# In the theme package directory:
pnpm link --global

# In the consuming app directory:
pnpm link --global @ekonavi/theme
```

Or use `yalc` for a more reliable local publishing workflow:
```bash
# In theme package:
yalc publish

# In consuming app:
yalc add @ekonavi/theme
```

---

## 7. Brand Color Reference (from Style Guide PDF)

| Swatch | Hex | Usage |
|---|---|---|
| Sage Green | `#A8C8B1` | Light backgrounds, forest theme base |
| Deep Green | `#2D502F` | Primary forest, headings |
| Amber | `#E28509` | Earthy theme primary, CTAs |
| Coral/Orange | `#FF914D` | Accents, highlights |
| Earth Brown | `#9D4F14` | Earthy theme secondary |
| Cream | `#EFEDE7` | Light earthy backgrounds |
| Dark Teal | `#00634D` | Forest accents, links |
| Gold | `#FFDE59` | Earthy accents, badges |
| White | `#FFFFFF` | Cards, surfaces |
| Dark Green BG | `#0D3D33` | Dark mode backgrounds |

**Typography:** Josefin Sans (body/UI), Bryndan Write (display/headings)

---

## 8. Decision Required

Choose which strategy the team will implement:

- **[A] NPM Token Package** ← recommended, lowest friction, fits current architecture
- **[B] Git Submodule** — simpler but fragile
- **[C] Monorepo** — best long-term but major migration
- **[D] NPM + Compiled CSS** — not recommended (collision issues)
- **[E] Hybrid NPM + shadcn Registry** — good but more infrastructure

Once a strategy is chosen, the next step is to build the actual `@ekonavi/theme` package with all the token files, publish it, and run the migration on each app.
