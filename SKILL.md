---
name: ambient-editorial-ui
description: >-
  Use this skill when designing, redesigning, reviewing, or polishing mobile or
  web UI interfaces (Jetpack Compose, SwiftUI, Flutter, React, Tailwind CSS) to
  eliminate generic "AI-slop" boxed cards and achieve Apple Music / Endel
  Ambient Aurora or Kinfolk / Apple Journal Quiet Editorial aesthetics with full
  light/dark 2x2 cohesion.
---

# Ambient Editorial UI (`ambient-editorial-ui`)

A reusable UI art-direction and implementation skill that replaces fragmented,
over-boxed, "AI-generated" interfaces with two battle-tested, cohesive design
languages:

1. **Plan A — Ambient Aurora (`AURORA`)**: Edge-to-edge radial mist glow
   bleeding smoothly behind the status bar into a serene canvas, open hero focus,
   `0°` translucent surfaces with `0.5px` specular rims, diffuse ambient shadows,
   and frameless hairline lists. (Inspired by Apple Music, Endel, VisionOS.)
2. **Plan B — Quiet Editorial (`EDITORIAL`)**: Warm archival bone-white paper
   (`#F6F4EF` light / `#111214` matte charcoal dark), subtle paper grain,
   `0.7px` print rules, serif display headlines paired with monospace kickers,
   and editorial magazine framing. (Inspired by Kinfolk, Things 3, Apple Journal.)

## When to Activate

- Creating a new app homepage, dashboard, reader, media player, or settings UI.
- Fixing a UI that feels "AI-generated", "fragmented", "cheap", or "too boxy".
- Translating abstract feedback ("not premium enough") into concrete tokens and
  cross-platform layout code.
- Adding a user-toggleable dual home-style theme (`AURORA` vs `EDITORIAL`) with
  synchronized light/dark modes.

## Core 5-Step Workflow

1. **Audit for Fragmentation First**
   Read [references/anti-ai-slop-checklist.md](./references/anti-ai-slop-checklist.md)
   and count how many competing visual styles live on one screen (e.g., hard dark
   box + stark pill wall + dashboard ring + tilted Polaroid + settings inset box).
   Unify to **one** dominant style per screen.

2. **Select the Aesthetic Mode (or Wire Both)**
   - **Modern, airy, audio/focus/lifestyle apps** → default to **Ambient Aurora**.
   - **Reading, journaling, podcast libraries, long-session study apps** → choose
     **Quiet Editorial**.
   - **Power users** → expose a clean 2-option segmented toggle (`光晕融合 | 杂志纸感`)
     paired with Light/Dark (`2×2` synchronized palette for canvas, bottom dock,
     status bar, and bottom sheets).

3. **Apply Exact Tokens & Hierarchy**
   Read [references/design-tokens.md](./references/design-tokens.md) for verified
   hex/alpha tokens, glow radii, diffuse shadow limits, concentric radii, and
   typography scales. Enforce the **Single Focal Point** rule: at most one
   high-contrast primary action button per viewport.

4. **Implement Using Platform Recipes**
   Read [references/platform-recipes.md](./references/platform-recipes.md) for
   drop-in patterns in **Jetpack Compose**, **React + Tailwind CSS**, and
   **SwiftUI**.

5. **Verify Against Visual & Stability Guardrails**
   - Status bar bleeds seamlessly into the hero glow or paper canvas (true Edge-to-Edge).
   - Zero tilted gimmick cards (`0°` alignment only).
   - Zero hard `1px` dark borders around every box; replace with tonal elevation
     or `0.5px` top specular rims.
   - Lists sit directly on the canvas separated only by `0.5px`–`0.7px` hairline
     dividers (no nested white boxes inside gray backgrounds).
   - **Jetpack Compose safety**: Guard every custom `Canvas` with
     `if (size.minDimension <= 1f) return@Canvas`. Gate `Modifier.blur` behind
     `Build.VERSION.SDK_INT >= Build.VERSION_CODES.S` and avoid unguarded external
     blur libraries.
   - **Bottom dock & sheets stay cohesive**: Match dock material and modal sheet
     background/accent to the active style (`AURORA` vs `EDITORIAL`) and theme
     (`LIGHT` vs `DARK`).

## Progressive References

- [references/design-tokens.md](./references/design-tokens.md) — Exact 2×2 color,
  glow, shadow, radius, and typography tokens.
- [references/anti-ai-slop-checklist.md](./references/anti-ai-slop-checklist.md)
  — 12 concrete forbidden patterns and direct replacements.
- [references/platform-recipes.md](./references/platform-recipes.md) — Copy-ready
  Jetpack Compose, Tailwind/React, and SwiftUI snippets.
- [references/visual-glossary-prompts.md](./references/visual-glossary-prompts.md)
  — Bilingual visual glossary and prompt templates for humans and AI tools.
- [preview/ui-aesthetic-glossary.html](./preview/ui-aesthetic-glossary.html) —
  Offline interactive anatomy & before/after visual glossary (open in any browser).
