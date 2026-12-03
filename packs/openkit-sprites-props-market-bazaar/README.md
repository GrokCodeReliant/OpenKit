# Open Kit — Market Bazaar Props

Eight world props for an outdoor market square: a striped-awning stall, produce crates, spice sacks, a cloth bolt rack, a handcart, a pottery table, a barrel cluster, and a coin chest. Original CC0 geometry in a warm 3/4 top-down view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-market-awning-stall` | Wooden merchant booth with a striped crimson-and-cream canvas awning and a plank display counter holding fruit |
| `prop-market-produce-crates` | Pair of open slatted oak crates overflowing with red apples, golden pears, and green cabbages |
| `prop-market-spice-sacks` | Three plump burlap market sacks rolled open at the top showing saffron-gold, paprika-red, and turmeric-amber spices |
| `prop-market-bolt-rack` | Freestanding timber post stand with three open shelf boards holding rolled bolts of indigo, emerald, and gold woven cloth |
| `prop-market-handcart` | Two-wheeled oak merchant pushcart with long curved handles, a prop leg, a five-spoke wheel, and a canvas-covered cargo bundle |
| `prop-market-pottery-table` | Plank display table lined with glazed terracotta amphorae, stacked bowls, and ceramic pitchers |
| `prop-market-barrel-cluster` | Trio of banded oak cargo barrels, two upright with sealed lids and one open and heaped with dried grain |
| `prop-market-coin-chest` | Iron-banded oak merchant strongbox with a domed lid slightly ajar revealing glinting gold coins |

## Alignment (world sprites)

These are **world props**, not inventory icons.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 top-down, light from the upper left, one dark outline colour for every sprite
- The stall, the handcart, and the barrel cluster are multi-part props: the footing line sits under the stall posts, the cart wheel and prop leg, and the front barrel

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| awning-stall | 48px | The striped awning and the booth frame read at 32; the fruit on the counter is clearer at 48 |
| produce-crates | 48px | Two slatted crates with red and green mounds read at 32; apples, pears, and cabbages separate at 48 |
| spice-sacks | 32px | Three plump sacks with gold, red, and amber tops read at 32; the burlap stitching is clearer at 64 |
| bolt-rack | 48px | The two posts, three shelves, and the blue, green, and gold bolts read at 32; the weave stripes are clearer at 48 |
| handcart | 48px | Dome cargo, wheel, and prop leg read at 32; the handles are thin at 32 and clearer at 48, and the five spokes at 64 |
| pottery-table | 48px | Table and the colour dots of the pots read at 32; the amphora handles, bowls, and pitchers are clearer at 64 |
| barrel-cluster | 32px | Three oak barrels with iron hoops read at 32; the grain heap in the open barrel is clearer at 48 |
| coin-chest | 32px | Chest body, raised lid, and the gold row read at 32; the coin glints and the spilled coins are clearer at 48 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
