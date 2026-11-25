# AutoSize

`autoSize` tells a chart to recalculate its geometry when its container changes size. This example starts with a 600 × 320 CSS box and narrows it to 360 × 320. The two bars represent Q1 = 50 and Q2 = 75.

## The same chart with AutoSize on and off

![Three views of the same Q1 and Q2 bar chart. Both modes start at 600 × 320. When narrowed to 360 × 320, AutoSize on redraws bars in a new 280 × 240 plot. AutoSize off fits the old geometry into the narrow box at 60% scale.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-comparison.svg)

| State | CSS box | SVG `viewBox` | Plot inside the margins |
| --- | --- | --- | --- |
| Before the resize, either mode | 600 × 320 | `0 0 600 320` | 520 × 240 |
| After the resize, `autoSize: true` | 360 × 320 | `0 0 360 320` | 280 × 240 |
| After the resize, `autoSize: false` | 360 × 320 | `0 0 600 320` | 520 × 240 in the saved SVG coordinates |

Both modes measure the host on the first render. With AutoSize on, `ResizeObserver` triggers a redraw after the width changes. With it off, the browser still fits the saved SVG into the new CSS box. The default SVG fit preserves the aspect ratio, so the old drawing scales to 60% and uses 360 × 192 pixels, centered with 64 pixels above and below it. Call `chart.resize()` to recalculate from the current box without turning on observation.

## What the chart calculates first

![Flowchart showing what starts the layout calculation. First or manual renders proceed directly. A container resize proceeds when AutoSize observes a changed dimension. The chart resolves dimensions, margins and the plot, then calculates scales and geometry before it draws the layers.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-flow.svg)

The chart uses the same calculation order on an initial render, a manual `resize()` call, and an observed resize that changes the resolved dimensions.

![Annotated 360 × 320 bar chart showing the four margins, a 280 × 240 plot starting at SVG (50, 24), the bottom X axis, left Y axis, and the Q1 bar geometry.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-anatomy.svg)

The annotated chart uses the coordinates after the AutoSize redraw. Each bar is positioned relative to the plot's top left, then the plot is offset by its margins inside the SVG.

1. **Resolve the outer size.** After the resize, the example has a measured width of 360 and height of 320. With no explicit numeric dimensions, these become the new SVG `viewBox` dimensions.
2. **Reserve margins and find the plot.** The margins are top 24, right 30, bottom 56, and left 50. The plot starts at SVG `(50, 24)`, with a width of `360 − 50 − 30 = 280` and height of `320 − 24 − 56 = 240`. Plot coordinates start at `(0, 0)` inside those margins.
3. **Place the category bands.** The X scale uses `Q1` and `Q2` across the 280-unit plot width. Band padding `0.2` means inner padding `0.2` and outer padding `0.1` on each end. One step is `280 / (2 − 0.2 + 2 × 0.1) = 140`. Start the first band at `0.1 × 140 = 14` and the second at `14 + 140 = 154`. Each band is `140 × (1 − 0.2) = 112` units wide. With one series, each bar fills its band.
4. **Map data values to Y positions.** The Y domain is `[0, 100]` and the plot range is `[240, 0]` because SVG Y increases downward. Apply `y(value) = 240 × (1 − value / 100)`. The zero baseline is at `240`, the Q1 bar starts at `120`, and the Q2 bar starts at `60`. Each bar height is the distance from its top to the baseline, or `120` and `180` respectively.
5. **Draw the axes and bars.** The X axis sits at plot `y = 240` and its ticks sit at the band centers, `70` and `210`. The Y axis sits at plot `x = 0`. Its ticks for `0`, `50`, and `100` sit at plot `y = 240`, `120`, and `0`. The chart adds `(50, 24)` to place the plot in the outer SVG. For example, the Q1 bar starts at SVG `(64, 144)`.

| Bar | Initial plot rectangle `(x, y, width, height)` | Narrow plot rectangle with AutoSize on |
| --- | --- | --- |
| Q1, value 50 | `(26, 120, 208, 120)` | `(14, 120, 112, 120)` |
| Q2, value 75 | `(286, 60, 208, 180)` | `(154, 60, 112, 180)` |

## Try the example

Use this in an app with a JavaScript bundler. Change the container from 600 to 360 pixels with the button. To compare modes, set `autoSize` to `false` and start with a fresh render at 600 pixels.

```html
<button type="button" id="narrow-sales">Set width to 360 px</button>
<div id="sales-frame" style="width: 600px; height: 320px;">
  <mc-bar-chart id="sales"></mc-bar-chart>
</div>

<script type="module">
  import 'modern-charts/bar';

  const frame = document.querySelector('#sales-frame');
  const chart = document.querySelector('#sales');
  chart.config = {
    autoSize: true,
    margin: { top: 24, right: 30, bottom: 56, left: 50 },
    indexBy: 'quarter',
    keys: ['sales'],
    data: [{ quarter: 'Q1', sales: 50 }, { quarter: 'Q2', sales: 75 }],
    groupMode: 'grouped',
    layout: 'vertical',
    padding: 0.2,
    yScale: { type: 'linear', min: 0, max: 100, nice: false, tickCount: 2 },
    layers: ['axes', 'bars'],
    enableLabels: false,
    outerLabels: { enabled: false },
    legend: { enabled: false },
    animate: false
  };

  document.querySelector('#narrow-sales').addEventListener('click', () => {
    frame.style.width = '360px';
  });
</script>
```

All ten charts support `autoSize: true`, the HTML `auto-size` attribute, and the `chart.autoSize` property. The configuration value takes precedence over the HTML attribute. The library default is off. Give the host or its container a measurable CSS width and height.

## How legends wrap on resize

![At 600 px, three legend entries fit on one row. At 360 px, AutoSize on moves the third entry to a second row. With AutoSize off, the existing row scales with the SVG. Each label has two lines in all three views.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-legend.svg)

**Entry wrapping** moves the swatch and label together. The default `legend.wrap: true` starts a new row for a top or bottom legend when the next entry and its gap exceed the available plot width after padding. A left or right legend starts a new column when entries exceed the available plot height after padding.

**Label wrapping** breaks the text inside one entry. Set `legend.maxItemWidth` and use `label: { target: 'legend', overflow: 'wrap', maxLines: 2 }` to have Pretext measure the text and wrap it onto up to two lines. A width limit alone uses the default single-line ellipsis. With label wrapping enabled and `legend.wrap: false`, labels can use two lines and the entries stay on one row or column. The fixed text width limit stays the same after a resize. AutoSize redraws the legend using the new plot dimensions, so whole entries can move even when each label keeps the same line breaks.

For the 600 → 360 px example, the plot narrows from 520 to 280 px. Subtract 12 px of legend padding on each side to get 496 and 256 px of usable width. With Arial at 12 px, these three wrapped labels produced entries 104, 122, and 116 px wide, including their swatches and swatch gaps. All three entries and two 14 px gaps need 370 px, so they fit on one row at 600 px. At 360 px with AutoSize on, the first two need 240 px and the third moves to a centered second row. With AutoSize off, the old single row stays in the SVG and scales with the rest of the drawing until the next redraw.

Append this to the example's module script and start at 600 px. Narrow the container with the same button.

```js
const keys = [
  'North America Enterprise Sales',
  'Europe Commercial Sales',
  'Asia Pacific Online Sales'
];

chart.config = {
  ...chart.config,
  keys,
  data: [
    { quarter: 'Q1', [keys[0]]: 40, [keys[1]]: 55, [keys[2]]: 68 },
    { quarter: 'Q2', [keys[0]]: 53, [keys[1]]: 63, [keys[2]]: 75 }
  ],
  theme: { fontFamily: 'Arial' },
  margin: { ...chart.config.margin, bottom: 112 },
  layers: ['axes', 'bars', 'legends'],
  legend: {
    position: 'bottom',
    wrap: true,
    fontSize: 12,
    maxItemWidth: 110,
    padding: { top: 4, right: 12, bottom: 4, left: 12 }
  },
  label: { target: 'legend', overflow: 'wrap', maxLines: 2 }
};
```

The layout reserves a baseline legend allowance. Give the legend's side enough margin for the rows or columns you expect at the smallest chart size. The two 32 px rows, 8 px row gap, and 8 px total vertical padding need an 80 px legend slot. The 112 px bottom margin also leaves 24 px for the X axis labels and an 8 px gap below the legend.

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

## Related documentation

[Chart Components](Chart-Components) · [Component Architecture](Component-Architecture) · [Studio and Guides](Studio-and-Guides) · [Shared layout source](https://github.com/jingcai86/modern-charts/blob/main/src/core/chart-layout.ts) · [Chart models](https://github.com/jingcai86/modern-charts/tree/main/src/models)
