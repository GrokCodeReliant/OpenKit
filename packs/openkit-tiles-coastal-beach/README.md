# Open Kit — Coastal Beach Tiles

Twelve top-down tiles for sunny coastal levels: dry and wet beach sand, a sea-pebble shingle bed, windswept dune grass, turquoise shallows with lacy sea-foam, deep cerulean sea, a limestone sea-cliff top with a rounded outer corner, a layered sea-cliff face, a shell cluster overlay, a tide pool overlay, and a weathered boardwalk pier. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: warm cream sand, damp tawny shoreline, tumbled sea pebbles, sage dune grass, bright turquoise, rich cerulean, chalk-buff limestone, coral and pearl shells, and sun-bleached silver-tan timber.

## Contents

| Tile | Function |
|------|----------|
| `tile-coast-dry-sand` | Seamless sun-warmed cream beach sand with gentle wind-blown ripple ridges and fine pale shell grit |
| `tile-coast-wet-sand` | Seamless smooth damp tawny shoreline sand with glossy water-sheen bands and scattered tiny polished stones |
| `tile-coast-pebble-shingle` | Seamless dense coastal shingle bed of smooth rounded grey, cream, and rose-tan sea pebbles |
| `tile-coast-dune-grass` | Seamless pale coastal sand dotted with curved tufts of windswept sage-green marram dune grass |
| `tile-coast-shallow-surf` | Seamless bright clear turquoise coastal shallows with lacy white sea-foam ripples and soft sandy glow beneath |
| `tile-coast-deep-ocean` | Seamless rich deep cerulean sea water with gentle rolling swell lines and crisp sunlit glints |
| `tile-coast-sea-cliff-top` | Seamless pale weathered coastal limestone bluff caprock with fine wind-worn pockets and sparse coastal thyme tufts |
| `tile-coast-sea-cliff-face` | Seamless layered buff-and-ochre coastal cliff strata face with horizontal sedimentary ledges and eroded crevices |
| `tile-coast-sea-cliff-corner` | Outer sea-cliff bluff corner with a rounded transparent top-left; the right and bottom edges carry the sea-cliff-top limestone |
| `tile-coast-shell-cluster` | Sunny arrangement of a ribbed pink scallop shell, a spiral cream conch, and a five-armed coral starfish on a transparent ground; a floor overlay |
| `tile-coast-tide-pool` | Rocky circular tidal basin ring holding clear turquoise pool water, two tiny purple six-petal sea-anemone rosettes, and smooth wet pebbles on a transparent ground; a floor overlay |
| `tile-coast-boardwalk-pier` | Sun-bleached silver-tan weathered wooden pier planks with sturdy edge stringers and iron nail dots over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every wavy stroke extends past both edges
- Overlay tiles (shell cluster, tide pool) and the transparent-backed pieces keep their alpha, so they sit on any sand, shingle, grass, or water tile
- The shallow-surf and deep-ocean tiles share one turquoise-to-cerulean family, so a shoreline strip grades from dry sand through wet sand and surf into open sea
- The corner tile carries the sea-cliff-top limestone on its right and bottom sides, so it joins the bluff pixel for pixel

| Tile | Tiling |
|------|--------|
| dry-sand | Wraps on both axes |
| wet-sand | Wraps on both axes |
| pebble-shingle | Wraps on both axes |
| dune-grass | Wraps on both axes |
| shallow-surf | Wraps on both axes |
| deep-ocean | Wraps on both axes |
| sea-cliff-top | Wraps on both axes |
| sea-cliff-face | Wraps on both axes |
| sea-cliff-corner | Edge piece; right and bottom edges match the sea-cliff-top tile pixel for pixel |
| shell-cluster | Overlay; place on any sand, shingle, grass, or water tile |
| tide-pool | Overlay; place on any sand, shingle, grass, or water tile |
| boardwalk-pier | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of dry-sand, pebble-shingle, shallow-surf, and sea-cliff-face.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the dry sand and the dune grass share a cream sand base and differ by the green tufts, the wet sand reads as a warm tawny band pattern, the pebble shingle reads as a multicoloured speckle, the sea-cliff top and the sea-cliff face share a chalk-buff tone and differ by layout (polygonal slabs against horizontal strata), and the shallow surf and the deep ocean differ by value (bright turquoise against deep blue); the shell cluster, tide pool, and pier stay distinct.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
