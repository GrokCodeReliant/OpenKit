# Open Kit — Tailor & Weaver Props

Eight world props for a tailor and weaver workshop: a floor loom, a spinning wheel, a cutting table, a dress form, a dye vat, yarn baskets, a drying rack, and a fabric chest. Original CC0 geometry in a warm 3/4 top-down view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-tailor-floor-loom` | Upright timber weaving loom with a rolled cream warp beam and a half-woven crimson-and-gold tapestry cloth |
| `prop-tailor-spinning-wheel` | Traditional timber spinning wheel with a five-spoke flywheel on a sloped bench, a spindle with a bobbin, and a coil of wool roving |
| `prop-tailor-cutting-table` | Wide oak cutting table draped with a bolt of emerald wool cloth, with brass shears and a red pincushion on top |
| `prop-tailor-dress-form` | Linen-covered tailor's mannequin torso on a turned walnut tripod stand, draped with a cobalt-blue capelet |
| `prop-tailor-dye-vat` | Wide iron-hooped oak dye tub filled with deep indigo dye and a wooden stirring paddle resting in the rim |
| `prop-tailor-yarn-baskets` | Trio of woven willow baskets overflowing with skeins of ochre, berry-red, and forest-green wool yarn |
| `prop-tailor-drying-rack` | Freestanding timber frame with two posts and a top bar hung with three freshly dyed cloth panels in saffron, teal, and plum |
| `prop-tailor-fabric-chest` | Cedar blanket chest open at an angle with folded linens, ribbon spools, and embroidered trim spilling over the front edge |

## Alignment (world sprites)

These are **world props**, not inventory icons.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 top-down, light from the upper left, one dark outline colour for every sprite
- The yarn baskets are a three-piece group: the footing line sits under the front basket, and the two back baskets stand slightly higher

- The spinning wheel stands on a gently sloped bench, so its footing line sits under the bench legs

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| floor-loom | 48px | The timber frame, the cream warp beam, and the red-and-gold cloth band read at 32; the diamond motif and the warp threads are clearer at 48 |
| spinning-wheel | 48px | The large spoked wheel and the sloped bench read at 32; the bobbin and the roving coil are clearer at 48, and the five spokes at 64 |
| cutting-table | 48px | Table, green cloth, and the draped front read at 32; the shears and the pincushion are small marks at 32 and clearer at 64 |
| dress-form | 48px | Blue capelet, linen torso, and the tripod stand read at 32; the seam lines and the neck clasp are clearer at 64 |
| dye-vat | 32px | Wide hooped tub, indigo surface, and the leaning paddle read at 32; the dye drips on the staves are clearer at 48 |
| yarn-baskets | 48px | Three baskets with gold, red, and green mounds read at 32; the individual skeins are clearer at 48 |
| drying-rack | 32px | Frame and the saffron, teal, and plum panels read at 32; the folds and the hem pegs are clearer at 64 |
| fabric-chest | 32px | Chest body, raised lid, and the linen stacks read at 32; the spools and the trim pattern are clearer at 64 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
