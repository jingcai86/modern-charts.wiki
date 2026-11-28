# Feature Bootstrapping

`modern-charts` splits optional runtime capabilities into independent lazy chunks so applications only download the features they use.

![Modular Feature Bootstrapping and Async Chunks](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/feature-bootstrapping.svg)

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
