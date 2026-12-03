# Open Kit — Observatory Navigation Icons

Eight inventory icons for observatory and navigation instruments: maps, journals, and UI. Original CC0 geometry. Editable SVG + transparent PNG pairs under `icons/`. Layered flat shading with rim highlights and dark outlines so the shapes hold at 32px.

## Contents

| Icon | Function |
|------|----------|
| `icon-nav-astrolabe` | Brass astrolabe with a suspension ring, a ticked limb, an offset rete ring, and a sweeping S-shaped alidade |
| `icon-nav-spyglass` | Extended brass and leather handheld telescope angled diagonally, with a glass lens glare |
| `icon-nav-star-chart` | Unrolled parchment scroll with a navy celestial panel, dotted constellation curves, and a wax seal on a ribbon tab |
| `icon-nav-orrery` | Compact brass tabletop planetary model on a turned pedestal, with three tilted rings and three small spheres |
| `icon-nav-sundial` | Octagonal stone dial plate in three-quarter view, with a brass ring, etched hour ticks, and a slanted brass gnomon |
| `icon-nav-sextant` | Brass sextant with a curved graduated limb, an index arm, an eyepiece tube, and a prism housing |
| `icon-nav-hourglass` | Walnut and brass hourglass frame with two glass bulbs and amber sand pouring through the waist |
| `icon-nav-celestial-globe` | Tilted indigo celestial sphere in a brass meridian ring and horizon cradle on a turned wooden base, with a gilded ecliptic band and star dots |

## Alignment (inventory icons)

These are **inventory / UI icons**, not world-ground sprites.

- Canvas: untrimmed **256×256**
- Intended placement: **visual center alignment** of the artwork within the square
- **Not** an engine ground-plane pivot; do not treat bottom-of-bbox as a foot point

## Display size (honest)

PNG masters are **256×256 export resolution**, not native UI scale. Inventory slots often show **32–64px**. Inspected at 32/48/64/96 on light and dark slots.

| Icon | Min recommended | Notes |
|------|-----------------|-------|
| astrolabe | 48px | Ring, throne, and medallion read at 32; the rete ring and the alidade sweep are clearer at 48 |
| spyglass | 32px | Diagonal barrel, leather grip, and lens read at 32; the lens glare is clearer at 48 |
| star-chart | 32px | Scroll, navy panel, and wax seal read at 32; the dotted curves are clearer at 48 |
| orrery | 48px | Pedestal, sun, and tilted rings read at 32; the three small spheres are clearer at 48 |
| sundial | 32px | Octagonal plate and brass gnomon read at 32; the hour ticks are clearer at 48 |
| sextant | 32px | Sector frame, curved limb, and eyepiece read at 32; the prism housing is clearer at 48 |
| hourglass | 32px | Frame, glass bulbs, and amber sand read at 32 |
| celestial-globe | 32px | Indigo sphere, ring, and base read at 32; the star dots are clearer at 48 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `icons/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet
