![description](https://github.com/hfcf76-es-de/splashcreens-es-de/blob/main/ergoproxy-es.svg)

# Ergo Proxy (Revisited) for EmulationStation-fcamod

Port of the ES-DE theme [Ergo Proxy (Revisited)](https://github.com/hfcf76-es-de/ergoproxy-es-de) by [HFCF (hfcf76-es-de)](https://github.com/hfcf76-es-de) to [EmulationStation-fcamod](https://github.com/christianhaitian/EmulationStation-fcamod), the frontend used by ArkOS handhelds.

This branch works with fcamod only. For ES-DE use the `main` branch.

## Installation

1. Copy this folder into the themes folder of your device, for example `/roms/themes/ergoproxy-es-fca` (ArkOS) or `~/.emulationstation/themes/ergoproxy-es-fca`.
2. Restart EmulationStation.
3. Select the theme in `Main menu > UI settings > Theme`.
4. In `Theme configuration`, leave `Gamelist view style` and `Default grid size` on `automatic`. The theme only styles the grid view, and a custom grid size breaks the carousel.

## Options

Options are in `Main menu > UI settings > Theme configuration`. All except the aspect ratio can also be set per system in `Options > View customization` of a game list.

| Option | Values |
| --- | --- |
| Screen aspect ratio | 4:3 (default), 3:2 (default on 480x320), 16:9, 1:1 |
| Carousel | 1: selected game on the left (default), 2: centered, 3: centered, with smaller neighbours |
| Game artwork | Cover / 3D box (`thumbnail`, default), Screenshot / Miximage (`image`), Logo (`marquee`) |
| Artwork fit | Crop to fill (default), Keep aspect ratio, Stretch / squash |
| Artwork corners | Square (default), Rounded |

fcamod cannot detect the aspect ratio, so set it by hand on 16:9, 1:1 and larger 3:2 screens.

With `Keep aspect ratio` the selected game gets a wider area. Use it for cartridges, discs and other artwork that is not box-shaped.

On 1:1 screens, carousels 2 and 3 have their own game list layout: buttons at the bottom, a wider description, a bigger selected game, and no system name or `Play game` label.

The artwork comes from the `thumbnail`, `image` and `marquee` tags of `gamelist.xml`. What they contain depends on your scraper settings.

## Differences from the ES-DE version

- No separate "physical media" artwork: fcamod has no such image type.
- No 16:10 and 19.5:9 layouts.
- No clock, battery and badges from the theme: fcamod draws its own status bar and clock.
- System descriptions are shortened, because fcamod cannot scroll them.
- Images are PNG and JPG: fcamod cannot read WebP properly and does not render all of the SVG logos.

## Adding a system

Files are looked up by the `<theme>` name of the system in `es_systems.cfg`:

- `_inc/systems/controllers/<theme>.png`
- `_inc/systems/fanart/left/<theme>.jpg` and `_inc/systems/fanart/right/<theme>.jpg`
- `_inc/systems/logos_white/<theme>.png` and `_inc/systems/logos_color/<theme>.png`
- `_inc/systems/metadata/<theme>.xml`: description, and optionally which existing artwork to reuse (see `konami.xml`)

Anything missing falls back to generic artwork.

## Credits

- **Original ES-DE theme:** [Ergo Proxy (Revisited)](https://github.com/hfcf76-es-de/ergoproxy-es-de) by [HFCF (hfcf76-es-de)](https://github.com/hfcf76-es-de).
- **Theme it is based on:** Ergo Proxy by "Ryuuji" for the [RetroFE](http://retrofe.nl/) frontend.
- **fcamod port:** converted with the help of [Claude](https://claude.com/claude-code), an AI agent by Anthropic.

# License
You are free to share and adapt this theme as long as you provide attribution back to all orinal authors, as well share any updates you make under the same licence terms.
(https://creativecommons.org/licenses/by-nc-sa/4.0/)
