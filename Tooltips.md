# Tooltips

Built-in tooltips (`<mc-tooltip>`) are enabled by default (`features.tooltip: true`) and load as a separate async chunk. You can customize them via callbacks, templates, and CSS parts, or disable the built-in hosts and project custom UI into `slot="tooltip"`.

![Built-in mc-tooltip vs custom slot="tooltip"](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/tooltip-modes.svg)

## Built-in `<mc-tooltip>` (`features.tooltip: true`)

Each interactive chart manages internal `<mc-tooltip>` singletons for chart items and legends. Configure tooltips via `chart.config.tooltip` or a declarative `<mc-tooltip>` child:

```html
<mc-bar-chart id="chart">
  <mc-tooltip position="item" anchor-gap="10">
    <template>
      <strong>{{title}}</strong> — {{label}}: {{formattedValue}}
    </template>
  </mc-tooltip>
</mc-bar-chart>
```

- **Positioning**: `position: 'item'` (clamped anchor box with directional arrow) or `'follow'` (tracks pointer; keyboard focus automatically uses `'item'`).
- **Callbacks**: `tooltip.formatter(payload)` (returns plain text; return `null` to suppress) or `tooltip.renderer(payload)` (returns an `HTMLElement` or sanitized HTML string).
- **CSS parts**: `::part(tooltip)`, `::part(header)`, `::part(body)`, `::part(row)`, `::part(marker)`, `::part(label)`, `::part(value)`.

## Opt-out and custom `slot="tooltip"` (`features.tooltip: false`)

Skip downloading and mounting the chart-owned `<mc-tooltip>` hosts at registration and mount your own element in `slot="tooltip"`:

```js
import { registerBarChart } from 'modern-charts/bar';

await registerBarChart({ features: { tooltip: false } });
```

```html
<mc-bar-chart id="chart">
  <dashboard-tooltip slot="tooltip"></dashboard-tooltip>
</mc-bar-chart>
```

A custom element in `slot="tooltip"` can implement `CustomTooltipElement`:

- `show(payload, context)`: Receives `payload` with `payload.target` (`'item' | 'legend'`), `payload.positionMode`, `payload.source` (`'pointer' | 'keyboard'`), and `payload.anchor`. Return `false` to suppress `mc-tooltip-show` / `mc-legend-tooltip-show`.
- `moveToPointer?(clientX, clientY, containerRect)`: Fast-path pointer tracking in `'follow'` mode.
- `hide?(target)`: Called with `'item'` or `'legend'` when that target dismisses.

Composed events `mc-tooltip-show`, `mc-tooltip-hide`, `mc-legend-tooltip-show`, and `mc-legend-tooltip-hide` always include `target: 'item' | 'legend'` in `event.detail`.

See the [Unified Tooltips guide](https://jingcai86.github.io/modern-charts/#/guide/tooltips).

[Home](Home) · [Features](Features) · [Feature Bootstrapping](Feature-Bootstrapping) · [Loading and Empty States](Loading-and-Empty-States)
