# Neon Samurai — Scene port

Light sage-paper, black ink, raspberry accent. Ported from
[HANCORE-linux/omarchy-neon-samurai-theme](https://github.com/HANCORE-linux/omarchy-neon-samurai-theme)
(MIT) for [Scene](https://github.com/InsaneArts/Scene).

Scene's Omarchy importer reads only `colors.toml` + `backgrounds/`, so this fork
keeps exactly that: the original palette, verbatim, plus three hero stills
converted WebP 6K → JPEG 3200×1800. The upstream's 10 video intros/loops
(74 MB), 31 extra wallpapers, `preview.png`, `wallpapers.jpg`, and the
Linux-only configs (`hyprland.lua`, `neovim.lua`, `shell.toml`, `gtk.css`,
`btop.theme`, `cava_theme`, `vencord.theme.css`, `icons.theme`) were removed —
Scene never reads them. Upstream tree: 171,777 KB. This fork: ~1.6 MB.

## Install

In Scene: **Add Theme → Install from GitHub…**, paste:

```
https://github.com/rgworldz/omarchy-neon-samurai-theme
```

Or from the command line:

```bash
/Applications/Scene.app/Contents/MacOS/Scene --install-theme rgworldz/omarchy-neon-samurai-theme
```

Palette: `colors.toml` (unchanged from upstream, light mode).

## Wallpapers

| # | Scene | File |
|---|---|---|
| 1 | Behind the Blade | `backgrounds/01-behind-the-blade.jpg` |
| 2 | Black Water | `backgrounds/02-black-water.jpg` |
| 4 | Lone Wolf | `backgrounds/04-lone-wolf.jpg` |

## License

MIT © 2026 HANCORE, preserved in `LICENSE`. Wallpaper art remains the
upstream author's.
