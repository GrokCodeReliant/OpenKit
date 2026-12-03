# Open Kit — Mining Tunnel Props

Eight world props for an underground mine and quarry: an ore cart, a timber support frame, a hoist winch, an ore chute, a tool crate, a rail bumper, a lantern post, and a stack of powder kegs. Original CC0 geometry in a warm 3/4 view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-mine-cart-ore` | Wooden and iron wheeled ore cart brimming with faceted slate grey coal and bright silver blue ore nuggets sitting on two short parallel timber sleepers with solid disc wheels |
| `prop-mine-timber-frame` | Sturdy oak mine tunnel support arch with two vertical pit posts, a heavy horizontal headbeam, iron corner straps and small wooden wedges at the top |
| `prop-mine-hoist-winch` | Timber hoist stand with a coiled hemp rope windlass drum, an iron side crank handle and a hanging riveted iron ore bucket beneath |
| `prop-mine-ore-chute` | Sloped oak plank loading hopper chute on stout legs with an open iron spout and a small heap of ore rubble spilled below |
| `prop-mine-tool-crate` | Open wooden supply crate holding upright parallel pickaxe and shovel handles alongside a neat coil of pale hemp rope |
| `prop-mine-rail-bumper` | Heavy oak and iron end of track mine rail buffer block bolted to two short parallel iron rails on timber sleepers |
| `prop-mine-lantern-post` | Stout timber post with a curved iron bracket arm holding a glowing amber brass mine lantern with a soft warm halo |
| `prop-mine-powder-kegs` | Three strapped oak blasting powder kegs with crimson warning bands stacked in a stable two on one pyramid with a short coiled fuse resting beside the base |

## Alignment (world sprites)

These are **world props** placed on the floor of a scene.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 view, light from the upper left, one dark outline colour for every sprite
- Palette: weathered oak timber, riveted dark iron, glowing amber lantern light, faceted slate-blue and silver ore, crimson powder keg bands, and sandy dust
- The cart rolls on solid disc wheels, the support frame uses clean vertical posts and one horizontal headbeam, the tool handles stand parallel, the sleepers and rails lie parallel, and the kegs carry plain crimson bands

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| cart-ore | 32px | Wooden cart with its heap of faceted ore reads at 32; the facets and the wheel hubs are clearer at 48 |
| timber-frame | 32px | Oak arch with its dark opening reads at 32; the corner straps and the wedges are clearer at 48 |
| hoist-winch | 48px | Timber stand with the rope drum and the hanging bucket reads at 32; the rope wraps and the crank are clearer at 64 |
| ore-chute | 32px | Sloped plank chute with its hopper reads at 32; the iron spout and the rubble heap are clearer at 48 |
| tool-crate | 48px | Open crate with tall tool handles reads at 32; the pick heads and the rope coil are clearer at 64 |
| rail-bumper | 32px | Iron rails leading to the oak block read at 32; the rivets and the straps are clearer at 48 |
| lantern-post | 32px | Tall post, the curved arm, and the glowing lantern read at 32; the chain and the stone foot are clearer at 48 |
| powder-kegs | 32px | Three crimson-banded kegs in a pyramid read at 32; the staves and the fuse coil are clearer at 48 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
