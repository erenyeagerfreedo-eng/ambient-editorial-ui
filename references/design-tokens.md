# Design Tokens (2×2 Synchronized Palettes)

All tokens are tuned for low eye fatigue, crisp readability, and cohesive
background-to-foreground fusion across both light and dark modes.

---

## Plan A: Ambient Aurora (`AURORA`)

Best for: audio/media hubs, daily dashboards, focus apps, modern lifestyle tools.

| Token | Light Mode | Dark Mode | Purpose |
| :--- | :--- | :--- | :--- |
| `canvas` | `#F5F6FA` | `#0A0D14` | Unified full-screen base behind status bar & lists |
| `ink` | `#111622` | `#F3F6FB` | Primary display text & icons |
| `muted` | `#5D667A` | `#9AA6BE` | Subtitles, metadata, secondary labels |
| `subtle` | `#8B94A7` | `#68748E` | Counters, IPA, micro captions |
| `glass` | `#FFFFFF` @ `76%` | `#FFFFFF` @ `7.5%` | Card surface fill |
| `glassStrong` | `#FFFFFF` @ `90%` | `#FFFFFF` @ `12%` | Secondary pill / top badge fill |
| `specularRim` | `#FFFFFF` @ `92%` | `#FFFFFF` @ `12%` | `0.5dp`/`0.5px` crisp rim highlight |
| `hairline` | `#111622` @ `7%` | `#FFFFFF` @ `8%` | Frameless list dividers (`0.5dp`) |
| `accent` | `#2B5CE6` | `#7EB3FF` | Subtle focal accent, rings, progress, active icon |
| `accentSoft` | `#2B5CE6` @ `11%` | `#7EB3FF` @ `18%` | Progress ring track |
| `primaryBtnBg` | `#111622` | `#F3F6FB` | Single focal-point action circle |
| `primaryBtnInk` | `#FFFFFF` | `#0A0D14` | Icon inside primary action circle |

### Top Aurora Radial Glows (Bleed Behind Status Bar)

Render 3 soft overlapping radial circles inside a header container (`height ≈ statusBar + 320–340dp`), then fade vertically into `canvas` from `48% → 100%`:

| Blob | Light Color | Dark Color | Center `(x, y)` | Radius |
| :--- | :--- | :--- | :--- | :--- |
| Left primary | `#93BEFF` @ `40%` | `#3872E8` @ `32%` | `(0.16, 0.10)` | `0.72 × width` |
| Right warm | `#FED7B4` @ `32%` | `#74C6D4` @ `19%` | `(0.90, 0.18)` | `0.64 × width` |
| Center mist | `#C4D4FF` @ `28%` | `#A78BFA` @ `16%` | `(0.52, 0.44)` | `0.58 × width` |

### Diffuse Shadow Spec

- **Light**: `blur: 24–36px`, `offsetY: 10–14px`, color `#0F172A` @ `6%–10%` (never tight dark shadows).
- **Dark**: rely primarily on tonal step (`glass` vs `canvas`) and `specularRim`; keep drop shadows `0dp` or subtle accent glow behind the active play button.

---

## Plan B: Quiet Editorial (`EDITORIAL`)

Best for: reading, journaling, podcast shelves, long-form learning, note apps.

| Token | Light Mode (Archival Paper) | Dark Mode (Matte Charcoal) | Purpose |
| :--- | :--- | :--- | :--- |
| `canvas` | `#F6F4EF` | `#111214` | Full-screen warm paper / matte charcoal base |
| `sheetBg` | `#FAF8F4` | `#1A1B1E` | Bottom sheets & dialogs |
| `sheetCard` | `#F1EDE4` | `#111214` | Nested stat box inside sheets |
| `ink` | `#1C1917` | `#EFECE6` | Primary serif headlines & body |
| `muted` | `#666057` | `#9A968E` | Secondary descriptions & icons |
| `subtle` | `#968F84` | `#68645E` | Micro metadata & dates |
| `rule` | `#1C1917` @ `10%` | `#EFECE6` @ `12%` | `0.7dp` editorial horizontal/vertical dividers |
| `ruleStrong` | `#1C1917` @ `22%` | `#EFECE6` @ `24%` | Masthead rule & thumbnail frames |
| `editorialAccent` | `#9A5B2A` | `#B78C56` | Warm copper/ochre kicker & active speaker tint |
| `dataCobalt` | `#1F4B99` | `#8EA8D6` | Review count & heatmap accent |
| `grainTint` | `#1C1917` @ `2.4%` | `#FFFFFF` @ `2.2%` | Subtle paper texture lines/noise |

---

## Shared Spatial & Typography Discipline

### Concentric Corner Radii
When nesting a rounded child inside a padded card, obey:
`innerRadius = max(outerRadius - padding, 4dp)`
Example: `24dp` card with `8dp` inset → `16dp` inner image.

### Floating Bottom Dock Cohesion
- **Aurora**: Translucent cool glass shell + white active lens pill + `cobalt` active icon.
- **Editorial**: Warm paper `#FAF8F4` @ `94%` (dark `#1A1B1E` @ `92%`) + `#1C1917` @ `9%` soft lens pill + ink active icon/label.

### Typography Roles
- **Plan A (Aurora)**: Clean geometric Sans-Serif (`30sp` Bold greeting, `22–23sp` SemiBold hero, `15sp` Medium list row) + Monospace kickers (`10.5–11.5sp`, wide tracking `1.1–1.4sp`).
- **Plan B (Editorial)**: `Serif` display headlines (`31sp` greeting, `18sp` headline, `16sp` Bold list headword, italic serif caption over photos) + `Monospace` uppercase eyebrows (`9.5–10sp`, tracking `1.2–1.6sp`) + clean Sans-Serif Chinese body copy.
