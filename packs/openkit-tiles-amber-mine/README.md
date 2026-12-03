# Open Kit — Amber Mine Tileset

Twelve top-down tiles for subterranean resin-mine levels: dark shale courses with a rounded corner, branching resin veins, lignite chippings, honey-banded sediment, lumber-shored gallery coursework, a seep overhang above a honey-gold mere, stepped excavation benches, a fossil nodule overlay, a geode collar overlay, and a lumber trestle. Original CC0 geometry, drawn with solid fills only. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: radiant honey-resin, burnt orange, charcoal-brown shale, warm ochre, seasoned lumber, and gold gleams.

## Contents

| Tile | Function |
|------|----------|
| `tile-amber-shale-courses` | Seamless dark charcoal-brown lignite shale courses in strict staggered running bond with thin radiant honey-resin joints and fine laminations |
| `tile-amber-resin-vein` | Seamless raw dark shale floor traversed by meandering translucent gold-honey resin veins that branch only in three-way junctions |
| `tile-amber-lignite-chippings` | Seamless compacted dark-brown gallery floor of angular lignite chippings flecked with bright gold resin chips and ochre fines |
| `tile-amber-honey-banding` | Seamless banded sedimentary floor of warm ochre marl layers and fossilised honey-resin ripples |
| `tile-amber-gallery-shoring` | Seamless staggered dark-shale gallery coursework with warm resin pockets under a bold bolted lumber crown beam on each level |
| `tile-amber-seep-overhang` | Dark lignite gallery ledge with an overhang front and hanging resin beads that meets the sap-mere colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-amber-excavation-benches` | Seamless two-level stepped benching with ochre treads over staggered dark-shale courses and oozing gold resin runs |
| `tile-amber-sap-mere` | Seamless translucent honey-gold liquid resin with swirling gold currents and trapped air bubbles |
| `tile-amber-shale-corner` | Rounded transparent top-left outer shale corner with a honey-resin trim; the right and bottom edges carry the shale-courses pattern |
| `tile-amber-fossil-nodule` | Top-down gold resin nodule set in a dark shale matrix with a delicate trapped prehistoric frond frond inside on a transparent ground; a floor overlay |
| `tile-amber-geode-collar` | Top-down octagonal dark-shale collar with bolts framing a radiant gold prism of five radial facets on a transparent ground; a floor overlay |
| `tile-amber-sap-trestle` | Seasoned lumber trestle with parallel vertical boards between twin bolted side beams over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, reflection, and groove stroke extends past both edges
- Overlay tiles (fossil nodule, geode collar) and the transparent-backed pieces keep their alpha, so they sit on any shale, chippings, banding, or vein tile
- The seep overhang carries the sap-mere honey-gold along its bottom edge, so an overhang run joins the resin cleanly
- The corner tile carries the shale-courses pattern on its right and bottom sides, so it joins the shale courses pixel for pixel

| Tile | Tiling |
|------|--------|
| shale-courses | Wraps on both axes |
| resin-vein | Wraps on both axes |
| lignite-chippings | Wraps on both axes |
| honey-banding | Wraps on both axes |
| gallery-shoring | Wraps on both axes |
| seep-overhang | Wraps on the horizontal axis |
| excavation-benches | Wraps on both axes |
| sap-mere | Wraps on both axes |
| shale-corner | Edge piece; right and bottom edges match the shale-courses tile pixel for pixel |
| fossil-nodule | Overlay; place on any shale, chippings, banding, or vein tile |
| geode-collar | Overlay; place on any shale, chippings, banding, or vein tile |
| sap-trestle | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of shale-courses, resin-vein, sap-mere, and honey-banding.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the shale courses read as dark units with bright joints, the resin vein as bright lines on dark, the lignite chippings as dark speckle with gold, the honey banding as warm stripes, the gallery shoring as beams over dark courses, the excavation benches as ochre treads over dark courses, and the sap mere as warm orange; the fossil nodule, geode collar, and sap trestle stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
