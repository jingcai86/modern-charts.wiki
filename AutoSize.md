# AutoSize

`autoSize` gives all ten chart components responsive layout. Set `auto-size` on the element or `autoSize: true` in its configuration. With `ResizeObserver` available, the chart watches its host and its immediate parent if present at setup, then redraws when the resolved width or height changes.

## Use a sized container

Give the chart or its parent a measurable width and height. This wrapper follows the available width and keeps a 320 px height.

```html
<div style="width: 100%; height: 320px;">
  <mc-bar-chart id="sales" auto-size></mc-bar-chart>
</div>

<script type="module">
  import 'modern-charts/bar';

  document.querySelector('#sales').config = {
    indexBy: 'quarter',
    keys: ['sales'],
    data: [{ quarter: 'Q1', sales: 42 }, { quarter: 'Q2', sales: 55 }]
  };
</script>
```

With JavaScript configuration, include `autoSize: true` when setting `chart.config`, or set `chart.autoSize = true` on an existing chart. The configuration value takes precedence over the HTML attribute. The flag is off by default in the library. When it is off, a chart still measures itself during rendering. Call `chart.resize()` to trigger a render after changing its CSS size.

## How width and height are resolved

The sizing order applies independently to each dimension. The first positive value wins.

| Priority | Source |
| --- | --- |
| 1 | Numeric `chart.config.width` or `chart.config.height` |
| 2 | Numeric `width` or `height` HTML attribute |
| 3 | Chart host measurement |
| 4 | Immediate parent measurement |
| 5 | Width defaults to `640`. Height defaults to `max(280, round(width × 0.56))` with `autoSize` enabled, or `380` with it off. |

The host and parent measurements each use `clientWidth` or `clientHeight` first and fall back to the rounded bounding rectangle. The final SVG width and height are rounded and clamped to at least 160 × 140. The host stylesheet also supplies a 240 px minimum CSS height by default.

Use CSS for percentages and responsive sizing. A positive numeric configuration value or attribute fixes that dimension in the SVG coordinate system even when the CSS box changes. For example, `height: 320` lets the width follow the container while holding the SVG height at 320. Passing dimensions to `chart.resize(width, height)` sets explicit values. To restore measurement on an axis, clear its explicit configuration and attribute.

When the host or parent resizes, the observer compares the new dimensions to those used by the last render. Equal dimensions leave the current geometry in place. Turning off `autoSize` or disconnecting the element disconnects the observer. In an environment without `ResizeObserver`, normal renders still resolve dimensions from the same inputs.

## From the SVG to the plot

The chart starts from its default margins, merges any sides supplied in `chart.config.margin`, and applies a valid `margin` attribute on top. The attribute accepts a single number, four numbers in top/right/bottom/left order, or a JSON object. The layout can enlarge individual sides for a top X axis, a right Y axis, outside marker annotations, or a configured legend. Outside annotations reserve space using measured label dimensions. Top and right axis allowances use the axis placement and whether titles are present.

The chart sets its SVG `viewBox` to `0 0 width height`. The plot origin is translated by `(margin.left, margin.top)`, and the model receives the remaining space.

```text
innerWidth  = max(40, width  - margin.left - margin.right)
innerHeight = max(40, height - margin.top  - margin.bottom)
```

For a 640 × 320 SVG with resolved margins of top 32, right 28, bottom 76, and left 56, the plot starts at `(56, 32)` in SVG coordinates and measures 556 × 212. A Cartesian X axis at the bottom sits at `y = innerHeight` in plot coordinates. A custom layer in `ctx.layerGroup` uses the same plot origin. It can read `ctx.width`, `ctx.height`, `ctx.innerWidth`, `ctx.innerHeight`, and `ctx.margin` on each render. Use `chart.resolveDimensions()` to inspect these values from application code. [Custom Layers guide](https://jingcai86.github.io/modern-charts/#/guide/custom-layers)

## How each chart places its marks

On resize, the shared layout passes the new plot dimensions into the chart's model. Each model maps the same input data to the new drawing area.

| Chart | Position calculation |
| --- | --- |
| Line and area | The X scale spans the plot width and the Y scale runs from the bottom to the top by default. The scales place each point and area baseline before the curve is built. |
| Bar | A band scale allocates one band per category. The value scale sets each bar's endpoints, and grouping or stacking determines its placement within the category. Horizontal layout switches the category and value axes. |
| Scatter | X and Y scales place each point within the plot. Bubble values can control symbol size, and configured jitter offsets point positions. |
| Heatmap | Column and row band scales divide the plot into cells. Each mark is centered in its band pair, with optional square cells or value-driven mark size. |
| Pie and donut | The center is `(innerWidth / 2, innerHeight / 2)`. The base outer radius is `max(30, min(innerWidth, innerHeight) / 2 - 16)`. Values determine the arcs, and the inner-radius ratio determines the donut hole. |
| Radar | Equally spaced angles start from the plot center. Values map to a radius scaled to the shorter plot side, with space for axis labels. |
| Sunburst | The hierarchy is partitioned into angular spans and radial bands around the plot center. The shorter side sets the outer radius, and drilldown lays out the selected subtree. |
| Treemap | D3 tiles the hierarchy into rectangles using the plot width and the height available below any drilldown breadcrumb. Tile padding and parent headers reserve space within the layout. |
| Sankey | The flow direction sets which plot dimension is used to space stages. The cross-axis span and node padding determine the scale for node and link thickness. |
| Gauge | A scale maps values to angles in the configured sweep. The radius accounts for the available width and height, arc sweep, bands, and subtitle. The model centers the gauge horizontally and chooses its vertical position from the occupied height. |

## Related documentation

[Chart Components](Chart-Components) · [Component Architecture](Component-Architecture) · [Studio and Guides](Studio-and-Guides) · [Shared layout source](https://github.com/jingcai86/modern-charts/blob/main/src/core/chart-layout.ts) · [Chart models](https://github.com/jingcai86/modern-charts/tree/main/src/models)
