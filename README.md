# herdr-app-bru

Warm espresso dark and creamy latte light — Bru theme suite for Herdr. Ported from [kmf/bru](https://github.com/kmf/bru) for [Herdr](https://herdr.dev).

## Variants

- **`bru-espresso`** *(Dark)* — `#1c1814` buffer, `#26211c` chrome, `#41c7b9` accent. Rich dark roast background with warm cream text and vibrant teal accents.
- **`bru-latte`** *(Light)* — `#faf3e0` buffer, `#f3ead0` chrome, `#007d73` accent. Warm latte paper background with deep coffee text and high-contrast teal accents.

## Installation

### Via Herdr Agent

In any Herdr terminal, prompt your agent:

```text
Add the Herdr themes from github.com/kmf/herdr-app-bru
```

The agent will read `RECIPE.md` and copy `themes/*.json` into `~/.config/herdr-app/themes/`.

### Manual Installation

```sh
git clone https://github.com/kmf/herdr-app-bru.git
cp herdr-app-bru/themes/*.json ~/.config/herdr-app/themes/
```

Herdr automatically discovers new files in `~/.config/herdr-app/themes/`.

## Usage

Pick a variant in Herdr **Settings → Appearance**, switch live from the CLI:

```sh
herdr-app do app.theme --name bru-espresso
herdr-app do app.theme --name bru-latte
```

Or pair light and dark modes in `~/.config/herdr-app/settings.json`:

```json
{
  "theme": {
    "light": "bru-latte",
    "dark": "bru-espresso"
  }
}
```

## License

MIT — see [LICENSE](LICENSE).
