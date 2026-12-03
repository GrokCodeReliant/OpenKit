# Open Kit — Tinsmith Coppersmith Props

Eight world props for a bright tinsmith and coppersmith workshop: a forming stakeblock, a sliproll former, a dishing hollowblock, a tinware hangscreen, a solder firepot, a platestock slotframe, a levershear seamer, and a wares shopboard.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-tinsmith-forming-stakeblock` | Heavy oak block holding a single row of upright soot dark iron forming stakes with mushroom beak and half moon heads |
| `prop-tinsmith-sliproll-former` | Cast iron slip roll former on straight side frames with three parallel tinplate rollers a side crank and a curved tin sheet emerging |
| `prop-tinsmith-dishing-hollowblock` | Square oak dishing block with a carved hollow holding a half hammered rosy copper bowl and an ash mallet standing beside it |
| `prop-tinsmith-tinware-hangscreen` | Freestanding arched ash panel on two feet with staggered pegs holding a pierced tin lantern a tin funnel a long dipper and a pierced tin cup |
| `prop-tinsmith-solder-firepot` | Sheet iron charcoal firepot with a glowing ember door on a low ash stand holding two parallel soldering coppers in the embers beside a tin flux pot |
| `prop-tinsmith-platestock-slotframe` | Low oak slot frame of parallel leaning tinplate and rosy copper sheets with a coiled roll of copper strip on its end post |
| `prop-tinsmith-levershear-seamer` | Oak workbench with a bench mounted lever shear opening from one brass pivot and a hand seamer and a cut tin strip laid parallel |
| `prop-tinsmith-wares-shopboard` | Oak shop counter showing a rosy hammered copper pitcher a tin coffee pot and three nested tin measures in a row |

## Alignment (world sprites)

These are **world props** placed on the floor of a scene.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 view, light from the upper left, one dark outline colour for every sprite
- Palette: polished tinplate silver, rosy hammered copper, warm brass, soot dark iron, oak and ash, and a charcoal ember orange glow
- The stakes, the rollers, the leaning sheets, and the hanging wares all run in even, ordered sets

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| forming-stakeblock | 32px | Oak block with three iron stakes reads at 32; the stake head shapes are clearer at 48 |
| sliproll-former | 32px | Iron frame with three rollers reads at 32; the curled sheet is clearer at 48 |
| dishing-hollowblock | 32px | Oak block with a copper bowl reads at 32; the hammer dents are clearer at 64 |
| tinware-hangscreen | 32px | Arched ash panel of tinware reads at 32; the piercing dots are clearer at 64 |
| solder-firepot | 32px | Iron firepot with an ember door reads at 32; the soldering coppers are clearer at 48 |
| platestock-slotframe | 32px | Low frame of leaning sheets reads at 32; the copper coil is clearer at 48 |
| levershear-seamer | 32px | Bench with a lever shear reads at 32; the seamer is clearer at 48 |
| wares-shopboard | 32px | Oak counter with three wares reads at 32; the nested measures are clearer at 48 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
