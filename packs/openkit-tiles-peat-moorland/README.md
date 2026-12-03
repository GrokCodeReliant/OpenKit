# Open Kit — Peat Moorland Tileset

Twelve top-down tiles for misty highland moor levels: ling sward with a rounded corner, cottongrass sedge, turbary sods, granite grus, a drystone dyke, a burn brae above tea-brown burn, stepped hagg risers, a peat-stained tea burn, a mire flush overlay, a tor clitter overlay, and a clapper causey. Original CC0 geometry, drawn with solid fills only. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: dark umber sod, muted plum-magenta and dusky-violet ling, khaki-rust bracken and sphagnum, pale cottongrass, cool weathered grey granite, and tea-brown burn.

## Contents

| Tile | Function |
|------|----------|
| `tile-moor-ling-sward` | Seamless dark umber moor sod scattered with low dusky-plum ling clumps and khaki-brown moor bents fans |
| `tile-moor-cottongrass-sedge` | Seamless soaked khaki-rust sphagnum dotted with sedge fans and nodding white cottongrass plumes |
| `tile-moor-turbary-sods` | Seamless stacked dark brown hand-cut sods in staggered horizontal bands, each with a fibrous top skin and spade marks |
| `tile-moor-grus-spread` | Seamless highland grus of weathered grey granite chips over brown-grey fines, with sparse moor bents |
| `tile-moor-drystone-dyke` | Seamless cool grey granite drystone dyke in staggered stretcher bands with pinners and pale crottle flecks |
| `tile-moor-burn-brae` | Overhanging ling and umber sod brae above dark tea-brown burn, meeting the tea-burn colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-moor-hagg-risers` | Seamless two-level stepped umber sod landings with ling and moor bents, over staggered grey granite risers |
| `tile-moor-tea-burn` | Seamless peat-stained tea-brown highland burn with pale foam flecks, gentle current lines, and gilt sheen |
| `tile-moor-ling-corner` | Rounded transparent top-left outer ling corner with a rust-brown trim; the right and bottom edges carry the ling-sward pattern |
| `tile-moor-mire-flush` | Top-down oval dark peaty flush girdled by khaki-rust sphagnum and cottongrass tufts, with a pale overcast sheen, on a transparent ground; a floor overlay |
| `tile-moor-tor-clitter` | Top-down rounded weathered grey granite tor group with bedding joints, loose clitter, and a ling girdle, on a transparent ground; a floor overlay |
| `tile-moor-clapper-causey` | Paired rough-hewn grey granite clapper flags in staggered runs above the tea-brown burn, with ling-topped sod banks; transparent top and bottom margins; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail through every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every caustic, swell, and groove stroke extends past both edges
- Overlay tiles (mire flush, tor clitter) and the transparent-backed pieces keep their alpha, so they sit on any ling, sedge, sod, or grus tile
- The burn brae carries the tea-burn colour along its bottom edge, so a brae run joins the burn cleanly
- The corner tile carries the ling-sward pattern on its right and bottom sides, so it joins the ling sward pixel for pixel

| Tile | Tiling |
|------|--------|
| ling-sward | Wraps on both axes |
| cottongrass-sedge | Wraps on both axes |
| turbary-sods | Wraps on both axes |
| grus-spread | Wraps on both axes |
| drystone-dyke | Wraps on both axes |
| burn-brae | Wraps on the horizontal axis |
| hagg-risers | Wraps on both axes |
| tea-burn | Wraps on both axes |
| ling-corner | Edge piece; right and bottom edges match the ling-sward tile pixel for pixel |
| mire-flush | Overlay; place on any ling, sedge, sod, or grus tile |
| tor-clitter | Overlay; place on any ling, sedge, sod, or grus tile |
| clapper-causey | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of ling-sward, cottongrass-sedge, drystone-dyke, and tea-burn.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the ling sward reads as umber sod with plum dots, the cottongrass sedge as khaki sphagnum with white dots, the turbary sods as dark brown bands, the grus spread as grey speckle, the drystone dyke as grey coursework, the hagg risers as umber landings over grey risers, and the tea burn as warm tea-brown; the mire flush and tor clitter stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
