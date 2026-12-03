# Open Kit — Mushroom Grotto Tiles

Twelve top-down tiles for subterranean bioluminescent mushroom grotto levels: a mycelium-laced cavern floor, velvety spore loam, damp basalt flagstones, a glowing lichen mat, a luminous spring pool with a fungal bank, overlapping bracket-fungus shelf plates with a rounded corner, a spore-studded strata wall, a giant toadstool overlay, a puffball cluster overlay, and a pale mushroom-stem walkway. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: deep indigo-plum loam, glowing cyan-mint mycelium and pools, coral-magenta and violet caps, dusky slate-violet basalt, and pale cream fungal plates.

## Contents

| Tile | Function |
|------|----------|
| `tile-grotto-mycelium-floor` | Seamless dark indigo-plum cavern floor laced with organic branching pale cyan-cream mycelium threads that fork in three-way Y junctions |
| `tile-grotto-spore-loam` | Seamless soft velvety deep-violet fungal soil speckled with glowing mint and coral drifting spore motes |
| `tile-grotto-damp-basalt` | Seamless smooth wet plum-slate cavern flagstones with faint turquoise mineral sheen in the hollows |
| `tile-grotto-lichen-mat` | Seamless dense cushiony carpet of glowing teal-cyan and pale-lavender cave lichen rosettes across dark cavern earth |
| `tile-grotto-glow-pool` | Seamless luminous bioluminescent cyan-teal subterranean spring water with gentle horizontal ripples and bright mint shimmer motes |
| `tile-grotto-pool-edge` | Mossy plum-violet fungal bank studded with tiny glowing teal shelf-caps that meets the luminous glow-pool water colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-grotto-fungal-shelf` | Seamless interlocking overlapping pale cream-and-lavender giant bracket-fungus terrace plates with subtle concentric growth rings |
| `tile-grotto-spore-wall` | Seamless vertical dark-violet cavern rock strata studded with glowing coral-magenta and cyan horizontal bracket-mushroom shelves |
| `tile-grotto-shelf-corner` | Rounded transparent top-left outer fungal shelf corner; the right and bottom edges carry the fungal-shelf plates |
| `tile-grotto-giant-toadstool` | Plump domed glowing magenta-coral spotted toadstool mushroom cap with a pale cream curved stipe and soft cavern shadow on a transparent ground; a floor overlay |
| `tile-grotto-puffball-cluster` | Cluster of three glowing mint-cyan translucent cavern puffball fungi emitting tiny rising spore dots on a transparent ground; a floor overlay |
| `tile-grotto-cap-bridge` | Subterranean walkway of parallel vertical pale cream mushroom-stem planks flanked by parallel glowing cyan-veined fungal side rails along the top and bottom over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, current, and strata stroke extends past both edges
- Overlay tiles (giant toadstool, puffball cluster) and the transparent-backed pieces keep their alpha, so they sit on any loam, basalt, lichen, or mycelium tile
- The pool edge carries the glow-pool cyan along its bottom edge, so a bank strip joins the pool water cleanly
- The corner tile carries the fungal-shelf plates on its right and bottom sides, so it joins the shelf plates pixel for pixel

| Tile | Tiling |
|------|--------|
| mycelium-floor | Wraps on both axes |
| spore-loam | Wraps on both axes |
| damp-basalt | Wraps on both axes |
| lichen-mat | Wraps on both axes |
| glow-pool | Wraps on both axes |
| pool-edge | Wraps on the horizontal axis |
| fungal-shelf | Wraps on both axes |
| spore-wall | Wraps on both axes |
| shelf-corner | Edge piece; right and bottom edges match the fungal-shelf tile pixel for pixel |
| giant-toadstool | Overlay; place on any loam, basalt, lichen, or mycelium tile |
| puffball-cluster | Overlay; place on any loam, basalt, lichen, or mycelium tile |
| cap-bridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of mycelium-floor, lichen-mat, glow-pool, and spore-wall.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the mycelium floor reads as glowing threads on dark plum, the spore loam as violet with bright motes, the damp basalt as slate plates with dark joints, the lichen mat as teal and lavender dots, the glow pool as luminous cyan water, the fungal shelf as cream and lavender scales, and the spore wall as violet bands with glowing shelves; the toadstool, puffballs, and cap bridge stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
