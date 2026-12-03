# Open Kit — Cloud Citadel Tiles

Twelve top-down tiles for luminous sky-island cloud citadel levels: a billowing cumulus sea, polished ivory marble flooring, alabaster pebble courtyards, celadon sky-garden moss, a radiant azure reflecting pool with a marble coping edge, a gilded hexagonal terrace with a rounded corner, gold-trimmed parapet masonry, a wind-swept cloud-pine bonsai overlay, a celestial lotus cluster overlay, and an aerial marble footbridge. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: sunlit ivory-white marble, pale brushed gold, silver-white and periwinkle cloud, sky-cerulean water, and soft celadon green.

## Contents

| Tile | Function |
|------|----------|
| `tile-cloud-cumulus-sea` | Seamless billowing silver-white and soft periwinkle-blue cumulus cloud deck seen from above, with warm sunlit golden-cream cloud crests |
| `tile-cloud-marble-floor` | Seamless polished ivory-white celestial marble flagstones in staggered running bond, threaded with delicate diagonal pale-gold mineral veins |
| `tile-cloud-alabaster-pebble` | Seamless smooth rounded pale pearl-white and celadon alabaster courtyard stones set in warm ivory grout |
| `tile-cloud-sky-moss` | Seamless soft luminous celadon-mint sky-garden turf dotted with tiny five-petal golden-white star blossoms |
| `tile-cloud-azure-pool` | Seamless radiant sky-cerulean reflecting pool water with shimmering pale-gold light ripples and soft drifting cloud reflections |
| `tile-cloud-pool-edge` | Carved ivory marble coping rim and celadon moss terrace that meet the azure-pool water colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-cloud-gilded-terrace` | Seamless hexagonal pale-cream and champagne-gold inlaid sanctuary terrace pavers with three-way junctions |
| `tile-cloud-parapet-wall` | Seamless horizontal layered ivory marble and gold-trimmed cloud-citadel masonry courses with fine recessed shadow grooves |
| `tile-cloud-terrace-corner` | Rounded transparent top-left outer gilded marble terrace corner; the right and bottom edges carry the gilded-terrace pavers |
| `tile-cloud-golden-bonsai` | Sculpted wind-swept sky-island cloud-pine tree with layered celadon-emerald foliage pads tipped in gold, casting a soft periwinkle shadow on a transparent ground; a floor overlay |
| `tile-cloud-lotus-cluster` | Radiant cluster of three multi-petal pale-pearl and rose-gold celestial lotus blooms resting on broad celadon lily pads on a transparent ground; a floor overlay |
| `tile-cloud-sky-bridge` | Luminous ivory marble parallel-slab aerial footbridge bordered by twin gold-trimmed marble parapet rails along the top and bottom over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, reflection, and groove stroke extends past both edges
- Overlay tiles (golden bonsai, lotus cluster) and the transparent-backed pieces keep their alpha, so they sit on any marble, moss, pebble, or terrace tile
- The pool edge carries the azure-pool cerulean along its bottom edge, so a coping strip joins the azure-pool water cleanly
- The corner tile carries the gilded-terrace plates on its right and bottom sides, so it joins the hexagonal pavers pixel for pixel

| Tile | Tiling |
|------|--------|
| cumulus-sea | Wraps on both axes |
| marble-floor | Wraps on both axes |
| alabaster-pebble | Wraps on both axes |
| sky-moss | Wraps on both axes |
| azure-pool | Wraps on both axes |
| pool-edge | Wraps on the horizontal axis |
| gilded-terrace | Wraps on both axes |
| parapet-wall | Wraps on both axes |
| terrace-corner | Edge piece; right and bottom edges match the gilded-terrace tile pixel for pixel |
| golden-bonsai | Overlay; place on any marble, moss, pebble, or terrace tile |
| lotus-cluster | Overlay; place on any marble, moss, pebble, or terrace tile |
| sky-bridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of cumulus-sea, marble-floor, azure-pool, and gilded-terrace.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the cumulus sea reads as white clouds on periwinkle, the marble floor as ivory slabs with gold lines, the alabaster pebbles as pearl and mint stones, the sky moss as mint green with pale stars, the azure pool as bright cerulean water, the gilded terrace as cream hexagons with gold outlines, and the parapet wall as ivory courses with gold bands; the golden bonsai, lotus cluster, and sky bridge stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
