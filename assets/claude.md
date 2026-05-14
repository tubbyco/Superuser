# Superuser Design System

## Overview

Superuser is a SaaS IT support website. The design is clean, modern, and professional with a strong emphasis on clarity, trust, and usability.

---

## Design Tokens (Source of Truth)

### Colors

* Primary: `--color-primary` → #22B8B0

* Secondary: `--color-secondary` → #1E7BFF

* Gradient: `--gradient-primary` → teal → blue

* Text: `--color-text` → #0F172A

* Background:

  * `--color-bg` → #F7FAFC
  * `--color-card` → #F1F5F9
  * `--color-white` → #FFFFFF

---

### Typography

Font family: Inter

#### Font Sizes

* Hero (H1): `--font-hero` → 80px
* Header (H2): `--font-header` → 50px
* Title (H3): `--font-title` → 30px
* Subtitle (H4): `--font-subtitle` → 24px
* Body: `--font-body` → 18px
* Small: `--font-small` → 16px

#### Font Weights

* Regular: 400
* Medium: 500
* Semibold: 600
* Bold: 700
* Extrabold: 800

---

### Spacing

* Section: `--section-padding` → responsive (clamp)
* Hero: `--hero-padding` → 100px
* Container: `--container-padding` → 20px

---

## Typography System (Figma Alignment)

* Heading/H1 → 80px, bold, line-height: 1
* Heading/H2 → 50px, bold, line-height: 1.2
* Heading/H3 → 30px, semibold
* Heading/H4 → 24px, semibold
* Body/Default → 18px, medium
* Body/Small → 16px, regular

---

## Components

### Buttons

* Use `.btn` base class
* Primary button uses gradient (`--gradient-primary`)
* Rounded pill shape (border-radius: 999px)
* Font: semibold

---

### Cards

* Background: `--color-card`
* Border radius: 16px
* Padding: 24px

---

### Layout

* `.container` max-width: 1500px
* Centered with horizontal padding
* Sections use consistent vertical spacing

---

## Utilities

* `.gradient-text` → gradient applied to text
* `.text-center` → text alignment

---

## Rules (VERY IMPORTANT)

* Always use CSS variables (`var(--color-*)`, `var(--font-*)`)
* Never hardcode colors or font sizes
* Follow naming conventions:

  * color/*
  * font/*
  * spacing/*
  * Heading/*
  * Body/*

---

## Responsive Behavior

* Typography scales down on smaller screens
* Section titles reduce to ~36px on mobile
* Layout switches to single column under 990px

---

## Goal for Claude

When generating UI or code:

* Use existing tokens only
* Follow typography hierarchy
* Maintain consistent spacing
* Keep output clean, minimal, and production-ready
* Avoid introducing new arbitrary styles
