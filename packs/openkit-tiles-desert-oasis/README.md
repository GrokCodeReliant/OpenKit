# Open Kit — Desert Oasis Tiles

Twelve top-down tiles for desert levels: rippled and cracked sand, sandstone flagstones, oasis grass and turquoise water with a sandy bank, a terracotta mesa plateau with a rounded outer corner, a stratified mesa cliff face, a date palm overlay, a cactus and boulder overlay, and a timber boardwalk. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One warm, sunlit palette runs through all twelve: golden ochre sand, terracotta sandstone, turquoise water, and palm emerald.

## Contents

| Tile | Function |
|------|----------|
| `tile-desert-sand-rippled` | Seamless wind-rippled golden dune sand with ochre crest lines |
| `tile-desert-sand-cracked` | Seamless parched sun-baked clay pan with polygonal dry-earth cracks and pebbles |
| `tile-desert-flagstone` | Seamless sun-bleached sandstone paving slabs with drifted sand in the joints |
| `tile-desert-oasis-grass` | Seamless warm oasis grass with sandy soil patches and tall pale sedge tufts |
| `tile-desert-oasis-water` | Seamless clear turquoise oasis pool water with sunlit ring ripples and glints |
| `tile-desert-oasis-shore` | Sandy bank with grass patches and a sedge fringe on a transparent ground, with a wet-sand lip meeting turquoise water that settles to the oasis-water colour at the bottom edge; repeats along the horizontal axis |
| `tile-desert-mesa-top` | Seamless flat-topped terracotta red-rock plateau of large plates with wind-scoured fissures |
| `tile-desert-mesa-face` | Seamless stratified red-ochre sandstone cliff face with wind-carved ledges, sand lips, and crevices |
| `tile-desert-mesa-corner` | Outer terracotta mesa corner with a rounded transparent top-left; the right and bottom edges carry the mesa-top rock |
| `tile-desert-palm-cluster` | Top-down date palm with nine emerald fronds and golden date clusters on a transparent ground; a floor overlay |
| `tile-desert-cactus-rocks` | Red faceted boulders with blooming prickly-pear pads and a ribbed barrel cactus on a transparent ground; a floor overlay |
| `tile-desert-plank-walkway` | Sun-bleached timber boardwalk planks on two driftwood bearers with brown straps, over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles**, not inventory icons.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with no visible joint; geometry is built to wrap, with every shape that touches an edge continuing on the opposite edge
- Overlay tiles (palm cluster, cactus and rocks) and the transparent-backed pieces keep their alpha, so they can sit on any sand, grass, or flagstone tile
- The shore bottom edge settles to the colour of the oasis-water tile, so the shore sits directly above turquoise water
- The corner tile uses the same rock as the mesa-top tile on its right and bottom sides, so it joins the plateau with no joint

| Tile | Tiling |
|------|--------|
| sand-rippled | Wraps on both axes |
| sand-cracked | Wraps on both axes |
| flagstone | Wraps on both axes |
| oasis-grass | Wraps on both axes |
| oasis-water | Wraps on both axes |
| oasis-shore | Wraps on the horizontal axis |
| mesa-top | Wraps on both axes |
| mesa-face | Wraps on both axes |
| mesa-corner | Edge piece; right and bottom edges join the mesa-top rock |
| palm-cluster | Overlay; place on any sand, grass, or flagstone tile |
| cactus-rocks | Overlay; place on any sand, grass, or flagstone tile |
| plank-walkway | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of sand-rippled, flagstone, oasis-water, and mesa-face.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the rippled sand and the cracked sand share a golden-brown tone and differ mainly by line pattern, and the mesa-top and mesa-corner plates merge; the flagstone, grass, water, shore, mesa-face, palm, cactus, and boardwalk stay distinct.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
