# Open Kit — Coral Reef Tiles

Twelve top-down tiles for sunlit underwater reef levels: rippled sand with aqua caustic ribbons, porous reef limestone, a seagrass meadow, shell and coral gravel, deep sapphire trench water with a limestone trench-drop ledge, a rose-and-ivory coral shelf with a rounded outer corner, a reef wall with table coral shelves, a brain coral overlay, a sea anemone cluster overlay, and a sunken plank walkway. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: pale sunlit aqua sand, porous blue-grey limestone, deep sapphire water, coral pink, tangerine orange, soft lavender, emerald seagrass, and barnacled dark oak.

## Contents

| Tile | Function |
|------|----------|
| `tile-reef-rippled-sand` | Seamless pale sunlit underwater seabed sand sculpted into smooth horizontal current ripples with bright aqua caustic light ribbons |
| `tile-reef-limestone-bed` | Seamless porous pale blue-grey underwater reef rock floor speckled with tiny coral-pink and lavender calcified crust patches |
| `tile-reef-seagrass-meadow` | Seamless sandy seabed carpeted with emerald-teal ribbon seagrass tufts drifting gently in one current direction |
| `tile-reef-shell-gravel` | Seamless coarse coral rubble gravel strewn with tiny pale scallop fans, spiral shells, and coral-pink fragments |
| `tile-reef-deep-trench` | Seamless deep sapphire-navy abyssal trench water with subtle horizontal current bands and drifting pale bioluminescent plankton motes |
| `tile-reef-trench-drop` | Scalloped limestone reef ledge crusted with pink coral and seagrass that meets the deep sapphire-navy deep-trench colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-reef-coral-shelf` | Seamless flat terraced pale-rose and ivory reef plateau slabs pitted with small porous hollows |
| `tile-reef-reef-wall` | Seamless vertical underwater limestone cliff strata encrusted with horizontal shelves of warm orange and violet table coral |
| `tile-reef-shelf-corner` | Rounded transparent top-left outer coral shelf corner; the right and bottom edges carry the coral-shelf slabs |
| `tile-reef-brain-coral` | Plump domed warm-tangerine and golden brain-coral colony with sinuous meandering surface ridges and a soft shadow on a transparent ground; a floor overlay |
| `tile-reef-anemone-cluster` | Lush cluster of soft pink-and-lavender sea anemone rosettes with six and eight wavy lobes perched on a small reef rock on a transparent ground; a floor overlay |
| `tile-reef-sunken-planks` | Weathered waterlogged shipwreck plank walkway laid in parallel vertical boards speckled with tiny pale barnacles, edged by parallel dark oak side rails along the top and bottom over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, caustic, strata, and coral-band stroke extends past both edges
- Overlay tiles (brain coral, anemone cluster) and the transparent-backed pieces keep their alpha, so they sit on any sand, rock, seagrass, or gravel tile
- The trench drop carries the deep-trench sapphire-navy along its bottom edge, so a ledge strip joins the trench water cleanly
- The corner tile carries the coral-shelf slabs on its right and bottom sides, so it joins the plateau pixel for pixel

| Tile | Tiling |
|------|--------|
| rippled-sand | Wraps on both axes |
| limestone-bed | Wraps on both axes |
| seagrass-meadow | Wraps on both axes |
| shell-gravel | Wraps on both axes |
| deep-trench | Wraps on both axes |
| trench-drop | Wraps on the horizontal axis |
| coral-shelf | Wraps on both axes |
| reef-wall | Wraps on both axes |
| shelf-corner | Edge piece; right and bottom edges match the coral-shelf tile pixel for pixel |
| brain-coral | Overlay; place on any sand, rock, seagrass, or gravel tile |
| anemone-cluster | Overlay; place on any sand, rock, seagrass, or gravel tile |
| sunken-planks | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of rippled-sand, seagrass-meadow, deep-trench, and reef-wall.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the rippled sand reads as cream stripes with aqua ribbons, the limestone bed as blue-grey stone with dark pits, the seagrass meadow as emerald blades on sand, the shell gravel as pale chunks with pink flecks, the deep trench as navy with bright motes, the coral shelf as rose-and-ivory slabs, and the reef wall as grey strata with orange and violet shelves; the brain coral, anemone cluster, and sunken planks stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
