# Open Kit — Glacier Icecave Tiles

Twelve top-down tiles for translucent arctic glacier and ice-cave levels: a sapphire ice floe, wind-sculpted firn, frosted rime masonry, crevasse ice plates, glacial meltwater with a jagged ice lip, a tiered icicle wall, cut-ice floor setts with a rounded corner, a serac shard overlay, a wind-packed drift overlay, and a translucent ice bridge. Original CC0 geometry, drawn with solid fills only. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: deep sapphire ice, pale cyan frost, bright white firn, slate-blue frosted stone, dark-teal meltwater, and faceted turquoise ice.

## Contents

| Tile | Function |
|------|----------|
| `tile-glacier-sapphire-floe` | Seamless deep sapphire-blue glacial ice floe with pale cyan internal fracture veins meeting at three-way junctions and glossy highlight facets |
| `tile-glacier-wind-firn` | Seamless wind-sculpted white-blue rippled glacier firn crust with parallel rows of subtle sastrugi ridges |
| `tile-glacier-rime-masonry` | Seamless dark blue-grey frosted glacial stone blocks in staggered running bond with pale rime mortar and T-joints |
| `tile-glacier-crevasse-plates` | Seamless cracked pale-cyan glacial ice plates separated by deep cobalt fissure seams with three-way junctions |
| `tile-glacier-meltwater` | Seamless frigid dark-teal glacial meltwater with pale slush ripples, drifting slush clumps, and frost flecks |
| `tile-glacier-melt-lip` | Jagged translucent cyan-white glacier ice lip that meets the meltwater colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-glacier-icicle-wall` | Seamless tiered translucent blue-cyan stratified glacier ice wall with pale ledges and hanging icicle flutes |
| `tile-glacier-rime-setts` | Seamless pale silver-blue cut-ice floor setts in staggered running bond with T-joints and faceted sheen |
| `tile-glacier-sett-corner` | Rounded transparent top-left outer cut-ice floor corner; the right and bottom edges carry the rime-setts pattern |
| `tile-glacier-serac-shards` | Top-down cluster of faceted translucent cyan-blue glacial serac shards with soft blue shadows on a transparent ground; a floor overlay |
| `tile-glacier-frost-drift` | Top-down sculpted wind-packed firn-and-ice mound with wind-carved crescents, small ice shards, and a pale blue shadow rim on a transparent ground; a floor overlay |
| `tile-glacier-frozen-span` | Translucent blue-ice bridge with parallel carved ice treads between two frosted side curbs along the top and bottom over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, reflection, and groove stroke extends past both edges
- Overlay tiles (serac shards, frost drift) and the transparent-backed pieces keep their alpha, so they sit on any ice, firn, stone, or sett tile
- The melt lip carries the meltwater teal along its bottom edge, so a lip strip joins the meltwater water cleanly
- The corner tile carries the rime-setts plates on its right and bottom sides, so it joins the cut-ice setts pixel for pixel

| Tile | Tiling |
|------|--------|
| sapphire-floe | Wraps on both axes |
| wind-firn | Wraps on both axes |
| rime-masonry | Wraps on both axes |
| crevasse-plates | Wraps on both axes |
| meltwater | Wraps on both axes |
| melt-lip | Wraps on the horizontal axis |
| icicle-wall | Wraps on both axes |
| rime-setts | Wraps on both axes |
| sett-corner | Edge piece; right and bottom edges match the rime-setts tile pixel for pixel |
| serac-shards | Overlay; place on any ice, firn, stone, or sett tile |
| frost-drift | Overlay; place on any ice, firn, stone, or sett tile |
| frozen-span | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of sapphire-floe, wind-firn, meltwater, and rime-setts.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the sapphire floe reads as deep blue with pale lines, the wind firn as pale striped crust, the rime masonry as dark blocks with white mortar, the crevasse plates as pale cells on cobalt, the meltwater as dark teal with white flecks, the icicle wall as blue terraces, and the rime setts as pale blue blocks; the serac shards, frost drift, and frozen span stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
