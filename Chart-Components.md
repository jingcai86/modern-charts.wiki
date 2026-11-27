# Chart Components

modern-charts provides ten chart Web Components. Each has a chart-specific data model and a configurable rendering pipeline, with shared controls for themes, labels, tooltips, animation, accessibility, and internationalization.

![modern-charts gallery of 10 chart Web Components](https://raw.githubusercontent.com/jingcai86/modern-charts/main/assets/hero-gallery.png)

Open a chart in Studio to inspect its data, edit its configuration, toggle rendering layers, and inspect events. Shared controls are shown according to the chart's supported capabilities; an available option can also depend on which layers are enabled.

## Chart reference

| Component and source | Data shape | Selected capabilities | Playground |
| --- | --- | --- | --- |
| [`<mc-line-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-line-chart.ts) | Series with `id` and `data: [{ x, y }]`; `y` can be `null`. | Multiple series, curves, optional areas, stacking, null handling, point labels, slice tooltips, markers, and viewport zoom/pan. | [Line and area](https://jingcai86.github.io/modern-charts/#/chart/line) |
| [`<mc-bar-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-bar-chart.ts) | Records selected by `indexBy`, with numeric series named in `keys`. | Grouped or stacked bars, vertical/horizontal layout, reverse order, bar sizing, outer labels, markers, and viewport zoom/pan. | [Bar](https://jingcai86.github.io/modern-charts/#/chart/bar) |
| [`<mc-pie-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-pie-chart.ts) | `{ id, value, label?, color? }[]`. | Pie, donut, and rose layouts; angle ranges; sorting; hover offset; arc labels; link labels; and a center summary. | [Pie and donut](https://jingcai86.github.io/modern-charts/#/chart/pie) |
| [`<mc-heatmap-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-heatmap-chart.ts) | Rows with `id` and `data: [{ x, y }]`; `x` names a column and `y` holds its value or `null`. | Color scales, rectangular or circular cells, independent row/column padding, value-based sizing, square cells, empty-cell styling, and a color legend. | [Heatmap](https://jingcai86.github.io/modern-charts/#/chart/heatmap) |
| [`<mc-radar-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-radar-chart.ts) | Records selected by `indexBy`, with numeric series named in `keys`. | Circular or polygon grids, split-area shading, rotation, filled series, blend modes, dots, dot labels, and legends. | [Radar](https://jingcai86.github.io/modern-charts/#/chart/radar) |
| [`<mc-sunburst-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-sunburst-chart.ts) | A hierarchy with `name`, optional `value`, and optional `children`. | Radial partitions, angle ranges, parent color inheritance, label orientation, focus highlighting, drilldown, and a center summary. | [Sunburst](https://jingcai86.github.io/modern-charts/#/chart/sunburst) |
| [`<mc-sankey-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-sankey-chart.ts) | `{ nodes: [{ id }], links: [{ source, target, value }] }`. | Directed acyclic flows, horizontal/vertical layout, node alignment, curved gradient links, adjacency/trajectory focus, labels, and viewport zoom/pan. | [Sankey](https://jingcai86.github.io/modern-charts/#/chart/sankey) |
| [`<mc-scatter-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-scatter-chart.ts) | Series with `id` and `data: [{ x, y, size? }]`. | Bubble sizing, symbol shapes and rotation, deterministic jitter, nearest-point interaction, regression trendlines, clipping, markers, and viewport zoom/pan. | [Scatter and bubble](https://jingcai86.github.io/modern-charts/#/chart/scatter) |
| [`<mc-treemap-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-treemap-chart.ts) | A hierarchy with `name`, optional `value`, and optional `children`. | Squarify, resquarify, binary, slice, dice, and slice-dice tiling; parent headers; label orientation; color grouping; and subtree drilldown. | [Treemap](https://jingcai86.github.io/modern-charts/#/chart/treemap) |
| [`<mc-gauge-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-gauge-chart.ts) | A gauge datum, or an array of gauge data; fields include `value`, `min`, `max`, `label`, `unit`, `target`, and `bands`. | Track and value arcs, colored bands, major/minor ticks, pointer styles, a target indicator, center labels, and a legend. | [Gauge](https://jingcai86.github.io/modern-charts/#/chart/gauge) |

The [TypeScript data definitions](https://github.com/jingcai86/modern-charts/blob/main/src/core/types.ts) describe the complete input shapes and optional fields. Studio examples provide working configurations for each chart.

## Default rendering layers

These are the exact layer names and order returned by each chart's `defaultLayers` getter. Names are case-sensitive. A layer can produce no visible marks when its feature is disabled or the data does not require it.

| Chart | Default `layers` order |
| --- | --- |
| Line | `grid`, `markers`, `axes`, `areas`, `lines`, `points`, `pointLabels`, `slices`, `legends` |
| Bar | `grid`, `axes`, `bars`, `markers`, `labels`, `legends` |
| Pie | `arcs`, `arcLabels`, `arcLinkLabels`, `center`, `legends` |
| Heatmap | `axes`, `cells`, `labels`, `legends` |
| Radar | `grid`, `axes`, `layers`, `dots`, `labels`, `legends` |
| Sunburst | `arcs`, `labels`, `center`, `legends` |
| Sankey | `links`, `nodes`, `labels`, `legends` |
| Scatter | `grid`, `markers`, `axes`, `trendline`, `nodes`, `labels`, `legends` |
| Treemap | `tiles`, `labels`, `legends` |
| Gauge | `track`, `bands`, `valueArc`, `ticks`, `needle`, `center`, `legends` |

Set `chart.config.layers` to choose or reorder built-in layers and insert custom render functions. This replaces the default list. Chart headings, tooltip hosts, loading/empty overlays, and viewport controls are managed separately by the base chart.

See [Component Architecture](Component-Architecture) and the [Custom Layers guide](https://jingcai86.github.io/modern-charts/#/guide/custom-layers) for composition examples.

## Import one chart or the full library

```js
import 'modern-charts/bar'; // Registers <mc-bar-chart> and its required shared elements.
```

The other chart entry points are `modern-charts/line`, `/pie`, `/heatmap`, `/radar`, `/sunburst`, `/sankey`, `/scatter`, `/treemap`, and `/gauge`.

```js
import 'modern-charts';      // Registers all chart and shared components.
import 'modern-charts/core'; // Shared engines and components, without chart registration.
```

Imports register their components idempotently in the browser. Use the chart subpath when an application only needs that chart. The resulting bundle depends on the application's bundler and imports.

### Configure bootstrap features at registration

Call `registerModernCharts({ features })` or a standalone chart's `register<Chart>Chart({ features })` to choose which optional feature chunks download:

```js
import { registerBarChart } from 'modern-charts/bar';

await registerBarChart({
  features: {
    zoom: true,         // default: false (opt-in)
    csvExport: true,    // default: false (opt-in)
    selection: true,    // default: false (opt-in)
    // chartState: false, // default: true (set false to skip the built-in loading/empty overlay)
    // tooltip: false     // default: true (set false to skip built-in <mc-tooltip> and use slot="tooltip")
  }
});
```

See the [Feature Bootstrapping & Lazy Loading guide](https://jingcai86.github.io/modern-charts/#/guide/bootstrapping) for live examples.

### Lazy-load a chart in your app

Call a dynamic per-chart import when you need the chart, for example when a panel opens or a chart host approaches the viewport. Wait for the import before assigning the config. For sizing the chart host, see [AutoSize](AutoSize).

```js
async function mountBarChart(chart, data) {
  await import('modern-charts/bar');
  chart.config = {
    data,
    indexBy: 'quarter',
    keys: ['Cloud'],
    autoSize: true
  };
}
```

Studio handles this automatically for its chart previews and playgrounds. [Studio loading behavior](Studio-and-Guides#automatic-lazy-loading).

### Mount charts in a server-rendered app

The current package source supports importing the root, core, and chart entry points on the server. The browser renders the chart SVG after it registers the custom element and receives its config. Serve the sized chart host and an HTML data table in the initial page so readers can access the data before the chart loads. In a browser entry point or client component, import the chart and assign its data or config.

For working plain HTML and Next.js examples and the status of Node-safe imports in the npm release, see the [Server-Side Rendering guide](https://jingcai86.github.io/modern-charts/#/guide/ssr) and the [SSR release note](Architecture-Limits#server-side-rendering-and-static-svg).

## Related documentation

[Home](Home) · [Features](Features) · [Component Architecture](Component-Architecture) · [AutoSize](AutoSize) · [Studio and Guides](Studio-and-Guides) · [Internationalization](Internationalization) · [AI Context](AI-Context)
