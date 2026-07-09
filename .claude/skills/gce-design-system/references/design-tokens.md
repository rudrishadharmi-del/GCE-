# GCE Design Tokens

Source of truth: `../assets/tokens.css`. Style **through** these variables —
never hard-code a hex value in a component.

## Color — greyscale only

| Token | Hex | Use |
|---|---|---|
| `--ink` | `#0B0C0E` | Primary text; dark grounds |
| `--ink-2` | `#141517` | Hero / dark section background |
| `--gray-900` | `#2B2C2E` | Dark placeholders, hover on dark |
| `--gray-700` | `#4C4E50` | Secondary text (lead paragraphs) |
| `--gray-500` | `#7C7E80` | Muted body / captions / eyebrows |
| `--gray-400` | `#A2A3A5` | Placeholder icon, disabled, logo row |
| `--line` | `#D8D8D6` | Hairline borders / grid gaps |
| `--line-soft` | `#E7E7E5` | Softer internal rules |
| `--panel` | `#F1F1F0` | Placeholder base / alt fill |
| `--panel-2` | `#F7F7F6` | Card hover, alt section fill |
| `--paper` | `#FBFBFA` | Page background |
| `--white` | `#FFFFFF` | Inputs, cards on dark |
| `--on-dark` | `#F4F4F3` | Text on dark bands |
| `--on-dark-muted` | `#9A9C9E` | Muted text on dark |
| `--line-dark` | `#2E3033` | Borders on dark |

**Rule:** emphasis is expressed with **weight / size / the dark band**, never
with color. There is no accent hue in this system.

## Type

- **Display:** `--font-display` → `"Neue Plak", "Neue Haas Grotesk Display",
  "Helvetica Neue", Arial, sans-serif`. Weight **300** at large sizes; **700**
  for the emphasized clause inside a heading. Letter-spacing `-0.02em`.
- **Body/UI:** `--font-body` → `"Inter", system-ui, …`. 300–700.
- **Neue Plak is not on Google Fonts.** Declare it first in the stack; if the
  licensed face isn't installed it falls back to a grotesk — acceptable for
  mid-fi. Load **Inter** from Google Fonts (see homepage `<head>`).

### Scale
| Role | Size | Notes |
|---|---|---|
| Eyebrow | `.72rem` | uppercase, tracking `.14em`, `+` prefix |
| Caption | `.8rem` | Inter, muted |
| Body | `.95rem` | Inter, line-height 1.6 |
| Lead | `clamp(1rem,1.4vw,1.15rem)` | gray-700, max 56ch |
| H3 / card title | `~1.1rem` | Neue Plak medium |
| H2 / section | `clamp(1.7rem,3.4vw,2.4rem)` | Neue Plak light + bold clause |
| Display / hero | `clamp(2rem,4.4vw,3.4rem)` | Neue Plak light |
| Stat number | `clamp(2.4rem,5vw,3.6rem)` | Neue Plak light, `-0.03em` |

## Layout
- `--maxw: 1200px`, `--gutter: clamp(20px,5vw,64px)`, `--section-y: clamp(56px,8vw,104px)`.
- `--radius: 2px` (near-square — this is a mid-fi tell). `--radius-pill` only for
  actual pills, which this system avoids.
- Grids use a 1px `--line` gap over a `--line` background to draw hairline cells.
