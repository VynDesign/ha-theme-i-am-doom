# I AM DOOM — Home Assistant Theme

A backlit emerald-and-chartreuse stained-glass theme for Home Assistant inspired by *Avengers: Doomsday*, featuring dark leadwork section frames, glowing radial glass cards, and high-contrast cathedral controls.

## Theme Variants & Previews

### `I AM DOOM` (Full Version — Requires UIX)
Features dark leadwork section frames, radial oval card gradients, a custom stained-glass sidebar strip, and opaque dark pop-up dialogs.

## Prerequisites
* Ensure `frontend:` in your `configuration.yaml` includes theme directory merging.
* **[UIX (UI eXtension)](https://github.com/Lint-Free-Technology/uix)** installed via HACS *(required for `I AM DOOM`; optional for `I AM DOOM (Lite)`)*.

![I AM DOOM Dashboard Preview](support/I_AM_DOOM_screenshot.png)

### `I AM DOOM (Lite)` (Standalone — No Dependencies)
A native Home Assistant theme with **no external dependencies**, featuring the stained-glass wallpaper, deep emerald glass cards, luminous text, and leadwork card borders.

## Prerequisites
* Ensure `frontend:` in your `configuration.yaml` includes theme directory merging.

![I AM DOOM Lite Dashboard Preview](support/I_AM_DOOM_lite_screenshot.png)

## Installation via HACS
Both **`I AM DOOM`** and **`I AM DOOM (Lite)`** install together automatically:

1. Open **HACS** (or **Marketplace**) → **Frontend** (or **Themes**).
2. Add custom repository `https://github.com/VynDesign/ha-theme-i-am-doom` with category **Theme**.
3. Download **I AM DOOM**, reload themes in Home Assistant, and select your preferred variant in your Profile settings.

## Optional: Local Background Images (`/config/www/`)
To host background images locally instead of using GitHub's CDN:
1. Download `DOOM_main_bg.jpg` and `DOOM_sidebar_bg.png` from the repository's `images/` folder.
2. Place them into `/config/www/themes/i-am-doom/` on your Home Assistant instance.
3. Update the image URLs in your theme YAML files to point to `/local/themes/i-am-doom/...` paths, then reload themes and refresh your browser.
