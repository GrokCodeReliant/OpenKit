# Open Kit — Volcanic Obsidian Tiles

Twelve top-down tiles for volcanic levels: basalt and ash ground, glossy obsidian flagstones, a molten lava stream with a cooled-basalt bank, a columnar basalt plateau with a rounded outer corner, a fluted basalt cliff face, an ember-cracked crust, a magma vent overlay, an obsidian spire overlay, and a stone-and-iron causeway. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: dark basalt charcoal, warm cinder ash, glossy violet-black obsidian, and glowing magma orange.

## Contents

| Tile | Function |
|------|----------|
| `tile-volc-basalt-floor` | Seamless dark charcoal-slate basalt ground with polygonal cooling fractures and warm grey ash dust |
| `tile-volc-ash-ground` | Seamless soft charcoal ash plain with wind-swept cinder ripples and scattered tiny pumice pebbles |
| `tile-volc-obsidian-flagstone` | Seamless staggered glassy obsidian paving slabs with pale-violet edge highlights and ash-filled joints |
| `tile-volc-lava-flow` | Seamless molten magma stream with bright yellow-orange hot channels, deep crimson-orange crust, and floating dark slag islands |
| `tile-volc-lava-bank` | Craggy cooled basalt bank on a transparent ground, with a glowing ember crust meeting lava that settles to the lava-flow base colour at the bottom edge; repeats along the horizontal axis |
| `tile-volc-basalt-wall-top` | Seamless columnar basalt plateau top of hexagonal plates with warm soot-rimmed seams |
| `tile-volc-basalt-wall-face` | Seamless columnar basalt cliff face with vertical flutes, staggered horizontal ledges, and ember-glowing undersides |
| `tile-volc-basalt-wall-corner` | Outer basalt corner with a rounded transparent top-left; the right and bottom edges carry the basalt-wall-top plates |
| `tile-volc-cracked-ember` | Seamless dark volcanic crust of plates split by separate glowing orange-amber heat fissures |
| `tile-volc-magma-vent` | Top-down volcanic fumarole with a craggy dark stone rim, a glowing orange core, and soft pale-ash heat puffs on a transparent ground; a floor overlay |
| `tile-volc-obsidian-spire` | Cluster of jagged glossy black-violet obsidian shards rising from dark basalt rubble on a transparent ground with a soft shadow disc; a floor overlay |
| `tile-volc-cinder-bridge` | Weathered dark-iron planks with iron rivets resting on two stone bearers with iron straps, over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every wavy stroke extends past both edges
- Overlay tiles (magma vent, obsidian spire) and the transparent-backed pieces keep their alpha, so they sit on any basalt, ash, or flagstone tile
- The lava-bank bottom edge settles to the base colour of the lava-flow tile, so the bank sits directly above a lava stream
- The corner tile carries the basalt-wall-top plates on its right and bottom sides, so it joins the plateau pixel for pixel

| Tile | Tiling |
|------|--------|
| basalt-floor | Wraps on both axes |
| ash-ground | Wraps on both axes |
| obsidian-flagstone | Wraps on both axes |
| lava-flow | Wraps on both axes |
| lava-bank | Wraps on the horizontal axis |
| basalt-wall-top | Wraps on both axes |
| basalt-wall-face | Wraps on both axes |
| basalt-wall-corner | Edge piece; right and bottom edges match the basalt-wall-top tile pixel for pixel |
| cracked-ember | Wraps on both axes |
| magma-vent | Overlay; place on any basalt, ash, or flagstone tile |
| obsidian-spire | Overlay; place on any basalt, ash, or flagstone tile |
| cinder-bridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of basalt-floor, obsidian-flagstone, lava-flow, and basalt-wall-face.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the basalt floor and the basalt-wall-top plateau share a dark charcoal value and differ by plate shape, the ash ground settles into a soft grey with pale flecks, and the wall-top and wall-corner plates match; the flagstone, lava, bank, wall-face, ember crust, vent, spire, and causeway stay distinct.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
