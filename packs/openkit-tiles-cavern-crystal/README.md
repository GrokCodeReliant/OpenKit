# Open Kit — Cavern Crystal Tiles

Twelve top-down tiles for cavern levels: five seamless floor and water tiles, a stone shoreline, a cliff cap, a stratified cliff face, a rounded outer corner, two glowing crystal clusters, and a timber plank bridge. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: deep slate blues, damp basalt greys, moss greens, and amethyst and teal crystal light.

## Contents

| Tile | Function |
|------|----------|
| `tile-cavern-floor-slate` | Seamless dark slate flagstone floor with fine fractures and small pebbles |
| `tile-cavern-floor-damp` | Seamless wet basalt flagstone floor with shallow puddles that carry a specular sheen |
| `tile-cavern-floor-moss` | Seamless stone floor with dark emerald moss patches and moss along the joints |
| `tile-cavern-floor-rubble` | Seamless field of broken scree and flat stone shards with small chips |
| `tile-cavern-water-deep` | Seamless dark teal subterranean pool with concentric ripple rings and small glints |
| `tile-cavern-water-shore` | Wet stone shoreline with a ragged top edge on a transparent ground, meeting shallow teal water that deepens to the pool colour at the bottom edge; repeats along the horizontal axis |
| `tile-cavern-wall-top` | Seamless rugged cliff-cap rock of angular boulders with dark crevices |
| `tile-cavern-wall-face` | Seamless stratified cliff face with layered ledges, lit lips, and dark crevices |
| `tile-cavern-wall-corner` | Outer cavern rock corner with a rounded transparent top-left; the right and bottom edges carry the cliff-cap rock |
| `tile-cavern-crystal-amethyst` | Glowing amethyst crystal cluster rising from a rock collar on a transparent ground; a floor overlay or a prop |
| `tile-cavern-crystal-teal` | Luminous teal crystal cluster on a dark stone base on a transparent ground; a floor overlay or a prop |
| `tile-cavern-bridge-planks` | Weathered timber planks lashed with two ropes over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles**, not inventory icons.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with no visible joint; geometry is built to wrap, with every shape that touches an edge continuing on the opposite edge
- Overlay tiles (crystals) and the transparent-backed pieces keep their alpha, so they can sit on any floor or water tile
- The shoreline bottom edge uses the pool colour of the deep-water tile, so the shore sits directly above deep water
- The corner tile uses the same rock as the cliff cap on its right and bottom sides, so it joins the cap with no joint

| Tile | Tiling |
|------|--------|
| floor-slate | Wraps on both axes |
| floor-damp | Wraps on both axes |
| floor-moss | Wraps on both axes |
| floor-rubble | Wraps on both axes |
| water-deep | Wraps on both axes |
| water-shore | Wraps on the horizontal axis |
| wall-top | Wraps on both axes |
| wall-face | Wraps on both axes |
| wall-corner | Edge piece; right and bottom edges join the cliff-cap rock |
| crystal-amethyst | Overlay; place on any floor |
| crystal-teal | Overlay; place on any floor |
| bridge-planks | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of floor-slate, floor-moss, water-deep, and wall-face.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a charcoal ground. All twelve read at 64px. At 32px the slate floor, damp floor, cliff cap, and corner settle into similar grey cobble; the crystals, shoreline, bridge, moss, rubble, and deep water stay distinct.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
