# Feature Bootstrapping

`modern-charts` splits optional runtime capabilities into independent lazy chunks so the browser only downloads the code your application needs and saves runtime memory by skipping controllers, listeners, and internal Shadow DOM hosts for unused features.

![Modular Feature Bootstrapping and Async Chunks](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/feature-bootstrapping.svg)

## Why bootstrap features on demand?

- **Download only what the browser needs**: Disabled features never trigger a browser download or JavaScript parse/compile cost. Each enabled capability downloads once as an independent async chunk.
- **Save runtime memory & DOM overhead**: Skipping unused features avoids allocating per-chart state machines, event listeners, and internal Shadow DOM elements across multi-chart dashboards (for example, `tooltip: false` skips mounting the chart-owned item and legend `<mc-tooltip>` custom element hosts on every chart instance).
- **Lean defaults, full control**: `zoom`, `csvExport`, and `selection` default to `false` so standard charts pay zero network or memory overhead for them, while `chartState` and `tooltip` default to `true` and can be set to `false` when your application uses custom UI (such as `slot="tooltip"` or page-level skeletons).

## Registration options

Pass `features` to `registerModernCharts()`, any standalone chart registration function (`registerBarChart()`, `registerLineChart()`, etc.), or `configureChartFeatures()`:

```js
import { registerBarChart } from 'modern-charts/bar';

await registerBarChart({
  features: {
    zoom: true,         // default: false
    csvExport: true,    // default: false
    selection: true,    // default: false
    chartState: true,   // default: true
    tooltip: true       // default: true
  }
});
```

Top-level shorthands (`registerBarChart({ zoom: true, tooltip: false })`) are also accepted.

## Feature matrix

| Feature key | Default bootstrap included | Lazy chunk | Behavior when disabled (`false`) | Documentation |
| --- | --- | --- | --- | --- |
| `features.zoom` | `false` | `chart-view-controller` | Skips zoom/pan/brush/slider controller and hides `.mc-view-controls`. | [Viewport Zoom and Pan](Viewport-Zoom-and-Pan) |
| `features.csvExport` | `false` | `csv-export` | `chart.toCsv()` returns `""`; `chart.exportCsv()` returns an empty payload without downloading. | [CSV Data Export](CSV-Data-Export) |
| `features.selection` | `false` | `selection-engine` | Clicking or pressing `Enter`/`Space` on items fires normal item events without toggling selection state. | [Item Selection](Item-Selection) |
| `features.chartState` | `true` | `chart-state-view` | Hides `<mc-chart-state>` visuals while keeping `chart.loading`, `chart.chartState`, `aria-busy`, and `mc-state-change`. | [Loading and Empty States](Loading-and-Empty-States) |
| `features.tooltip` | `true` | `tooltip-view` | Skips downloading and mounting chart-owned `<mc-tooltip>` hosts while preserving custom `slot="tooltip"` elements and tooltip events. | [Tooltips](Tooltips) |

## Inspecting enabled features

```js
import { getChartFeatures, isChartFeatureEnabled } from 'modern-charts/core';

console.log(getChartFeatures());
// { zoom: true, csvExport: true, selection: true, chartState: true, tooltip: true }

console.log(isChartFeatureEnabled('tooltip')); // true
console.log(chart.isFeatureEnabled('zoom'));   // true
```

Try the interactive registration playground in the [Feature Bootstrapping & Lazy Loading guide](https://jingcai86.github.io/modern-charts/#/guide/bootstrapping).

[Home](Home) · [Features](Features) · [Tooltips](Tooltips) · [Loading and Empty States](Loading-and-Empty-States) · [Viewport Zoom and Pan](Viewport-Zoom-and-Pan) · [Item Selection](Item-Selection) · [CSV Data Export](CSV-Data-Export)
