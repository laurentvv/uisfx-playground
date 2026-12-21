---
name: Uisfx Playground Dark
version: alpha
description: Instrument-panel dark theme for a browser audio-effects playground - GitHub-adjacent greys, functional status accents.
colors:
  primary: "#388bfd"
  bg-dark: "#0e1117"
  bg-card: "#161b22"
  bg-card-hover: "#1f242c"
  bg-accent: "#21262d"
  border: "#30363d"
  border-focus: "#58a6ff"
  text-main: "#f0f6fc"
  text-muted: "#8b949e"
  text-dim: "#6e7681"
  accent-blue: "#388bfd"
  accent-purple: "#8957e5"
  accent-green: "#238636"
  accent-green-bright: "#3fb950"
  accent-red: "#da3633"
  accent-yellow: "#d29922"
  accent-cyan: "#39c5cf"
rounded:
  sm: 6px
  md: 10px
  lg: 14px
typography:
  body:
    fontFamily: Plus Jakarta Sans
    fontSize: 1rem
---

## Overview

A single-dark-theme playground for UI sound effects: instrument-panel cards
floating on a near-black ground, one accent colour per function (blue
primary/interaction, purple secondary, green success, red error, yellow
warning, cyan info). No light theme; the page is a demo surface, so cards
carry soft large shadows (`0 8px 24px rgba(0, 0, 0, 0.4)`).

Token source of truth: the `:root` block in `src/style.css`.

## Colors

- **Grounds**: `bg-dark` page, `bg-card` panels, `bg-card-hover` interactive
  panels, `bg-accent` inset areas.
- **Lines**: `border` for card edges, `border-focus` for keyboard focus.
- **Text**: `text-main` body, `text-muted` secondary, `text-dim` de-emphasized.
- **Accents (functional, not decorative)**: `accent-blue` primary actions,
  `accent-purple` secondary, `accent-green`/`accent-green-bright` success and
  play states, `accent-red` errors/record, `accent-yellow` warnings,
  `accent-cyan` informational highlights.

## Typography

- **Plus Jakarta Sans**, system fallbacks; body 1rem, line-height 1.5,
  page padding 24/20 px with a 1400 px max width.

## Rounded

- `sm` 6 px controls, `md` 10 px tiles, `lg` 14 px cards and the header.

Components and spacing follow plain CSS layout (flex, gaps 20-24 px); no
tokenized component layer yet — the playground stays a single-page demo.
