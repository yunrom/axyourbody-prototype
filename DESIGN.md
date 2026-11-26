---
name: Ethereal Craft
colors:
  surface: '#121315'
  surface-dim: '#121315'
  surface-bright: '#38393a'
  surface-container-lowest: '#0d0e0f'
  surface-container-low: '#1b1c1d'
  surface-container: '#1f2021'
  surface-container-high: '#292a2b'
  surface-container-highest: '#343536'
  on-surface: '#e3e2e3'
  on-surface-variant: '#c8c7be'
  inverse-surface: '#e3e2e3'
  inverse-on-surface: '#303032'
  outline: '#929189'
  outline-variant: '#474740'
  surface-tint: '#c9c6c0'
  primary: '#ffffff'
  on-primary: '#31312c'
  primary-container: '#e5e2db'
  on-primary-container: '#65645f'
  inverse-primary: '#5f5e59'
  secondary: '#c7c6ca'
  on-secondary: '#2f3034'
  secondary-container: '#46464a'
  on-secondary-container: '#b5b4b9'
  tertiary: '#ffffff'
  on-tertiary: '#482904'
  tertiary-container: '#ffdcbd'
  on-tertiary-container: '#845c32'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e5e2db'
  primary-fixed-dim: '#c9c6c0'
  on-primary-fixed: '#1c1c18'
  on-primary-fixed-variant: '#474742'
  secondary-fixed: '#e3e2e6'
  secondary-fixed-dim: '#c7c6ca'
  on-secondary-fixed: '#1b1b1f'
  on-secondary-fixed-variant: '#46464a'
  tertiary-fixed: '#ffdcbd'
  tertiary-fixed-dim: '#f0bd8b'
  on-tertiary-fixed: '#2c1600'
  on-tertiary-fixed-variant: '#623f18'
  background: '#121315'
  on-background: '#e3e2e3'
  surface-variant: '#343536'
typography:
  headline-xl:
    fontFamily: Newsreader
    fontSize: 56px
    fontWeight: '400'
    lineHeight: 64px
    letterSpacing: -0.03em
  headline-xl-mobile:
    fontFamily: Newsreader
    fontSize: 36px
    fontWeight: '400'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Newsreader
    fontSize: 40px
    fontWeight: '400'
    lineHeight: 48px
    letterSpacing: -0.025em
  headline-lg-mobile:
    fontFamily: Newsreader
    fontSize: 28px
    fontWeight: '400'
    lineHeight: 36px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.02em
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 26px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 26px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 22px
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 13px
    fontWeight: '600'
    lineHeight: 18px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  gutter: 1.5rem
  margin: 2rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.75rem
  space-xl: 3rem
---

## Brand & Style

This design system embodies an ethereal, hyper-crafted digital aesthetic where high-end editorial sophistication meets cutting-edge SaaS utility. It creates a serene, focused atmosphere through deep abyss blacks, luminous pearl reflections, and warm champagne/rose atmospheric undertones. 

The mood shifts fluidly between deep, celestial focus (midnight dark mode for tool surfaces) and warm, airy clarity (cream and radiant dusk gradients for storytelling moments). The aesthetic rejects generic flat minimalism in favor of dimensional tactile elegance: iridescent glass orbs, hairline borders with subtle metallic sheens, pill capsules, and high-contrast editorial typography paired with razor-sharp geometric grotesk body text.

## Colors

The palette is anchored by deep void neutrals (`#08090A` to `#16181C`), balanced with luminescent alabaster whites (`#F4F1EA`), iridescent pearl tones (`#E2E8F0`), and warm ambient golden-peach accents (`#D4A373` and `#E07A5F`) evoking dusk light over mountains.

- **Primary (`#F4F1EA`)**: High-contrast editorial titles, primary button text, and luminous foreground markers.
- **Secondary (`#121316`)**: Rich, tinted container surfaces providing optical depth without harsh pitch blacks.
- **Tertiary (`#D4A373`)**: Warm ambient highlights, focus rings, delicate glowing halos, and status badging.
- **Neutral (`#08090A`)**: Grounding foundation for canvas backgrounds and deep dimensional recesses.

Functional accents (such as teal status badges `#2DD4BF` and crisp crimson accents) are applied sparingly at high saturation against dark glass backdrops.

## Typography

The typographical identity relies on an intentional tension between classical literary serifs and sleek modern grotesk letterforms:
- **Headlines**: Set in Newsreader with tight negative tracking, conveying editorial gravitas and deliberate craftsmanship. Italics are reserved for poetic emphasis within phrases (e.g., *designed* or *organize*).
- **Body & Structural Elements**: Set in Plus Jakarta Sans for crystal-clear readability across dense SaaS boards, floating workspace panes, and feature lists.
- **Labels & Micro-data**: Set in JetBrains Mono or tracked-out small caps to introduce a subtle precision-engineered instrument feel.

## Layout & Spacing

The layout operates on a flexible 12-column grid balanced by expansive vertical negative space (80px to 140px section spacing) that lets ambient lighting and floating 3D glass elements breathe.

- **Desktop (>= 1200px)**: 12-column grid with a max content container of 1280px, 24px gutters, and 32px to 64px horizontal margins.
- **Tablet (768px - 1199px)**: 8-column layout with 20px gutters and 24px margins. Heavy card grids reflow to 2-column or stacked carousels.
- **Mobile (< 768px)**: 4-column layout with 16px gutters and 16px outer margin. Spacing scales tighten by ~35% vertically, and interactive pill-nav bars anchor to the top or bottom viewport edges.

## Elevation & Depth

Visual hierarchy is constructed through luminous tonal layering and glassmorphic depth rather than heavy physical drop shadows:

- **Level 0 (Canvas Base)**: Deep black or sunset atmospheric gradient canvas (`#08090A`).
- **Level 1 (Card & Drawer Layer)**: Translucent surface container (`rgba(22, 24, 28, 0.75)`) with `backdrop-filter: blur(24px)` and a crisp 1px perimeter border (`rgba(255, 255, 255, 0.08)`).
- **Level 2 (Hover & Interactive Overlays)**: `rgba(32, 35, 42, 0.85)` surface with faint top-edge highlight (`linear-gradient(180deg, rgba(255,255,255,0.12) 0%, rgba(255,255,255,0.02) 100%)`) and an ambient diffuse glow (`box-shadow: 0 20px 40px -15px rgba(0, 0, 0, 0.6)`).
- **Level 3 (Floating Orbs & Popovers)**: High-gloss iridescent reflections with inner refraction rings (`box-shadow: inset 0 1px 1px rgba(255, 255, 255, 0.6), 0 30px 60px -12px rgba(0, 0, 0, 0.75)`).

## Shapes

The design system employs a soft, pill-shaped silhouette hierarchy (`roundedness: 3`). 
- Primary CTA buttons, badge pills, and floating navigation bars use full stadium/pill borders (`9999px` or `rounded-full`).
- Content cards, dashboard modules, and interactive list cards use soft geometric curves (`16px` to `24px`), avoiding harsh boxy corners while preserving the structure required for data visualization.
- Micro-elements such as checkboxes and tooltips follow an `8px` corner radius.

## Components

### Buttons
- **Primary**: Full pill radius (`rounded-full`), solid light alabaster fill (`#F4F1EA`), dark typography (`#08090A`), with a delicate inner ambient bevel and subtle outward glow on hover.
- **Secondary / Ghost Pill**: Pill radius with semi-transparent obsidian fill (`rgba(255, 255, 255, 0.05)`), 1px border (`rgba(255, 255, 255, 0.12)`), white text, and backdrop blur.

### Cards & Kanban Containers
- Dark glass containers (`#111215` at 85% opacity) with 16px corner radii.
- Fine hairline header dividers (`rgba(255, 255, 255, 0.06)`).
- Status tags embedded as micro-pills with glowing status dots (e.g., emerald, amber, sky blue).

### Input Fields & Search Bars
- Recessed pill or 12px rounded rects with deep slate backgrounds (`#0D0E11`).
- Inset border `1px solid rgba(255, 255, 255, 0.08)`, transitioning to an ambient tertiary glow (`#D4A373` at 40% blur) upon focus.
- Monospace keyboard shortcut badges (`Cmd + K`) nestled inside the right edge.

### Floating Dock / Navigation
- Fixed pill capsule centered horizontally with translucent acrylic glass fill (`rgba(14, 15, 18, 0.8)`), 12px padding, and miniature segmented icon controls.

### Badges & Chips
- Compact pills with `4px` vertical padding, `10px` horizontal padding, fine typography (`label-sm`), and muted background washes (`rgba(255, 255, 255, 0.06)`).