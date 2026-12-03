# Open Kit — Cobblestone Town Tiles

Twelve top-down tiles for medieval town levels: river-cobble streets, cream limestone plaza paving, packed dirt lanes, trimmed park lawn, clear canal water with a dressed-stone quay edge, a slate-blue roof with a rounded outer corner, a limestone wall face, a flower bed overlay, a fountain basin overlay, and a cobbled footbridge. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: weathered grey-ochre cobblestone, cream limestone, packed warm dirt, emerald lawn, blue-teal canal water, slate-blue shingle, and warm limestone masonry.

## Contents

| Tile | Function |
|------|----------|
| `tile-town-cobble-street` | Seamless rounded grey-and-warm-tan river cobblestones set in dark sandy mortar with subtle wear highlights |
| `tile-town-flagstone-plaza` | Seamless formal dressed cream-limestone town-square paving slabs in staggered ashlar rows with fine mortar lines and light corner chips |
| `tile-town-dirt-lane` | Seamless packed warm ochre-brown market lane dirt with soft horizontal wagon-rut ripples and scattered pale gravel pebbles |
| `tile-town-trimmed-lawn` | Seamless tidy bright-emerald town park grass with subtle mowing stripes, tiny clover leaves, and occasional pale daisies |
| `tile-town-canal-water` | Seamless clear blue-teal town canal water with gentle horizontal current ripples and soft sunlit glints |
| `tile-town-quay-edge` | Dressed stone canal embankment coping with iron mooring rings on a transparent ground, meeting the canal-water base colour at the bottom edge; repeats along the horizontal axis |
| `tile-town-slate-roof-top` | Seamless overlapping slate-blue roof shingles in neat staggered horizontal courses with subtle weathering variation |
| `tile-town-stone-wall-face` | Seamless warm medieval limestone block wall face in staggered courses with recessed mortar joints and subtle moss specks near the base |
| `tile-town-slate-roof-corner` | Outer slate roof corner with a rounded transparent top-left; the right and bottom edges carry the slate-roof-top shingles |
| `tile-town-flower-bed` | Tidy circular low stone garden planter rim filled with dark soil and bright crimson, gold, and violet blossom clusters on a transparent ground; a floor overlay |
| `tile-town-fountain-basin` | Top-down octagonal carved-limestone plaza fountain basin filled with clear blue rippling water and a central tiered stone spout with water arcs on a transparent ground; a floor overlay |
| `tile-town-arch-bridge` | Cobbled stone footbridge deck with low dressed-stone parapet curbs along the top and bottom edges over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every wavy stroke extends past both edges
- Overlay tiles (flower bed, fountain basin) and the transparent-backed pieces keep their alpha, so they sit on any lawn, plaza, street, or lane tile
- The quay-edge bottom edge settles to the base colour of the canal-water tile, so the quay sits directly above open water
- The corner tile carries the slate-roof-top shingles on its right and bottom sides, so it joins the roof pixel for pixel

| Tile | Tiling |
|------|--------|
| cobble-street | Wraps on both axes |
| flagstone-plaza | Wraps on both axes |
| dirt-lane | Wraps on both axes |
| trimmed-lawn | Wraps on both axes |
| canal-water | Wraps on both axes |
| quay-edge | Wraps on the horizontal axis |
| slate-roof-top | Wraps on both axes |
| stone-wall-face | Wraps on both axes |
| slate-roof-corner | Edge piece; right and bottom edges match the slate-roof-top tile pixel for pixel |
| flower-bed | Overlay; place on any lawn, plaza, street, or lane tile |
| fountain-basin | Overlay; place on any lawn, plaza, street, or lane tile |
| arch-bridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of cobble-street, flagstone-plaza, canal-water, and stone-wall-face.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the cobble street reads as a grey-tan mosaic, the flagstone plaza and the stone wall face both read as pale rows and differ by value (cream against ochre), the canal water and the fountain basin water share a blue-teal tone, and the cobble street and the bridge deck share stones; the dirt lane, lawn, quay edge, slate roof, flower bed, fountain, and bridge curbs stay distinct.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
