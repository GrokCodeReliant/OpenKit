# Open Kit — Stable Barn Props

Eight world props for a rural stable and barn: a water trough, a hay manger, a saddle rack, a grain bin, a hitching post, a wagon wheel, a pair of milk churns, and a lantern post. Original CC0 geometry in a warm 3/4 top-down view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-stable-water-trough` | Sturdy iron-banded hollowed timber horse water trough brimming with clear sky-blue water and a subtle sunlit surface ripple |
| `prop-stable-hay-manger` | Low timber stable feeding rack and manger crib filled high with golden loose hay wisps and resting on solid plank legs, with vertical rack bars only |
| `prop-stable-saddle-rack` | Curved wooden saddle horse stand holding a stitched chestnut-leather riding saddle with brass stirrup rings hanging down neatly along one side |
| `prop-stable-grain-bin` | Stout hinged oak oat and grain storage chest with its lid propped partly open revealing a bright heap of golden oats and a small wooden grain scoop |
| `prop-stable-hitching-post` | Heavy weathered timber hitching rail of two sturdy upright posts connected by a single horizontal top rail with two iron tether rings hanging beneath |
| `prop-stable-wagon-wheel` | Large iron-rimmed wooden five-spoke cart wheel leaning slightly against a low timber wheel chock block |
| `prop-stable-milk-churns` | Pair of classic tapered tin and pewter farm dairy milk churns, one taller and one medium, with domed lids, side loop handles, and a warm specular metal sheen |
| `prop-stable-lantern-post` | Stout barn stall wooden post with a curved wrought-iron wall hook holding a warm glowing brass storm lantern and a coiled leather lead rope draped over a side peg |

## Alignment (world sprites)

These are **world props** placed on the floor of a scene.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 top-down, light from the upper left, one dark outline colour for every sprite
- Palette: weathered oak timber, golden hay and oats, chestnut saddle leather, wrought iron, pewter-tin dairy metal, and clear blue water
- The wagon wheel carries five spokes, the hay manger carries vertical bars, the hitching post is two uprights with one horizontal rail ending flush at the posts, and the trough carries parallel iron bands

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| water-trough | 32px | Banded timber trough with bright blue water reads at 32; the ripple highlights and the rivets are clearer at 48 |
| hay-manger | 32px | Timber crib with the golden hay heap reads at 32; the vertical bars and the hay wisps are clearer at 48 |
| saddle-rack | 48px | Chestnut saddle on its wooden stand reads at 32; the stitching and the brass stirrup rings are clearer at 64 |
| grain-bin | 32px | Oak chest with the open lid and the golden oat heap reads at 32; the grain scoop and the oat grains are clearer at 48 |
| hitching-post | 32px | Two tall posts, the horizontal rail, and the two iron rings read at 32; the grain and the iron straps are clearer at 48 |
| wagon-wheel | 32px | Large round wheel with five spokes beside its chock reads at 32; the tyre rivets are clearer at 64 |
| milk-churns | 32px | Two tapered silver churns with domed lids read at 32; the loop handles and the sheen are clearer at 48 |
| lantern-post | 32px | Tall post, the curved iron hook, the glowing lantern, and the coiled lead rope read at 32; the rope and the peg are clearer at 64 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
