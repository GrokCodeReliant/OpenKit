# Open Kit — Swamp & Marsh Tiles

Twelve top-down tiles for bog and marsh levels: wet peat mud, olive moss turf, sunken mossy flagstones, murky teal marsh water with a reed-topped mud bank, a raised peat hummock with a rounded outer corner, a peat cliff face hung with roots and moss, a duckweed pool, a lily-pad overlay, a cypress stump overlay, and a timber boardwalk. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: bog-olive moss, dark peat mud, murky teal-green water, pale reed gold, and weathered cypress wood.

## Contents

| Tile | Function |
|------|----------|
| `tile-swamp-mud-ground` | Seamless dark wet peat mud with boot-soft ripples, olive sheen puddles, and scattered damp pebbles |
| `tile-swamp-moss-turf` | Seamless lush olive-and-sage bog moss carpet dotted with small damp earth patches and pale marsh grass blades |
| `tile-swamp-flagstone-sunken` | Seamless sunken mossy grey stepping flagstones half-swallowed by dark mud, with emerald moss along the seams |
| `tile-swamp-bog-water` | Seamless murky teal-olive marsh water with soft slow ripple rings, submerged pale-brown silt patches, and tiny floating bubbles |
| `tile-swamp-water-bank` | Mossy mud bank with reed tufts on a transparent ground, meeting a dark wet-mud rim and settling to the bog-water base colour at the bottom edge; repeats along the horizontal axis |
| `tile-swamp-peat-mound-top` | Seamless raised dark-brown peat hummock plateau laced with moss cushions and gnarled surface rootlets |
| `tile-swamp-peat-bank-face` | Seamless vertical earthy peat cliff face with exposed tangled root overhangs, damp clay strata, and hanging moss curtains |
| `tile-swamp-peat-mound-corner` | Outer peat hummock corner with a rounded transparent top-left; the right and bottom edges carry the peat-mound-top surface |
| `tile-swamp-duckweed-pool` | Seamless bog water heavily carpeted with drifting clusters of bright lime-green duckweed flecks and open dark-teal water lanes |
| `tile-swamp-lily-pads` | Cluster of five notched emerald water-lily pads with two pale cream-pink lotus blooms floating on a transparent ground; a water overlay |
| `tile-swamp-cypress-roots` | Gnarled moss-draped cypress stump and flaring knee-roots with tiny ochre shelf mushrooms on a transparent ground with a soft shadow disc; a floor overlay |
| `tile-swamp-plank-causeway` | Weathered moss-spotted marsh boardwalk planks lashed to two sunken timber runners over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every wavy stroke extends past both edges
- Overlay tiles (lily pads, cypress roots) and the transparent-backed pieces keep their alpha, so they sit on any water, mud, or moss tile
- The water-bank bottom edge settles to the base colour of the bog-water tile, so the bank sits directly above open water
- The corner tile carries the peat-mound-top surface on its right and bottom sides, so it joins the hummock pixel for pixel

| Tile | Tiling |
|------|--------|
| mud-ground | Wraps on both axes |
| moss-turf | Wraps on both axes |
| flagstone-sunken | Wraps on both axes |
| bog-water | Wraps on both axes |
| water-bank | Wraps on the horizontal axis |
| peat-mound-top | Wraps on both axes |
| peat-bank-face | Wraps on both axes |
| peat-mound-corner | Edge piece; right and bottom edges match the peat-mound-top tile pixel for pixel |
| duckweed-pool | Wraps on both axes |
| lily-pads | Overlay; place on any water, mud, or moss tile |
| cypress-roots | Overlay; place on any water, mud, or moss tile |
| plank-causeway | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of mud-ground, flagstone-sunken, bog-water, and peat-bank-face.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the mud ground and the peat mound top share a dark brown value and differ by surface detail, the moss turf settles into a speckled olive green, and the bog water and duckweed pool share a teal base; the flagstone, bank, peat face, lily pads, cypress stump, and boardwalk stay distinct.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
