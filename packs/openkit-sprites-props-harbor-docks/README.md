# Open Kit — Harbor Docks Props

Eight world props for a weathered harbor dock: a mooring bollard, a cargo crate stack, a pair of fish barrels, a rope coil pile, a beacon lamp post, a rowboat skiff, an anchor rest, and a dock winch. Original CC0 geometry in a warm 3/4 top-down view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-harbor-mooring-bollard` | Stout weathered timber and cast-iron dockside mooring bollard with heavy coiled hemp hawser rope looped neatly around the post |
| `prop-harbor-cargo-crate-stack` | Stacked pair of sturdy wooden shipping crates with horizontal plank boards, corner iron brackets, vertical side battens, and a small stenciled ripple emblem band on the front |
| `prop-harbor-fish-barrel-pair` | Two iron-hooped oak harbor barrels side-by-side, one sealed and one open overflowing with shiny silver-blue fresh-caught fish and crushed ice |
| `prop-harbor-rope-coil-pile` | Large thick spiral coil of golden-tan hemp mooring rope resting on the dock beside a wooden belaying cleat |
| `prop-harbor-beacon-post` | Tall weathered timber harbor lamp post with a curved wrought-iron bracket arm suspending a warm glowing brass-and-glass dockside lantern |
| `prop-harbor-rowboat-skiff` | Classic clinker-built painted wooden dock rowboat with sea-teal trim over a warm cedar hull resting on timber chocks with a single wooden oar lying along the thwarts |
| `prop-harbor-anchor-rest` | Heavy dark cast-iron curved fluke anchor leaning against a low timber dock block with a thick iron chain looped beside its ring |
| `prop-harbor-dock-crane-winch` | Sturdy timber harbor cargo winch stand with a wooden winding drum, coiled rope, a side crank handle, and a simple curved iron hoisting hook hanging from the overhanging beam |

## Alignment (world sprites)

These are **world props** placed on the floor of a scene.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 top-down, light from the upper left, one dark outline colour for every sprite
- Palette: salt-bleached timber, dark tarred iron, golden hemp rope, sea-teal accents, cedar hulls, and warm lantern glow
- The crates use horizontal planks with vertical corner battens; the anchor leans on its block with a crescent crown; the winch frame is two uprights, a horizontal beam, and a curved knee bracket

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| mooring-bollard | 32px | Dark iron post with golden rope loops on a timber plinth reads at 32; the rope twist is clearer at 48 |
| cargo-crate-stack | 32px | Two stacked timber crates with iron corners and the teal emblem band read at 32; the ripple lines are clearer at 48 |
| fish-barrel-pair | 32px | Two hooped barrels and the heap of silver fish read at 32; the individual fish are clearer at 48 |
| rope-coil-pile | 48px | Round golden coil on a plank reads at 32; the belaying cleat and the rope twist are clearer at 64 |
| beacon-post | 32px | Tall post, curved arm, and the glowing lantern read at 32; the chain links are clearer at 64 |
| rowboat-skiff | 32px | Teal-trimmed cedar hull on two chocks reads at 32; the lap strakes, the thwarts, and the oar are clearer at 64 |
| anchor-rest | 32px | Dark curved anchor, the timber block, and the looped chain read at 32; the chain links are clearer at 48 |
| dock-crane-winch | 48px | Timber frame, drum, and hook read at 32; the rope coils, the crank, and the pulley are clearer at 64 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
