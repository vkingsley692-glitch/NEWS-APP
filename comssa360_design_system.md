---
name: "COMSSA360 Design System"
description: "Editorial-grade digital newsroom and campus social ecosystem design system pairing deep navy authority with electric cyan accents."
---

## Overview

COMSSA360 is a mobile-first Progressive Web Application (PWA) built for university communities—starting with the University of Port Harcourt, Nigeria—combining credible campus journalism with real-time social networking, voice-note conversations, and academic resources.

The visual language blends **Modern Editorial** authority with **Clean Interactive Social** clarity. Deep navy blue anchors institutional trust and newsroom credibility, crisp white and cool off-white surfaces maximize reading comfort on mobile screens, and electric cyan highlights live interactions, breaking news alerts, voice-note waveforms, and primary calls to action.

## Colors

The palette pairs a deep navy primary (`#00081F` / `#0B1F44`) with an electric cyan accent (`#00B4D8`) for interactive states, live indicators, and breaking news highlights. Semantic status colors (`success`, `warning`, `error`) are reserved strictly for verification badges, moderation states, and system feedback.

- **Primary:** Deep navy blue conveying institutional credibility, editorial authority, and focus.
- **Accent:** Electric cyan (`#00B4D8`) and ocean blue (`#0077B6`) used for active navigation, voice-note progress, unread badges, and primary highlights.
- **Surfaces:** Clean cool-tinted whites in light mode and deep slate-navy neutrals in dark mode (never pure `#000000`) for comfortable long-form reading.

```yaml
colors:
  accent: "#00B4D8"
  on-accent: "#001E26"
  accent-deep: "#0077B6"
  success: "#0D9488"
  on-success: "#1D1D1D"
  warning: "#D97706"
  on-warning: "#2A2A2A"
  light:
    primary: "#0B1F44"
    on-primary: "#FFFFFF"
    primary-container: "#D9E2FF"
    on-primary-container: "#051A3F"
    secondary: "#4D5E86"
    on-secondary: "#FFFFFF"
    secondary-container: "#DCE2F7"
    on-secondary-container: "#151B2A"
    tertiary: "#0077B6"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#D6F2FF"
    on-tertiary-container: "#00334E"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#410002"
    background: "#F7F9FC"
    on-background: "#1B1B1E"
    surface: "#F7F9FC"
    surface-dim: "#DBD9DD"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F1F4F9"
    surface-container: "#EAEFF6"
    surface-container-high: "#E2E8F0"
    surface-container-highest: "#D9E0EA"
    on-surface: "#1B1B1E"
    surface-variant: "#E1E2EB"
    on-surface-variant: "#44464E"
    outline: "#75777F"
    outline-variant: "#C5C6CF"
    inverse-surface: "#1E293B"
    inverse-on-surface: "#F2F0F4"
    inverse-primary: "#B5C6F4"
  dark:
    primary: "#B5C6F4"
    on-primary: "#051A3F"
    primary-container: "#1E2F55"
    on-primary-container: "#D9E2FF"
    secondary: "#C0C6DA"
    on-secondary: "#2A3040"
    secondary-container: "#35466D"
    on-secondary-container: "#EDF0FF"
    tertiary: "#5CD6F5"
    on-tertiary: "#003544"
    tertiary-container: "#004D63"
    on-tertiary-container: "#D6F2FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#0B1120"
    on-background: "#E4E2E5"
    surface: "#0B1120"
    surface-dim: "#0B1120"
    surface-bright: "#1E293B"
    surface-container-lowest: "#070B14"
    surface-container-low: "#11192B"
    surface-container: "#172136"
    surface-container-high: "#1E293B"
    surface-container-highest: "#293548"
    on-surface: "#E4E2E5"
    surface-variant: "#334155"
    on-surface-variant: "#C5C6CF"
    outline: "#8F9099"
    outline-variant: "#334155"
    inverse-surface: "#E4E2E5"
    inverse-on-surface: "#1B1B1E"
    inverse-primary: "#0B1F44"
```

## Typography

COMSSA360 uses **Yrsa** for editorial headlines and article titles—giving campus journalism a distinct, authoritative voice—paired with **Lato** for high-legibility social feeds, comments, and navigation on mobile screens, and **Spline Sans Mono** for timestamps, student IDs, and telemetry.

```yaml
typography:
  display-lg:
    fontFamily: "Yrsa"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Yrsa"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Yrsa"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Yrsa"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.15px
  headline-md:
    fontFamily: "Yrsa"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0px
  headline-md-mobile:
    fontFamily: "Yrsa"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Lato"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Lato"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Lato"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0.1px
  body-md:
    fontFamily: "Lato"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0.15px
  label-lg:
    fontFamily: "Lato"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Lato"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.3px
  label-sm:
    fontFamily: "Lato"
    fontSize: 11px
    fontWeight: 700
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

The layout uses a **Mobile-First Fluid Grid** (`390px` baseline) with generous `16px` horizontal page gutters and `12px`–`16px` vertical rhythm between feed cards. Sticky top headers (`56px` height) and persistent 5-tab bottom navigation (`64px` height) frame scrollable content without crowding the viewport. On tablet and desktop breakpoints, content centers inside a max-width editorial column (`768px`–`1200px`).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 16px
```

## Elevation & Depth

COMSSA360 relies on **Tonal Surface Layering** paired with crisp, low-contrast `1px` `outline-variant` borders rather than heavy drop shadows. Cards sit on `surface-container-lowest` (`#FFFFFF`) over a `surface` (`#F7F9FC`) canvas, while interactive pills, voice-note players, and reaction bars step up to `surface-container-low` or `surface-container`. Sticky headers and bottom navigation use subtle tonal separation and crisp hairlines.

## Shapes

Restrained, modern corner radii keep the interface approachable yet editorial. Cards and media containers use `12px` (`md`) or `16px` (`lg`), buttons and inputs use `8px` (`DEFAULT`) or `12px` (`md`), and status badges, reaction pills, and avatars use `9999px` (`full`).

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, responsive, and purposeful. Tap feedback, reaction pops, and tab switches resolve within `120ms`, while drawers, comment sheets, and voice-note drawers decelerate smoothly over `240ms`. All animations respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Credible, lively, and campus-smart—clear enough for official university circulars, warm enough for student discussions. Avoid generic buzzwords.
- **Capitalisation:** Sentence case for UI labels, buttons, and navigation; title case for formal sections and publication mastheads.
- **Terminology:** Always distinguish *Official Announcement*, *Verified Newsroom*, and *Community Post* with clear badges. Use *Voice Note* (not audio clip), *Faculty* and *Department* (matching University of Port Harcourt structure).
- **Button and action labels:** Verb-led and specific (`Publish Post`, `Record Voice Note`, `Read Full Story`, `Create Account`).
- **Numbers and timestamps:** Tabular numerals (`tabular-nums`) for reaction counts, comment counts, and audio durations (`0:42`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
