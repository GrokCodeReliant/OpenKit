# Open Kit — Canyon Mesa Tiles

Twelve top-down tiles for red-rock canyon and desert mesa levels: sun-warmed sandstone slickrock, organic mud-crack clay, rust-red scree gravel, sagebrush dust, a turquoise canyon river with a stepped gorge bank, a flagstone mesa cap with a rounded rim corner, a banded cliff face, a prickly pear cactus overlay, a layered hoodoo spire overlay, and a sun-bleached plank bridge. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: warm terracotta sandstone, burnt sienna and ochre bands, pale buff clay, dusty grey-green sagebrush, clear turquoise river water, and sun-bleached juniper timber.

## Contents

| Tile | Function |
|------|----------|
| `tile-canyon-red-sandstone` | Seamless sun-warmed terracotta sandstone slickrock floor with subtle layered wind-carved horizontal ripples and pale ochre mineral streaks |
| `tile-canyon-cracked-clay` | Seamless sun-baked buff-terracotta dry canyon flat with organic polygonal mud-crack plates separated by dark three-way cracks |
| `tile-canyon-red-gravel` | Seamless rust-red scree and rounded sandstone pebbles scattered across packed ochre dust |
| `tile-canyon-sagebrush-dust` | Seamless dusty terracotta floor dotted with compact grey-green desert sagebrush tufts and tiny pale-gold rabbitbrush blooms |
| `tile-canyon-river-gorge` | Seamless bright turquoise-teal canyon river water with sinuous horizontal current lines and pale foam streaks |
| `tile-canyon-gorge-bank` | Jagged stepped terracotta sandstone ledge dusted with pebbles that meets the turquoise-teal river-gorge water colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-canyon-mesa-cap` | Seamless flat-topped warm ochre-and-sienna layered caprock flagstones with shallow eroded hollows |
| `tile-canyon-cliff-strata` | Seamless vertical red-rock canyon cliff face showing dramatic horizontal sedimentary strata bands in rust, ochre, cream, and deep burnt umber |
| `tile-canyon-mesa-corner` | Rounded transparent top-left outer mesa rim corner; the right and bottom edges carry the mesa-cap flagstones |
| `tile-canyon-prickly-pear` | Cluster of flat emerald-olive prickly pear cactus pads topped with bright coral-orange buds and tiny golden spine tufts on a soft shadow over a transparent ground; a floor overlay |
| `tile-canyon-layered-hoodoo` | Sculpted wind-eroded red-and-ochre sandstone hoodoo rock spire with banded sedimentary rings on a transparent ground; a floor overlay |
| `tile-canyon-plank-bridge` | Weathered desert canyon suspension walkway of parallel vertical sun-bleached timber planks flanked by parallel taut hemp side ropes along the top and bottom over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, current, and strata stroke extends past both edges
- Overlay tiles (prickly pear, layered hoodoo) and the transparent-backed pieces keep their alpha, so they sit on any slickrock, clay, gravel, or dust tile
- The gorge bank carries the river-gorge turquoise along its bottom edge, so a ledge strip joins the river water cleanly
- The corner tile carries the mesa-cap flagstones on its right and bottom sides, so it joins the caprock pixel for pixel

| Tile | Tiling |
|------|--------|
| red-sandstone | Wraps on both axes |
| cracked-clay | Wraps on both axes |
| red-gravel | Wraps on both axes |
| sagebrush-dust | Wraps on both axes |
| river-gorge | Wraps on both axes |
| gorge-bank | Wraps on the horizontal axis |
| mesa-cap | Wraps on both axes |
| cliff-strata | Wraps on both axes |
| mesa-corner | Edge piece; right and bottom edges match the mesa-cap tile pixel for pixel |
| prickly-pear | Overlay; place on any slickrock, clay, gravel, or dust tile |
| layered-hoodoo | Overlay; place on any slickrock, clay, gravel, or dust tile |
| plank-bridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of red-sandstone, cracked-clay, river-gorge, and cliff-strata.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the red sandstone reads as terracotta with fine ripples, the cracked clay as buff plates with dark gaps, the red gravel as rust chunks on ochre, the sagebrush dust as grey-green clumps on terracotta, the river gorge as turquoise water with white streaks, the mesa cap as ochre flagstones, and the cliff strata as broad rust, cream, and umber bands; the prickly pear, hoodoo, and plank bridge stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
