---
name: "Mobile Kid — Neo-Cartoon Tactile"
description: "A playful, high-contrast tactile neo-cartoon design system for a kid-safe mobile launcher, creative studio, and parental companion app."
---

## Overview

Mobile Kid embodies a **Tactile Neo-Cartoon** aesthetic—combining crisp, comic-book ink outlines (`#090D16`), chunky hard-offset 3D shadows, and joyful pop-color tiles on a calm sky-tinted canvas (`#F0F7FF`). Designed for children and their parents, every interactive surface feels like a physical toy button that physically depresses on tap, balancing high-energy playfulness with unmistakable visual hierarchy, generous touch targets, and WCAG AA legibility.

## Colors

The color system pairs a grounded deep-ink outline (`#090D16`) and vibrant mode-agnostic **Pop Accents** (`sunny`, `sky-pop`, `cobalt-pop`, `emerald-pop`, `violet-pop`, `amber-pop`) with full Material 3 `light` and `dark` semantic surface and container roles. Pop accents identify app categories, reward milestones, and primary playful actions, while semantic roles govern navigation chrome, forms, and parental settings.

- **Ink (`ink`)**: Universal `2px` border and hard-offset shadow color (`#090D16`) that anchors every card, button, and input.
- **Pop Accents**: Mode-agnostic saturated fills (`sunny`, `sky-pop`, `cobalt-pop`, `emerald-pop`, `violet-pop`, `amber-pop`) paired with explicit `on-*` foreground tokens for guaranteed contrast.
- **Light & Dark Semantic Surfaces**: Sky-tinted light backgrounds (`#F0F7FF`) and deep slate dark backgrounds (`#0F172A`) with tiered surface containers (`low`, `default`, `high`) for clear spatial grouping.

```yaml
colors:
  ink: "#090D16"
  sunny: "#FACC15"
  on-sunny: "#090D16"
  sky-pop: "#38BDF8"
  on-sky-pop: "#090D16"
  cobalt-pop: "#2563EB"
  on-cobalt-pop: "#FFFFFF"
  emerald-pop: "#059669"
  on-emerald-pop: "#1C1C1C"
  violet-pop: "#7E22CE"
  on-violet-pop: "#FFFFFF"
  amber-pop: "#EA580C"
  on-amber-pop: "#212121"
  success: "#059669"
  on-success: "#1C1C1C"
  warning: "#D97706"
  on-warning: "#2A2A2A"
  light:
    primary: "#0037B0"
    on-primary: "#FFFFFF"
    primary-container: "#1D4ED8"
    on-primary-container: "#FFFFFF"
    secondary: "#4D5B94"
    on-secondary: "#FFFFFF"
    secondary-container: "#DCE1FF"
    on-secondary-container: "#001551"
    tertiary: "#7F2500"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFDBCF"
    on-tertiary-container: "#390C00"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F0F7FF"
    on-background: "#090D16"
    surface: "#FFFFFF"
    on-surface: "#090D16"
    surface-container-low: "#F3F2FE"
    surface-container: "#E0F2FE"
    surface-container-high: "#FEF9C3"
    on-surface-variant: "#334155"
    outline: "#090D16"
    outline-variant: "#CBD5E1"
  dark:
    primary: "#B7C4FF"
    on-primary: "#002682"
    primary-container: "#1D4ED8"
    on-primary-container: "#FFFFFF"
    secondary: "#B7C4FF"
    on-secondary: "#1D2C63"
    secondary-container: "#35437B"
    on-secondary-container: "#DCE1FF"
    tertiary: "#FFB59C"
    on-tertiary: "#5C1900"
    tertiary-container: "#A73400"
    on-tertiary-container: "#FFC9B7"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#0F172A"
    on-background: "#F8FAFC"
    surface: "#1E293B"
    on-surface: "#F8FAFC"
    surface-container-low: "#1E1B4B"
    surface-container: "#282932"
    surface-container-high: "#334155"
    on-surface-variant: "#CBD5E1"
    outline: "#94A3B8"
    outline-variant: "#475569"
```

## Typography

Typography pairs **Fredoka** for rounded, friendly display headings and button labels with **Nunito** for highly legible body copy and card titles, plus **Source Code Pro** for numeric counters, PINs, and contact codes. Bold weights (`600`–`800`) ensure text remains crisp inside colorful tactile tiles and over subtle cartoon shadows.

```yaml
typography:
  display-lg:
    fontFamily: "Fredoka"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Fredoka"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Fredoka"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Fredoka"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Fredoka"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Nunito"
    fontSize: 16px
    fontWeight: 800
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Nunito"
    fontSize: 15px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Nunito"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Fredoka"
    fontSize: 15px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Fredoka"
    fontSize: 12px
    fontWeight: 800
    lineHeight: 16px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0.5px
```

## Layout & Spacing

Mobile screens use a single-column **Fluid Grid** constrained to a `390px`–`430px` mobile frame with `16px` (`page-margin`) horizontal padding and `28px` (`section`) vertical rhythm between major blocks. Cards and launcher tiles use a 2-column grid with `12px` (`gutter-md`) or `16px` (`gutter-lg`) gaps, while micro-elements (icon-to-label pairs, badge clusters) align on a `4px`/`8px` base step. Minimum interactive touch targets are `40px × 40px` (`w-10 h-10` or `w-11 h-11`) for comfortable kid tapping.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 28px
  page-margin: 16px
```

## Elevation & Depth

Depth is expressed through **Tactile Neo-Cartoon Hard Shadows** rather than soft Gaussian blurs:

- **Standard Elevation (`cartoon-shadow`)**: A crisp `2px` solid `#090D16` (`ink`) border paired with a `0 4px 0 #090D16` bottom offset shadow.
- **Hero / Featured Elevation (`cartoon-shadow-lg`)**: A `2px` solid `#090D16` border with a deeper `0 6px 0 #090D16` bottom offset shadow for primary launcher cards, modals, and reward milestones.
- **Pressed State (`cartoon-press`)**: On `:active`, elements translate downward (`translateY(3px)`) and collapse their shadow to `0 1px 0 #090D16`, simulating a physical spring-loaded button.
- **Modal Backdrop**: Native `<dialog>` overlays dim the canvas with `rgba(9, 13, 22, 0.6)`.

## Shapes

All containers and interactive controls feature generous, toy-like rounded corners that soften the bold `2px` ink outlines. Buttons and inputs default to `16px` (`DEFAULT`), launcher tiles and feature cards use `24px` (`lg`) or `28px` (`xl`), and status pills, avatars, and dock badges use `9999px` (`full`).

```yaml
rounded:
  sm: 10px
  DEFAULT: 16px
  md: 20px
  lg: 24px
  xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

Motion is lively, springy, and responsive—giving every tap immediate physical feedback while keeping continuous ambient loops subtle and respectful of `prefers-reduced-motion`:

- **Tap & Press (`press`)**: `120ms` `ease-out` downward translation on `:active` so buttons feel snappy.
- **Dock & Tile Lift (`dock-lift`)**: `180ms` overshoot spring (`cubic-bezier(0.34, 1.56, 0.64, 1)`) for selected tabs, dock icons, and reward badges.
- **Drawer & Modal Enter (`drawer-enter`)**: `260ms` decelerating curve (`cubic-bezier(0.2, 0, 0, 1)`) for sheets, dialogs, and parental gates.
- **Restraint**: Animate only `transform` and `opacity`; disable ambient container pulses and conic-gradient rim sweeps when `prefers-reduced-motion: reduce` is active.

```yaml
motion:
  press:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  dock-lift:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.56, 0.64, 1)
  drawer-enter:
    duration: 260ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of Voice**: Warm, encouraging, and playful for kids (e.g., *"Crea qualcosa di magico!"*, *"Ottimo lavoro!"*), paired with clear, reassuring, and transparent language for parents in settings and privacy screens.
- **Capitalisation**: Sentence case for body copy and descriptions; Title Case for screen headers, app tile titles, and primary action buttons.
- **Button & Action Labels**: Short, concrete verb phrases naming the outcome (*"Salva Profilo"*, *"Aggiungi Contatto"*, *"Sblocca"*, *"Torna alla Home"*), avoiding vague labels like *"OK"* or *"Invia"*.
- **Numbers & Points**: Reward points, timers, and contact PINs use `mono-md` (`Source Code Pro`) for scannable alignment and clear legibility.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Toggle** → `@components/toggle.html` — `toggle-standard`, `toggle-label`, `toggle-description`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
