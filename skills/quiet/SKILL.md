---
name: quiet
description: Design or restyle an interface in the Quiet look - calm dark and light tiles, cards and controls where colour appears only when it means something. Use when the user asks for the quiet look or designs-that-pop quiet, or wants a calm, polished dashboard, settings page, tool, widget or status bar.
---

# Quiet

Calm instruments. Colour carries the meaning, so the frame stays out of the way. Best for tools, settings, dashboards, dense data and anything used all day.

## Workflow

1. **Look first.** Read the existing screens, the project's own tokens and its limits (platform, speed, file size). List what must not change: logos, names, features.
2. **Read [reference/guide.md](reference/guide.md)** for the exact colours, sizes and motion. For the web, start from the code in [examples/quiet.html](examples/quiet.html).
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

- Grey outlines or grey boxes behind every item.
- A costume for the data, such as keycaps, dials, tickets or faceplates.
- Small icons and numbers. When unsure, go one step bigger.
- A sparkline on a small tile: at low values it is one flat line and looks broken. Use bars.
- Cards inside cards, glows, glass and blur.
- More than one accent colour on a screen.
- Movement that nothing caused.

## Final check

- [ ] Compared side by side with the example page
- [ ] Seen at real size, not only zoomed
- [ ] Every state drawn, including empty and very long text
- [ ] Text contrast at least 4.5:1 (3:1 from 24 px up), also on warning and critical colours
- [ ] Usable with the keyboard only, focus visible
- [ ] Reduced motion on: nothing moves, nothing is missing
- [ ] Hidden: no timers running
- [ ] Dark and light both checked
