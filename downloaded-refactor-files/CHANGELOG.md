# Changelog

## [1.1.0] - 2026-03-06

### Changed
- **BREAKING:** Default import (`@ekonavi/theme`) is now pure CSS — no Tailwind dependency
- Removed `peerDependencies` on `tailwindcss` entirely
- `@theme inline` block moved to opt-in import: `@ekonavi/theme/tw4`
- `shadcn-base.css` and `utilities.css` are now opt-in imports (not bundled in default)
- Repo URL updated to `Ekonavi/lib-theme`

### Added
- `src/base.css` — pure CSS base element styles (body, headings, links) with no `@apply`
- Stacking layer system (`--layer-canvas` through `--layer-toast`) replacing ad-hoc z-index values
- Stacking layer migration instructions for Claude Code

### How to upgrade
Apps on TW4 that were using `@import "@ekonavi/theme"` now need to add the TW add-ons explicitly:
```css
@import "@ekonavi/theme";          /* still works — tokens + base */
@import "@ekonavi/theme/tw4";              /* NEW: opt-in */
@import "@ekonavi/theme/shadcn-base.css";  /* NEW: opt-in */
@import "@ekonavi/theme/utilities.css";    /* NEW: opt-in */
```

Apps on TW3 or no Tailwind: `@import "@ekonavi/theme"` just works, no changes needed.

## [1.0.0] - 2026-03-06

### Added
- Brand color palette from Ekonavi style guide (Clara Goldenstein refresh)
- Forest theme (light + dark modes) — green-dominant
- Earthy theme (light + dark modes) — brown/amber-dominant
- Extra themes preserved from existing codebase: Air, Sea, Midnight (light + dark)
- Typography tokens (Josefin Sans body, Bryndan Write display)
- Spacing, radius, sidebar, and z-index tokens
- Tailwind CSS 4 `@theme inline` integration
- shadcn/ui base layer styles
- Shared utility classes: scrollbar, radio chips, product grid, WCM overlay, mobile optimization
- Brand palette exposed as Tailwind utilities (`bg-eko-sage`, `text-eko-amber`, etc.)
- `@custom-variant dark` for Tailwind 4 dark mode
- Animation keyframes: `scaleUp`, `gradient-border`
- Full package exports for granular imports
- Claude Code migration instructions
