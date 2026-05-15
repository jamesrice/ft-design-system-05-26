---
name: Fiction Tribe Design System
description: Design system reference for Fiction Tribe derived from fictiontribe.com.
version: 1.0.0
category: design-system
generated_at: 2026-05-15T16:44:23.300Z
source_run: https://ft-designspec.vercel.app/run/oXOLASS1
---

# Fiction Tribe Design System Skill

This skill teaches an LLM rendering pipeline (Claude artifacts, Cursor, shadcn-style codegen) how to build UI in the **Fiction Tribe** visual language.

## Files

- `DESIGN.md` — Canonical nine-section design spec with tokens, components, and a renderer-ready token map.
- `tokens.css` — Drop-in CSS custom properties (HSL triples) matching the DESIGN.md Renderer Token Map.
- `fonts.css` — Google Font `@import` and family aliases.
- `tailwind.preset.js` — Tailwind preset wiring `hsl(var(--token))` into `theme.extend`.
- `tokens/*.json` — Machine-readable color, typography, and spacing tokens.

## Usage with shadcn / Tailwind

1. Copy `tokens.css` and import it once at the root of the app.
2. Copy `fonts.css` and import it (or merge its `@import` line into the app's global CSS).
3. Add `tailwind.preset.js` to `presets: [require('./tailwind.preset.js')]` in `tailwind.config.ts`.
4. Use shadcn-style classes throughout the codebase: `bg-primary`, `text-primary-foreground`, `focus-visible:ring-ring`, `bg-destructive`, etc.

## Usage with Claude artifacts

Paste the contents of `DESIGN.md` and `tokens.css` into the Claude artifact prompt. Claude will render UI that conforms to the brand language and renderer-ready token map.
