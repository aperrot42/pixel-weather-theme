# Pixel Weather Theme

A Home Assistant theme that gives every card the colours and square corners of the [Pixel Weather Card](https://github.com/aperrot42/pixel-weather-card).

It sets a warm dark ground or a warm paper ground (it follows Home Assistant's light and dark mode), cream or dark text, flat square cards with a thin border, and slightly see-through card backgrounds so the weather shows behind cards placed inside the Pixel Weather Card.

| Dark | Light |
| --- | --- |
| ![Dark mode](docs/dark-cards.png) | ![Light mode](docs/light-cards.png) |

It is a plain theme: it changes colours and shapes, not how a thermostat or a slider is drawn. It needs nothing else installed. Checked on Home Assistant 2026.2 in a desktop browser.

## Install

1. Make sure `configuration.yaml` loads themes, then restart Home Assistant:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```

2. In HACS, open the menu, choose **Custom repositories**, add `https://github.com/aperrot42/pixel-weather-theme` with type **Theme**, then download **Pixel Weather Theme**.

   Without HACS: copy `themes/pixel-weather.yaml` into the `themes/` folder of your Home Assistant configuration.

3. Developer tools, Actions, run **Frontend: Reload themes**.
4. Choose **Pixel Weather** or **Pixel Weather Pixel Font** in your user profile, or for one dashboard in its settings.

## As the default for everybody

To make it the theme of every user and device that has not chosen one, run the action **Frontend: Set theme** once (Developer tools, Actions), or from YAML:

```yaml
action: frontend.set_theme
data:
  name: Pixel Weather Pixel Font
```

Give only `name`: the theme carries its own dark mode, so no separate dark theme is needed.

## With the card

```yaml
type: custom:pixel-weather-card
cards:
  - type: thermostat
    entity: climate.living_room
  - type: entities
    entities:
      - light.living_room
```

With the theme on, the thermostat and the list are see-through and the weather moves behind them. Dialogs and menus stay solid.

![Cards over the weather](docs/dark-weather.png)

## The pixel font

The theme comes twice in the list: **Pixel Weather** keeps Home Assistant's font, **Pixel Weather Pixel Font** sets all dashboard text in a pixel font.

| Dark | Light |
| --- | --- |
| ![Pixel font, dark](docs/font-dark-cards.png) | ![Pixel font, light](docs/font-light-cards.png) |

The font (Jersey 15) comes inside the [Pixel Weather Card](https://github.com/aperrot42/pixel-weather-card), so there is nothing else to install. Without the card, or on pages that do not load it such as Settings opened directly, text falls back to the normal font.

## With the pixel controls

The Pixel Weather Card also brings pixel-art controls (toggle, slider, thermostat, alarm keypad, graph and more). They take their colours from this theme, heating and cooling included.

| Dark | Light |
| --- | --- |
| ![Pixel controls, dark](docs/controls-dark.png) | ![Pixel controls, light](docs/controls-light.png) |

## Support

If you enjoy the theme, you can [buy me a coffee](https://www.buymeacoffee.com/antonin.uningenieur).

MIT licence, see [LICENSE](LICENSE).
