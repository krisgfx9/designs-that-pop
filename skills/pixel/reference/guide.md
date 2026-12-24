# Pixel: the full guide

Working page: [../examples/pixel.html](../examples/pixel.html)

## The idea

The background of the tile **is** the value. It is not a chart with pixel decoration. Before drawing, finish this sentence: "When the value goes up, you see ___." If nothing comes to mind, use the liquid.

| Kind of value | Scene |
|---|---|
| A level or quota (CPU, memory, disk, battery, budget) | Liquid filling the tile |
| Intensity or heat (GPU, load, streak) | Fire, as high as the load |
| Time of day | Sky with sun, moon, stars and a skyline |
| Flow in two directions (network, money in and out) | Columns above and below a line, with packets running |
| Something counting down | Liquid that drains; confetti at the end |
| Things piling up (notifications, trash) | Objects that fall and stack |
| Days or activity | A grid of squares; a click sends a ripple |
| A device or product | A small sprite floating in its liquid |

Give each scene **one** thing to do: click to splash, move to blow the flames, drag to scrub the hours. Write it in a few words under the card.

## The grid

- Cell **4 px** on tiles, **6 px** on cards. One cell size per surface.
- Everything in the scene sits on the grid. Round to whole cells; no half cells, no rotation, no smoothing (`shape-rendering="crispEdges"`, or fill whole rectangles).
- **Text is not pixelated.** Numbers and labels stay smooth and sharp. This is what keeps it readable and modern.
- **Outer corners are smooth:** tile radius 12, card radius 28. Small controls get a notched corner: one 4 px cell cut out of each.
- No gradients, glows, shadows or scanlines. Depth comes from 3 or 4 flat shades.

## Sizes and text

- **Tile 160 x 64** (5:2). Label 11 / 700 at top left (10, 17 baseline). Value 26 / 800, baseline 10 above the bottom, unit half that size.
- **Card 314 x 400**, padding 20. Title 22 / 800, line below 13 / 600 at 70 %. At top right a 40 high pill button (radius 20, text 15 / 800) and maybe one round 40 button. Value 88 / 800, tracking -2 px, unit 0.3 of that.
- Weight 800 for values, titles and buttons.
- Two ways to keep the value readable on a moving scene:
  1. **Liquid on a card:** draw the number twice. Above the surface in `ink`, below it in `onLiquid`, clipped to the surface.
  2. **Tiles and other scenes:** `ink` with an outline in the background colour, 4 px on tiles and 8 px on cards.
- The large number sits near the surface, but never under the header.

## Colours

Frame around the scenes:

| Role | Pixel | Christmas |
|---|---|---|
| page | `#0f0f11` | `#0e1712` |
| bar | `#141416` | `#0a110d` |
| card, window | `#15161b` | `#13201a` |
| well, field | `#0f1014` | `#0c1611` |
| panel | `#20222a` | `#1a2a21` |
| text | `#f3f1ea` | `#fff8ef` |
| text, secondary | `#b0aea8` | `#b3c2b8` |
| track | `#343741` | `#2c4035` |
| divider | `#2a2c34` | `#24342b` |
| button | `#2a2c34` | `#24382d` |
| main button / text | `#f3f1ea` / `#15161b` | `#f6c945` / `#13201a` |
| info | `#38bdf8` | `#f6c945` |
| good: text / fill | `#4ade80` / `#4ade80` | `#5fd07d` / `#2fa84f` |
| warning | `#facc15` | `#f6c945` |
| critical: text / fill | `#ff8a6a` / `#ff7a45` | `#ff7a70` / `#e23b3b` |

Each scene has its own small palette with fixed roles: `bg`, `ink` (text), `mid`, `deep`, `dark` (three steps of the same hue) and `foam` (the light edge). `onLiquid` is `bg`, except in Peach, Critical and Off: there `ink` reads better, so use that. For a palette of your own, take whichever has more contrast with `mid` and `deep` (at least 3:1).

| Name | bg | ink | mid | deep | dark | foam |
|---|---|---|---|---|---|---|
| Water | `#101a33` | `#eaf2ff` | `#1f9bd6` | `#167bb5` | `#0e568a` | `#a5e6ff` |
| Mint | `#0f2219` | `#eafff2` | `#2fbf71` | `#22995a` | `#167043` | `#a8f0c6` |
| Amber | `#241a08` | `#fff4dc` | `#e8a91c` | `#c88a10` | `#94650a` | `#ffe08a` |
| Ember | `#2a120a` | `#fff0e8` | `#f06a3c` | `#d4511f` | `#a63c19` | `#ffb08f` |
| Lemon and blue | `#f5d23c` | `#14244f` | `#2a62d8` | `#1a43a8` | `#0f2a6b` | `#7fd3ec` |
| Cream and violet | `#f3ece0` | `#2a1f4d` | `#7b61e8` | `#5d43c9` | `#43309a` | `#c8bcff` |
| Peach | `#ffe0cc` | `#3b1407` | `#f06a3c` | `#d4511f` | `#a63c19` | `#ffb08f` |
| Critical | `#2a0f12` | `#ffeaea` | `#e5484d` | `#b42f35` | `#7a1c22` | `#ffb3a8` |
| Off, asleep | `#22252e` | `#d2d5de` | `#5a6072` | `#474c5c` | `#353947` | `#8e94a6` |

Fire ramp, cold to hot, on `#17110e`: `#4a1208 #8c240b #d4461a #f28a22 #ffc844 #fff2bd`.

Neighbouring tiles get different hues. Most are dark; one or two light ones (Lemon, Cream) make the row lively. A calmer version: every tile uses the bar's colour and only the liquid has colour.

## The liquid

In cells, `T` in seconds, `hash(x, y)` a fixed pseudo-random number from 0 to 1:

1. **Surface:** `base + 1.3 sin(0.45x - 2.6T) + 0.8 sin(0.19x + 1.3T)`, rounded. On tiles use 0.6 and 0.3.
2. **Room on top:** 100 % stops at 92 % of a tile and 80 % of a card. With a sprite floating in it, at 68 % of a tile.
3. **First row** foam (85 %), **second row** foam or mid, flickering about 6 times a second.
4. **Below,** mid turns to deep and then dark with depth, dithered with `hash`, never a clean band.
5. **Bubbles:** about 3 % of the upper cells, rising one row per step.
6. **Spray:** a few foam cells in the three rows above the surface.
7. **Splash** on a click or a big change: a two-column jet for 1.2 s, 6 (tile) or 12 (card) droplets on arcs, ripples running outwards, then a slosh that settles within 2.4 s.
8. **New value:** the level eases there in 0.9 s, and the number counts along with it.

## Fire

A small heat grid with values 0 to 14. The bottom row is set to `load x 14`. Each step every cell passes its heat one row up, moves at most one column sideways (wind changes the odds) and sometimes cools by 1. Map heat to the six ramp colours.

## Sky

Two flat bands of colour that change with the hour, sun and moon on an arc, fixed stars at night, a dark skyline with a few lit windows. Key hours, top and bottom: 0 h `#070b22 #1a2150`, 6:30 `#3d5fa8 #f4a27a`, 8 h `#4f8fe0 #a9d3f5`, 18:30 `#3a3f86 #f08a5d`, 21 h `#0b1030 #232a5c`.

## Sprites

- Letter grids, about 9 to 19 cells wide for cards and 5 to 11 for tiles. Draw the small one again; never shrink the big one.
- Five roles: `a` body, `b` shade, `k` dark, `w` light, `g` light or LED. No outline all around.
- Test the silhouette in one colour first. If it is not recognisable, change the shape, not the colours.
- Icons: a 14 x 14 grid, drawn at a whole number of screen pixels per cell.

## Motion

- **Steps, not smooth frames:** tiles about 8 a second, cards about 12. Positions jump a whole cell.
- Fast only while pointed at or changing. Otherwise a slow tick, about once a second, or nothing.
- Characters need more care: up to 24 steps a second, with anticipation, in-between poses and parts that follow later (ears, tail).
- States speak through the scene: charging has rising sparks, low shakes a little and turns red, off is grey with a drifting Z, unknown is a dotted pattern.
- A switch knob moves in 5 steps over 180 ms.

## Controls

- **Switch** 44 x 24, notched, square white 16 knob, 4 inset. **Radio** 20, notched, square 8 dot.
- **Window or card** radius 20, panels 14 to 16, fields 10. No edge lines, no shadows.
- **Progress** is a pixel tube of liquid, 24 high.
- **Selection** has a square tick.
- Dialogs: a strip of the scene on top (56 to 72 high), a plain question below it.

## Christmas

The same scenes, dressed up. The data stays exactly as readable. (The example page shows only the snow; the rest is described here.)

- Pine green, red, gold and warm white. Snow lies one or two cells high on every top edge, uneven, with a shaded underside. A few flakes fall, only above the liquid.
- Liquids become drinks: mulled wine, cocoa with marshmallow foam, eggnog, ice.
- Fire burns on logs under a string of lights; a sleigh crosses the sky every 14 s; files become presents; a grid becomes twinkling lights.
- One idea per scene. Any season works the same way: change the liquid, the thing on the top edge and one passing guest.

## In another place

- **Website:** use one large scene as the hero or for live numbers. Keep the text, forms and navigation plain on the frame colours.
- **Dashboard:** one row of pixel tiles on top, calm panels below.
- **Speed:** draw on one canvas with `fillRect`, or a small bitmap scaled up without smoothing. Join cells of the same colour into runs. Do not use one element per cell. Draw text once and keep it.
