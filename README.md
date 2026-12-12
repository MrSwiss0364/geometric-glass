# Geometric Glass

A dark, translucent Discord theme maintained by [MrSwiss0364](https://github.com/MrSwiss0364). Designed around a teal and violet geometric wallpaper, with adjustable glass opacity and a standalone stylesheet.

## Installation (Vencord)

1. Open Discord Settings > Themes (under Vencord).
2. In Online Themes, paste the URL below and apply it. Alternatively, install the CSS file in your local themes folder.

```text
https://raw.githubusercontent.com/MrSwiss0364/geometric-glass/main/geometric-glass.theme.css
```

Use a dark Discord appearance and disable other themes when troubleshooting.

## Wallpaper

Upload your chosen wallpaper as `background.png` to the root of this repository. The CSS will load it from the raw GitHub URL. The temporary Discord attachment link may expire; a teal/violet gradient is included as a final fallback. You may remove the temporary URL after uploading the wallpaper (set `--gg-temporary-image: none;`).

## Customisation

Edit the variables at the top of `geometric-glass.theme.css`. Lower `--opacity` for more visible wallpaper, and increase it for darker panels. `--gg-wallpaper-dim` controls the dimming overlay and `--gg-accent` controls the accent colour.

## Credits and licence

Geometric Glass is a reworked theme inspired by [Vibrant Glass](https://github.com/Kayno0o/vibrant-glass-theme), originally created by Kaynooo (Kayno0o). Thanks to the original developer for the glass theme concept and customisation approach. The upstream MIT copyright and permission notice are retained in [LICENSE](LICENSE).

The theme is a work in progress; Discord UI updates can affect selectors. Wallpaper is not included in this distribution.
