# I AM DOOM — Home Assistant Theme

A backlit emerald-and-chartreuse stained-glass theme for Home Assistant inspired by *Avengers: Doomsday*, featuring dark leadwork section frames, glowing radial glass cards, and high-contrast cathedral controls.

![I AM DOOM Dashboard Preview](support/I_AM_DOOM_screenshot.png)

## Prerequisites
* **[UIX (UI eXtension)](https://github.com)** installed via HACS (required for section lead frames, radial card gradients, sidebar overlay, and pop-up styling).
* Ensure `frontend:` in your `configuration.yaml` includes:
  ```yaml
  frontend:
    themes: !include_dir_merge_themes themes
  ```

## Installation via HACS
1. Open **HACS** → **Frontend** (or **Themes**).
2. Click the three-dot menu in the top right → **Custom repositories**.
3. Paste `https://github.com` and select **Theme** as the category.
4. Click **Add**, find **I AM DOOM**, and click **Download**.
5. Reload themes (`Home Assistant Frontend: Reload themes`) and select **I AM DOOM** (Dark mode) in your Home Assistant Profile settings.

## Optional: Using Local Background Images (`/config/www/`)
By default, this theme loads its background images from GitHub's CDN so it works immediately after a HACS install. If you prefer to host the images locally (for offline use or faster local loading):

1. Download both images from the [`images/`](images/) folder in this repository:
   * `DOOM_main_bg.jpg`
   * `DOOM_sidebar_bg.png`
2. Copy them into your Home Assistant `/config/www/themes/i-am-doom/` directory (create the subfolders if they don't exist).
3. Open `/config/themes/i_am_doom/i_am_doom.yaml` and replace the two `://githubusercontent.com` URLs with `/local/` paths:

   **In `uix-sidebar`:**
   ```yaml
   top / 100% auto no-repeat url("/local/themes/i-am-doom/DOOM_sidebar_bg.png") !important;
   ```

   **In `modes: dark:` (`lovelace-background`):**
   ```yaml
   lovelace-background: 'linear-gradient(rgba(3, 6, 4, 0.45), rgba(3, 6, 4, 0.55)), center / cover no-repeat fixed url("/local/themes/i-am-doom/DOOM_main_bg.jpg")'
   ```
4. Save the file, run **`Home Assistant Frontend: Reload themes`** under **Developer Tools → Actions**, and hard-refresh your browser (`Ctrl + Shift + R`).
