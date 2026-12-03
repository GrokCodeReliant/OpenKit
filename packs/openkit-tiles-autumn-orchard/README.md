# Open Kit — Autumn Orchard Tiles

Twelve top-down tiles for autumn orchard levels: fallen-leaf carpet, amber meadow grass, tilled orchard soil, buff gravel footpath, cool creek water with a leafy grassy bank, a drystone terrace top with a rounded outer corner, a drystone retaining wall face, a pumpkin patch overlay, an apple stump overlay, and a split-oak footbridge. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: amber-ochre turf, crimson-russet-gold leaves, dark orchard loam, pale limestone gravel, cool slate-blue water, mossy fieldstone, and warm harvest orange and red.

## Contents

| Tile | Function |
|------|----------|
| `tile-autumn-fallen-leaves` | Seamless rich carpet of overlapping burnt-orange, crimson, and golden maple and oak autumn leaves over dark woodland loam |
| `tile-autumn-amber-grass` | Seamless warm golden-olive autumn meadow turf with subtle tufted grass blades and scattered amber leaf flecks |
| `tile-autumn-soil-furrow` | Seamless tilled dark-brown orchard and garden soil in gentle horizontal furrows with subtle clod texture and tiny pale pebbles |
| `tile-autumn-gravel-path` | Seamless packed warm buff-and-grey orchard gravel footpath with rounded pebbles and scattered fallen red leaves along the grit |
| `tile-autumn-creek-water` | Seamless cool clear slate-blue autumn brook water with gentle horizontal ripples, sunlit glints, and a few tiny floating golden leaves |
| `tile-autumn-creek-bank` | Leafy grassy stream bank on a transparent ground overhanging the cool slate-blue creek-water base colour at the bottom edge; repeats along the horizontal axis |
| `tile-autumn-stone-wall-top` | Seamless mossy drystone orchard terrace capstones in warm russet-grey fieldstone with tiny amber moss tufts in the joints |
| `tile-autumn-stone-wall-face` | Seamless stacked drystone orchard retaining wall face in warm weathered fieldstone courses with tucked golden leaves |
| `tile-autumn-stone-wall-corner` | Outer drystone terrace corner with a rounded transparent top-left; the right and bottom edges carry the stone-wall-top fieldstones |
| `tile-autumn-pumpkin-patch` | Cluster of three plump ribbed orange harvest pumpkins with curling green vines and broad autumn leaves on a transparent ground; a floor overlay |
| `tile-autumn-apple-stump` | Weathered cut apple-tree stump surrounded by fallen crimson and gold apples and curled russet leaves on a transparent ground; a floor overlay |
| `tile-autumn-wood-bridge` | Rustic split-oak timber orchard footbridge planks with warm wooden side rails and a few blown autumn leaves over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every wavy stroke extends past both edges
- Overlay tiles (pumpkin patch, apple stump) and the transparent-backed pieces keep their alpha, so they sit on any grass, soil, gravel, or leaf tile
- The creek-bank bottom edge settles to the base colour of the creek-water tile, so the bank sits directly above open water
- The corner tile carries the stone-wall-top fieldstones on its right and bottom sides, so it joins the terrace pixel for pixel

| Tile | Tiling |
|------|--------|
| fallen-leaves | Wraps on both axes |
| amber-grass | Wraps on both axes |
| soil-furrow | Wraps on both axes |
| gravel-path | Wraps on both axes |
| creek-water | Wraps on both axes |
| creek-bank | Wraps on the horizontal axis |
| stone-wall-top | Wraps on both axes |
| stone-wall-face | Wraps on both axes |
| stone-wall-corner | Edge piece; right and bottom edges match the stone-wall-top tile pixel for pixel |
| pumpkin-patch | Overlay; place on any grass, soil, gravel, or leaf tile |
| apple-stump | Overlay; place on any grass, soil, gravel, or leaf tile |
| wood-bridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of fallen-leaves, amber-grass, creek-water, and stone-wall-face.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the fallen-leaf carpet reads as warm orange-red confetti on dark loam, the amber grass settles into a soft golden-olive, the gravel path reads as a speckled buff-grey, the stone wall top and the stone wall face share a russet-grey fieldstone value and differ by layout (polygonal slabs against stacked courses), and the creek water and the creek bank water share a slate-blue tone; the soil furrow, the bank, the pumpkins, the apple stump, and the bridge stay distinct.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
