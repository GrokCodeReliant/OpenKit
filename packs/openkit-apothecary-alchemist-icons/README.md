# Open Kit — Apothecary Alchemist Icons

Eight inventory icons for apothecary and alchemist workshop gear: maps, journals, and UI. Original CC0 geometry. Editable SVG + transparent PNG pairs under `icons/`. Layered flat shading with rim highlights and dark outlines so the shapes hold at 32px.

## Contents

| Icon | Function |
|------|----------|
| `icon-alch-alembic` | Copper and glass distillation alembic with a curved swan-neck condenser and a bubbling amber flask |
| `icon-alch-mortar-pestle` | Heavy carved grey stone mortar bowl with an angled wooden pestle and crushed green herb leaves |
| `icon-alch-herb-bundle` | Tied upside-down bunch of dried sage and lavender sprigs bound with twine |
| `icon-alch-apothecary-scale` | Brass balance scale with an arched beam, suspended curved pans, and a turned base |
| `icon-alch-glass-retort` | Tilted long-neck round-bottom glass retort filled with luminous emerald liquid on a tripod ring |
| `icon-alch-vial-rack` | Wooden tabletop rack holding four corked glass vials in ruby, amber, teal, and violet |
| `icon-alch-incense-burner` | Squat hammered bronze brazier bowl with a perforated dome lid and curling pale smoke wisps |
| `icon-alch-dried-root-jar` | Wide-mouth glass apothecary jar with a cork stopper, a parchment tie tag, and gnarled dried roots inside |

## Alignment (inventory icons)

These are **inventory / UI icons**, not world-ground sprites.

- Canvas: untrimmed **256×256**
- Intended placement: **visual center alignment** of the artwork within the square
- **Not** an engine ground-plane pivot; do not treat bottom-of-bbox as a foot point

## Display size (honest)

PNG masters are **256×256 export resolution**, not native UI scale. Inventory slots often show **32–64px**. Inspected at 32/48/64/96 on light and dark slots.

| Icon | Min recommended | Notes |
|------|-----------------|-------|
| alembic | 32px | Copper pot, swan neck, and amber flask read at 32; the bubbles are clearer at 48 |
| mortar-pestle | 32px | Stone bowl and angled pestle read at 32; the herb leaves are clearer at 48 |
| herb-bundle | 48px | The tied bunch reads at 32 on light grounds; the sage leaves and lavender buds are clearer at 48 |
| apothecary-scale | 48px | Arched beam, pans, and base read at 32 on light grounds; the chains are clearer at 48 |
| glass-retort | 32px | Round bulb, emerald liquid, and tripod read at 32; the long neck is clearer at 48 |
| vial-rack | 32px | Four coloured vials and the wooden rack read at 32; the corks are clearer at 48 |
| incense-burner | 32px | Domed bronze lid, perforations, and smoke read at 32; the hammered dimples are clearer at 48 |
| dried-root-jar | 32px | Glass jar, cork, and roots read at 32; the tie tag is clearer at 48 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `icons/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet
