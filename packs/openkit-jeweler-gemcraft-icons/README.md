# Open Kit — Jeweler Gemcraft Icons

Eight inventory icons for jewelry, gemcraft, and lapidary work: a ruby, a geode, a signet ring, a locket, a pearl strand, a loupe, a brooch, and a gem pouch. Original CC0 geometry. Editable SVG + transparent PNG pairs under `icons/`. Layered flat shading with rim highlights and dark outlines so the shapes hold at 32px.

## Contents

| Icon | Function |
|------|----------|
| `icon-gem-cut-ruby` | Emerald-cut faceted crimson ruby with crisp specular bevels and deep wine shadow facets |
| `icon-gem-raw-geode` | Split grey basalt stone geode revealing a sparkling hollow lined with violet amethyst crystal points |
| `icon-gem-gold-signet` | Heavy forged gold band ring set with an oval polished emerald cabochon in a plain bezel |
| `icon-gem-silver-locket` | Hinged oval silver pendant locket on a short curved chain loop, slightly open to show a warm interior |
| `icon-gem-pearl-strand` | Draped cream-white pearl necklace coil with a small gold oval clasp |
| `icon-gem-brass-loupe` | Fold-out brass jeweler's magnifying eye loupe with a swivel housing and a pale-blue glass lens |
| `icon-gem-gold-brooch` | Ornate oval gold filigree cloak clasp set with a tear-drop sapphire stone and curved scrolls |
| `icon-gem-velvet-pouch` | Cinched plum velvet drawstring gem pouch with gold cord tassels and two small amber gems resting beside it |

## Alignment (inventory icons)

These are **inventory / UI icons**, not world-ground sprites.

- Canvas: untrimmed **256×256**
- Intended placement: **visual center alignment** of the artwork within the square
- **Not** an engine ground-plane pivot; do not treat bottom-of-bbox as a foot point

## Display size (honest)

PNG masters are **256×256 export resolution**, not native UI scale. Inventory slots often show **32–64px**. Inspected at 32/48/64/96 on light and dark slots.

| Icon | Min recommended | Notes |
|------|-----------------|-------|
| cut-ruby | 32px | The faceted octagon and the specular bevels read at 32; the small sparkles are clearer at 48 |
| raw-geode | 32px | The grey stone and the violet hollow read at 32; the crystal points are clearer at 48 |
| gold-signet | 32px | The gold band and the green cabochon read at 32; the bezel rim is clearer at 48 |
| silver-locket | 32px | The oval locket, the chain loop, and the warm gap read at 32; the lid detail is clearer at 48 |
| pearl-strand | 48px | The ring of pearls and the gold clasp read at 32 on dark grounds; the cream pearls fade on light grounds |
| brass-loupe | 32px | The round blue lens and the brass handle read at 32; the swivel rivet is clearer at 48 |
| gold-brooch | 48px | The gold oval and the blue stone read at 32; the filigree scrolls are clearer at 48 |
| velvet-pouch | 48px | The plum pouch and the gold tassels read at 32; the two amber gems are clearer at 48 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `icons/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet
