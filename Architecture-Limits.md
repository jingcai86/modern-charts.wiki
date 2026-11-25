# Architecture Limits

modern-charts uses SVG in Shadow DOM and provides one Web Component per chart type. The package declares two direct runtime dependencies, `d3` for chart geometry and `@chenglou/pretext` for text measurement. Its compressed bundle budgets are 135 kB Brotli and 160 kB gzip for the full entry point, 90 and 105 kB for core, and 90–100 and 105–115 kB for individual charts. [Component Architecture](Component-Architecture) · [Package manifest](https://github.com/jingcai86/modern-charts/blob/main/package.json) · [Bundle budgets](https://github.com/jingcai86/modern-charts/blob/main/.size-limit.json)

## Status of issue #70

The status below reflects the source on `main` at `d5f52c9`. The published npm package may lag behind that source. [Issue #70](https://github.com/jingcai86/modern-charts/issues/70) · [Reviewed source](https://github.com/jingcai86/modern-charts/commit/d5f52c9)

| Issue item | Available in the reviewed source | Remaining library capability |
| --- | --- | --- |
| 1. Large datasets | SVG line updates and data replacement. Apps can aggregate or sample input before rendering. | Built-in large-data batching, progressive mark rendering, and a Canvas or WebGL chart renderer. |
| 2. Mixed series and multiple coordinates | Configurable axis sides, including both sides of a shared scale. Markers and custom SVG layers can add overlays. | A single component that composes different chart types, independent axis domains, and multiple plot grids. |
| 3. 3D charts | Custom layers can draw projected shapes on the 2D SVG. | A native 3D renderer, camera, and shader pipeline. |
| 4. GPU and particle effects | SVG animation and transitions. Scatter marks and radar polygons support CSS `blendMode`. | Built-in particle effects, animated trails, and GPU rendering for dense effects. |
| 5. DOM-free SSR | Node-safe imports and server-rendered HTML hosts with browser mounting shipped on `main` in #108. | A DOM-free renderer that returns chart SVG. |
| 6. Geographic maps | Apps can supply their own projection and geometry in a custom layer. | A built-in geographic chart and projection pipeline. |
| 7. Force-directed networks | Sankey handles flow diagrams. Apps can lay out networks and draw them through custom layers. | A built-in force simulation and network or swarm chart. |
| 8. Linking, data transforms, and type switching | Chart events and view controls are available. Apps can share state, transform data, and replace a chart element. | Built-in synchronized chart groups, a dataset transform pipeline, and in-place chart type switching. |
| 9. Image and PDF export | SVG text labels and app-managed SVG capture or browser screenshots. | A built-in export API with reliable handling of Shadow DOM styles and HTML labels. |

## Dense datasets

SVG layout, painting, and memory costs depend on how many marks, labels, and interactive targets the chart draws. A long line can use a single path alongside many individual point and label nodes. Test with representative data and target devices. Aggregate categories or downsample points before passing them to the chart. For live views, pass a rolling window through `chart.data`. Studio's layer streaming reveals SVG layers in sequence. Scatter's `useMesh` enables nearest-point hit testing over the plot and still draws each point as an SVG mark. Canvas is used for text measurement in the existing pipeline. [Dynamic Updates guide](https://jingcai86.github.io/modern-charts/#/guide/dynamic-updates) · [Scatter layers](https://github.com/jingcai86/modern-charts/blob/main/src/presentation/layers/scatter.layers.ts) · [ECharts renderer choices](https://echarts.apache.org/handbook/en/best-practices/canvas-vs-svg/) · [Nivo BarCanvas](https://nivo.rocks/bar/canvas/) · [Nivo ScatterPlotCanvas](https://nivo.rocks/scatterplot/canvas/)

## Mixed series, axes, and panels

Each element owns one chart model and sets its own layout, tooltip, and view controls. Cartesian models expose one X and one Y scale. Axis placement supports top and bottom for X, and left and right for Y. Setting `position: 'both'` draws both sides from the same scale and domain. For a reference line or a small line overlay on a bar chart, use a marker or a custom SVG layer. A custom layer owns any additional scale, positioning, and interactions it introduces. Use multiple chart elements for separate panels. An ECharts-style configuration with heterogeneous series, independent axes, and shared interaction across several grids would need an additional composition layer. [Axis positions #84](https://github.com/jingcai86/modern-charts/pull/84) · [Custom Layers guide](https://jingcai86.github.io/modern-charts/#/guide/custom-layers) · [ECharts mixed series and axes](https://echarts.apache.org/handbook/en/concepts/axis/) · [ECharts multi-grid example](https://echarts.apache.org/handbook/en/concepts/dataset/)

## 3D and GPU effects

The built-in chart models draw in two dimensions. A custom layer can draw projected SVG shapes. A 3D scene with camera controls, lighting, and shaders needs a dedicated renderer, such as the WebGL renderer in the ECharts-GL extension. [ECharts-GL](https://github.com/ecomfe/echarts-gl)

Scatter and Radar support `blendMode` on scatter symbols and radar polygons, using CSS `mix-blend-mode`. The SVG animation engine handles chart transitions and interaction. Continuous particle trails, repeated filter effects, and per-frame updates across many marks increase work for the browser. For sustained effects with a large number of moving elements, evaluate a Canvas or GPU renderer with the intended workload. [Scatter blending #74](https://github.com/jingcai86/modern-charts/pull/74) · [Radar blending #76](https://github.com/jingcai86/modern-charts/pull/76) · [ECharts renderer choices](https://echarts.apache.org/handbook/en/best-practices/canvas-vs-svg/)

## Server-side rendering and static SVG

#108 made the root, core, and chart entry points safe to import in Node without a DOM. Serve a sized chart host and an HTML data table from the server, then mount and configure the chart in the browser. Chart construction and SVG drawing use browser DOM APIs. For an SVG file generated entirely on the server, use a renderer with a server SVG API. [SSR-safe imports #108](https://github.com/jingcai86/modern-charts/pull/108) · [Studio SSR guide](https://jingcai86.github.io/modern-charts/#/guide/ssr) · [ECharts server rendering](https://echarts.apache.org/handbook/en/how-to/cross-platform/server/) · [Nivo SSR FAQ](https://nivo.rocks/faq/)

The published npm `0.1.0` artifact was built at `3e6492e`, before #108. Its root, core, and bar imports fail in Node without browser globals. For DOM-free imports, use a build that includes #108. [npm 0.1.0 metadata](https://registry.npmjs.org/modern-charts/0.1.0) · [Node import tests](https://github.com/jingcai86/modern-charts/blob/main/tests/ssr-imports.test.ts)

## Geographic maps

The chart catalog covers data charts with predefined layouts. The default `ctx.d3` namespace omits geographic projections. An app can supply its own projection and simplified geometry in a custom SVG layer. A full map view also needs to manage geography data, projection, zoom behavior, and interaction. Consider a dedicated map component for detailed geometries or map-specific controls. [D3 guide](https://jingcai86.github.io/modern-charts/#/guide/d3) · [ECharts geographic rendering](https://github.com/apache/echarts-doc/blob/master/en/tutorial/geo-svg.md) · [Nivo ChoroplethCanvas](https://nivo.rocks/choropleth/canvas/)

## Force-directed networks

Sankey lays out flows using stages and links. A force-directed network requires a simulation that updates positions as forces change. The default D3 namespace omits force and Delaunay helpers. If you need a small network inside a custom layer, compute its positions in your app or import the D3 modules you need. Budget for the extra modules and for any ongoing redraws. For a built-in network layout, see [ECharts force graph](https://github.com/apache/echarts-doc/blob/master/en/option/series/graph.md#layoutstring--none) or [Nivo Network](https://nivo.rocks/network/).

## Coordinating charts, transforming data, and switching types

Keep shared filters, selected points, or viewport state in your app. The unified event API provides `chart.on()` and composed chart events. Supported views expose `mc-zoom` and `mc-brush` for app-managed coordination. Run joins, filters, and aggregations before assigning `chart.data` or `chart.config`. To switch types, mount the new custom element with compatible data and config. [Unified events #54](https://github.com/jingcai86/modern-charts/pull/54) · [Brush and view controls #89](https://github.com/jingcai86/modern-charts/pull/89) · [Events & Interactions guide](https://jingcai86.github.io/modern-charts/#/guide/events) · [ECharts `connect`](https://echarts.apache.org/en/api.html#echarts.connect) · [ECharts data transforms](https://echarts.apache.org/handbook/en/concepts/data-transform/) · [ECharts `magicType`](https://github.com/apache/echarts-doc/blob/master/en/option/component/toolbox.md#magictypeobject)

## Export to images and PDF

Image and PDF export are application responsibilities. For standalone SVG, copy the chart's SVG and embed the styles, fonts, and resources it needs. Set `labelMode: 'svg'` where you want to carry over plain SVG text. If labels contain HTML inside `<foreignObject>`, test the exact rasterization or printing workflow. Styles inherited from Shadow DOM, external resources, and differences in HTML rendering can affect the result. If you rasterize through Canvas, verify cross-origin assets are readable before exporting pixels. A browser screenshot or print workflow can capture the rendered page for reports that depend on those styles. [Custom Labels guide](https://jingcai86.github.io/modern-charts/#/guide/custom-labels) · [SVG as an image](https://developer.mozilla.org/en-US/docs/Web/SVG/Guides/SVG_as_an_image) · [Canvas and cross-origin images](https://developer.mozilla.org/en-US/docs/Web/HTML/How_to/CORS_enabled_image)

[Issue #70](https://github.com/jingcai86/modern-charts/issues/70) · [Component Architecture](Component-Architecture) · [Chart Components](Chart-Components) · [Home](Home)
