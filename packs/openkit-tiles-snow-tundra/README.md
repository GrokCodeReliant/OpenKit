# Open Kit — Snow Tundra Tiles

Twelve top-down tiles for alpine and arctic levels: fresh and packed snow, frozen tundra ground, glacial ice, frigid water with an icy bank, a snow-capped cliff plateau with a rounded outer corner, a frosted cliff face, a pine cluster overlay, an ice spire overlay, and a frosted timber bridge. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One crisp winter palette runs through all twelve: cool snow whites, glacial sky blues, slate stone, and evergreen pine.

## Contents

| Tile | Function |
|------|----------|
| `tile-tundra-snow-fresh` | Seamless wind-rippled fresh snowfield with cool-blue drift shadows |
| `tile-tundra-snow-packed` | Seamless trodden icy-snow trail with scattered frost-crusted pebbles |
| `tile-tundra-permafrost` | Seamless frozen rocky tundra ground with tufts of pale winter sedge, lichen, and snow in the joints |
| `tile-tundra-ice-sheet` | Seamless clear glacial blue ice floor with fine fracture lines, air bubbles, and pale frost reflections |
| `tile-tundra-water-icy` | Seamless frigid dark-navy arctic stream water with drifting slush streaks |
| `tile-tundra-ice-shore` | Snow-and-ice bank on a transparent ground, with an icicle-rimmed ice edge meeting frigid water that settles to the water-icy colour at the bottom edge; repeats along the horizontal axis |
| `tile-tundra-cliff-top` | Seamless snow-capped rugged alpine rock plateau of slate boulders |
| `tile-tundra-cliff-face` | Seamless steep frosted granite cliff face with snow-lipped, icicle-rimmed ledges and dark crevices |
| `tile-tundra-cliff-corner` | Outer snow-capped cliff corner with a rounded transparent top-left; the right and bottom edges carry the cliff-top rock |
| `tile-tundra-pine-sapling` | Snow-laden evergreen pine cluster on a snowdrift, on a transparent ground; a floor overlay |
| `tile-tundra-ice-spire` | Jagged glacial ice crystal cluster sprouting from a snowdrift on a transparent ground; a floor overlay |
| `tile-tundra-timber-bridge` | Frosted timber plank bridge on two round beams with snow-dusted edges and iron bands, over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles**, not inventory icons.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with no visible joint; geometry is built to wrap, with every shape that touches an edge continuing on the opposite edge
- Overlay tiles (pine sapling, ice spire) and the transparent-backed pieces keep their alpha, so they can sit on any snow, ice, or ground tile
- The shore bottom edge settles to the colour of the water-icy tile, so the shore sits directly above frigid water
- The corner tile uses the same rock as the cliff-top tile on its right and bottom sides, so it joins the plateau with no joint

| Tile | Tiling |
|------|--------|
| snow-fresh | Wraps on both axes |
| snow-packed | Wraps on both axes |
| permafrost | Wraps on both axes |
| ice-sheet | Wraps on both axes |
| water-icy | Wraps on both axes |
| ice-shore | Wraps on the horizontal axis |
| cliff-top | Wraps on both axes |
| cliff-face | Wraps on both axes |
| cliff-corner | Edge piece; right and bottom edges join the cliff-top rock |
| pine-sapling | Overlay; place on any floor |
| ice-spire | Overlay; place on any floor |
| timber-bridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of snow-fresh, permafrost, ice-sheet, and cliff-face.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the fresh snow and the packed snow settle into similar pale blue-white textures, and the cliff-top and cliff-corner rock merge; the ice, water, shore, permafrost, cliff-face, pine, spire, and bridge stay distinct.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
