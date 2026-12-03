# Open Kit — Blacksmith & Forge Props

Eight world props for a medieval smithy: a stone hearth, an anvil on a stump, a quench trough, a weapon rack, a grindstone, a coal bin, a bellows stand, and an ingot crate. Original CC0 geometry in a warm 3/4 top-down view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-forge-stone-hearth` | Masonry stone smithy forge hearth with an elevated bed of glowing orange-gold coals, a tapered stone hood and chimney overhead, and iron tongs hanging vertically at the side |
| `prop-forge-anvil-stump` | Heavy dark-steel horned blacksmith anvil bolted atop a stout iron-banded oak tree stump with a stubby smithing hammer resting flat in front |
| `prop-forge-quench-trough` | Long rectangular dark-timber water quench trough reinforced with iron corner straps, filled with shimmering cool slate-blue water and rising pale steam wisps |
| `prop-forge-weapon-rack` | Freestanding oak armory stand with vertical posts and a notched upper rail holding three upright steel blades and a mace standing side by side |
| `prop-forge-grindstone` | Round pale-sandstone sharpening wheel mounted in a sturdy rectangular timber frame over a box water basin with a small brass side crank |
| `prop-forge-coal-bin` | Stout slatted dark-wood charcoal bunker with a sloped open front heaped with matte black coal chunks and a short-handled iron coal shovel leaning upright against the corner |
| `prop-forge-bellows-stand` | Large tear-drop leather-and-oak smithy bellows with brass studs, pleated crimson-brown leather sides, a tapered iron nozzle and a pull lever, mounted on a sturdy timber stand |
| `prop-forge-ingot-crate` | Low heavy iron-bound timber crate neatly stacked with gleaming bronze, iron and silver metal ingots in staggered pyramid rows |

## Alignment (world sprites)

These are **world props** placed on the floor of a scene.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 top-down, light from the upper left, one dark outline colour for every sprite
- The weapon rack holds its four weapons side by side, all upright and parallel; the grindstone sits in a rectangular timber frame

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| stone-hearth | 32px | Stone hood, glowing coal bed, and hanging tongs read at 32; the individual stones and coal chunks are clearer at 48 |
| anvil-stump | 32px | Horned dark anvil on a banded stump reads at 32; the hammer and the rivets are clearer at 64 |
| quench-trough | 32px | Long dark trough, blue water, and steam read at 32; the iron straps and rivets are clearer at 48 |
| weapon-rack | 48px | Two posts, a rail, and four tall weapons read at 32; the blade widths, guards, and mace head are clearer at 64 |
| grindstone | 32px | Pale round wheel in a timber frame reads at 32; the brass crank and the water basin are clearer at 48 |
| coal-bin | 32px | Slatted bin with a black coal heap and the leaning shovel reads at 32; the coal chunks are clearer at 48 |
| bellows-stand | 32px | Tear-drop bellows, crimson-brown pleats, and iron nozzle read at 32; the brass studs are clearer at 64 |
| ingot-crate | 32px | Banded crate and stacked pyramid of bronze, iron, and silver ingots read at 32; the individual ingot faces are clearer at 64 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
