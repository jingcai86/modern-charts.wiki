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
- **Overflow strategies**: `truncate`, `wrap`, `wrap-truncate`, `rotate`, `both`, and `rotate-wrap-truncate` with `maxWidth`, `maxChars`, `maxLines`, `maxRotation`, and automatic full-text tooltips (`enableTooltip: true`).
- **Automatic `autoSize` margin clearance**: When `autoSize: true` is enabled on Cartesian charts, `MCBaseChart` pre-measures rotated and wrapped X-axis ticks via `@chenglou/pretext` (zero DOM writes) and automatically expands bottom/top margins, rotated left/right overhang, `xTitle`, and bottom/top legend clearance (including heatmap color legends) — with safe caps (`≤ 48%` height, `≤ 25%` width) and zero hardcoded `margin`.

| `autoSize: true` · Tick-aware margins (`0 px` clip) | `autoSize: false` · Frozen `margin.bottom: 34` |
| --- | --- |
| ![Bar chart with autoSize enabled expanding bottom margin automatically from 34 to 63, 126, and 86 px across truncate, wrap, rotate -45 degrees, and both with 0 px clipping.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-ticks-on.gif?v=tick-clearance) | ![Bar chart with autoSize disabled keeping bottom margin locked at 34 px and clipping wrapped and rotated X-axis ticks.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-ticks-off.gif?v=tick-clearance) |

```html
<mc-bar-chart auto-size>
  <mc-label for="data" format="${{value}}M" mode="foreignObject"></mc-label>
  <mc-truncate for="axis-tick" strategy="rotate" max-width="82" max-rotation="-45" enable-tooltip="true"></mc-truncate>
</mc-bar-chart>
```

See the [Labels & Custom Labels guide](https://jingcai86.github.io/modern-charts/#/guide/labels), [Overflowing Text guide](https://jingcai86.github.io/modern-charts/#/guide/labels/overflow), and [AutoSize reference](AutoSize).

[Home](Home) · [Features](Features) · [Component Architecture](Component-Architecture) · [Studio and Guides](Studio-and-Guides)
