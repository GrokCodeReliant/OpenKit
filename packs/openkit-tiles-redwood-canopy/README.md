# Open Kit — Redwood Canopy Tileset

Twelve top-down tiles for towering old-growth redwood levels: rust needle duff with a rounded corner, a redwood sorrel carpet, a swordfern understory, cushioned humus, round-ended bole cribbing, a duff shoreline above a tannin rill, stepped root treads, a clear tannin rill, a heartwood rings overlay, a fairy circle overlay, and a puncheon footwalk. Original CC0 geometry, drawn with solid fills only. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: russet-cinnamon bark, dark-chocolate humus, rust needles, vivid swordfern and sorrel greens, misty sage, pale sunbeam dapples, and tea-brown tannin.

## Contents

| Tile | Function |
|------|----------|
| `tile-sequoia-needle-duff` | Seamless soft rust-brown redwood needle litter combed into gentle drifts, with scattered small cones and twig bits on dark-chocolate humus |
| `tile-sequoia-sorrel-carpet` | Seamless dense redwood sorrel ground cover of three-part heart-shaped leaflets with small pale-pink blooms |
| `tile-sequoia-swordfern-understory` | Seamless arching swordfern frond sprays fanning from scattered crowns over dark humus and needle litter |
| `tile-sequoia-cushion-humus` | Seamless dark humus dotted with soft sage and emerald verdure cushions with bright dew dots and a few needles |
| `tile-sequoia-bole-cribbing` | Staggered round-ended redwood bole cribbing in horizontal layers with fibrous russet bark, topped by a soft green verdure pad along the top edge; transparent top edge; repeats along the horizontal axis |
| `tile-sequoia-tannin-shoreline` | Needle-duff rise with a dark eroded front and trailing rootlets above a verdure-flecked stony fringe, dropping into clear tea-brown tannin rill that meets the tannin-rill colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-sequoia-root-treads` | Seamless two-level stepped forest path with tamped humus treads, split-redwood nosings, and staggered split-redwood risers |
| `tile-sequoia-tannin-rill` | Seamless clear tea-brown tannin rill with submerged stony knobs, drifting needles, gentle ripples, and bright glints |
| `tile-sequoia-duff-corner` | Rounded transparent top-left outer needle-duff corner with a sage trim; the right and bottom edges carry the needle-duff pattern |
| `tile-sequoia-heartwood-rings` | Top-down cut redwood heartwood showing concentric growth rings around an off-centre pith, a fibrous russet bark border, and a single offset curved check, set in a soft green verdure surround on a transparent ground; a floor overlay |
| `tile-sequoia-fairy-circle` | Top-down spread of needle duff with seven young redwood sprouts in a circle around a soft green clearing, on a transparent ground; a floor overlay |
| `tile-sequoia-puncheon-footwalk` | Split-redwood puncheon footwalk with parallel vertical slats between twin pegged side rails over a tea-brown tannin runnel with verdure-flecked humus rims; transparent top and bottom margins; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every caustic, swell, and groove stroke extends past both edges
- Overlay tiles (heartwood rings, fairy circle) and the transparent-backed pieces keep their alpha, so they sit on any duff, sorrel, swordfern, or humus tile
- The tannin shoreline carries the tannin-rill tea brown along its bottom edge, so a shoreline run joins the rill cleanly
- The corner tile carries the needle-duff pattern on its right and bottom sides, so it joins the needle duff pixel for pixel

| Tile | Tiling |
|------|--------|
| needle-duff | Wraps on both axes |
| sorrel-carpet | Wraps on both axes |
| swordfern-understory | Wraps on both axes |
| cushion-humus | Wraps on both axes |
| bole-cribbing | Wraps on the horizontal axis |
| tannin-shoreline | Wraps on the horizontal axis |
| root-treads | Wraps on both axes |
| tannin-rill | Wraps on both axes |
| duff-corner | Edge piece; right and bottom edges match the needle-duff tile pixel for pixel |
| heartwood-rings | Overlay; place on any duff, sorrel, swordfern, or humus tile |
| fairy-circle | Overlay; place on any duff, sorrel, swordfern, or humus tile |
| puncheon-footwalk | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of needle-duff, sorrel-carpet, swordfern-understory, and tannin-rill.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the needle duff reads as warm rust texture, the sorrel carpet as bright green, the swordfern understory as green sprays on dark humus, the cushion humus as green cushions on dark humus, the root treads as brown treads over russet risers, and the tannin rill as clear tea brown; the heartwood rings and fairy circle stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
