# Quiet: the full guide

Working page: [../examples/quiet.html](../examples/quiet.html)

## The six ideas

1. **Shadows, not outlines.** No 1 px grey border. Dark plates get a faint light top edge and a black hairline; light plates get a 6 % ring and a soft drop.
2. **Concentric corners.** Inner radius = outer radius minus padding, never below what still looks round. A corner never fights its parent.
3. **Numbers that hold still.** Tabular figures, small grey unit.
4. **Colour only when it means something.** The number is plain until 75 %, amber from there, red from 90 %. In history bars only the newest takes the colour; the rest are grey.
5. **Bars instead of a sparkline.** 14 bars, 3 px wide, 2 px apart, at least 3 px high.
6. **Cheap to draw.** Rounded rectangles, arcs, lines, text. No blur, no glow, no glass.

## Colours

| Role | Dark | Light |
|---|---|---|
| page | `#0f0f11` | `#e9ebef` |
| bar (strip) | `#18181b` | `#eceef1` |
| tile | `#27272a` | `#ffffff` |
| card, panel | `#1f1f23` | `#ffffff` |
| window | `#18181b` | `#f4f4f6` |
| well (sunken chart area) | `#18181b` | `#f4f4f5` |
| text | `#fafafa` | `#18181b` |
| text, secondary | `#a1a1aa` | `#5f5f68` |
| text, disabled | `#8a8a94` | `#6b6b75` |
| track (empty part of a meter) | `#3f3f46` | `#dcdce2` |
| divider | `#2e2e33` | `#e6e6ea` |
| button, selected row | `#2c2c31` | `#ececf0` |
| main button / its text | `#fafafa` / `#18181b` | `#18181b` / `#ffffff` |
| field | `#141416` | `#ffffff` |
| accent | `#fb923c` | `#b4470b` |

Do not use the disabled text colour for anything that must be read. On the light page colour, state text is just under 4.5:1, so keep it on tiles and cards.

State colours need two shades in light mode: a dark one for **text**, a bright one for **fills**.

| State | Dark (both) | Light text | Light fill |
|---|---|---|---|
| normal, info | `#38bdf8` | `#0272ad` | `#0ea5e9` |
| good | `#34d399` | `#0b7a55` | `#10b981` |
| warning | `#fbbf24` | `#a34a07` | `#f59e0b` |
| critical | `#f87171` | `#cf2222` | `#ef4444` |

Tinted backgrounds: the state colour at 14 % (dark) or 9 to 10 % (light). One accent per screen, used for the thing that is "now".

## Depth

```css
/* tile, dark */  box-shadow: inset 0 1px 0 rgba(255,255,255,.06), 0 0 0 1px rgba(0,0,0,.5), 0 2px 6px rgba(0,0,0,.35);
/* card, dark */  box-shadow: inset 0 1px 0 rgba(255,255,255,.06), 0 0 0 1px rgba(0,0,0,.6), 0 12px 32px rgba(0,0,0,.5);
/* tile, light */ box-shadow: 0 0 0 1px rgba(0,0,0,.06), 0 1px 2px rgba(0,0,0,.06), 0 2px 8px rgba(0,0,0,.04);
/* card, light */ box-shadow: 0 0 0 1px rgba(0,0,0,.06), 0 2px 4px rgba(0,0,0,.04), 0 12px 32px rgba(0,0,0,.10);
```

Three levels only: page, plate, floating. A well goes down, never up. No card inside a card.

## Type

`"Segoe UI Variable Display", "Segoe UI Variable Text", "Segoe UI", system-ui, sans-serif`, or the project's own sans.

| Use | Size / weight |
|---|---|
| Page title | 40 to 48 / 700, line height 1.05 to 1.15, tracking -0.02em |
| Hero number in a card | 44 / 700, line height 1, tracking -0.02em |
| Tile value | 22 / 700 (16 when two values share a tile) |
| Section title | 17 to 18 / 700 |
| Card title | 14 / 700 |
| Body, rows | 13 to 15 / 400, line height 1.5; values 600 |
| Unit, label, note | 12 / 600, secondary colour |

Two weights carry the page: 700 for values and titles, 600 for labels. Sentence case. No all caps, no label above a heading.

## Sizes

These sizes suit a dashboard. The look began on a Windows taskbar, where the tiles are half as big.

- **Tile:** 64 high, 112 to 214 wide, padding 0 14, gap 12, radius 16. 10 between tiles.
- **Ring:** 34 box, radius 13, stroke 3.5, round ends, starting at 12 o'clock.
- **Meter:** 6 high, radius 3.
- **Card:** 314 wide, padding 16, radius 24, gap 14 between blocks. Its well has radius 8 and padding 10 to 14.
- **Panel in a window:** radius 16. Buttons radius 8 to 10, fields 36 high with radius 8, main buttons 40 high.
- **Card rows:** label left in secondary, value right in 600, 9 px above and below, 1 px divider between, none after the last.
- **Icons:** 24 grid, 2 px stroke, round ends and joins, one colour, no fill.
- **Switch:** 40 x 22, white 16 knob, 3 inset, track turns "good" when on. **Radio:** 18, 2 px ring, 8 dot.

Card order: header (title left, context right), hero number (note at the far right), well with the history, rows of facts.

## Motion

Easing `cubic-bezier(.22, 1, .36, 1)`, unless noted. Closing is faster than opening. The timings follow the scale of [transitions.dev](https://transitions.dev).

| Moment | Time | How |
|---|---|---|
| Tile hover | 120 ms in, 200 out | Colour only, ease-out |
| Press | 80 ms in, 150 out | Scale 0.97; icon-only 0.95 |
| Card opens | 250 ms | From scale 0.97, 6 px lower, fading in, growing out of its tile |
| Card closes | 150 ms | To 0.99 and transparent, no delay |
| Card rows | 40 ms apart | Header, number, chart, rows; all under 300 ms |
| Live number | 455 ms | Only changed digits, 0.14em in the direction of the change |
| Meter, ring, fill | 400 ms | Eases to the new value; a reset to 0 jumps |
| Icon swap | 250 ms | Scale 0.25 to 1 with a fade, ease-in-out |
| Alert | 500 ms, once | Small bounce, `cubic-bezier(.34, 1.36, .64, 1)` |
| Never | | First paint, theme change, resize, hidden values |

## In another place

- **Website:** use the page, plate and floating levels, the type scale and the card rows. Keep wide pages calm: one accent, a lot of plain space.
- **Phone:** tiles in a two-column grid, text one step bigger, targets at least 44.
- **Other brand:** replace `accent` and `normal`. Keep the greys, warning and critical, or shift all greys slightly to the brand hue.
- **Native (Win32, GDI):** draw the shadow once into a cached picture; turn the easing into a 32-entry table; run one timer only while something moves.
