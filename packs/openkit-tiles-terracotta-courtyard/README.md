# Open Kit — Terracotta Courtyard Tileset

Twelve top-down tiles for sun-drenched Mediterranean courtyard levels: russet cotto flags with a rounded corner, glazed majolica fish scales, a riverstone walk, warm lime stucco, a pantile-crowned yard enclosure, a terracotta kerb above a turquoise cistern, stepped stucco flights, turquoise cistern ripples, a majolica medallion overlay, an oleaster planter overlay, and an olivewood footway. Original CC0 geometry, drawn with solid fills only. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: russet terracotta, lime-white plaster, cobalt blue, saffron ochre, weathered olivewood, and cool turquoise.

## Contents

| Tile | Function |
|------|----------|
| `tile-plaza-cotto-bond` | Seamless warm russet cotto courtyard flags in strict staggered running bond with sandy lime grout and kiln mottling |
| `tile-plaza-majolica-scales` | Seamless hand-glazed cobalt-blue, cream, and saffron-ochre majolica fish-scale paving built from curved scales with glazed roundel motifs |
| `tile-plaza-riverstone-walk` | Seamless Mediterranean courtyard walk of rounded cream, slate-grey, and ochre riverstones set in pale mortar in gently curving lines |
| `tile-plaza-lime-stucco` | Seamless warm sun-baked whitewashed lime plaster ground with gentle trowel arcs and fine terracotta bloom |
| `tile-plaza-pantile-enclosure` | Staggered whitewashed plaster yard enclosure with limewash flakes showing the cotto beneath, crowned by scalloped ruddy cotto barrel eave tiles along the top edge; transparent top edge; repeats along the horizontal axis |
| `tile-plaza-cistern-kerb` | Warm terracotta bullnose kerb over a glazed cobalt front course, dropping into a cool turquoise cistern that meets the cistern-ripple colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-plaza-stucco-flights` | Seamless two-level stepped courtyard flights with lime-plaster treads and rounded nosings over staggered terracotta risers |
| `tile-plaza-cistern-ripple` | Seamless clear turquoise cistern surface over a staggered glazed floor, with dancing caustic light, pale-aqua surface ripples, and bright glints |
| `tile-plaza-cotto-corner` | Rounded transparent top-left outer cotto corner with a lime-white trim; the right and bottom edges carry the cotto-bond pattern |
| `tile-plaza-majolica-medallion` | Top-down circular glazed ceramic medallion in a terracotta frame with a cobalt band, a saffron dot border, and a six-petalled saffron floral bloom on a cream centre, on a transparent ground; a floor overlay |
| `tile-plaza-planter-kerb` | Top-down octagonal terracotta planter kerb filled with rich dark humus, an oleaster stub, and five radial oleaster sprigs with small black olives, on a transparent ground; a floor overlay |
| `tile-plaza-olivewood-footway` | Sun-weathered olivewood yard footway with parallel vertical slats between twin pegged side rails over a turquoise cistern runnel with lime-plaster rims; transparent top and bottom margins; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, caustic, and groove stroke extends past both edges
- Overlay tiles (majolica medallion, planter kerb) and the transparent-backed pieces keep their alpha, so they sit on any cotto, majolica, riverstone, or stucco tile
- The cistern kerb carries the cistern-ripple turquoise along its bottom edge, so a kerb run joins the cistern cleanly
- The corner tile carries the cotto-bond pattern on its right and bottom sides, so it joins the cotto bond pixel for pixel

| Tile | Tiling |
|------|--------|
| cotto-bond | Wraps on both axes |
| majolica-scales | Wraps on both axes |
| riverstone-walk | Wraps on both axes |
| lime-stucco | Wraps on both axes |
| pantile-enclosure | Wraps on the horizontal axis |
| cistern-kerb | Wraps on the horizontal axis |
| stucco-flights | Wraps on both axes |
| cistern-ripple | Wraps on both axes |
| cotto-corner | Edge piece; right and bottom edges match the cotto-bond tile pixel for pixel |
| majolica-medallion | Overlay; place on any cotto, majolica, riverstone, or stucco tile |
| planter-kerb | Overlay; place on any cotto, majolica, riverstone, or stucco tile |
| olivewood-footway | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of cotto-bond, majolica-scales, riverstone-walk, and cistern-ripple.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the cotto bond reads as warm russet-brown flags with pale lines, the majolica scales as a cobalt, cream, and saffron scallop, the riverstone walk as a speckled riverstone spread, the lime stucco as soft cream, the stucco flights as white treads over terracotta risers, and the cistern ripple as bright turquoise; the majolica medallion and planter kerb stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
