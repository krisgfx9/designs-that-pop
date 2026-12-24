---
name: pixel
description: Design or restyle an interface in the Pixel look - each value is a small living pixel-art scene (water, fire, sky, sprites) with sharp modern text, plus an optional Christmas version. Use when the user asks for the pixel look or designs-that-pop pixel, or wants playful pixel-art tiles, widgets, live stats or a pixel hero.
---

# Pixel

The value is a scene: water at 23 %, a fire at 78 %. Best for widgets, status, live numbers, games and launch pages. Keep long text, tables and forms on a plain background beside it.

## Workflow

1. **Look first.** Read the existing screens, the project's own tokens and its limits (platform, speed, file size). List what must not change: logos, names, features.
2. **Read [reference/guide.md](reference/guide.md)** for the exact colours, sizes and motion. For the web, start from the code in [examples/pixel.html](examples/pixel.html).
3. **Say what each element answers,** in one sentence: "Is my CPU busy?" If there is no question, leave the element out.
4. **Build one tile and one card first,** with realistic content, and show it before doing the rest.
5. **Extend** to every state: normal, warning, critical, empty, loading, offline, off, long text.
6. **Check** with the list below, on a rendered picture and not only in the code.

Keep the project's own framework, and its fonts and brand colours when it has them. Take the rules, proportions and roles from here and swap the hues.

## Rules

- **One anatomy.** Every tile has the same parts in the same place, and the same height.
- **One home per value.** Never show the same number twice in one tile.
- **A glance, not a read.** One value per tile, readable at real size. Details go in a card that opens from it.
- **Fixed steps for state.** Normal, warning at 75 %, critical at 90 %. Turn it round for things that run out, and use the product's own limits when it has them. Always add a word, icon or motion; colour alone is not enough.
- **Numbers hold still.** Tabular figures, so a change moves nothing around it. The unit is smaller, on the same baseline.
- **Cards belong to their tile.** They open next to the tile that was pointed at.
- **Real controls.** Hover, press, keyboard focus and a name for screen readers. Targets of at least 24 px, 40 px for main buttons, 44 px on touch.
- **Respect "reduce motion".** Everything jumps to its end state and nothing loops.
- **Cost only for what is visible.** No timer for anything hidden, minimised or off.
- **Plain words.** Say what happened and what to do next.
- **Never redraw a logo.** Use the original file.

## Avoid

- Pixel fonts. Text stays smooth and sharp; that keeps it readable and modern.
- Pixel decoration around an ordinary chart. The scene itself must show the value.
- Smooth gradients, glows, scanlines, half cells and rotated pixels.
- Motion that stutters or has too few in-between poses. If it cannot run well, make it simpler.
- Every scene moving at full speed at once. Only the one being pointed at does.
- One page element per pixel. Draw on a canvas.

## Final check

- [ ] Compared side by side with the example page
- [ ] Seen at real size, not only zoomed
- [ ] Every state drawn, including empty and very long text
- [ ] Text contrast at least 4.5:1 (3:1 from 24 px up), also on warning and critical colours
- [ ] Usable with the keyboard only, focus visible
- [ ] Reduced motion on: nothing moves, nothing is missing
- [ ] Hidden: no timers running
- [ ] The value can be read at the lowest, middle and highest level
