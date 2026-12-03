# Open Kit — Ancient Ruins Tiles

Twelve top-down tiles for overgrown classical-fantasy ruin levels: mossy flagstones, cracked ivory marble, ivy-tangled turf, crushed marble rubble, a jade-teal reflecting pool with a mossy limestone pool curb, a limestone terrace with a rounded outer corner, a carved ashlar wall with a scalloped molding band, a broken pillar overlay, an ivy urn overlay, and a marble stone causeway. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: weathered ivory-grey marble, deep emerald ivy and moss, slate-grey flagstone, pale limestone, jade-teal water, and warm sandstone.

## Contents

| Tile | Function |
|------|----------|
| `tile-ruin-mossy-flagstone` | Seamless ancient weathered pale-grey courtyard flagstones with emerald moss growing deep along the joints |
| `tile-ruin-cracked-marble` | Seamless pale ivory-and-dove temple marble slabs with delicate weathered hairline fissures that stay apart and soft stone veining |
| `tile-ruin-overgrown-turf` | Seamless wild deep-emerald courtyard grass tangled with trailing ivy vines and tiny pale sunken stone chips |
| `tile-ruin-gravel-rubble` | Seamless scattered pale-grey chiseled marble rubble chunks, dust, and crushed masonry gravel |
| `tile-ruin-reflecting-pool` | Seamless still jade-teal ancient courtyard pool water with gentle horizontal ripples, soft sunken mosaic-glint highlights, and subtle floating ivy leaves |
| `tile-ruin-pool-curb` | Carved mossy limestone basin coping curb that meets the jade-teal reflecting-pool colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-ruin-terrace-top` | Seamless weathered temple terrace limestone blocks with pale ochre lichen patches and crisp chiseled bevels |
| `tile-ruin-carved-wall-face` | Seamless weathered ashlar temple wall courses featuring a subtle carved scalloped and fluted horizontal relief molding band and creeping emerald ivy |
| `tile-ruin-terrace-corner` | Rounded transparent top-left outer ruin terrace corner; the right and bottom edges carry the terrace-top limestone |
| `tile-ruin-broken-pillar` | Top-down fluted ivory-marble broken column drum surrounded by mossy rubble chips and a curving ivy vine on a transparent ground; a floor overlay |
| `tile-ruin-ivy-urn` | Weathered carved-stone garden amphora urn overflowing with cascading emerald ivy leaves and a single pale six-petal blossom on a transparent ground; a floor overlay |
| `tile-ruin-stone-causeway` | Ancient dressed-marble courtyard causeway slabs with low mossy carved parapet curbs along the top and bottom edges over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple and course stroke extends past both edges
- Overlay tiles (broken pillar, ivy urn) and the transparent-backed pieces keep their alpha, so they sit on any flagstone, marble, turf, or rubble tile
- The pool curb carries the reflecting-pool jade-teal along its bottom edge, so a curb strip joins the pool water cleanly
- The corner tile carries the terrace-top limestone on its right and bottom sides, so it joins the terrace pixel for pixel

| Tile | Tiling |
|------|--------|
| mossy-flagstone | Wraps on both axes |
| cracked-marble | Wraps on both axes |
| overgrown-turf | Wraps on both axes |
| gravel-rubble | Wraps on both axes |
| reflecting-pool | Wraps on both axes |
| pool-curb | Wraps on the horizontal axis |
| terrace-top | Wraps on both axes |
| carved-wall-face | Wraps on both axes |
| terrace-corner | Edge piece; right and bottom edges match the terrace-top tile pixel for pixel |
| broken-pillar | Overlay; place on any flagstone, marble, turf, or rubble tile |
| ivy-urn | Overlay; place on any flagstone, marble, turf, or rubble tile |
| stone-causeway | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of mossy-flagstone, cracked-marble, reflecting-pool, and carved-wall-face.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the mossy flagstone reads as grey stones in green joints, the cracked marble as ivory slabs with fine lines, the turf as deep emerald grass, the rubble as pale chunks on grey, the reflecting pool as jade-teal with light ripple lines, the terrace as pale limestone blocks with ochre dots, and the carved wall as warm blocks around a fluted band; the broken pillar, ivy urn, and causeway stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
