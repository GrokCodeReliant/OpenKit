# Open Kit — Sunlit Vineyard Tiles

Twelve top-down tiles for sun-drenched Mediterranean sloping vineyard levels: furrowed red loam, honey travertine flagstones, a crushed-stone estate lane, a burnt-sienna clay patio with a rounded corner, a turquoise irrigation canal with a cut-stone bank, a tiered retaining wall with trailing ivy, an overhead grapevine pergola, a grape arbor overlay, a cypress overlay, and an arched travertine footbridge. Original CC0 geometry, drawn with solid fills only. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: warm ochre stone, red-ochre loam, deep vine green, indigo-purple grapes, turquoise water, and burnt-sienna clay.

## Contents

| Tile | Function |
|------|----------|
| `tile-vineyard-red-loam` | Seamless sun-warmed red-ochre furrowed vineyard earth with scattered pale pebbles and wild herb tufts |
| `tile-vineyard-travertine-flagstone` | Seamless warm honey-ochre travertine flagstones in staggered running bond with dusty mortar seams and T-joints |
| `tile-vineyard-gravel-lane` | Seamless pale cream crushed-stone estate path with faint wheel-rut shading and fallen silver-green leaves |
| `tile-vineyard-sienna-patio` | Seamless warm burnt-sienna clay paving tiles in staggered running bond with T-joints |
| `tile-vineyard-canal-water` | Seamless clear turquoise stone-bedded irrigation water with sunlit ripples and floating vine leaves |
| `tile-vineyard-canal-bank` | Warm ochre cut-stone canal lip with grass and herb tufts that meets the canal-water colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-vineyard-retaining-wall` | Seamless tiered warm stone terrace retaining wall with protruding shadow ledges and trailing ivy |
| `tile-vineyard-trellis-canopy` | Seamless overhead parallel wooden pergola slats draped in lush grapevine leaves and indigo grape clusters |
| `tile-vineyard-patio-corner` | Rounded transparent top-left outer clay patio corner; the right and bottom edges carry the sienna-patio tiles |
| `tile-vineyard-grape-arbor` | Top-down grapevine bush cluster with broad lobed leaves and ripe purple grape bunches on a transparent ground; a floor overlay |
| `tile-vineyard-cypress-tree` | Top-down deep-emerald Mediterranean cypress canopy with a tight tufted foliage spiral and a long soft shadow on a transparent ground; a floor overlay |
| `tile-vineyard-arch-bridge` | Arched pale travertine footbridge with parallel paving blocks between two low stone parapets along the top and bottom over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, reflection, and groove stroke extends past both edges
- Overlay tiles (grape arbor, cypress tree) and the transparent-backed pieces keep their alpha, so they sit on any loam, gravel, stone, or patio tile
- The canal bank carries the canal-water turquoise along its bottom edge, so a bank strip joins the canal-water water cleanly
- The corner tile carries the sienna-patio plates on its right and bottom sides, so it joins the clay tiles pixel for pixel

| Tile | Tiling |
|------|--------|
| red-loam | Wraps on both axes |
| travertine-flagstone | Wraps on both axes |
| gravel-lane | Wraps on both axes |
| sienna-patio | Wraps on both axes |
| canal-water | Wraps on both axes |
| canal-bank | Wraps on the horizontal axis |
| retaining-wall | Wraps on both axes |
| trellis-canopy | Wraps on both axes |
| patio-corner | Edge piece; right and bottom edges match the sienna-patio tile pixel for pixel |
| grape-arbor | Overlay; place on any loam, gravel, stone, or patio tile |
| cypress-tree | Overlay; place on any loam, gravel, stone, or patio tile |
| arch-bridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of red-loam, travertine-flagstone, canal-water, and sienna-patio.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the red loam reads as warm striped earth, the travertine flagstones as honey blocks, the gravel lane as pale speckled stone, the sienna patio as warm square tiles, the canal water as bright turquoise, the retaining wall as pale terraced bands, and the trellis canopy as wood slats with green leaves and purple grapes; the grape arbor, cypress tree, and arch bridge stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
