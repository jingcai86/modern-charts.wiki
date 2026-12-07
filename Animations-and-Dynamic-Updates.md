# Animations and Dynamic Updates

Every `<mc-*-chart>` element supports live post-render updates without recreating the Web Component.

![Animated keyed data transitions for adding, randomizing, and removing data points](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/data-transitions.gif)

## Keyed data transitions across all 16 charts

Assigning `chart.data = nextData` or `chart.setConfig({ ...chart.config, data: nextData })` retains keyed SVG item groups (`joinChartItems`) and smoothly animates entering, updating, reordered, and exiting marks across all 16 chart types:

| Chart | Transition behavior on add / remove / update |
| --- | --- |
| **Bar** | Bars grow from baseline on entry, morph height/width and band position on update, and collapse between surviving neighbors on exit. |
| **Line & Area** | Paths and areas morph across point updates and sliding-window shifts. |
| **Pie & Donut** | Arcs sweep and morph angular boundaries as slices enter, update, reorder, or collapse. |
| **Heatmap** | Cells morph position, size, and interpolated fill color as rows/columns change. |
| **Radar** | Polygons and vertex dots expand, morph, and retract when series or metric axes are added or removed. |
| **Sunburst** | Hierarchy wedges morph radial angles and radii across updates and subtree drilldowns. |
| **Sankey** | Nodes and curved gradient ribbons morph geometry and retract toward departing node centers on exit. |
| **Scatter** | Keyed points glide to new coordinates and bubble radii while entering/exiting circles scale smoothly. |
| **Treemap** | Rectangular tiles morph layout bounds and colors as hierarchy values or nodes change. |
| **Gauge** | Value arcs and pointers (`needle`, `pin`, `triangle`) sweep from their displayed angles across single- and multi-series updates. |
| **Candlestick *(Beta)*** | Wicks and open-close bodies morph positions, heights, and bullish/bearish fills across period updates. |
| **Tree *(Beta)*** | Nodes and parent-child curves glide smoothly across expand/collapse toggles and layout changes. |
| **Funnel *(Beta)*** | Stage trapezoids/curves morph widths and heights smoothly as conversion counts update, including zero-value slivers. |
| **Chord *(Beta)*** | Category arcs and asymmetric/directed ribbons smoothly interpolate angular spans across matrix updates. |
| **Circle Packing *(Beta)*** | Nested circles morph radii and centers across hierarchy updates and click-to-zoom group focus transitions. |
| **Bump *(Beta)*** | Rank trajectory curves and point markers smoothly transition across rank shifts, ties, and missing-rank gaps. |

## Motion presets and layer streaming

```js
chart.config = {
  ...chart.config,
  animate: true,
  motionConfig: 'stiff', // 'default' | 'gentle' | 'wobbly' | 'stiff' | 'slow'
  animation: {
    duration: 420,
    stagger: 35,
    streamDelay: 140
  }
};
```

- **Replay & AI streaming**: Call `chart.replayAnimation()` to replay item entrance animations or `chart.streamLayers()` to reveal the chart's layer pipeline progressively.
- **State recovery**: Transitioning from `loading` or `empty` to `ready` fades out `<mc-chart-state>` and reveals the chart's layers and marks smoothly.
- **Reduced motion**: When `prefers-reduced-motion: reduce` is active, geometry transitions settle immediately without motion.

## High-frequency feeds and batching

- **Batch multiple options**: Pass one object to `chart.setConfig({ ...chart.config, data, palette, groupMode })` so the chart computes layout and renders once.
- **Sub-second feeds**: For 1s+ streams keep `animate: true`; for high-frequency sub-second feeds set `animate: false`.

Explore the 10-chart tabbed dataset playground and 1-second stream in the [Dynamic Updates & Streaming guide](https://jingcai86.github.io/modern-charts/#/guide/dynamic-updates).

[Home](Home) · [Features](Features) · [Chart Components](Chart-Components) · [Studio and Guides](Studio-and-Guides)
