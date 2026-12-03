# Open Kit — Bank Vault Props

Eight world props for a Victorian bank lobby and vault: a round vault portal, a teller wicket, an iron strongbox, a bullion dolly, a safe deposit tier, a stock ticker, a coin tally table, and an assay balance. Original CC0 geometry in a warm 3/4 view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-bank-vault-portal` | Heavy circular riveted steel vault door in a dark green marble wall block with a five spoke brass locking wheel and steel hinge cylinders |
| `prop-bank-teller-wicket` | Ornate mahogany and green marble teller counter topped with a brass grille of vertical bars and an arched service window |
| `prop-bank-iron-strongbox` | Sturdy upright cast iron floor safe on brass claw feet with gold pinstripe trim brass rivets a round brass dial knob and a lever handle |
| `prop-bank-bullion-dolly` | Steel hand truck dolly with a five spoke wheel carrying a gleaming pyramid of six trapezoidal cast gold ingots |
| `prop-bank-deposit-tier` | Tall riveted brass and gunmetal safe deposit cabinet with staggered rows of small brass box fronts each with a keyhole and label slot |
| `prop-bank-stock-ticker` | Brass stock ticker under a glass bell dome on a turned mahogany pedestal with a curling cream paper tape |
| `prop-bank-coin-tally` | Green marble topped mahogany coin tally table holding golden coin stacks a brass scoop tray of loose coins and a leather bound register book |
| `prop-bank-assay-balance` | Heavy pedestal assay balance on a green marble plinth with a brass beam and two suspended shallow weighing pans one holding a gold nugget |

## Alignment (world sprites)

These are **world props** placed on the floor of a scene.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 view, light from the upper left, one dark outline colour for every sprite
- Palette: dark green marble, warm polished mahogany, burnished brass, gunmetal steel, cast iron, and gleaming gold
- The vault wheel spokes, the grille bars, the deposit box rows, and the balance chains all run in even, ordered sets

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| vault-portal | 32px | Round steel door with its brass wheel in a green block reads at 32; the rivets and the hinges are clearer at 48 |
| teller-wicket | 48px | Mahogany counter with its brass grille reads at 32; the arched window and the panels are clearer at 64 |
| iron-strongbox | 32px | Dark safe on golden claw feet reads at 32; the dial and the pinstripe are clearer at 48 |
| bullion-dolly | 48px | Gold ingot pyramid on a steel truck reads at 32; the wheel spokes are clearer at 64 |
| deposit-tier | 48px | Tall brass box cabinet reads at 32; the keyholes and the label slots are clearer at 64 |
| stock-ticker | 48px | Glass dome on a mahogany pedestal reads at 32; the brass works and the paper tape are clearer at 64 |
| coin-tally | 48px | Green topped table with golden coin stacks reads at 32; the scoop and the register are clearer at 64 |
| assay-balance | 32px | Brass beam with two pans on a green plinth reads at 32; the chains and the weights are clearer at 64 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
