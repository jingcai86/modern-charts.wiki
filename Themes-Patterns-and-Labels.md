# Themes, Patterns and Labels

`modern-charts` separates color palettes from light/dark surface appearance, supports declarative SVG patterns and gradients, and measures typography off-DOM with `@chenglou/pretext`.

![Built-in palettes, SVG patterns, and Pretext off-DOM labels](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/themes-and-patterns.svg)

## Themes and palettes

- **Built-in palettes**: `shadcn` (default), `material`, `bootstrap`, `antd`, and Studio's generated grayscale `neutral` (starting at `#737373`). Each palette provides 20 colors.
- **Surface appearance**: `themeMode: 'system' | 'light' | 'dark'` controls background, grid, axis, and tooltip surfaces independently of `palette`.
- **Color utilities**: Use `generateColorPalette(baseHex, count)` and `generateGradientPalette(colors, options)` to generate custom ramps.

```html
<mc-bar-chart>
  <mc-theme-layer palette="bootstrap" mode="dark"></mc-theme-layer>
</mc-bar-chart>
```

See the [Themes & Palettes guide](https://jingcai86.github.io/modern-charts/#/guide/themes).

---

## Patterns and gradients (`<mc-def>`)

Define chart-scoped SVG patterns (`dots`, `lines`, `squares`, `crosshatch`, `custom`) and gradients (`linearGradient`, `radialGradient`) via `config.defs` / `config.fill` or declarative `<mc-def>` children:

```html
<mc-bar-chart>
  <mc-def def-id="stripe-cloud" type="lines" match="Cloud" rotation="-45" spacing="7"></mc-def>
  <mc-def def-id="dot-edge" type="dots" match="Edge" size="3" spacing="8"></mc-def>
</mc-bar-chart>
```

Enable automatic directional gradients on any chart with `gradient: true` or `gradient="auto"`.

See the [Patterns & Gradients guide](https://jingcai86.github.io/modern-charts/#/guide/patterns).

---

## Labels and truncation (`<mc-label>` & `<mc-truncate>`)

`LabelEngine` uses `@chenglou/pretext` to measure, wrap, and truncate text in pure JavaScript without querying the live DOM.

- **Rendering modes**: `labelMode: 'svg'` (fast vector `<text>`/`<tspan>`) or `'foreignObject'` (HTML pills, borders, and inline SVG icons).
- **Overflow strategies**: `truncate`, `wrap`, `wrap-truncate`, `rotate`, and `rotate-wrap-truncate` with `maxWidth`, `maxChars`, `maxLines`, `maxRotation`, and automatic full-text tooltips (`enableTooltip: true`).

```html
<mc-bar-chart>
  <mc-label for="data" format="${{value}}M" mode="foreignObject"></mc-label>
  <mc-truncate for="axis-tick" strategy="wrap-truncate" max-width="80" max-lines="2" enable-tooltip="true"></mc-truncate>
</mc-bar-chart>
```

See the [Custom Labels guide](https://jingcai86.github.io/modern-charts/#/guide/custom-labels) and [Label Truncation & Overflow guide](https://jingcai86.github.io/modern-charts/#/guide/truncation).

[Home](Home) · [Features](Features) · [Component Architecture](Component-Architecture) · [Studio and Guides](Studio-and-Guides)
