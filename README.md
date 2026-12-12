# Geometric Glass

A dark, translucent Discord theme maintained by [MrSwiss0364](https://github.com/MrSwiss0364). Designed around a teal and violet geometric wallpaper, with adjustable glass opacity and a standalone stylesheet.

## Features

- Translucent dark interface with adjustable panel opacity.
- Included geometric wallpaper, hosted directly on GitHub.
- Customisable accent colour and wallpaper dimming.
- Standalone CSS with no external theme imports.

## Installation (Vencord)

1. Open Discord Settings > Themes (under Vencord).
2. Under Online Themes, paste the following URL and apply it:

```text
https://raw.githubusercontent.com/MrSwiss0364/geometric-glass/main/geometric-glass.theme.css
```

Alternatively, download [geometric-glass.theme.css](geometric-glass.theme.css) and place it in your local themes folder.

Use a dark Discord appearance and disable other themes when troubleshooting.

## Wallpaper

The default wallpaper is included in this repository as [backround.jpg](backround.jpg). It is loaded directly from GitHub, so no separate image download or upload is required.

![Default Geometric Glass wallpaper](backround.jpg)

To use a different wallpaper, change the `--background-url` variable in the stylesheet to a direct image URL. A teal and violet gradient is included as a fallback. The legacy Discord attachment fallback can be disabled by setting `--gg-temporary-image: none;`.

## Customisation

Edit the variables at the top of `geometric-glass.theme.css`.

| Setting | Default | Description |
| --- | --- | --- |
| `--light-opacity` | 0.2 | Light glass panel opacity |
| `--opacity` | 0.5 | Main glass panel opacity |
| `--dark-opacity` | 0.75 | Dark glass panel opacity |
| `--gg-wallpaper-dim` | 0.12 | Wallpaper dimming overlay |
| `--gg-accent` | `#72dedb` | Accent colour |
| `--background-url` | `backround.jpg` (GitHub URL) | Wallpaper image |

Lower opacity values make the wallpaper more visible. Higher values darken the panels with the default black background colour.

## Development status

Geometric Glass is a work in progress. Discord interface updates may affect theme compatibility.

## Credits and licence

Geometric Glass is a continuation of [Vibrant Glass](https://github.com/Kayno0o/vibrant-glass-theme), originally created by Kaynooo (Kayno0o).

I really liked the original theme and its glass aesthetic, but it had not been updated for some time and parts of it no longer worked with newer versions of Discord. Rather than letting a great theme disappear, I decided to update it, restore its functionality and put my own spin on it under the name Geometric Glass.

Full credit goes to Kaynooo for the original theme and design concept. Geometric Glass is independently maintained by MrSwiss0364.

The upstream MIT copyright and permission notice are retained in [LICENSE](LICENSE).
