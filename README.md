# Kanagawa for Kugutsu

Dark and light themes for [Kugutsu](https://github.com/myuron/kugutsu), inspired by the colors of the famous painting by Katsushika Hokusai. Palettes are taken from [kanagawa.nvim](https://github.com/rebelot/kanagawa.nvim).

## Variants

| Variant | Theme name |
| --- | --- |
| 🌊 Wave | `kanagawa-wave` |
| 🐉 Dragon | `kanagawa-dragon` |
| 🪷 Lotus | `kanagawa-lotus` |

## Usage

Add the plugin to `~/.config/kugutsu/init.lua` and select a variant:

```lua
kugutsu.plugins.setup({ "myuron/kanagawa.kugutsu" })
kugutsu.opt.theme = "kanagawa-wave"
```

Then resolve and clone it:

```sh
kugutsu lock
kugutsu install
```

Reload the configuration with `Ctrl-b` `r` (or restart Kugutsu).

Alternatively, copy one of the files in [`colors/`](colors/) to `~/.config/kugutsu/colors/`.

## Development

The theme files in [`colors/`](colors/) are written by hand. Edit them directly, then try them with the development shell, which points `KUGUTSU_CONFIG` at a local `init.lua`:

```sh
echo 'kugutsu.opt.theme = "kanagawa-wave"' > init.lua
nix develop   # or `direnv allow`
```

## License

[MIT](LICENSE)
