# Open Kit — Meadow Farmland Tiles

Twelve top-down tiles for sunny pastoral farm levels: a clover meadow, freshly plowed earth, a golden wheat field, a worn pasture lane, a clear irrigation brook with a clover brook bank, a golden thatched hay-loft roof with a rounded outer corner, a drystone field wall, a wildflower tuft overlay, a coiled hay bale overlay, and a pine plank footbridge. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: bright clover green, rich chocolate loam, ripe golden wheat, warm buff-ochre lane, sky-blue water, grey-tan limestone, crimson poppies, buttercup yellow, and golden straw.

## Contents

| Tile | Function |
|------|----------|
| `tile-farm-clover-meadow` | Seamless lush sunny pasture green filled with soft grass tufts and three-leaf clover patches |
| `tile-farm-plowed-earth` | Seamless freshly plowed dark chocolate farmland soil in neat parallel horizontal ridges with damp furrow shading |
| `tile-farm-wheat-field` | Seamless dense golden ripe wheat stalks and plump grain heads swaying gently in horizontal rows |
| `tile-farm-pasture-path` | Seamless worn buff-ochre dirt farm lane with soft wheel tracks and scattered tiny grass tufts along the edges |
| `tile-farm-irrigation-brook` | Seamless clear sky-blue farm brook water with gentle horizontal ripples, pale sandy pebbles beneath, and sunlit glints |
| `tile-farm-brook-bank` | Grassy clover stream bank with tiny reeds that meets the clear sky-blue irrigation-brook colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-farm-hay-loft-top` | Seamless warm golden-straw thatched barn roof texture in neat overlapping horizontal reed bundles |
| `tile-farm-stone-fence-face` | Seamless stacked country drystone pasture wall face in warm grey-tan fieldstone with tiny green lichen specks |
| `tile-farm-hay-loft-corner` | Rounded transparent top-left outer thatched roof corner; the right and bottom edges carry the hay-loft-top thatch |
| `tile-farm-wildflower-tuft` | Cheerful meadow wildflower cluster with five-petal crimson poppies, six-petal golden buttercups, and fresh green leaves on a transparent ground; a floor overlay |
| `tile-farm-hay-bale-ring` | Round coiled golden-straw harvest hay bale bound with two parallel hemp twine bands and loose straw wisps around its base on a transparent ground; a floor overlay |
| `tile-farm-plank-footbridge` | Rustic weathered pine farm brook footbridge planks with side rail logs over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, furrow, and thatch stroke extends past both edges
- Overlay tiles (wildflower tuft, hay bale) and the transparent-backed pieces keep their alpha, so they sit on any meadow, soil, lane, or crop tile
- The brook bank carries the irrigation-brook sky-blue along its bottom edge, so a bank strip joins the brook water cleanly
- The corner tile carries the hay-loft-top thatch on its right and bottom sides, so it joins the roof pixel for pixel

| Tile | Tiling |
|------|--------|
| clover-meadow | Wraps on both axes |
| plowed-earth | Wraps on both axes |
| wheat-field | Wraps on both axes |
| pasture-path | Wraps on both axes |
| irrigation-brook | Wraps on both axes |
| brook-bank | Wraps on the horizontal axis |
| hay-loft-top | Wraps on both axes |
| stone-fence-face | Wraps on both axes |
| hay-loft-corner | Edge piece; right and bottom edges match the hay-loft-top tile pixel for pixel |
| wildflower-tuft | Overlay; place on any meadow, soil, lane, or crop tile |
| hay-bale-ring | Overlay; place on any meadow, soil, lane, or crop tile |
| plank-footbridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of clover-meadow, wheat-field, irrigation-brook, and stone-fence-face.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the clover meadow reads as a bright green field with darker clover dots, the plowed earth as chocolate stripes, the wheat field as a dense golden stipple, the pasture lane as warm buff with soft tracks, the irrigation brook as sky-blue with light ripple lines, the thatch as golden overlapping bands, and the stone wall as tan blocks over dark joints; the wildflower tuft, hay bale, and footbridge stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
