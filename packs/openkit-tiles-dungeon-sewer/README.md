# Open Kit — Dungeon Sewer Tiles

Twelve top-down tiles for underground dungeon and canal sewer levels: rain-slicked wet cobblestones, mossy subterranean brick, a damp flagstone floor with seepage puddles, a heavy slab floor with a runoff channel, olive-emerald canal water with a stone canal curb, a dark vault roof with a rounded outer corner, an ashlar wall with a riveted iron pipe band, a round iron floor grate overlay, a glowing fungus cluster overlay, and a mossy stone walkway. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: cool damp slate-grey stone, dark wet mortar, olive-emerald water, bright chartreuse slime, rusted dark iron, and warm amber-teal fungus glow.

## Contents

| Tile | Function |
|------|----------|
| `tile-sewer-wet-cobble` | Seamless rain-slicked dark slate cobblestones with glossy wet sheen highlights and dark damp mortar joints |
| `tile-sewer-mossy-brick` | Seamless aged subterranean grey-green masonry bricks streaked with damp moss along the horizontal courses |
| `tile-sewer-damp-puddle` | Seamless dark wet cellar flagstones scattered with irregular glossy olive-teal seepage puddles and tiny water droplets |
| `tile-sewer-flagstone-drain` | Seamless heavy dressed dungeon floor slabs with a recessed narrow longitudinal runoff channel groove running horizontally through the center |
| `tile-sewer-canal-water` | Seamless murky olive-emerald underground canal water with slow dark current ripples, foam streaks, and glossy surface reflections |
| `tile-sewer-canal-curb` | Damp bevel-edged stone canal embankment lip with dark algae staining that meets the murky olive-emerald canal-water colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-sewer-vault-roof` | Seamless dark weathered cellar vault stone ceiling blocks with soot shadows and crisp chiseled bevels |
| `tile-sewer-arch-wall-face` | Seamless subterranean dungeon ashlar wall courses with a riveted dark-iron horizontal pipe band and damp moss drips |
| `tile-sewer-vault-corner` | Rounded transparent top-left outer vault roof corner; the right and bottom edges carry the vault-roof stone |
| `tile-sewer-iron-grate` | Circular riveted dark-iron floor drain frame with parallel vertical iron bars over a dark circular sump opening on a transparent ground; a floor overlay |
| `tile-sewer-fungus-cluster` | Cluster of glowing teal-and-amber subterranean shelf and cap mushrooms sprouting from a damp mossy stone mound on a transparent ground; a floor overlay |
| `tile-sewer-stone-walkway` | Narrow mossy dressed-stone canal footbridge slabs with low rusted-iron curb rails along the top and bottom edges over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, course, channel, and pipe stroke extends past both edges
- Overlay tiles (iron grate, fungus cluster) and the transparent-backed pieces keep their alpha, so they sit on any cobble, brick, flagstone, or slab tile
- The canal curb carries the canal-water olive-emerald along its bottom edge, so a curb strip joins the canal water cleanly
- The corner tile carries the vault-roof stone on its right and bottom sides, so it joins the roof pixel for pixel

| Tile | Tiling |
|------|--------|
| wet-cobble | Wraps on both axes |
| mossy-brick | Wraps on both axes |
| damp-puddle | Wraps on both axes |
| flagstone-drain | Wraps on both axes |
| canal-water | Wraps on both axes |
| canal-curb | Wraps on the horizontal axis |
| vault-roof | Wraps on both axes |
| arch-wall-face | Wraps on both axes |
| vault-corner | Edge piece; right and bottom edges match the vault-roof tile pixel for pixel |
| iron-grate | Overlay; place on any cobble, brick, flagstone, or slab tile |
| fungus-cluster | Overlay; place on any cobble, brick, flagstone, or slab tile |
| stone-walkway | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of wet-cobble, mossy-brick, canal-water, and arch-wall-face.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the wet cobble reads as glossy slate stones, the mossy brick as grey-green courses with green streaks, the damp puddle as dark slabs with teal pools, the drain floor as heavy slabs with a dark centre channel, the canal water as olive-emerald with pale foam, the vault roof as dark blocks, and the wall as grey courses around a dark iron band; the iron grate, fungus cluster, and walkway stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
