# Anti-AI-Slop Checklist (12 Concrete Rules)

Run every screen through this checklist before shipping. If any rule fails, fix
the offending component before adding new features.

| # | Forbidden "AI-Slop" Pattern ❌ | Premium Replacement ✅ | Why It Matters |
| :---: | :--- | :--- | :--- |
| 1 | Hard-cut dark navy hero rectangle floating on a pale gray page | Seamless Edge-to-Edge radial ambient glow fading smoothly into the canvas | Removes the "pasted sticker" seam between header and content |
| 2 | Mixing 4–5 unrelated card languages on one screen (tech card + pills + dashboard + tilted photo + inset settings box) | Commit to **one** cohesive system (`AURORA` or `EDITORIAL`) end to end | Visual fragmentation reads immediately as uncurated AI output |
| 3 | Stark black/white pill walls sitting mid-screen between hero and content | Collapse secondary actions into subtle top-right micro badges or inline text links | Protects reading flow and visual calm |
| 4 | Multiple competing high-contrast primary buttons (rainbow/neon blocks) | **Single Focal Point**: one solid high-contrast CTA per viewport | Guides the eye in under 1 second |
| 5 | Tilted "cute" gimmick cards (`rotationZ = 2°`) | Strict `0°` orthogonal alignment | Tilted rectangles feel dated and break grid discipline |
| 6 | Heavy `1px`–`1.5px` gray/black borders around every card | Tonal elevation (`surface` vs `canvas`) + `0.5px` white top specular rim | Hard borders look like wireframes |
| 7 | Tight, muddy black drop shadows (`blur < 10px`, `opacity > 20%`) | Large-radius low-opacity diffuse shadows (`blur ≥ 24px`, `opacity ≤ 10%`) | Creates natural atmospheric depth instead of dirty halos |
| 8 | Nesting white rounded list boxes inside a light-gray page ("box-in-box-in-box") | Frameless list directly on canvas separated by `0.5px`–`0.7px` hairline dividers | Opens breathing room and cuts visual clutter in half |
| 9 | Redundant explanatory micro-copy under every label and button | Delete filler text; keep only essential state, count, or primary data | Senior product UI trusts clear hierarchy over chatter |
| 10 | Raw harsh `#FFFFFF` + saturated blue buttons for reading/study apps | Warm archival paper (`#F6F4EF`) or cool mist (`#F5F6FA`) with restrained accents | Eliminates glare and creates tactile warmth |
| 11 | Leaving status bar or floating bottom dock mismatched after theme/style switch | Full **2×2 synchronization** across status bar, canvas, dock, and modal sheets | One mismatched bar breaks immersion immediately |
| 12 | Unchecked zero-size canvas drawing or unguarded blur dependencies | Guard Compose `Canvas` with `if (size.minDimension <= 1f) return@Canvas` | Prevents silent crashes and black frames on real devices |
