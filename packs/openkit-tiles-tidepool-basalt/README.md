# Open Kit — Tidepool Basalt Tileset

Twelve top-down tiles for dramatic volcanic-coast levels: hexagonal columnar basalt tops with a rounded corner, a barnacle outcrop, an oarweed wrack drape, an emerald tidepool shimmer, a capstone seawall, a colonnade plunging into a tidepool, stepped tidal stairs, an actinia tidepool, an actinia crown overlay, a rockpool outflow overlay, and a driftwood boardway. Original CC0 geometry, drawn with solid fills only. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: charcoal-slate basalt, crisp pale grey, barnacle cream, bottle green, emerald turquoise, salmon pink, and bleached silver grey.

## Contents

| Tile | Function |
|------|----------|
| `tile-basalt-hex-columns` | Seamless top-down interlocking dark-slate hexagonal columnar basalt tops with crisp pale-grey bevel facets and narrow dark joints that meet only in three-way vertices |
| `tile-basalt-barnacle-outcrop` | Seamless spray-worn dark volcanic coastal basalt dappled with clusters of pale ivory volcano-shaped barnacles and small limpets |
| `tile-basalt-wrack-drape` | Seamless glistening dark littoral slate draped with glossy bottle-green oarweed straps combed by tidal currents and translucent ulva sheets |
| `tile-basalt-tidepool-shimmer` | Seamless clear emerald-turquoise tidepool showing faint dark columnar basalt tops below, sun-bright caustics, and white spume flecks |
| `tile-basalt-seawall-capstones` | Staggered dark basalt seawall layers with a green intertidal band at the foot, capped by glistening salt-spray capstones along the top edge; transparent top edge; repeats along the horizontal axis |
| `tile-basalt-ledge-plunge` | Colonnade of dark basalt columns of varied height plunging into a clear turquoise tidepool with a white spume fringe, meeting the tidepool-shimmer colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-basalt-tidal-stairs` | Seamless two-level stepped basalt colonnade stairs with glistening flat treads, small puddles, and barnacled nosings over staggered dark volcanic risers |
| `tile-basalt-actinia-tidepool` | Seamless sun-warmed turquoise tidepool dotted with tiny jewel-pink and mint-green actinia crowns, submerged pebbles, and soft caustics |
| `tile-basalt-hex-corner` | Rounded transparent top-left outer basalt corner with a pale-grey trim; the right and bottom edges carry the hex-columns pattern |
| `tile-basalt-actinia-crown` | Top-down tidepool hollow ringed by glistening columnar basalt tops and holding a vibrant salmon-pink six-lobed actinia with tentacle-tipped frills, on a transparent ground; a floor overlay |
| `tile-basalt-rockpool-outflow` | Top-down basalt tidal outflow frame framing a dark runnel spanned by five parallel curved wrought tidal bars with bolted ends and rust flecks, on a transparent ground; a floor overlay |
| `tile-basalt-driftwood-boardway` | Bleached silver-grey driftwood boardway with parallel vertical slats between twin pegged side beams over a turquoise tidepool runnel with dark basalt rims; transparent top and bottom margins; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every caustic, swell, and groove stroke extends past both edges
- Overlay tiles (actinia crown, rockpool outflow) and the transparent-backed pieces keep their alpha, so they sit on any hexagon, barnacle, wrack, or tidepool tile
- The ledge plunge carries the tidepool-shimmer turquoise along its bottom edge, so a colonnade run joins the tidepool cleanly
- The corner tile carries the hex-columns pattern on its right and bottom sides, so it joins the hex columns pixel for pixel

| Tile | Tiling |
|------|--------|
| hex-columns | Wraps on both axes |
| barnacle-outcrop | Wraps on both axes |
| wrack-drape | Wraps on both axes |
| tidepool-shimmer | Wraps on both axes |
| seawall-capstones | Wraps on the horizontal axis |
| ledge-plunge | Wraps on the horizontal axis |
| tidal-stairs | Wraps on both axes |
| actinia-tidepool | Wraps on both axes |
| hex-corner | Edge piece; right and bottom edges match the hex-columns tile pixel for pixel |
| actinia-crown | Overlay; place on any hexagon, barnacle, wrack, or tidepool tile |
| rockpool-outflow | Overlay; place on any hexagon, barnacle, wrack, or tidepool tile |
| driftwood-boardway | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of hex-columns, barnacle-outcrop, wrack-drape, and tidepool-shimmer.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the hex columns read as dark hexagons with pale bevels, the barnacle outcrop as dark basalt with ivory dots, the wrack drape as bottle-green straps on slate, the tidepool shimmer as emerald turquoise, the tidal stairs as glistening treads over dark risers, and the actinia tidepool as turquoise with pink dots; the actinia crown and rockpool outflow stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
