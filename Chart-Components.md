# Chart Components

`main` provides eighteen chart Web Components (10 **Stable** and 8 **Beta**). Each has a chart-specific data model and a configurable rendering pipeline, with shared controls for themes, labels, tooltips, animation, accessibility, and internationalization.

![modern-charts gallery of chart Web Components](https://raw.githubusercontent.com/jingcai86/modern-charts/main/assets/hero-gallery.png)

Open a Stable chart in the published Studio to inspect its data, edit its configuration, toggle rendering layers, and inspect events. Beta chart references include examples for a [local Studio build](https://github.com/jingcai86/modern-charts#build--develop-locally). Studio shows controls for the chart’s supported capabilities. Some options also depend on which layers are enabled.

## Chart reference

| Component and source | Status | Data shape | Selected capabilities | Playground or reference |
| --- | --- | --- | --- | --- |
| [`<mc-bar-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-bar-chart.ts) | Stable | Records selected by `indexBy`, with numeric series named in `keys`. | Grouped or stacked bars, vertical/horizontal layout, reverse order, bar sizing, outer labels, markers, and viewport zoom/pan. | [Bar](https://jingcai86.github.io/modern-charts/#/chart/bar) |
| [`<mc-line-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-line-chart.ts) | Stable | Series with `id` and `data: [{ x, y }]`; `y` can be `null`. | Multiple series, curves, optional areas, stacking, null handling, point labels, slice tooltips, markers, and viewport zoom/pan. | [Line and area](https://jingcai86.github.io/modern-charts/#/chart/line) |
| [`<mc-pie-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-pie-chart.ts) | Stable | `{ id, value, label?, color? }[]`. | Pie, donut, and rose layouts; angle ranges; sorting; hover offset; arc labels; link labels; and a center summary. | [Pie and donut](https://jingcai86.github.io/modern-charts/#/chart/pie) |
| [`<mc-heatmap-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-heatmap-chart.ts) | Stable | Rows with `id` and `data: [{ x, y }]`; `x` names a column and `y` holds its value or `null`. | Color scales, rectangular or circular cells, independent row/column padding, value-based sizing, square cells, empty-cell styling, and a color legend. | [Heatmap](https://jingcai86.github.io/modern-charts/#/chart/heatmap) |
| [`<mc-radar-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-radar-chart.ts) | Stable | Records selected by `indexBy`, with numeric series named in `keys`. | Circular or polygon grids, split-area shading, rotation, filled series, blend modes, dots, dot labels, and legends. | [Radar](https://jingcai86.github.io/modern-charts/#/chart/radar) |
| [`<mc-sunburst-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-sunburst-chart.ts) | Stable | A hierarchy with `name`, optional `value`, and optional `children`. | Radial partitions, angle ranges, parent color inheritance, label orientation, focus highlighting, drilldown, and a center summary. | [Sunburst](https://jingcai86.github.io/modern-charts/#/chart/sunburst) |
| [`<mc-sankey-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-sankey-chart.ts) | Stable | `{ nodes: [{ id }], links: [{ source, target, value }] }`. | Directed acyclic flows, horizontal/vertical layout, node alignment, curved gradient links, adjacency/trajectory focus, labels, and viewport zoom/pan. | [Sankey](https://jingcai86.github.io/modern-charts/#/chart/sankey) |
| [`<mc-scatter-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-scatter-chart.ts) | Stable | Series with `id` and `data: [{ x, y, size? }]`. | Bubble sizing, symbol shapes and rotation, deterministic jitter, nearest-point interaction, regression trendlines, clipping, markers, and viewport zoom/pan. | [Scatter and bubble](https://jingcai86.github.io/modern-charts/#/chart/scatter) |
| [`<mc-treemap-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-treemap-chart.ts) | Stable | A hierarchy with `name`, optional `value`, and optional `children`. | Squarify, resquarify, binary, slice, dice, and slice-dice tiling; parent headers; label orientation; color grouping; and subtree drilldown. | [Treemap](https://jingcai86.github.io/modern-charts/#/chart/treemap) |
| [`<mc-gauge-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-gauge-chart.ts) | Stable | A gauge datum, or an array of gauge data; fields include `value`, `min`, `max`, `label`, `unit`, `target`, and `bands`. | Track and value arcs, colored bands, major/minor ticks, pointer styles, a target indicator, center labels, and a legend. | [Gauge](https://jingcai86.github.io/modern-charts/#/chart/gauge) |
| [`<mc-candlestick-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-candlestick-chart.ts) | Beta | `{ date, open, high, low, close, volume? }[]`. | Financial OHLC wicks and bodies, configurable bullish/bearish colors, hollow-up style, markers, all-four-value tooltips, and viewport zoom/pan. | [Candlestick reference](https://github.com/jingcai86/modern-charts/blob/main/apps/context/charts/candlestick.md) |
| [`<mc-tree-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-tree-chart.ts) | Beta | A hierarchy with `name`, optional `value`, `collapsed?`, and `children?`. | Horizontal, vertical, and radial node-link trees; curved or polyline edges; interactive expand/collapse; initial depth; and ancestor/descendant focus. | [Tree reference](https://github.com/jingcai86/modern-charts/blob/main/apps/context/charts/tree.md) |
| [`<mc-funnel-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-funnel-chart.ts) | Beta | `{ id, label?, value, color? }[]`. | Ordered vertical or horizontal conversion stages, Nivo-style shape blending, step/overall conversion rates, hover expansion, and explicit zero-stage handling. | [Funnel reference](https://github.com/jingcai86/modern-charts/blob/main/apps/context/charts/funnel.md) |
| [`<mc-chord-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-chord-chart.ts) | Beta | `{ keys: string[], matrix: number[][], colors?: string[] }`. | Circular N × N transfer flows, asymmetric tapered or directional arrow ribbons, configurable ribbon color modes, sorting, and group hover/focus highlighting. | [Chord reference](https://github.com/jingcai86/modern-charts/blob/main/apps/context/charts/chord.md) |
| [`<mc-circle-packing-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-circle-packing-chart.ts) | Beta | A hierarchy with `name`, optional `value`, and optional `children`. | Nested proportional packed circles, leaves-only mode, depth/branch/node color modes, radius-aware Pretext labels, and click-to-zoom group focus. | [Circle Packing reference](https://github.com/jingcai86/modern-charts/blob/main/apps/context/charts/circle-packing.md) |
| [`<mc-bump-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-bump-chart.ts) | Beta | Series with `id` and `data: [{ x, y }]`; `y` is a rank or `null`. | Rank trajectories (rank 1 at top or reversed), smooth S-curve or linear interpolation, gap-preserving nulls, shared-coordinate ties, series highlight, and start/end labels. | [Bump reference](https://github.com/jingcai86/modern-charts/blob/main/apps/context/charts/bump.md) |
| [`<mc-boxplot-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-boxplot-chart.ts) | Beta | `{ category, min, q1, median, q3, max, outliers? }[]`. | Vertical and horizontal layouts, whiskers, outliers, and markers. | [Box Plot reference](https://github.com/jingcai86/modern-charts/blob/main/apps/context/charts/boxplot.md) |
| [`<mc-radial-bar-chart>`](https://github.com/jingcai86/modern-charts/blob/main/src/charts/mc-radial-bar-chart.ts) | Beta | Groups with `id` and `data: [{ x, y }]`. | Stacked or grouped concentric bars, tracks, grids, and interactive legends. | [Radial Bar reference](https://github.com/jingcai86/modern-charts/blob/main/apps/context/charts/radial-bar.md) |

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
| Candlestick *(Beta)* | `grid`, `axes`, `candles`, `markers`, `legends` |
| Tree *(Beta)* | `links`, `nodes`, `labels`, `legends` |
| Funnel *(Beta)* | `stages`, `labels`, `legends` |
| Chord *(Beta)* | `ribbons`, `arcs`, `labels`, `legends` |
| Circle Packing *(Beta)* | `circles`, `labels`, `legends` |
| Bump *(Beta)* | `grid`, `axes`, `lines`, `points`, `labels`, `legends` |
| Box Plot *(Beta)* | `grid`, `axes`, `boxes`, `outliers`, `markers`, `labels`, `legends` |
| Radial Bar *(Beta)* | `grid`, `tracks`, `bars`, `labels`, `legends` |

Set `chart.config.layers` to choose or reorder built-in layers and insert custom render functions. This replaces the default list. Chart headings, tooltip hosts, loading/empty overlays, and viewport controls are managed separately by the base chart.

See [Component Architecture](Component-Architecture) and the [Custom Layers guide](https://jingcai86.github.io/modern-charts/#/guide/layers) for composition examples.

## Import one chart or the full library

```js
import 'modern-charts/bar'; // Registers <mc-bar-chart> and its required shared elements.
```

The other Stable chart entry points are `modern-charts/line`, `/pie`, `/heatmap`, `/radar`, `/sunburst`, `/sankey`, `/scatter`, `/treemap`, and `/gauge`. Beta chart entry points on `main` are `/candlestick`, `/tree`, `/funnel`, `/chord`, `/circle-packing`, `/bump`, `/boxplot`, and `/radial-bar`.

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
