<p align="center">
    <img src="https://limonluk.com/icon-gece.svg" width="80" alt="Limonluk logo: a lemon slice with six coloured segments" />
    <h2 align="center">Limonluk for Zellij</h2>
</p>

<p align="center">A soft, dusky colour scheme where every ANSI colour is the colour its name says.<br><b>Gece</b> for the night, <b>Sabah</b> for the morning.</p>

## Usage

1. Copy the themes into Zellij's themes folder:

   ```sh
   mkdir -p ~/.config/zellij/themes
   cp dist/limonluk-gece.kdl dist/limonluk-sabah.kdl ~/.config/zellij/themes/
   ```

2. Pick one in `~/.config/zellij/config.kdl`:

   ```kdl
   theme "limonluk-gece" // or "limonluk-sabah"
   ```

You can also paste the contents of either file straight into `config.kdl` instead.

## Building

The files in `dist/` are generated from the template and `palette.json` (shared by all Limonluk ports) with a small dependency-free script:

```sh
python3 build.py template.kdl --format rgb-ns --ext .kdl --out dist
```

## Credits

This port is adapted from [rose-pine/zellij](https://github.com/rose-pine/zellij) by the [Rosé Pine](https://rosepinetheme.com) team. Limonluk keeps Rosé Pine's neutrals and soft character, and reassigns the accent colours to the canonical ANSI hues. All credit for the original design and structure goes to them. Please consider supporting [the Rosé Pine project](https://github.com/rose-pine).
