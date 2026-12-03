# Open Kit — Expedition Gear Icons

Eight inventory icons for travel and expedition gear: a lantern, a satchel, a grappling hook, a piton, a canteen, a bedroll, a signal horn, and a field journal. Original CC0 geometry. Editable SVG + transparent PNG pairs under `icons/`. Layered flat shading with rim highlights and dark outlines so the shapes hold at 32px.

## Contents

| Icon | Function |
|------|----------|
| `icon-exp-brass-lantern` | Hooded brass travel lantern with a bail handle and a warm amber flame behind glass panes |
| `icon-exp-leather-satchel` | Stitched brown leather explorer messenger bag with a brass buckle flap and a shoulder strap |
| `icon-exp-grappling-hook` | Forged iron three-prong grappling hook with an eyelet ring and a coiled hemp rope loop |
| `icon-exp-climbing-piton` | Forged steel wedge piton with a top eye ring and an attached curved carabiner loop |
| `icon-exp-leather-canteen` | Round stitched leather water flask with a cork stopper and a looped carrying strap |
| `icon-exp-bedroll` | Rolled olive canvas camp bedroll secured by two tan leather cinch straps with brass buckles |
| `icon-exp-signal-horn` | Curved ivory and brass scouting horn with a braided cord wrap |
| `icon-exp-field-journal` | Leather-bound expedition notebook with a brass clasp, a protruding bookmark ribbon and a tucked charcoal pencil |

## Alignment (inventory icons)

These are **inventory / UI icons**, not world-ground sprites.

- Canvas: untrimmed **256×256**
- Intended placement: **visual center alignment** of the artwork within the square
- **Not** an engine ground-plane pivot; do not treat bottom-of-bbox as a foot point

## Display size (honest)

PNG masters are **256×256 export resolution**, not native UI scale. Inventory slots often show **32–64px**. Inspected at 32/48/64/96 on light and dark slots.

| Icon | Min recommended | Notes |
|------|-----------------|-------|
| brass-lantern | 32px | Hood, glass panes, and amber flame read at 32; the post and pane detail is clearer at 48 |
| leather-satchel | 32px | Bag, flap, buckle, and strap arch read at 32; the stitching is clearer at 48 |
| grappling-hook | 48px | Ring, shank, prongs, and rope coil read at 32 on light grounds; the iron thins out on dark grounds |
| climbing-piton | 48px | Wedge, eye ring, and carabiner read at 32 on light grounds; the pale steel is clearer at 48 |
| leather-canteen | 32px | Round flask, stopper, and strap read at 32; the stitch rings are clearer at 48 |
| bedroll | 32px | Olive roll, tan straps, and spiral end read at 32; the buckles are clearer at 48 |
| signal-horn | 32px | The curved ivory body and brass bell read at 32; the cord wrap is clearer at 48 |
| field-journal | 48px | Book, clasp, and ribbon read at 32 on light grounds; the pencil is clearer at 48 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `icons/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet
