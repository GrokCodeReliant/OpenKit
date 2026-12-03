# Open Kit — Alpine Highlands Tiles

Twelve top-down tiles for alpine highland levels: mauve heather on olive moss, blue-grey granite scree, a sage alpine meadow with tiny wildflowers, lichen-blotched boulders, clear turquoise tarn water with a pebbled tarn shore, a granite plateau top with a rounded outer corner, a layered granite cliff face with grassy ledges, a spruce sapling overlay, a trail cairn overlay, and a pale pine trail-step walkway. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: cool blue-grey granite, warm purple-mauve heather, sage and olive grass, pale mint and ochre lichen, glacial turquoise, dark spruce green, and weathered pale pine.

## Contents

| Tile | Function |
|------|----------|
| `tile-alpine-heather-moss` | Seamless low mounded purple-mauve heather clumps on soft olive moss |
| `tile-alpine-granite-scree` | Seamless loose angular blue-grey granite scree shards and pebbles of mixed sizes |
| `tile-alpine-meadow-grass` | Seamless sage-green alpine turf with small scattered pale-blue and white five- and six-petal wildflowers |
| `tile-alpine-lichen-boulders` | Seamless field of rounded granite boulders blotched with pale mint and ochre lichen, with turf in the gaps |
| `tile-alpine-tarn-water` | Seamless clear glacial turquoise lake water with gentle horizontal ripples and soft sky-glint highlights |
| `tile-alpine-tarn-shore` | Rounded grey shore pebbles and a mossy bank that meets the turquoise tarn-water colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-alpine-cliff-top` | Seamless weathered slate-grey granite plateau slabs with lichen patches and crisp bevels |
| `tile-alpine-cliff-face` | Seamless layered granite cliff strata with horizontal ledges and tufts of grass on the ledges |
| `tile-alpine-cliff-corner` | Rounded transparent top-left outer plateau corner; the right and bottom edges carry the cliff-top granite |
| `tile-alpine-pine-sapling` | Top-down young spruce sapling as stacked tiered round needle layers with a soft contact shadow on a transparent ground; a floor overlay |
| `tile-alpine-cairn-stack` | Balanced stack of five smooth flat grey trail-marker stones with a little moss on a transparent ground; a floor overlay |
| `tile-alpine-trail-steps` | Weathered pale pine timber trail step boards laid in parallel, edged by low mossy stone curbs along the top and bottom over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple and strata stroke extends past both edges
- Overlay tiles (spruce sapling, cairn stack) and the transparent-backed pieces keep their alpha, so they sit on any heather, scree, grass, or boulder tile
- The tarn shore carries the tarn-water turquoise along its bottom edge, so a shore strip joins the tarn water cleanly
- The corner tile carries the cliff-top granite on its right and bottom sides, so it joins the plateau pixel for pixel

| Tile | Tiling |
|------|--------|
| heather-moss | Wraps on both axes |
| granite-scree | Wraps on both axes |
| meadow-grass | Wraps on both axes |
| lichen-boulders | Wraps on both axes |
| tarn-water | Wraps on both axes |
| tarn-shore | Wraps on the horizontal axis |
| cliff-top | Wraps on both axes |
| cliff-face | Wraps on both axes |
| cliff-corner | Edge piece; right and bottom edges match the cliff-top tile pixel for pixel |
| pine-sapling | Overlay; place on any heather, scree, grass, or boulder tile |
| cairn-stack | Overlay; place on any heather, scree, grass, or boulder tile |
| trail-steps | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of heather-moss, granite-scree, tarn-water, and cliff-face.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the heather moss reads as mauve mounds on olive, the granite scree as pale blue-grey shards on a dark ground, the meadow grass as sage turf with light dots, the lichen boulders as grey stones on green, the tarn water as turquoise with light ripple lines, the cliff top as blue-grey blocks, and the cliff face as grey strata bands with green ledge tufts; the sapling, cairn, and trail steps stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
