# Design System of Fiction Tribe

## 1. Visual Theme & Atmosphere

Fiction Tribe presents a high-contrast, bold, and modern aesthetic that prioritizes creative impact and rapid execution. The visual language is defined by a "dark-first" philosophy, utilizing deep black backgrounds to make white typography and brand-specific interactive elements pop. The atmosphere is professional yet provocative, designed for a creative agency that values speed, precision, and "cool shit."

The system relies on a restrained color palette, where whitespace is replaced by deep blacks and high-contrast white text, creating a gallery-like experience for portfolio work. Typography is treated as a primary design element, with bold weights and sharp, technical sans-serifs providing a sense of engineering-grade reliability.

**Key Characteristics:**
- **Canvas:** Deep black backgrounds (`#000`) for immersive, high-contrast viewing.
- **Typography:** Technical and editorial mix using `Inter` for UI and `IBM Plex Mono` for technical labels.
- **Motion:** Subtle, high-performance transitions with `will-change: transform` and `transition: fill .25s ease`.
- **Shape:** Sharp, utilitarian geometry with minimal rounding, favoring precision over softness.
- **Elevation:** Minimalist depth, relying on contrast rather than heavy drop shadows.
- **Brand Accent:** High-visibility white (`#FFFFFF`) for primary text and interactive borders.

## 2. Color Palette & Roles

### Primary
- **Background** (`#000`): The primary canvas color for all full-screen layouts.
- **Foreground** (`#FFFFFF`): Primary text and icon color.

### Interactive
- **Interactive Border** (`#FFFFFF`): Used for button outlines and active states.
- **Focus Ring** (`rgb(59 130 246 / .5)`): Standard focus indicator for accessibility.

### Neutral Scale
- **Neutral 200** (`#e5e7eb`): Default border color for structural elements.
- **Neutral 400** (`#9ca3af`): Placeholder and secondary text color.

### Surface & Borders
- **Divider** (`#e5e7eb`): Used for structural separators.

### Semantic States
- **Success** (`#22C55E`): Positive feedback and confirmation states. (derived)
- **Warning** (`#F59E0B`): Cautionary states and soft warnings. (derived)
- **Error / Destructive** (`#EF4444`): Destructive actions and validation errors. (derived)
- **Info** (`#3B82F6`): Neutral informational messaging. (derived)

## 3. Typography Rules

### Font Family
- **Primary**: `Inter`, with fallbacks: `ui-sans-serif, system-ui, sans-serif`.
- **Monospace**: `IBM Plex Mono`, with fallbacks: `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`.
- **Editorial**: `PT Serif`, used for specific editorial accents.

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Display Hero | Inter | 48px (3.00rem) | 800 | 1.1 | normal | Marketing headlines |
| Section Heading | Inter | 32px (2.00rem) | 700 | 1.2 | normal | Section titles |
| Body | Inter | 16px (1.00rem) | 500 | 1.5 | normal | General content |
| Button | Inter | 14px (0.875rem) | 500 | 1.2 | normal | UI controls |
| Mono Label | IBM Plex Mono | 12px (0.75rem) | 500 | 1.0 | normal | Technical metadata |

## 4. Component Stylings

### Buttons
- **Primary** (Sharp-cornered rectangle): Bordered style with white stroke.
  - Default: transparent background, `#FFFFFF` border, `#FFFFFF` text.
  - Hover: background `#FFFFFF`, text `#000000`.
  - Focus: ring `2px` `rgb(59 130 246 / .5)` offset `2px`.
  - Active: scale `0.97`.
  - Disabled: opacity `0.5`.

```tailwind
inline-flex items-center justify-center
border border-[hsl(var(--foreground))] text-[hsl(var(--foreground))]
rounded-none px-6 py-3
hover:bg-[hsl(var(--foreground))] hover:text-[hsl(var(--background))]
focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[hsl(var(--ring))]
disabled:opacity-50
```

### Cards
- **Visual shape**: Sharp-cornered rectangle, border `1px` `#e5e7eb`.
  - Default: background transparent, border `#e5e7eb`.
  - Hover: border `#FFFFFF`.

```tailwind
border border-[hsl(var(--border))] rounded-none p-6
hover:border-[hsl(var(--foreground))] transition-colors
```

### Inputs
- **Visual shape**: Sharp-cornered rectangle, `1px` border.
  - Default: transparent background, border `#e5e7eb`, text `#FFFFFF`.
  - Focus: ring `2px` `rgb(59 130 246 / .5)`.

```tailwind
bg-transparent border border-[hsl(var(--border))] rounded-none px-4 py-2
focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[hsl(var(--ring))]
```

### Navigation
- **Visual shape**: Minimalist text links.
  - Default: `#FFFFFF` text.
  - Hover: opacity `0.7`.

```tailwind
inline-flex items-center gap-4
text-[hsl(var(--foreground))] hover:opacity-70 transition-opacity
```

## 5. Layout Principles

### Spacing System
- Base unit: 8px
- Scale: 4px, 8px, 12px, 16px, 24px, 32px, 48px, 64px, 96px.

### Grid & Container
- Max width: 1280px.
- Grid: 12-column fluid grid.

### Whitespace Philosophy
- High-tension whitespace; sections are clearly demarcated by large vertical gaps (64px+) to allow content to breathe against the black background.

### Border Radius Scale
- None: 0px (Primary UI).
- Small: 2px.
- Medium: 4px.

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (Level 0) | No shadow | Page background |
| Ambient (Level 1) | `0 4px 6px -1px rgba(0,0,0,0.1)` | Cards, interactive elements |
| Deep (Level 2) | `0 20px 25px -5px rgba(0,0,0,0.2)` | Modals, overlays |

**Shadow Philosophy**: Shadows are used sparingly. We prefer high-contrast borders over heavy shadows to maintain the "Fiction Tribe" technical, sharp aesthetic.

## 7. Do's and Don'ts

### Do
- Use pure white (`#FFFFFF`) for all primary text.
- Use sharp corners (`0px`) for all UI components.
- Maintain high contrast between background and content.
- Use `IBM Plex Mono` for technical data or labels.

### Don't
- Don't use rounded corners on buttons or cards.
- Don't use light gray backgrounds; stick to `#000`.
- Don't use drop shadows for decorative purposes.
- Don't use low-contrast text colors.

## 8. Responsive Behavior

### Breakpoints
| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | < 768px | Nav collapses to menu toggle, single-column grid. |
| Tablet | 768px | Multi-column grid enabled. |
| Desktop | > 1024px | Full 12-column grid, expanded navigation. |

### Touch Targets
- Minimum 44px height for all interactive elements.

## 9. Agent Prompt Guide

### Quick Color Reference
- Primary CTA: White (`#FFFFFF`)
- Background: Black (`#000`)
- Border: Neutral 200 (`#e5e7eb`)
- Focus Ring: Blue (`rgb(59 130 246 / .5)`)

### Renderer Token Map

```css
:root {
  --background: 0 0% 0%;
  --foreground: 0 0% 100%;
  --primary: 0 0% 100%;
  --primary-foreground: 0 0% 0%;
  --secondary: 0 0% 10%;
  --secondary-foreground: 0 0% 100%;
  --accent: 0 0% 100%;
  --accent-foreground: 0 0% 0%;
  --muted: 0 0% 15%;
  --muted-foreground: 0 0% 60%;
  --border: 0 0% 20%;
  --input: 0 0% 20%;
  --ring: 217 91% 60%;
  --destructive: 0 84% 60%;
  --destructive-foreground: 0 0% 100%;
  --success: 142 71% 45%; /* derived */
  --warning: 38 92% 50%;  /* derived */
  --info: 217 91% 60%;    /* derived */
  --radius: 0px;
}
```

### Example Component Prompts
- "Create a hero section with a black background. Headline in Inter, 48px, weight 800, white color."
- "Design a card with a 1px white border, sharp corners, and white text."
- "Create a primary button: transparent background, 1px white border, white text, sharp corners."

### Iteration Guide
1. Ensure all `border-radius` values are set to `0px`.
2. Use `Inter` for all body and heading text.
3. Use `IBM Plex Mono` for small labels or technical metadata.
4. Maintain high contrast; text must be white on black.
5. Use sharp, 1px borders for all interactive elements.

### Implementation Warnings
- The system uses sharp corners (`0px`) as a brand standard; do not use `rounded-md` or similar utilities.
- Focus ring color is derived from standard Tailwind blue to ensure accessibility, as the brand palette is monochromatic.
- No conflicts detected.

## Appendix: Google Font Closest Matches
- Substitution note: Original "Inter`" -> Recommended closest Google Font "Inter" (web-safe fallback for implementation).
- Substitution note: Original "IBM Plex Mono`" -> Recommended closest Google Font "IBM Plex Mono" (web-safe fallback for implementation).
- Substitution note: Original "PT Serif`" -> Recommended closest Google Font "PT Serif" (web-safe fallback for implementation).
