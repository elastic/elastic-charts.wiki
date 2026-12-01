## How Elastic Charts theming works

Elastic Charts can be easily themed by creating a JSON object with the same shape of the existing [Theme](https://github.com/elastic/elastic-charts/blob/main/packages/charts/src/utils/themes/theme.ts) interface. Currently we maintain the following themes:

- LIGHT_THEME (the default Elastic Chart theme)
- DARK_THEME (the same theme in dark)
- LEGACY_LIGHT_THEME, LEGACY_DARK_THEME, AMSTERDAM_LIGHT_THEME and AMSTERDAM_DARK_THEME (legacy themes, see [legacy styles](Consuming-@elastic-charts#legacy-styles))

Each of these themes simply include a series of variables that adjust colors, sizing and styles to fit the needs of that theme.

## How to create and test a theme

### Create a new theme

1. Copy one theme from the `packages/charts/src/utils/themes/` directory and tweak its variables.
2. Pass it to the `Settings` component as the base theme:

   ```
   <Settings baseTheme={customTheme} />
   ```

### Extend an existing one

1. Create a JSON object that respects the `PartialTheme` interface.
2. Pass it to the `Settings` component together with the theme to extend. The chart merges the partial theme into the base theme (`LIGHT_THEME` when `baseTheme` is omitted):

   ```
   <Settings theme={partialTheme} baseTheme={DARK_THEME} />
   ```

   `theme` also accepts an array of partial themes, where index `0` has the highest priority.
