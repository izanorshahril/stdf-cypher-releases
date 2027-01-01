# Look and themes

Pick a theme at the bottom of the side bar, from the right-click menu, or on Settings, Appearance.
Each theme in the side bar's and the right-click menu's list shows its colours beside its name, so you can compare them without trying each one.
The half-circle button switches light and dark for every theme.

## Themes

| Theme | Look | Starts in |
|---|---|---|
| WorkLife | Navy, sky blue and yellow. The theme on first start. | light, blue accent |
| WorkHeart | Burgundy and magenta. | light, pink accent |
| CyberGeek | Dot matrix, neon and glow; bars filled with dots and dotted lines. | dark, green accent |
| RetroNerd | Pastel pop, ink outlines and hard 8-bit shadows. | light |
| ProMaxUltra | Frosted glass, metal edges and gloss. | dark |
| GemilangAuAgPd | Gold, silver and palladium, with metal edges. | dark |
| NoirCyreel | Black, white and greys. | dark |

Each theme keeps its own light or dark mode and accent: change them while a theme is on, and the theme comes back that way.
**Reset this theme's colours** (right-click, Theme) puts back the mode and accent it starts in.
WorkLife was called Workaholic and WorkHeart Struggling; a choice kept from then still finds them.
The Industry and Chillax themes are gone: a copy that used one starts in WorkLife.

## Appearance settings

Settings, Appearance changes any part of the theme.
Whatever you leave alone follows the theme, and every page changes at once.
**Reset the look to the theme's** goes back to the theme's own look, mode and accent.

### Type

Set the text and headings (page titles, the banner and big numbers) separately.

- An installed icon-capable monospace font is the default when available.
- Cypher Sans uses the system UI font and is the fallback when no icon-capable font is installed.
- Cypher Dot is the app's own dot-matrix font, used for CyberGeek headings.
- A system monospace font is also available.

### Accent

The theme's accent, a swatch or any colour.
A picked colour is darkened or lightened until it reads on the theme's background, and text on it is black or white, whichever reads better.

### Effects

- **Glow** around accents.
- **Glass**: translucent, blurred cards and panels.
- **Corner radius**.
- **Texture** on the background: dot grid, scan lines, squared paper or film grain.
- **Chart effect** on marks: neon glow, gloss, soft shadow or 8-bit shadow.
- **Long names**: how often a name too long for its place in the side panes (files, the open file, dashboards and pages) runs to its end and back, every 10 seconds at first, or **Stay still**.
- **Names on hover**: how often a long name runs under the pointer, every 3 seconds at first, or **Pause**.
  This holds for every name cut short with "…", also chart titles, table cells and lists, which run only under the pointer.
  A very long name takes longer than set, so that it can still be read.
  When Windows is set to show fewer animations, long names stay still and end in "…".

### Chart colours

The eight series colours as a set (theme, neon, pastel, colour-blind safe, accent shades, greys) or one by one, and the pass, fail, warning and limit colours.
Every chart follows, also charts already on screen.
Charts draw up to 64 layers (sites, bins, files), each in a colour of its own: the eight set here first, then 56 worked out from them, at an even lightness that stays readable on the theme's background.
A grey set (the Noir theme, the Greys colours) has fewer distinct greys than that, so some repeat.
Sites 1 to 64 keep their colour whatever a filter leaves: site 12 is always the twelfth colour.
More than 64 groups show the 63 largest and one "Other".

### Layer colours

Right-click a legend entry, or a point, bar or box of a layer, and open **Layer colour**:

- **Colour of** the layer: pick any colour; that layer keeps it in every chart of every page until it is set back (**back to its own colour**, or **Clear the colours set for layers**).
- **One colour for all but** the layer: every other layer of this page's charts turns grey, so one site stands out among 32 or 64.
  Then, on another layer, **Keep its colour too** to bring out several, **Colour of the others** to pick the shared colour instead of grey, and **Every layer in its own colour** to end it.

Layer colours are kept with the chart settings, so they survive a restart.

### Gradients

- The **magnitude** gradient: heat maps, count maps and table columns where rows are compared.
- The **better or worse** gradient: site maps of rates, correlation and rule cells.

Each is a preset or one to three colours of your own, and a stop can be clear.

### Conditioning

The rules that colour table cells are in Settings, Formatting, Conditioning.
Cpk, yield % and bad parts or bin % each have a bad and a warning threshold, and optionally a good one.
A cell past a threshold pops in the fail or warning colour.

| Mode | Cells |
|---|---|
| Colourful | Rule cells along the better or worse gradient, magnitude columns along the magnitude gradient, and pops past thresholds. |
| Monotone | The same cells shaded in the accent only. |
| Rule colours only | Only cells past a threshold are coloured; the rest stay plain. |
| Off | No shading. |

Test's Cpk column, the Bin page's fail pareto and bin tables, the Site page's values, Summary's yields and fail-bin shares, and Drift's defaults use these rules.
