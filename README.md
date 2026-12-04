# I AM DOOM — Home Assistant Theme

A backlit emerald-and-chartreuse stained-glass theme for Home Assistant inspired by *Avengers: Doomsday*, featuring dark leadwork section frames, glowing radial glass cards, and high-contrast cathedral controls.

![I AM DOOM Dashboard Preview](support/I_AM_DOOM_screenshot.png)

## Included Theme Variants
* **`I AM DOOM`** — The complete theme experience featuring dark leadwork section frames, radial oval card gradients, a custom stained-glass sidebar strip, and opaque dark pop-up dialogs (requires **UIX**).
* **`I AM DOOM (Lite)`** — A standalone native Home Assistant theme with **no external dependencies**, featuring the stained-glass wallpaper, emerald-chartreuse glass cards, and leadwork card borders.

## Prerequisites
* Ensure `frontend:` in your `configuration.yaml` includes:
  ```yaml
  frontend:
    themes: !include_dir_merge_themes themes
  ```
* **[UIX (UI eXtension)](https://github.com)** installed via HACS *(required for `I AM DOOM`; optional if using `I AM DOOM (Lite)`)*.

### `I AM DOOM (Lite)` (Standalone — No Dependencies)
A native Home Assistant theme with **no external dependencies**, featuring the stained-glass wallpaper, deep emerald glass cards, luminous text, and leadwork card borders.

![I AM DOOM Lite Dashboard Preview](support/I_AM_DOOM_lite_screenshot.png)

## Installation via HACS
1. Open **HACS** → **Frontend** (or **Themes**).
2. Click the three-dot menu in the top right → **Custom repositories**.
3. Paste `https://github.com` and select **Theme** as the category.
4. Click **Add**, find **I AM DOOM**, and click **Download**.
5. Reload themes (`Home Assistant Frontend: Reload themes`) and select either **I AM DOOM** or **I AM DOOM (Lite)** (Dark mode) in your Home Assistant Profile settings.

## Optional: Using Local Background Images (`/config/www/`)
By default, this theme loads its background images from GitHub's CDN so it works immediately after a HACS install. If you prefer to host the images locally (for offline use or faster local loading):

1. Download both images from the [`images/`](images/) folder in this repository:
   * `DOOM_main_bg.jpg`
   * `DOOM_sidebar_bg.png`
2. Copy them into your Home Assistant `/config/www/themes/i-am-doom/` directory (create the subfolders if they don't exist).
3. Open `/config/themes/i_am_doom/i_am_doom.yaml` and replace the `raw.githubusercontent.com` URLs with `/local/` paths:

   **In `I AM DOOM` → `uix-sidebar`:**
   ```yaml
   top / 100% auto no-repeat url("/local/themes/i-am-doom/DOOM_sidebar_bg.png") !important;
   ```

   **In `I AM DOOM` and `I AM DOOM (Lite)` → `modes: dark:` (`lovelace-background`):**
   ```yaml
   lovelace-background: 'linear-gradient(rgba(3, 6, 4, 0.45), rgba(3, 6, 4, 0.55)), center / cover no-repeat fixed url("/local/themes/i-am-doom/DOOM_main_bg.jpg")'
   ```
4. Save the file, run **`Home Assistant Frontend: Reload themes`** under **Developer Tools → Actions**, and hard-refresh your browser (`Ctrl + Shift + R`).
