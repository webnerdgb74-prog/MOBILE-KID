---
name: "Mobile Kid — Cartoon Playful"
description: "Tactile 3D cartoon design system for Mobile Kid, pairing bold ink outlines, sunny high-contrast surfaces, and bouncy micro-interactions."
---

## Overview

Mobile Kid is a joyful, parent-supervised Android launcher and creative playground for children (under 8 and 8+). The visual language draws directly from the 3D cartoon smartphone mascot: soft pill silhouettes, crisp dark ink outlines (`#090d16`), tactile hard-offset shadows (`0 4px 0 #090d16`), and high-contrast saturated pops of royal blue, sunny yellow, sky blue, berry pink, and emerald green over bright, clean light surfaces.

## Colors

The palette anchors on Royal Blue (`#0037B0` / `#1D4ED8`) from the mascot's body, paired with Sunny Yellow (`#FACC15`), Sky Pop (`#38BDF8`), Berry Pink (`#E11D48`), Emerald (`#059669`), and Violet (`#7E22CE`) for section differentiation, all framed by Cartoon Ink (`#090D16`).

- **Primary:** Royal Blue (`#0037B0`) and Mascot Blue (`#1D4ED8`) for primary navigation and hero framing.
- **Playful Accents:** Sunny Yellow, Sky Pop, Berry Pink, Emerald Pop, and Violet Pop give each child section (Canali, Giochi, Lavagna, Quaderno, Musica, Biblioteca) an unmistakable color identity.
- **Cartoon Ink:** `#090D16` is used for 2.5px–3px borders, comic drop-shadows, and high-legibility text.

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

**Fredoka** (600, 700) provides friendly, rounded cartoon display and headline lettering, paired with **Nunito** (600, 700, 800) for clear, high-legibility body copy and labels, and **Source Code Pro** for PIN codes, timers, and numeric counters.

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
    fontFamily: "Nunito"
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

Mobile-first 390px layout with generous touch targets (minimum 44x44px for kids' fingers), an 8px spacing grid, a compact top status header, a scrollable vertical main stage, and a persistent Mac-style magnifying Dock pinned at the bottom.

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

Tactile cartoon depth uses crisp `2.5px`–`3px` solid ink borders (`#090D16`) paired with hard-offset vertical shadows (`0 4px 0 #090D16` for buttons and chips, `0 6px 0 #090D16` for cards and panels). Pressing a button translates it down by `3px` and collapses the shadow to `0 1px 0 #090D16` for physical toy-like feedback.

## Shapes

Generous pill and cushion radii with zero sharp corners, matching the soft extruded geometry of the 3D mascot.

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

Playful, springy motion: buttons depress crisply in `120ms`, Mac-style dock icons scale and lift smoothly on pointer/finger proximity (`180ms`), and the 3D mascot bounces, blinks, and wiggles its speakers with rhythmic life. Always respect `prefers-reduced-motion` and animate only `transform` and `opacity`.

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

- **Tone of voice:** Friendly, encouraging, and clear in Italian (`"Ciao Leo!"`, `"Scegli cosa fare"`, `"Bravissimo!"`). Parent controls use calm, reassuring, unambiguous language (`"Area Genitori"`, `"Inserisci il PIN"`).
- **Capitalisation:** Sentence case for greetings and descriptions; short title case for app/section names (`Canali`, `Giochi`, `Quaderno`, `Lavagna`, `Scopri il mondo`, `Biblioteca`).
- **Terminology:** Consistent Italian naming matching the Mobile Kid specification (`Canali`, `Siti`, `Giochi`, `Quaderno`, `Disegno`, `GIF`, `Scopri il mondo`, `Social`, `Musica`, `Telefono`, `Biblioteca`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
