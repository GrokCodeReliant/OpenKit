# Open Kit — Seafaring Harbor Icons

Eight inventory icons for maritime and harbor gear: a helm wheel, a nautilus shell, a rope coil, a buoy, a message bottle, a ship bell, an oar, and a crab pot. Original CC0 geometry. Editable SVG + transparent PNG pairs under `icons/`. Layered flat shading with rim highlights and dark outlines so the shapes hold at 32px.

## Contents

| Icon | Function |
|------|----------|
| `icon-sea-ship-wheel` | Carved oak helm wheel with a brass hub and six turned spokes at 30°, 90°, 150°, 210°, 270°, and 330° |
| `icon-sea-nautilus-shell` | Chambered cream and ochre spiral nautilus seashell with pearl luster |
| `icon-sea-rope-coil` | Flat coil of thick braided hemp hawser rope with a tucked tail loop |
| `icon-sea-cork-buoy` | Red and cream striped wooden harbor float buoy with hemp cord loops and a top brass ring |
| `icon-sea-message-bottle` | Sea-green glass bottle with a wax-sealed cork holding a rolled parchment scroll |
| `icon-sea-brass-bell` | Flared polished brass ship bell hanging from a curved bracket with a short knotted clapper lanyard |
| `icon-sea-wooden-oar` | Angled varnished ash rowing oar with a copper-bound blade tip and a leather collar |
| `icon-sea-crab-pot` | Domed woven willow wicker crab trap with a funnel entry, curved parallel ribs, and a rope handle |

## Alignment (inventory icons)

These are **inventory / UI icons**, not world-ground sprites.

- Canvas: untrimmed **256×256**
- Intended placement: **visual center alignment** of the artwork within the square
- **Not** an engine ground-plane pivot; do not treat bottom-of-bbox as a foot point

## Display size (honest)

PNG masters are **256×256 export resolution**, not native UI scale. Inventory slots often show **32–64px**. Inspected at 32/48/64/96 on light and dark slots.

| Icon | Min recommended | Notes |
|------|-----------------|-------|
| ship-wheel | 48px | Rim, hub, and six spokes read at 32 on light grounds; the oak thins out on dark grounds |
| nautilus-shell | 32px | The spiral and the ochre stripes read at 32; the pearl sheen is clearer at 48 |
| rope-coil | 32px | Concentric hemp rings and the tail loop read at 32; the braid ticks are clearer at 48 |
| cork-buoy | 32px | The red and cream stripes and the brass ring read at 32; the cord loops are clearer at 48 |
| message-bottle | 32px | Green glass, red seal, and the scroll read at 32; the scroll lines are clearer at 48 |
| brass-bell | 32px | The flared bell, bracket, and clapper read at 32; the polished bands are clearer at 48 |
| wooden-oar | 32px | Grip, collar, shaft, and blade read at 32; the copper tip is clearer at 48 |
| crab-pot | 48px | The wicker dome and base read at 32; the funnel entry and rope handle are clearer at 48 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `icons/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet
