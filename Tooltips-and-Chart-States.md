# Tooltips and Chart States

Built-in tooltips (`<mc-tooltip>`) and loading/empty overlays (`<mc-chart-state>`) are enabled by default and load as separate async chunks. Both can be customized with CSS parts, slots, or disabled at bootstrap.

## Tooltips and custom tooltip slot

### Built-in `<mc-tooltip>` (`features.tooltip: true`)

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

- **Positioning**: `position: 'item'` (clamped anchor box with arrow) or `'follow'` (tracks pointer; keyboard focus automatically uses `'item'`).
- **Callbacks**: `tooltip.formatter(payload)` (returns text; return `null` to suppress) or `tooltip.renderer(payload)` (returns an `HTMLElement` or sanitized HTML string).
- **CSS parts**: `::part(tooltip)`, `::part(header)`, `::part(body)`, `::part(row)`, `::part(marker)`, `::part(label)`, `::part(value)`.

### Opting out and mounting `slot="tooltip"` (`features.tooltip: false`)

Disable the built-in `<mc-tooltip>` chunk at bootstrap and project your own element into `slot="tooltip"`:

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

- `show(payload, context)`: Receives `payload` with `payload.target` set to `'item'` or `'legend'`, `payload.positionMode`, `payload.source` (`'pointer' | 'keyboard'`), and `payload.anchor`. Return `false` to suppress `mc-tooltip-show` / `mc-legend-tooltip-show`.
- `moveToPointer?(clientX, clientY, containerRect)`: Fast-path pointer tracking in `'follow'` mode.
- `hide?(target)`: Called with `'item'` or `'legend'` when that target dismisses.

Composed events `mc-tooltip-show`, `mc-tooltip-hide`, `mc-legend-tooltip-show`, and `mc-legend-tooltip-hide` always include `target: 'item' | 'legend'` in `event.detail`.

See the [Unified Tooltips guide](https://jingcai86.github.io/modern-charts/#/guide/tooltips).

---

## Loading and empty states

### Built-in `<mc-chart-state>` (`features.chartState: true`)

Every chart automatically enters `'loading'` (when `chart.loading = true` or `loading` attribute is set), `'empty'` (when `data` is `null`, `[]`, or has no plottable values), or `'ready'`.

- **Smooth transitions**: The overlay animates entry and exit via `@starting-style`, `transition-behavior: allow-discrete`, and Web Animations API transitions while dimming `.mc-chart-svg` during loading and revealing chart layers on recovery.
- **Custom slots**: Supply `<div slot="loading">...</div>` or `<div slot="empty">...</div>` inside any chart tag.
- **Styling**: Style `::part(state)`, `::part(state-indicator)`, `::part(state-message)` or set `--mc-state-bg`, `--mc-state-color`, `--mc-state-font`, `--mc-state-spinner-color`, `--mc-state-spinner-size`, and `--mc-state-transition-duration`.
- **Events & ARIA**: Dispatches composed `mc-state-change` (`{ state, previousState, chartType }`) and toggles `aria-busy="true"` plus `:state(loading)` / `:state(empty)`.

Set `features.chartState: false` at registration to skip the overlay chunk while keeping `chart.chartState`, `aria-busy`, and `mc-state-change`.

See the [Loading & Empty States guide](https://jingcai86.github.io/modern-charts/#/guide/chart-state).

[Home](Home) · [Features](Features) · [Feature Bootstrapping](Feature-Bootstrapping) · [Studio and Guides](Studio-and-Guides)
