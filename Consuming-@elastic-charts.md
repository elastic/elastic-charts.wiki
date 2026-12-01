# Components

You can import Chart components from the top-level Elastic Chart module.

```js
import { Axis, BarSeries, Chart, Position, ScaleType } from '@elastic/charts';
```

# Using Elastic Charts in Kibana

To use Elastic Charts code in Kibana, check if `@elastic/charts` packages is already configured as dependency in `package.json` and simply import the components you want.

# Using Elastic Charts in a standalone project

You can consume Elastic Charts in standalone projects, such as plugins and prototypes. Elastic-Charts has a peer dependency on [moment-timezone](https://momentjs.com/timezone/). Add that dependency on your main project with:

```
yarn add moment-timezone
```

## Importing CSS

You __*MUST*__ import CSS styles related to the theme you are using. You may use Webpack or another bundler to import the compiled CSS style with the `style`, `css` and `postcss` loaders.

```js
import '@elastic/charts/dist/theme_light.css';
// or
import '@elastic/charts/dist/theme_dark.css';
```

If using Elastic Charts in a project that already uses [`eui`](https://github.com/elastic/eui) or some other styling library, you should import the **theme only** files, which excludes reset styles.

```js
import '@elastic/charts/dist/theme_only_light.css';
// or
import '@elastic/charts/dist/theme_only_dark.css';
```

> Note: `@elastic/charts` does not provide custom reset styles. We use and test using reset styles provided by [`eui`](https://github.com/elastic/eui) via the [`EuiProvider`](https://eui.elastic.co/#/utilities/provider).

### Legacy styles

If you desire to continue using our legacy themes (i.e. `AMSTERDAM_LIGHT_THEME`, `LEGACY_LIGHT_THEME`, etc.) you should import the equivalent styles from `/legacy`.

```js
import '@elastic/charts/dist/legacy/theme_only_light.css';
// or
import '@elastic/charts/dist/legacy/theme_only_dark.css';
```

> ⚠️ These legacy styles and respective themes will be removed in a future version.

## Importing sass

If using Elastic Charts in the same project that is already compiling EUI's Sass (like Kibana), you can import the SASS files directly instead of using the CSS. Just be sure to import Elastic Charts Sass files **after** EUI.

```scss
@import './node_modules/@elastic/charts/dist/theme.scss';
```

# Supported React versions

`@elastic/charts` supports, develops and tests against the version of `react` defined in [`kibana/package.json`](https://github.com/elastic/kibana/blob/main/package.json), currently React 18: the package declares `react@^18.0` and `react-dom@^18.0` as peer dependencies.

# Browser support

Elastic Charts is compiled to ES2022 and targets modern evergreen browsers. Internet Explorer 11 is not supported.
