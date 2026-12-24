# Designs that pop

Design skills for Claude Code. Pick a look, and Claude builds or restyles your app, website or widget in it, with exact colours, sizes and motion.

## The looks

### Quiet

Calm tiles and cards for tools, settings and dashboards. Colour appears only when it means something.

![The Quiet look: dark tiles with rings, a processor card and a quota card](images/quiet-dark.png)

![The Quiet look in light mode](images/quiet-light.png)

### Pixel

Each value is a small pixel-art scene: water that splashes, fire that burns as high as the load. There is a Christmas version too.

![The Pixel look: blue water at 23 %, violet liquid at 64 % and a fire at 78 %](images/pixel.png)

![The Pixel look with snow for Christmas](images/pixel-christmas.png)

## Install

In Claude Code:

```text
/plugin marketplace add krisgfx9/designs-that-pop
/plugin install designs-that-pop@designs-that-pop
```

Or copy a folder from `skills/` into your own `~/.claude/skills/`.

## Use

```text
/designs-that-pop:quiet restyle this dashboard
/designs-that-pop:pixel make live stat tiles for my server page
```

If you copied the folders instead, type `/quiet` or `/pixel`. You can also just ask for "the quiet look" or "the pixel look".

If your project has its own brand, say so: the skills keep your logo, fonts and brand colours, and change the rest.

## See it live

Download the repository and open these in a browser. Each is one file with no dependencies.

- `skills/quiet/examples/quiet.html`: switch between dark and light
- `skills/pixel/examples/pixel.html`: click the water, move over the fire, turn on Christmas

## Credits

Both looks began as a redesign of the Krispy Tools apps for Windows.

- [Make Interfaces Feel Better](https://github.com/jakubkrehel/make-interfaces-feel-better) by Jakub Krehel (MIT): matching corners, shadows instead of borders, steady numbers, the press effect
- [transitions.dev](https://transitions.dev) by Jakub Antalik: the timing scale and easing curves. Get the real transitions there; none of its code is included here.
- [A pixel water tracker](https://x.com/AadiChowdhury7/status/2134355586468684206) by AadiChowdhury7: the idea behind the Pixel look

## License

[MIT](LICENSE). Use it for anything, including paid work.
