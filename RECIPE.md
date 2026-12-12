# Bru

Warm espresso dark and creamy latte light — Bru theme suite for Herdr. Source palette: [github.com/kmf/bru](https://github.com/kmf/bru).

This file is the brief for installing the Bru themes into Herdr. It installs theme files only — no mods, keybindings, or layout overrides.

## What you get

- **`bru-espresso`** *(Dark)* — `#1c1814` buffer, `#26211c` chrome, `#41c7b9` accent. Rich dark roast background with warm cream text and vibrant teal accents.
- **`bru-latte`** *(Light)* — `#faf3e0` buffer, `#f3ead0` chrome, `#007d73` accent. Warm latte paper background with deep coffee text and high-contrast teal accents.

- Full 16-color ANSI terminal palettes and all 24 Herdr semantic UI tokens (`canvas`, `chrome`, `surface`, `raised`, `border`, `accent`, etc.) on Herdr's default layout.
- Agent status colors:
  - `bru-espresso` (Dark): `#dbb32d` working, `#fc8c87` blocked, `#78be39` done, `#b2ab9f` idle.
  - `bru-latte` (Light): `#896c00` working, `#d2212d` blocked, `#3f7e00` done, `#786e61` idle.

## Built from

- **Themes (`themes/`)**:
- `themes/bru-espresso.json` (Dark)
- `themes/bru-latte.json` (Light)

## How to install

1. Copy all theme files into `~/.config/herdr-app/themes/`:
   ```sh
   mkdir -p ~/.config/herdr-app/themes
   cp themes/*.json ~/.config/herdr-app/themes/
   ```
2. Switch to a variant via Settings or:
   ```sh
   herdr-app do app.theme --name bru-espresso
herdr-app do app.theme --name bru-latte
   ```

## Watch out

- **No `layouts/` or `mods/` folder:** Do not create or edit files in `layouts/` (which causes Herdr to generate `-edited` layouts). New `themes/*.json` files appear in Settings automatically.
- All color values are strict 6-digit `#rrggbb` hex strings per Herdr's theme schema.
- Terminal black (`ansi[0]`) is kept distinct from `background` on dark variants so black terminal text remains legible.

## Done when

1. Every file in `themes/*.json` is copied to `~/.config/herdr-app/themes/`.
2. Each variant switches cleanly via `herdr-app do app.theme --name <variant>` with zero errors.
3. No files are created in `~/.config/herdr-app/layouts/` or `~/.config/herdr-app/mods/`.
