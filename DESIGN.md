---
name: Serene Ceylon Editorial
colors:
  surface: '#f6fbf5'
  surface-dim: '#d7dbd6'
  surface-bright: '#f6fbf5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f5ef'
  surface-container: '#ebefea'
  surface-container-high: '#e5e9e4'
  surface-container-highest: '#dfe4de'
  on-surface: '#181d1a'
  on-surface-variant: '#414845'
  inverse-surface: '#2c322e'
  inverse-on-surface: '#edf2ed'
  outline: '#717974'
  outline-variant: '#c0c8c3'
  surface-tint: '#3c6658'
  primary: '#00241a'
  on-primary: '#ffffff'
  primary-container: '#0d3b2e'
  on-primary-container: '#79a694'
  inverse-primary: '#a3d0be'
  secondary: '#296a4e'
  on-secondary: '#ffffff'
  secondary-container: '#aef1cd'
  on-secondary-container: '#307054'
  tertiary: '#321800'
  on-tertiary: '#ffffff'
  tertiary-container: '#502a00'
  on-tertiary-container: '#df8726'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#beedd9'
  primary-fixed-dim: '#a3d0be'
  on-primary-fixed: '#002117'
  on-primary-fixed-variant: '#234e40'
  secondary-fixed: '#aef1cd'
  secondary-fixed-dim: '#93d4b2'
  on-secondary-fixed: '#002114'
  on-secondary-fixed-variant: '#075137'
  tertiary-fixed: '#ffdcc0'
  tertiary-fixed-dim: '#ffb877'
  on-tertiary-fixed: '#2d1600'
  on-tertiary-fixed-variant: '#6b3b00'
  background: '#f6fbf5'
  on-background: '#181d1a'
  surface-variant: '#dfe4de'
typography:
  display-hero:
    fontFamily: EB Garamond
    fontSize: 56px
    fontWeight: '400'
    lineHeight: 64px
    letterSpacing: -0.02em
  display-hero-mobile:
    fontFamily: EB Garamond
    fontSize: 36px
    fontWeight: '400'
    lineHeight: 42px
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: EB Garamond
    fontSize: 40px
    fontWeight: '400'
    lineHeight: 48px
    letterSpacing: -0.015em
  headline-lg-mobile:
    fontFamily: EB Garamond
    fontSize: 28px
    fontWeight: '400'
    lineHeight: 34px
  headline-md:
    fontFamily: EB Garamond
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
  headline-md-mobile:
    fontFamily: EB Garamond
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 30px
  headline-sm:
    fontFamily: EB Garamond
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Manrope
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Manrope
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 20px
  label-lg:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.02em
  label-md:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.04em
  label-sm:
    fontFamily: Manrope
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 14px
    letterSpacing: 0.08em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-desktop: 2.5rem
  margin: 1.25rem
  margin-tablet: 2.5rem
  margin-desktop: 5rem
  space-xs: 0.375rem
  space-sm: 0.75rem
  space-md: 1.25rem
  space-lg: 2.25rem
  space-xl: 3.5rem
---

## Brand & Style

This design system translates bespoke Sri Lankan private journeys into a tactile digital presence. It caters to high-net-worth experiential travelers seeking private safari estates, tea valley bungalows, and secluded coastal sanctuaries. 

The aesthetic is grounded in **Refined Editorial Hospitality**: generous white space, curated magazine pacing, and pillowy, organic card forms. The interface rejects frenetic booking patterns in favor of calm, immersive storytelling. Translucent frosted glass treatments evoke coastal ocean mists and highland dew, balancing archival luxury with contemporary utility.

## Colors

The palette draws directly from the Sri Lankan biosphere:

- **Primary (`#0D3B2E`)**: Sinharaja deep canopy green. Anchors structural navigation, primary action buttons, key banners, and critical highlights.
- **Secondary (`#1B5E43`)**: Wet-zone palm green. Serves as interactive hover states, badges, supportive iconography, and secondary indicators.
- **Tertiary (`#E08726`)**: Warm southern sunset amber. Used sparingly for curated seasonal ribbons, star ratings, conversion accents, and curated status markers.
- **Neutral (`#181D1A`)**: Deep Ceylon tea charcoal. Provides high-contrast editorial legibility without the harshness of pure black.
- **Canvases & Surfaces**: Backgrounds default to a soft coconut cream (`#FBFBFA`), paired with floating pure white (`#FFFFFF`) containers to maintain warmth and tactile depth.

## Typography

The type scale combines **EB Garamond** and **Manrope**:

- **Headlines (EB Garamond)**: Bestows historical gravitas and literary elegance reminiscent of heritage estate journals. Italics are reserved for sensory highlights and curated pull quotes.
- **Body & Labels (Manrope)**: Ensures structural clarity, geometric consistency, and open legibility across flight itineraries, schedules, and booking matrices.
- **Rhythm & Hierarchy**: Generous leading in display sizes prevents high-contrast serifs from colliding, maintaining an unhurried, magazine-like cadence across all screen widths.

## Layout & Spacing

The layout is built upon an adaptive 12-column system, expanding to a maximum canvas constraint of `1440px`:

- **Mobile (< 768px)**: 4 columns, `margin` of `1.25rem`, with continuous vertical scroll and full-width card presentations.
- **Tablet (768px – 1024px)**: 8 columns, `margin-tablet` of `2.5rem`, using asymmetric 5/3 content-to-aside divisions.
- **Desktop (> 1024px)**: 12 columns with `margin-desktop` of `5rem` and `gutter-desktop` of `2.5rem`. Wide borders cultivate visual air, framing hero landscapes like print spreads.

Component padding relies strictly on the `space-*` tokens, prioritizing expansive vertical breathing room (`space-lg` and `space-xl`) around editorial passages and itinerary milestones.

## Elevation & Depth

Visual hierarchy uses warm, ambient diffusion inspired by soft tropical sunlight, avoiding cold grey drop shadows:

- **Surface Base**: Flat coconut cream (`#FBFBFA`) grounds main section containers.
- **Raised Surfaces (Cards & Carousels)**: Pure white (`#FFFFFF`) with a dual shadow: `0 8px 24px -4px rgba(13, 59, 46, 0.06), 0 2px 6px rgba(13, 59, 46, 0.03)`. The rainforest green undertone retains warmth.
- **Floating Overlays & Glass Consoles (Booking Widgets)**: Translucent white (`rgba(255, 255, 255, 0.88)`) combined with a `16px` backdrop blur, a fine hairline border of `rgba(13, 59, 46, 0.08)`, and an elevated shadow: `0 20px 40px -8px rgba(13, 59, 46, 0.12)`.

## Shapes

The interface embraces a pillowed, organic aesthetic via level `3` roundedness:

- **Buttons, Badges, and Search Inputs**: Fully pill-shaped (`9999px`) to invite touch and reinforce relaxed luxury.
- **Cards and Itinerary Pods**: Formed with `rounded-lg` (`2rem`) on secondary modules and `rounded-xl` (`3rem`) on featured editorial showcase containers.
- **Media Containers**: Large photography masks adopt smooth, pebble-like radii (`3rem`), echoing eroded coastal boulders and tea valley landscapes.

## Components

- **Buttons**:
  - *Primary*: Deep rainforest green background (`#0D3B2E`), white text, pill-shaped silhouette, padded with `0.875rem 2rem`. Subtle hover transition lifts by `2px` with a sunset amber glow (`rgba(224, 135, 38, 0.2)`).
  - *Secondary*: Outlined with `1.5px` solid `#0D3B2E`, text in `#0D3B2E`, shifting on hover to `#0D3B2E` text over `rgba(13, 59, 46, 0.05)` fill.
- **Cards**:
  - Pure white pillowy surfaces (`2rem` border radius) framed by faint borders (`rgba(13, 59, 46, 0.06)`). Image ratios favor 4:5 vertical editorial crops with subtle zoom effects on hover.
- **Chips & Tags**:
  - Fully rounded pills styled in faint tint washes (e.g., `#1B5E43` at 10% opacity) with uppercase, tracked `label-sm` copy.
- **Input Fields**:
  - Minimalist rounded capsules (`1.5rem` or full pill) with interior backgrounds of `#FFFFFF` and active borders in `#0D3B2E`. Placeholder copy utilizes muted charcoal (`rgba(24, 29, 26, 0.4)`).
- **Checkboxes & Radios**:
  - Custom rounded controls in `#0D3B2E`. Checked states feature subtle micro-animations using sunset amber (`#E08726`) check indicators.
- **Itinerary Timeline Pods**:
  - Vertical connection paths rendered via fine botanical green guide-rules, linking day cards styled as soft floating ivory pills.