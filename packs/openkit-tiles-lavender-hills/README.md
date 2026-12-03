# Open Kit — Lavender Hills Tiles

Twelve top-down tiles for sunlit Provence-style lavender countryside and limestone hillside levels: parallel lavender rows, a limestone cobble path, a thyme meadow, hexagonal terracotta courtyard tiles, a sky-blue mill stream with a grassy bank, honey limestone terrace slabs with a rounded corner, a dry-stone retaining wall, an olive tree overlay, a lavender bush overlay, and a limestone footbridge. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: violet and lilac lavender, warm cream limestone, ochre and terracotta clay, silvery-sage olive foliage, and clear sky-blue water.

## Contents

| Tile | Function |
|------|----------|
| `tile-hills-lavender-rows` | Seamless sunlit lavender field arranged in parallel horizontal rows of lush violet-and-lilac bloom tufts separated by warm pale-ochre soil strips |
| `tile-hills-limestone-path` | Seamless pale cream-ivory limestone cobble path with dusty ochre earth seams and tiny thyme sprigs |
| `tile-hills-thyme-meadow` | Seamless sunlit pale sage-green hillside grass dotted with small clusters of soft lilac-pink wild thyme blossoms in five-petal and round clusters |
| `tile-hills-sunlit-terracotta` | Seamless warm handmade Provencal hexagonal terracotta courtyard tiles in soft sienna, apricot, and buff tones with three-way junctions |
| `tile-hills-mill-stream` | Seamless sparkling clear sky-blue hillside brook with gentle horizontal silver-white current ripples and smooth pale pebbles visible below |
| `tile-hills-stream-bank` | Grassy sage-and-limestone hillside bank dotted with tiny violet lavender tufts that meets the sky-blue mill-stream water colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-hills-courtyard-slab` | Seamless broad warm cream-and-honey dressed Provence limestone terrace flagstones with subtle fossil speckles |
| `tile-hills-dry-stone-wall` | Seamless horizontal stacked dry-stone pale limestone hillside retaining wall with tiny sage moss pockets between courses |
| `tile-hills-slab-corner` | Rounded transparent top-left outer limestone terrace corner; the right and bottom edges carry the courtyard-slab flagstones |
| `tile-hills-olive-tree` | Gnarled top-down silvery-sage olive tree canopy dappled with tiny dark-purple olives casting a soft warm shadow on a transparent ground; a floor overlay |
| `tile-hills-lavender-bush` | Plump rounded hillside lavender shrub bursting with radiating violet flower spikes from a silvery-green foliage mound on a transparent ground; a floor overlay |
| `tile-hills-stone-footbridge` | Rustic pale cream limestone footbridge laid in parallel vertical dressed stones edged by low parallel stone parapet curbs along the top and bottom over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, current, and course stroke extends past both edges
- Overlay tiles (olive tree, lavender bush) and the transparent-backed pieces keep their alpha, so they sit on any grass, soil, path, or slab tile
- The stream bank carries the mill-stream blue along its bottom edge, so a bank strip joins the stream water cleanly
- The corner tile carries the courtyard-slab stones on its right and bottom sides, so it joins the slab stones pixel for pixel

| Tile | Tiling |
|------|--------|
| lavender-rows | Wraps on both axes |
| limestone-path | Wraps on both axes |
| thyme-meadow | Wraps on both axes |
| sunlit-terracotta | Wraps on both axes |
| mill-stream | Wraps on both axes |
| stream-bank | Wraps on the horizontal axis |
| courtyard-slab | Wraps on both axes |
| dry-stone-wall | Wraps on both axes |
| slab-corner | Edge piece; right and bottom edges match the courtyard-slab tile pixel for pixel |
| olive-tree | Overlay; place on any grass, soil, path, or slab tile |
| lavender-bush | Overlay; place on any grass, soil, path, or slab tile |
| stone-footbridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of lavender-rows, sunlit-terracotta, mill-stream, and dry-stone-wall.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the lavender rows read as purple bands on ochre soil, the limestone path as cream cobbles, the thyme meadow as sage green with pink dots, the terracotta as a warm honeycomb, the mill stream as sky-blue water with white ripples, the courtyard slab as honey flagstones, and the dry-stone wall as stacked pale stones; the olive tree, lavender bush, and footbridge stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
