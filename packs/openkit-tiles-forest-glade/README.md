# Open Kit — Forest Glade Tiles

Twelve top-down tiles for woodland levels: two meadow grasses, a forest trail, a mossy floor, clear brook water with a grassy bank, an oak canopy with a rounded outer corner, a root-and-earth embankment, a fern and toadstool overlay, a fallen log overlay, and a timber footbridge. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One warm, sunlit palette runs through all twelve: emerald and moss greens, warm earth browns, clear teal water, and gold highlights.

## Contents

| Tile | Function |
|------|----------|
| `tile-forest-grass-lush` | Seamless lush woodland meadow grass with tufted blades and clover |
| `tile-forest-grass-wildflower` | Seamless forest grass scattered with tiny buttercup, daisy, and lavender blooms |
| `tile-forest-soil-trail` | Seamless packed earthen forest path with scattered pebbles, twigs, and dry cracks |
| `tile-forest-moss-floor` | Seamless deep mossy woodland floor with fallen oak leaves and pine needles |
| `tile-forest-brook-water` | Seamless clear woodland stream water with gentle current streaks and pebble hints |
| `tile-forest-brook-bank` | Grassy bank with an earthen lip on a transparent ground, meeting clear brook water that settles to the brook-water colour at the bottom edge; repeats along the horizontal axis |
| `tile-forest-canopy-top` | Seamless dense layered oak-leaf canopy for impassable tree walls |
| `tile-forest-cliff-hedge` | Seamless mossy earth embankment face with ledges, tangled roots, and embedded stones |
| `tile-forest-canopy-corner` | Outer forest canopy corner with a rounded, leaf-scalloped transparent top-left; the right and bottom edges carry the canopy-top leaves |
| `tile-forest-fern-cluster` | Vibrant green fern fronds with a small toadstool cluster on a transparent ground; a floor overlay |
| `tile-forest-fallen-log` | Mossy weathered fallen oak trunk with bark ridges, a cut end with growth rings, and a branch stub on a transparent ground; a floor overlay |
| `tile-forest-footbridge` | Rustic timber-plank footbridge on two round beams, lashed with twine, over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles**, not inventory icons.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with no visible joint; geometry is built to wrap, with every shape that touches an edge continuing on the opposite edge
- Overlay tiles (fern cluster, fallen log) and the transparent-backed pieces keep their alpha, so they can sit on any grass, trail, or moss tile
- The bank bottom edge settles to the colour of the brook-water tile, so the bank sits directly above brook water
- The corner tile uses the same leaves as the canopy-top tile on its right and bottom sides, so it joins the canopy with no joint

| Tile | Tiling |
|------|--------|
| grass-lush | Wraps on both axes |
| grass-wildflower | Wraps on both axes |
| soil-trail | Wraps on both axes |
| moss-floor | Wraps on both axes |
| brook-water | Wraps on both axes |
| brook-bank | Wraps on the horizontal axis |
| canopy-top | Wraps on both axes |
| cliff-hedge | Wraps on both axes |
| canopy-corner | Edge piece; right and bottom edges join the canopy-top leaves |
| fern-cluster | Overlay; place on any floor |
| fallen-log | Overlay; place on any floor |
| footbridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of grass-lush, soil-trail, brook-water, and canopy-top.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the two grasses, the moss floor, and the canopy settle into green textures that differ mostly by tone; the brook, bank, trail, embankment, log, fern, and bridge stay distinct.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
