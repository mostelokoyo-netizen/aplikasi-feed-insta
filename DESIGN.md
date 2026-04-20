# Design System Specification: The Electric Muse

## 1. Overview & Creative North Star
This design system is built to transform the utility of AI into an editorial experience. Our Creative North Star is **"The Electric Muse."** Unlike standard SaaS platforms that feel like rigid spreadsheets, this system mimics the fluid, high-energy environment of a high-end fashion magazine or a modern digital studio.

We break the "template" look through **Intentional Asymmetry** and **Tonal Depth**. By utilizing overlapping elements and dramatic shifts in typography scale, we move away from a flat grid and toward a layout that feels curated and alive. Every screen should feel like a finished piece of content, not just a container for one.

---

## 2. Colors & Surface Philosophy
The palette utilizes energetic purples and pinks to resonate with the Instagram ecosystem, but anchors them in a sophisticated, deep-black environment (`#0e0e0e`) to ensure a professional, high-contrast aesthetic.

### The "No-Line" Rule
To achieve a premium feel, **1px solid borders are strictly prohibited for sectioning.** Boundaries must be defined solely through background color shifts or subtle tonal transitions. 
- Use `surface-container-low` (`#131313`) for secondary sections sitting on the main `surface` (`#0e0e0e`).
- Use `surface-container-high` (`#20201f`) to define interactive zones or "active" work areas.

### Surface Hierarchy & Nesting
Think of the UI as a series of physical layers—like stacked sheets of tinted glass.
- **Base Layer:** `surface` (#0e0e0e)
- **Nested Content:** `surface-container` (#1a1a1a)
- **Elevated Interactive Elements:** `surface-container-highest` (#262626)
This nesting creates depth without the visual clutter of lines.

### The "Glass & Gradient" Rule
Floating elements (modals, popovers, or navigation bars) must use **Glassmorphism**. Apply a semi-transparent `surface-variant` with a 20px-40px backdrop-blur to allow the vibrant `primary` and `secondary` accents to bleed through from the background. 
- **Signature Gradients:** Use a linear gradient from `primary` (#ff8aa5) to `primary-container` (#ff7196) for primary CTAs to give them a "pulsing" energy.

---

## 3. Typography: The Editorial Voice
We use a high-contrast pairing: **Plus Jakarta Sans** for expressive moments and **Inter** for functional clarity.

- **Display & Headlines:** Use `display-lg` (3.5rem) for hero statements. The intentional use of tight letter-spacing and large scale conveys authority.
- **Functional Body:** Use `body-md` (0.875rem) in `on-surface-variant` (#adaaaa) for descriptions. This creates a clear hierarchy between the "art" (headlines) and the "info" (body).
- **Labels:** `label-md` and `label-sm` should be used for metadata and technical AI parameters. These should be uppercase with a 0.05em letter-spacing to feel like technical annotations on a blueprint.

---

## 4. Elevation & Depth
We eschew traditional shadows in favor of **Tonal Layering**.

- **The Layering Principle:** Depth is achieved by "stacking." A `surface-container-lowest` card placed on a `surface-container-low` section creates a natural "sunken" or "lifted" effect through color contrast alone.
- **Ambient Shadows:** For floating AI-generated components, use a shadow with a 32px blur and 6% opacity. The shadow color must be a tinted version of `secondary` (#cb80fe) rather than pure black, mimicking the glow of a screen.
- **The "Ghost Border" Fallback:** If a container is placed on a background with similar luminosity, use a "Ghost Border": the `outline-variant` token (#484847) at **15% opacity**. Never use 100% opacity borders.

---

## 5. Components

### Buttons & Chips
- **Primary Button:** Gradient-filled (Primary to Primary-Container) with `on-primary` (#620027) text. Use `xl` (1.5rem) roundedness.
- **Secondary Button:** `surface-container-highest` background with a `secondary` (#cb80fe) text.
- **Selection Chips:** Use `secondary-container` (#6a1c9b) with `on-secondary-container` (#e9c2ff) text. When unselected, they should be `surface-container-low` with no border.

### Editor Controls & Upload Zones
- **Upload Zones:** Do not use dashed lines. Use a `surface-container-high` (#20201f) background with a subtle "Glass" overlay and `primary` text for the call to action.
- **Editor Sliders:** Use `secondary` for the active track and `outline-variant` for the inactive track. The thumb should be a high-contrast `tertiary` (#ffe6aa) to stand out as a "magic" touchpoint.

### Cards & Lists
- **The "No-Divider" Rule:** Forbid 1px dividers between list items. Use vertical whitespace (1.5rem to 2rem) or alternating surface tints (`surface-container-low` vs `surface-container`) to separate content.
- **AI-Powered Insight Cards:** These should feature a subtle 2px left-accent-bar of `tertiary` (#ffe6aa) to signify "AI-generated" status.

---

## 6. Do’s and Don’ts

### Do
- **Do** use `primary-dim` (#ff6c93) for hover states on primary buttons to create a "glow-down" effect.
- **Do** allow headlines to overlap image containers slightly to create an editorial, non-boxed feel.
- **Do** use `tertiary` (#ffe6aa) sparingly as a "star" color—only for AI-specific features or suggestions.

### Don't
- **Don't** use pure white for body text. Use `on-surface-variant` (#adaaaa) to reduce eye strain in dark mode.
- **Don't** use standard "Drop Shadows." If an element needs to float, use Tonal Layering or Ambient (tinted) Shadows.
- **Don't** use `none` roundedness unless it's for a full-bleed background element. Everything interactive must have at least `sm` (0.25rem) rounding to feel modern and approachable.