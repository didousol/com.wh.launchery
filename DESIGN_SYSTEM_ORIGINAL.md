---
name: "DriveOS — Automotive Cockpit"
description: "An obsidian-and-cobalt Arabic-first automotive infotainment design system with pill-first organic tiles, live telemetry, and day/night cockpit polarity."
---

## Overview

DriveOS is an automotive head-unit and in-dash infotainment system built for drivers who want glanceable, zero-distraction control over navigation, live vehicle telemetry, media, and daily prayer schedules. Designed primarily for landscape automotive displays in right-to-left Arabic (`dir="rtl"`), it pairs deep obsidian cockpit surfaces with crisp Volkswagen-inspired cobalt blue and warm amber indicator highlights. Surfaces rely on tonal layering and generous pill-first organic radii so touch targets remain effortless to hit while driving.

## Colors

The color system uses a deep obsidian dark cockpit as the primary driving mode (`dark:` tokens) paired with a high-legibility daylight mode (`light:` tokens) for bright sun conditions. Cobalt blue (`primary` / `primary-container`) anchors active navigation, media playback, and primary controls, while warm amber (`secondary`) is reserved for turn indicators, next-prayer countdowns, and cautionary telemetry.

```yaml
colors:
  indicator-amber: "#F59E0B"
  signal-green: "#10B981"
  light:
    primary: "#0056B2"
    on-primary: "#FFFFFF"
    primary-container: "#1D6FD8"
    on-primary-container: "#F6F7FF"
    secondary: "#855300"
    on-secondary: "#FFFFFF"
    secondary-container: "#FEA619"
    on-secondary-container: "#684000"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    background: "#F8F9FF"
    on-background: "#181C22"
    surface: "#F8F9FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F1F3FC"
    surface-container: "#EBEEF7"
    surface-container-high: "#E5E8F1"
    surface-container-highest: "#DFE2EB"
    on-surface: "#181C22"
    on-surface-variant: "#424753"
    outline: "#727784"
    outline-variant: "#C2C6D5"
  dark:
    primary: "#ABC7FF"
    on-primary: "#002F66"
    primary-container: "#1D6FD8"
    on-primary-container: "#F6F7FF"
    secondary: "#FFB95F"
    on-secondary: "#472A00"
    secondary-container: "#EE9800"
    on-secondary-container: "#5B3800"
    error: "#FFB4AB"
    on-error: "#690005"
    background: "#0D1117"
    on-background: "#DFE2EB"
    surface: "#10141A"
    surface-container-lowest: "#0A0E14"
    surface-container-low: "#161B22"
    surface-container: "#1C2026"
    surface-container-high: "#262A31"
    surface-container-highest: "#31353C"
    on-surface: "#DFE2EB"
    on-surface-variant: "#C2C6D5"
    outline: "#8C919E"
    outline-variant: "#424753"
```

## Typography

**Alexandria** handles geometric display numerals and section titles with crisp Arabic and Latin balance. **Cairo** provides high-legibility UI copy, track titles, and settings labels at a glance. **Fira Code** renders tabular speed, clock, and prayer countdown digits so numbers never jitter as values update.

```yaml
typography:
  display-lg:
    fontFamily: "Alexandria"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 52px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Alexandria"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Alexandria"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Alexandria"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Cairo"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Cairo"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Cairo"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Cairo"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0px
  mono-lg:
    fontFamily: "Fira Code"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Fira Code"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

The cockpit uses a fixed-viewport 12-column landscape grid (`1280x800` / desktop) divided into a top status bar, a 3-column primary bento deck (Right Media, Center Road/Car/Map, Left Prayer + Quick Settings), and a floating bottom favorite-apps dock. An 8px base rhythm keeps touch targets at least 48px tall.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 24px
  page-margin: 16px
```

## Elevation & Depth

Hierarchy is expressed through tonal surface steps (`surface-container-lowest` → `surface-container-low` → `surface-container` → `surface-container-high`) paired with subtle `1px` `outline-variant` hairlines. Avoid heavy drop shadows on cockpit cards so the display stays calm and glare-free at night.

## Shapes

Pill-first organic tiles (`28px`–`32px` on primary widgets) and full-pill (`9999px`) docks, quick-setting circles, and playback buttons give the interface a modern, touch-friendly automotive feel.

```yaml
rounded:
  sm: 8px
  DEFAULT: 16px
  md: 20px
  lg: 28px
  xl: 32px
  full: 9999px
```

## Motion & Micro-interaction

Feedback on touch controls is immediate (`100ms`), while mode transitions (such as switching between the Car/Road view and Google Maps, or opening Settings) decelerate smoothly (`250ms`). Turn signals pulse cleanly at `500ms` intervals when active.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Copy is concise, Arabic-first (`dir="rtl"`), and action-oriented—designed to be read in under half a second while driving. Use clear Arabic labels for vehicle controls, prayer names, and quick toggles, with Latin/numeric telemetry (`km/h`, `VLC`, `Poweramp`, `GPS`) rendered cleanly in `Fira Code`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Slider** → `@components/slider.html` — `slider-continuous`, `slider-discrete`, `slider-range`
- **Toggle** → `@components/toggle.html` — `toggle-standard`, `toggle-label`, `toggle-description`
