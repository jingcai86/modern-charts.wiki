# AutoSize

`autoSize` tells a chart to recalculate its geometry when its container changes size. Follow one grouped bar chart with three sales series across Q1 and Q2 as its container narrows from 600 to 360 px. The diagrams and runnable example follow the same chart and legend.

## The same chart with AutoSize on and off

![Before resizing: grouped sales bars and single-row legend at 600 by 320 pixels.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-before.svg)

| After resizing · `autoSize: true` | After resizing · `autoSize: false` |
| --- | --- |
| ![After resizing to 360 by 320 with AutoSize on: 280 by 184 plot, 36 px bars, and 2 legend rows.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-on.svg) | ![After resizing to 360 by 320 with AutoSize off: saved 600 by 320 viewBox scaled to 60%.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-off.svg) |
| ![Animated width slider resizing between 600 and 360 px with AutoSize on.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-resize-on.gif) | ![Animated width slider resizing between 600 and 360 px with AutoSize off.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-resize-off.gif) |

| State | CSS box | SVG `viewBox` | Plot dimensions in SVG coordinates | Legend rows |
| --- | --- | --- | --- | --- |
| Before the resize, either mode | 600 × 320 | `0 0 600 320` | 520 × 184 | 1 |
| After the resize, `autoSize: true` | 360 × 320 | `0 0 360 320` | 280 × 184 | 2 |
| After the resize, `autoSize: false` | 360 × 320 | `0 0 600 320` | 520 × 184 | 1 |

Both modes measure the host on the first render. With AutoSize on, `ResizeObserver` triggers a redraw when a resolved dimension changes. With it off, the browser fits the last SVG drawing, including its legend, into the new CSS box. The default SVG fit preserves the aspect ratio. The drawing scales to 60% and takes up 360 × 192 px, with 64 px above and below. Call `chart.resize()` to recalculate from the current box in either mode.

## What the chart calculates first

| 1. Resize trigger & observer check | 2. Eight-step layout & legend pipeline |
| --- | --- |
| ![Decision flow from initial render or container resize through the autoSize and ResizeObserver check.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-flow-trigger.svg) | ![Eight-step layout and legend calculation pipeline.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-flow-steps.svg) |

The chart follows this order on each redraw. The bottom margin reserves the legend slot during sizing. The legend measures its text and packs the entries when the chart draws the legend layer.

| Plot & margin geometry (`360 × 320`) | Band width, Pretext cap & legend packing |
| --- | --- |
| ![Annotated 360 by 320 SVG of the grouped bar chart with 280 by 184 plot at origin (50, 24) and two legend rows in the 112 px bottom margin.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-anatomy-plot.svg) | ![Category band math (36 px per bar), 110 px Pretext two-line label width cap, and 256 px available per legend row.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-anatomy-legend.svg) |

1. **Resolve the outer size.** The example takes its width and height from the host, so its measured 360 × 320 size becomes the SVG `viewBox`.
2. **Reserve margins and find the plot.** The margins are top 24, right 30, bottom 112, and left 50. The plot starts at SVG `(50, 24)` and measures `360 − 50 − 30 = 280` by `320 − 24 − 112 = 184`. The bottom margin leaves 24 units for the X axis, 80 for the legend slot, and 8 below it.
3. **Calculate the X bands and bar widths.** With two quarters and `padding: 0.2`, the band scale uses inner padding 0.2 and outer padding 0.1. Its step is `280 ÷ (2 − 0.2 + 2 × 0.1) = 140`. The bands start at plot X coordinates 14 and 154, and each is `140 × 0.8 = 112` units wide. Three bars and two gaps of 2 units fit in each band, so a bar is `(112 − 2 × 2) ÷ 3 = 36` units wide. At 600 px the band width is 208 and the bar width is 68.
4. **Calculate the Y scale and bar heights.** Values from 0 to 100 map to plot Y coordinates from 184 to 0. The bar top is `184 × (1 − value ÷ 100)`. The height is the distance from that top to Y = 184. For example, Q1's North America bar has value 50, so its top and height are both 92.
5. **Draw the axes and bars.** The X axis sits at plot Y = 184 and its ticks mark the band centers at X = 70 and 210. The Y axis sits at plot X = 0, with ticks for 0, 50, and 100 at Y = 184, 92, and 0. The plot translation adds `(50, 24)` to each position. Q1's North America bar starts at SVG `(64, 116)`.
6. **Measure, pack, and draw the legend.** The legend uses the new plot width to lay out the same three series labels. [How legends wrap on resize](#how-legends-wrap-on-resize)

| Quarter | Series | Value | Initial plot rectangle `(x, y, width, height)` | Narrow plot rectangle with AutoSize on |
| --- | --- | ---: | --- | --- |
| Q1 | North America Enterprise Sales | 50 | `(26, 92, 68, 92)` | `(14, 92, 36, 92)` |
| Q1 | Europe Commercial Sales | 25 | `(96, 138, 68, 46)` | `(52, 138, 36, 46)` |
| Q1 | Asia Pacific Online Sales | 75 | `(166, 46, 68, 138)` | `(90, 46, 36, 138)` |
| Q2 | North America Enterprise Sales | 75 | `(286, 46, 68, 138)` | `(154, 46, 36, 138)` |
| Q2 | Europe Commercial Sales | 50 | `(356, 92, 68, 92)` | `(192, 92, 36, 92)` |
| Q2 | Asia Pacific Online Sales | 100 | `(426, 0, 68, 184)` | `(230, 0, 36, 184)` |

## How legends wrap on resize

1. **Wrap and measure the label text.** `legend.maxItemWidth: 110` limits the text width. The `label` override uses `overflow: 'wrap'` and `maxLines: 2` for `target: 'legend'`. Pretext measures each label in Arial at 12 px in this example. With the swatches and their gaps included, the three entries measure 104, 122, and 116 units. The text width limit stays at 110 as the container resizes.
2. **Pack the entries into rows.** With `legend.wrap: true`, the bottom legend uses the plot width minus 12 units of padding on each side. At 600 px, 496 units are available and all three entries plus two 14-unit gaps need 370. At 360 px, 256 units are available. The first two entries need `104 + 14 + 122 = 240`. The third starts a new row. Each row centers separately in the width available.
3. **Position the legend in its slot.** The two 32-unit rows, 8-unit row gap, and 4 units of padding at each end use the full 80-unit slot. The legend starts at SVG `(50, 232)` after the redraw. At 600 px, the one-row legend fits in 40 units and centers vertically in the same slot, starting at SVG `(50, 252)`.

The word breaks inside each label come from its width limit and overflow style. The number of rows comes from the space available to fit whole swatch-and-label entries. Top and bottom legends wrap entries into rows based on plot width. Left and right legends wrap entries into columns based on plot height. The initial margin calculation reserves a baseline allowance. Set the margin for the number of rows or columns you expect at the smallest chart size.

## Try the example

Use this in an app with a JavaScript bundler. Switch the container width with the button. To compare modes, set `autoSize` to `false` and start with a fresh render at 600 px.

```html
<button type="button" id="narrow-sales">Switch between 600 px and 360 px</button>
<div id="sales-frame" style="width: 600px; height: 320px;">
  <mc-bar-chart id="sales"></mc-bar-chart>
</div>

<script type="module">
  import 'modern-charts/bar';

  const frame = document.querySelector('#sales-frame');
  const chart = document.querySelector('#sales');
  const keys = [
    'North America Enterprise Sales',
    'Europe Commercial Sales',
    'Asia Pacific Online Sales'
  ];

  chart.config = {
    autoSize: true,
    indexBy: 'quarter',
    keys,
    data: [
      { quarter: 'Q1', [keys[0]]: 50, [keys[1]]: 25, [keys[2]]: 75 },
      { quarter: 'Q2', [keys[0]]: 75, [keys[1]]: 50, [keys[2]]: 100 }
    ],
    groupMode: 'grouped',
    layout: 'vertical',
    padding: 0.2,
    innerPadding: 2,
    margin: { top: 24, right: 30, bottom: 112, left: 50 },
    themeMode: 'light',
    theme: { fontFamily: 'Arial' },
    colors: ['#2563eb', '#10b981', '#f59e0b'],
    yScale: { type: 'linear', min: 0, max: 100, nice: false, tickCount: 2 },
    layers: ['axes', 'bars', 'legends'],
    enableLabels: false,
    outerLabels: { enabled: false },
    legend: {
      position: 'bottom',
      wrap: true,
      fontSize: 12,
      maxItemWidth: 110,
      padding: { top: 4, right: 12, bottom: 4, left: 12 }
    },
    label: { target: 'legend', overflow: 'wrap', maxLines: 2 },
    animate: false
  };

  document.querySelector('#narrow-sales').addEventListener('click', () => {
    frame.style.width = frame.style.width === '600px' ? '360px' : '600px';
  });
</script>
```

All 16 charts support `autoSize: true`, the HTML `auto-size` attribute, and the `chart.autoSize` property. The configuration value takes precedence over the HTML attribute. The library default is off. Give the host or its container a measurable CSS width and height.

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

A custom layer in `ctx.layerGroup` uses the plot origin. It can read `ctx.width`, `ctx.height`, `ctx.innerWidth`, `ctx.innerHeight`, and `ctx.margin` on each render. Use `chart.resolveDimensions()` to inspect the current sizing inputs and margins from application code. [Custom Layers guide](https://jingcai86.github.io/modern-charts/#/guide/custom-layers)

## How each chart places its marks

On render, the shared layout passes the plot dimensions into the chart's model. Each model maps its input data to that drawing area.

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
| Candlestick *(Beta)* | A band scale spaces each time period across the plot width, while a padded price scale maps high-low wicks and open-close candle bodies vertically. |
| Tree *(Beta)* | Nodes and parent-child links spread along the horizontal, vertical, or radial hierarchy layout with room reserved for branch and leaf labels. |
| Funnel *(Beta)* | Ordered stages span the primary axis with configurable spacing, while segment widths scale symmetrically around the plot center by value (or swap axes in horizontal layout). |
| Chord *(Beta)* | Category arcs form a ring centered on the plot midpoint, sized from the smaller plot dimension, with ribbons spanning between arcs inside the inner radius. |
| Circle Packing *(Beta)* | The hierarchy is packed into nested circles centered in the plot. Clicking a group scales and centers that circle, reserving top space for the zoom breadcrumb. |
| Bump *(Beta)* | Ordered steps spread across the X point scale. Ranks map top-to-bottom on the Y scale (rank 1 at top by default), reserving side margins for optional start and end series labels. |

## Related documentation

[Chart Components](Chart-Components) · [Component Architecture](Component-Architecture) · [Studio and Guides](Studio-and-Guides) · [Shared layout source](https://github.com/jingcai86/modern-charts/blob/main/src/core/chart-layout.ts) · [Chart models](https://github.com/jingcai86/modern-charts/tree/main/src/models)
