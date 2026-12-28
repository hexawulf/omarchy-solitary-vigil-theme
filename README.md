<div align="center">

# Solitary Vigil — 孤燈守夜

A dark purple theme for [Omarchy Linux](https://omarchy.org/) 4.6, built from a nocturnal rooftop scene over a misty megacity. It includes a 4K arrival intro, a 4K animated wallpaper loop with drifting night clouds, a standalone [Ghostty](https://ghostty.org/) theme, and a steaming ramen pixel-art [Fastfetch](https://github.com/fastfetch-cli/fastfetch) layout.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/solitary-vigil)

[![Omarchy 4.6](https://img.shields.io/badge/Omarchy-4.6-BFA4F5?style=flat-square&labelColor=120E1F)](https://omarchy.org/)
[![Dark Mode](https://img.shields.io/badge/Mode-Dark%20Violet-F3C46B?style=flat-square&labelColor=120E1F)](#color-palette)
[![WCAG 2.1 AAA](https://img.shields.io/badge/WCAG%202.1-AAA%20text-68CED9?style=flat-square&labelColor=120E1F)](#color-palette)
[![Ghostty Extra](https://img.shields.io/badge/Ghostty-Extra-92CFFE?style=flat-square&labelColor=120E1F)](#ghostty-theme)
[![Fastfetch Extra](https://img.shields.io/badge/Fastfetch-Pixel%20Art-78C9A4?style=flat-square&labelColor=120E1F)](#fastfetch-layout)
[![4K Animated Loop](https://img.shields.io/badge/Wallpaper-4K%20Intro%20%26%20Loop-EB9E52?style=flat-square&labelColor=120E1F)](#4k-arrival-intro-and-animated-loop)
[![MIT License](https://img.shields.io/badge/License-MIT-9E92B8?style=flat-square&labelColor=120E1F)](LICENSE)

</div>

![Solitary Vigil on a live Omarchy desktop with Neovim, Fastfetch, and btop](screenshots/desktop-hero.png)

## Relay Block 12

At 02:40, the rain stops over Sector 4 and mist settles around the pyramidal towers below. Lin-09 climbs the service ladder to the roof of Relay Block 12 with a warm bowl of noodles tucked inside her flight jacket.

Her synthetic frame runs on battery cells, so she does not need food. Every third night shift, she still visits a street stall forty floors down and buys hot ramen in a dark clay bowl. She places a brass work lantern on the wet concrete and sits on the ledge with her boots over the drop.

Warm amber light pools across the puddles beside her. Far below, red beacons blink on dark spires and transit lights streak through the smog. Above the clouds, a pale crescent planet and its small moon hang in the dark violet sky. She lifts noodles with wooden chopsticks and watches the steam fade into the cold air. For twenty minutes before the next antenna check, her radio stays silent.

## Gallery

| Ghostty, Neovim, ANSI swatches, and btop | Tiled workflow with Omarchy menu and notification |
|---|---|
| ![Ghostty coding workspace](screenshots/ghostty-coding.png) | ![Tiled workflow with Omarchy menu](screenshots/workflow-tiled.png) |

### 4K arrival intro and animated loop

On login or a theme switch, the 3840x2160 arrival intro (`24 fps`, `8 seconds`, no audio, `5.4 MB`) opens on the empty wet rooftop beside the glowing brass lantern. Lin-09 walks onto the ledge with her steaming ramen bowl and sits down. She swings her mechanical legs over the drop, takes a bite of noodles, and settles into the exact wallpaper pose.

The intro hands off directly into the 3840x2160 animated loop (`24 fps`, `8 seconds`, no audio, `4.8 MB`). Soft dark-violet clouds drift across the night sky past the crescent planet. Warm steam curls upward from the ramen bowl, her boots sway slightly over the ledge, and the brass lantern flickers across the wet concrete. You can [disable or enable the animated wallpaper](#disable-or-enable-the-animated-wallpaper) with one command.

| 4K arrival intro (plays once) | 4K drifting-cloud loop (plays continuously) |
|---|---|
| ![4K rooftop arrival intro preview](screenshots/intro-preview.webp) | ![4K animated wallpaper loop preview](screenshots/loop-preview.webp) |

### Palette card

![Solitary Vigil palette card](screenshots/palette.png)

## Disable or enable the animated wallpaper

Copy one of these commands into a terminal. You do not need to download anything first.

**Off** (show the still wallpaper):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s off
```

**On** (play the animated wallpaper again):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s on
```

The switch works for every Omarchy theme with an animated wallpaper. It stays set after a restart, a theme change, or a theme update. The intro still plays once.

**Power use:** The animated wallpaper plays all the time, like the ones in the stock Omarchy themes. It stops behind a fullscreen window. On a desktop with a GeForce RTX 2080 Ti, the graphics card used about 90 W with the animation and about 50 W with the still wallpaper. Other graphics cards can differ. The [Omarchy manual](https://github.com/omacom/omarchy/blob/HEAD/manual/40-backgrounds.md) says that laptops on battery show the still wallpaper.

## Color palette

Every token comes from regional pigment samples of the wallpaper. Deep midnight plum (`#120E1F`) anchors the top bar and recessed chrome. Terminals and shell popups use a lighter dusky-purple canvas (`#1F1932`, `OKLCH L=0.234`) so long coding sessions stay clear without flat black.

Primary body text reaches `13.43:1` on the canvas, which passes WCAG 2.1 AAA. Selected text reaches `9.41:1` on its moonlit violet wash (`1.64:1` against the canvas). All six normal ANSI colors pass AA (`5.79:1` minimum) with a `41.4` degree minimum OKLCH hue separation. Top-bar accent (`8.88:1`) and muted labels (`6.55:1`) also pass AA.

### Surfaces, text, and borders

| Token | Use | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `background` | Main terminal and popup canvas | `#1F1932` | `oklch(0.234 0.0475 293.4)` | 1.00:1 | 1.12:1 | Mid violet night sky |
| `lighter_background` | Cards, modals, and tooltips | `#2A2242` | `oklch(0.278 0.0582 293.8)` | 1.13:1 | 1.27:1 | Elevated dusk clouds |
| `dark_background` | Top bar and Chromium frame | `#120E1F` | `oklch(0.178 0.0346 293.4)` | 1.12:1 | 1.00:1 | Upper zenith plum sky |
| `darker_background` | Tracks and depressed wells | `#0B0814` | `oklch(0.146 0.0261 294.8)` | 1.17:1 | 1.05:1 | Deepest zenith void |
| `selection` | Selected text and menu rows | `#45386C` | `oklch(0.380 0.0870 293.3)` | 1.64:1 | 1.84:1 | Moonlit violet wash |
| `selection_foreground` | Text on a selection | `#F6F3FC` | `oklch(0.969 0.0123 301.3)` | 15.40:1 | 17.27:1 | Noodle steam white |
| `foreground` | Primary body text | `#E8E3F2` | `oklch(0.924 0.0208 301.1)` | 13.43:1 | 15.07:1 | Moonlit lilac-ivory |
| `bright_foreground` | Strong emphasis text | `#F6F3FC` | `oklch(0.969 0.0123 301.3)` | 15.40:1 | 17.27:1 | Steaming ramen highlight |
| `light_foreground` | Secondary text | `#C6BCD8` | `oklch(0.812 0.0403 301.8)` | 9.32:1 | 10.45:1 | Cool cloud highlight |
| `muted` | Comments and dim labels | `#9E92B8` | `oklch(0.683 0.0567 299.3)` | 5.84:1 | 6.55:1 | Alien crescent mist |
| `accent` | Focus, links, and active icons | `#BFA4F5` | `oklch(0.772 0.1166 299.0)` | 7.92:1 | 8.88:1 | Moonlit crescent lilac |
| active border, start | Focused window gradient | `#BFA4F5` | `oklch(0.772 0.1166 299.0)` | 7.92:1 | 8.88:1 | Moonlit lilac |
| active border, end | Focused window gradient | `#F3C46B` | `oklch(0.844 0.1200 81.9)` | 10.39:1 | 11.66:1 | Warm rooftop lantern gold |
| inactive border | Unfocused windows | `#463969` | `oklch(0.381 0.0807 294.7)` | 1.65:1 | 1.85:1 | Dusky cloud violet |

### Terminal colors

| Slot | Name | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `0` | Black | `#1F1932` | `oklch(0.234 0.0475 293.4)` | 1.00:1 | 1.12:1 | Mid violet night sky (`background`) |
| `1` | Red | `#FE6270` | `oklch(0.700 0.1898 18.2)` | 5.79:1 | 6.49:1 | Distant spire aviation beacon |
| `2` | Green | `#78C9A4` | `oklch(0.773 0.0967 163.3)` | 8.60:1 | 9.64:1 | Jacket olive-mint and transit glow |
| `3` | Yellow | `#F3C46B` | `oklch(0.844 0.1200 81.9)` | 10.39:1 | 11.66:1 | Caged brass lantern core |
| `4` | Blue | `#5B9CDB` | `oklch(0.676 0.1153 249.2)` | 5.81:1 | 6.52:1 | Twilight skyline sapphire |
| `5` | Magenta | `#BFA4F5` | `oklch(0.772 0.1166 299.0)` | 7.92:1 | 8.88:1 | Alien planet crescent lilac |
| `6` | Cyan | `#68CED9` | `oklch(0.794 0.0961 204.7)` | 9.18:1 | 10.30:1 | Megacity canyon highway trail |
| `7` | White | `#E8E3F2` | `oklch(0.924 0.0208 301.1)` | 13.43:1 | 15.07:1 | Moonlit lilac-ivory (`foreground`) |
| `8` | Bright black | `#9E92B8` | `oklch(0.683 0.0567 299.3)` | 5.84:1 | 6.55:1 | Alien crescent mist (`muted`) |
| `9` | Bright red | `#FA959E` | `oklch(0.777 0.1217 14.6)` | 7.93:1 | 8.89:1 | Bright spire beacon crimson |
| `10` | Bright green | `#94DCB9` | `oklch(0.837 0.0876 162.7)` | 10.61:1 | 11.91:1 | Pale rain-mist mint |
| `11` | Bright yellow | `#FAD88E` | `oklch(0.895 0.0999 85.8)` | 12.29:1 | 13.78:1 | Lantern filament highlight |
| `12` | Bright blue | `#92CFFE` | `oklch(0.830 0.0911 242.3)` | 10.12:1 | 11.35:1 | Bright twilight sky azure |
| `13` | Bright magenta | `#D4C0FA` | `oklch(0.844 0.0824 300.4)` | 10.23:1 | 11.48:1 | Bright crescent lavender |
| `14` | Bright cyan | `#88DFE8` | `oklch(0.852 0.0849 204.2)` | 11.07:1 | 12.42:1 | Bright canyon neon mist |
| `15` | Bright white | `#F6F3FC` | `oklch(0.969 0.0123 301.3)` | 15.40:1 | 17.27:1 | Steaming ramen highlight |
| `orange` | Orange | `#EB9E52` | `oklch(0.761 0.1298 63.2)` | 7.68:1 | 8.61:1 | Warm amber wet-concrete bounce |
| `brown` | Brown | `#CFA37B` | `oklch(0.746 0.0750 63.6)` | 7.38:1 | 8.28:1 | Leather boots and wooden chopsticks |

## What this theme includes

This repository contains zero denied executable root files (`*.lua`, `alacritty.toml`, `foot.ini`, `ghostty.conf`, `kitty.conf`, `vscode.json`) and zero shell or Python scripts. Omarchy 4.6 generates every app config directly from `colors.toml`.

A Marketplace install checks out only the core files (`colors.toml`, `backgrounds/`, `backgrounds/intros/`, `backgrounds/loops/`, `preview.png`, `README.md`, and `LICENSE`). Those files render the complete dark purple desktop on their own. The optional Ghostty and Fastfetch data files live under `extras/`, and all helper scripts live in [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras).

| Path | Content |
|---|---|
| `colors.toml` | Core palette for Omarchy 4.6 |
| `shell.toml` | Omarchy Shell bar, launcher, menu, notification, tooltip, polkit, and lock tokens |
| `btop.theme` | Matching dusky-purple, cyan, lilac, and lantern-gold gradients for btop |
| `chromium.theme` | Browser frame RGB (`18,14,31`) matching `dark_background` |
| `backgrounds/01-solitary-vigil.jpeg` | Source wallpaper, 2688x1512 (16:9) |
| `backgrounds/intros/01-solitary-vigil.mp4` | 4K arrival intro, 3840x2160, 24 fps, 8 seconds, no audio |
| `backgrounds/loops/01-solitary-vigil.mp4` | 4K drifting-cloud loop, 3840x2160, 24 fps, 8 seconds, no audio |
| `preview.png` | Desktop hero preview for Omarchy Marketplace |
| `extras/ghostty/solitary-vigil` | Standalone Ghostty 16-color theme matching `colors.toml` 1:1 |
| `extras/fastfetch/` | Full and compact steaming-ramen pixel-art Fastfetch layouts (data only) |
| `screenshots/` | Desktop hero, coding, tiled workflow, intro and loop WebP previews, and palette card |

## Installation

### Omarchy Linux 4.6

Install from the [Omarchy Theme Marketplace](https://themes.omarchy.org/) or paste the full repository URL into **Install > Style > Theme** in the Omarchy menu. You can also run this command in a terminal:

```bash
omarchy theme install https://github.com/hexawulf/omarchy-solitary-vigil-theme
```

Or install directly with the theme installer:

```bash
omarchy-theme-install https://github.com/hexawulf/omarchy-solitary-vigil-theme
```

Both commands apply the theme right away. To select it again later, run `omarchy theme set solitary-vigil`.

### Extras

Clone the helper scripts repository first. Its scripts download any missing `extras/` files automatically if you installed from the Marketplace.

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
```

### Ghostty theme

This command copies `solitary-vigil` to `~/.config/ghostty/themes/` and installs an Omarchy hook that activates it when Solitary Vigil is active.

```bash
./ghostty-theme.sh install solitary-vigil --dry-run
./ghostty-theme.sh install solitary-vigil
```

To use the Ghostty palette without Omarchy, clone this repository and copy the theme file manually:

```bash
git clone https://github.com/hexawulf/omarchy-solitary-vigil-theme
mkdir -p ~/.config/ghostty/themes
cp omarchy-solitary-vigil-theme/extras/ghostty/solitary-vigil ~/.config/ghostty/themes/solitary-vigil
```

Then add this line to `~/.config/ghostty/config`:

```ini
theme = solitary-vigil
```

### Fastfetch layout

The Fastfetch layout draws a steaming ramen bowl with wooden chopsticks under a starry dark-purple sky in 36x32 half-block pixel art. It needs a Nerd Font and a terminal with true color.

```bash
./fastfetch-theme.sh install solitary-vigil --dry-run
./fastfetch-theme.sh install solitary-vigil
```

For smaller terminals or half-screen laptop windows (61 columns by 18 rows), add `--compact`:

```bash
./fastfetch-theme.sh install solitary-vigil --compact
```

The script saves your prior layout as `default.jsonc` and restores it when you switch to a theme without a custom layout.

### Animated intro and loop

Omarchy plays `backgrounds/intros/01-solitary-vigil.mp4` automatically on login and theme switches, then hands off to `backgrounds/loops/01-solitary-vigil.mp4`. You do not need an extra install step.

To replace the arrival intro with a 60 fps camera zoom intro instead, run `render-intro.sh` (requires `ffmpeg`):

```bash
./render-intro.sh solitary-vigil --res 3840x2160
```

To disable all Omarchy boot and theme intros, run `omarchy theme bg intro disable`.

### Remove the extras

```bash
./ghostty-theme.sh uninstall solitary-vigil
./fastfetch-theme.sh uninstall solitary-vigil
```

## Credits and license

Google Veo 3.1 generated the 1080p arrival intro and loop clips from the wallpaper, composited onto a Lanczos 4K wallpaper canvas with optical-flow landing and periodic drifting-cloud layers.

Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`) for [Omarchy Linux](https://omarchy.org/), [Ghostty](https://ghostty.org/), and [Fastfetch](https://github.com/fastfetch-cli/fastfetch).

Licensed under the [MIT License](LICENSE).
