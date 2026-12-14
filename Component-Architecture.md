# Component Architecture

Each chart extends `MCBaseChart`, which coordinates configuration, rendering layers, interaction, and shared Web Components. Chart classes prepare a chart-specific model and provide the renderers for their built-in layers. Custom layers use the same rendering context.

The [core registry](https://github.com/jingcai86/modern-charts/blob/main/src/core/registry.ts), [base chart](https://github.com/jingcai86/modern-charts/blob/main/src/core/base-chart.ts), and [public types](https://github.com/jingcai86/modern-charts/blob/main/src/core/types.ts) are the source references for the APIs below.

See the rendering, composition, and server-side boundaries in [Architecture Limits](Architecture-Limits).

## Shared rendering internals

| Module | Responsibility |
| --- | --- |
| [`base-chart.ts`](https://github.com/jingcai86/modern-charts/blob/main/src/core/base-chart.ts) | Owns the element lifecycle and coordinates configuration, observers, SVG rendering, chart state, custom slots (`slot="tooltip"`, `slot="loading"`, `slot="empty"`), and interaction. |
| [`features.ts`](https://github.com/jingcai86/modern-charts/blob/main/src/core/features.ts) | Manages runtime bootstrap feature flags (`zoom`, `csvExport`, `selection`, `chartState`, `tooltip`) and triggers lazy chunk loading. |
| [`chart-item-join.ts`](https://github.com/jingcai86/modern-charts/blob/main/src/core/chart-item-join.ts) | Retains keyed item groups across renders to animate entering, updating, reordered, and exiting chart items. |
| [`chart-layout.ts`](https://github.com/jingcai86/modern-charts/blob/main/src/core/chart-layout.ts) | Resolves outer SVG size, unified 4-side margins (owned automatically when `autoSize: true`, stacking axes, Pretext-measured rotated/wrapped X ticks, markers, title band, Pretext-measured legends, view controls, and narrow compaction), inner plot size, and `#frozenLayout` when `autoSize: false`. [AutoSize](AutoSize). |
| [`chart-layers.ts`](https://github.com/jingcai86/modern-charts/blob/main/src/core/chart-layers.ts) | Resolves the ordered layers from chart defaults, config, and declarative children. |
| [`chart-styles.ts`](https://github.com/jingcai86/modern-charts/blob/main/src/core/chart-styles.ts) | Defines the shared chart Shadow DOM stylesheet, layer reveal animations, and state overlay transitions. |
| [`chart-view-controller.ts`](https://github.com/jingcai86/modern-charts/blob/main/src/core/chart-view-controller.ts) | Lazy-loaded (`features.zoom: true`) viewport controller that applies pan, zoom, brush, range slider, and toolbar controls. |
| [`selection-engine.ts`](https://github.com/jingcai86/modern-charts/blob/main/src/core/selection-engine.ts) | Lazy-loaded (`features.selection: true`) single- and multi-select item selection engine. |
| [`csv-export.ts`](https://github.com/jingcai86/modern-charts/blob/main/src/core/csv-export.ts) | Lazy-loaded (`features.csvExport: true`) RFC 4180 CSV serializer and browser download helper. |
| [`tooltip-view.ts`](https://github.com/jingcai86/modern-charts/blob/main/src/components/tooltip-view.ts) | Lazy-loaded (`features.tooltip: true`, default) `<mc-tooltip>` surface renderer, positioning controller, and `<template>` interpolator. |
| [`chart-state-view.ts`](https://github.com/jingcai86/modern-charts/blob/main/src/components/chart-state-view.ts) | Lazy-loaded (`features.chartState: true`, default) `<mc-chart-state>` overlay renderer with smooth entry/exit and `loading` ↔ `empty` transitions. |

## Shared components

The registry includes capability components, configuration layers, aliases, and adapters for custom rendering. A registered component is available to a chart; its effect depends on the chart's data model, enabled layers, and configuration.

| Registered tag | Purpose |
| --- | --- |
| `<mc-theme-layer>` | Palette, surface appearance, typography, axis/grid styling, and default label rendering mode. |
| `<mc-scale-layer>` | Axis scale configuration, including domains, placement, titles, tick counts, padding, and reversal where supported. |
| `<mc-view-layer>` | Viewport zoom, pan, brush, slider, and control settings. |
| `<mc-marker-layer>` | Groups marker definitions and supplies marker/threshold configuration. |
| `<mc-marker>` | One reference line, band, or point, with optional labels, annotations, legend entry, and conditional styling. |
| `<mc-legend>` | Legend configuration, positioning, interactions, and tooltips. |
| `<mc-tooltip>` | Tooltip configuration and custom formatter, renderer, or template content. |
| `<mc-label>` | Label measurement and rendering in SVG or `foreignObject`, including formatting and styling. |
| `<mc-truncate>` | Label overflow, truncation, wrapping, rotation, and full-text tooltip options. |
| `<mc-chart-state>` | Loading/empty overlay with configurable text, slots, and CSS parts. |
| `<mc-def>` | Declarative SVG pattern and gradient definitions. |
| `<mc-animation-layer>`, `<mc-animation>` | Animation settings, motion presets, duration, easing, stagger, and layer-stream timing. The shorter tag is an alias adapter. |
| `<mc-aria-layer>`, `<mc-aria>` | Chart/item labels, role descriptions, focusability, announcements, and accessible table settings. The shorter tag is an alias adapter. |
| `<mc-chart-layer>` | Names a built-in rendering layer and controls its enabled state and opacity. |
| `<mc-custom-layer>` | Adds a custom renderer or declarative custom-layer content. |

Chart entry points also register the presentation elements they need, such as `<mc-bar-item>`, `<mc-line-item>`, `<mc-point-item>`, `<mc-arc-item>`, `<mc-cell-item>`, `<mc-radar-item>`, `<mc-sankey-node-item>`, `<mc-sankey-link-item>`, and `<mc-scatter-item>`. These are distinct from the shared capability registry.

See [Chart Components](Chart-Components) for the chart tags and exact default layer pipelines.

## Configure with child elements

This example supplies declarative configuration for a bar chart. The chart creates the SVG rendering surface and manages its internal tooltip and state overlay; application code supplies the data.

```html
<mc-bar-chart id="spend" style="display:block; height:360px;">
  <mc-theme-layer mode="system" palette="neutral"></mc-theme-layer>
  <mc-scale-layer target="y" type="linear" min="0" position="left"></mc-scale-layer>
  <mc-marker-layer>
    <mc-marker
      id="budget"
      type="line"
      axis="y"
      value="150"
      label="Budget"
      stroke="#f59e0b"
    ></mc-marker>
  </mc-marker-layer>
  <mc-legend position="bottom"></mc-legend>
  <mc-tooltip position="item"></mc-tooltip>
  <mc-animation-layer preset="gentle"></mc-animation-layer>
  <mc-aria-layer label="Quarterly spend"></mc-aria-layer>
</mc-bar-chart>

<script type="module">
  import 'modern-charts/bar';

  const chart = document.querySelector('#spend');
  chart.config = {
    indexBy: 'quarter',
    keys: ['Cloud', 'Edge'],
    data: [
      { quarter: 'Q1', Cloud: 142, Edge: 94 },
      { quarter: 'Q2', Cloud: 168, Edge: 118 }
    ]
  };
</script>
```

Configuration can also be supplied directly through `chart.config`, for example `palette`, `themeMode`, `xScale`, `yScale`, `view`, `markers`, `legend`, `tooltip`, `animation`, and `aria`. Function-valued options such as custom formatters and renderers use JavaScript properties. Changing a configuration element's supported attributes notifies its chart to render again.

A chart without explicit child configuration elements uses internal defaults. The configuration elements are not a requirement to render a chart.

## Inspect managed configuration layers

`chart.getSubComponents()` returns these six properties, each containing an element or `null`:

```js
const {
  themeLayer,
  scaleLayer,
  viewLayer,
  markerLayer,
  animationLayer,
  ariaLayer
} = chart.getSubComponents();

themeLayer?.setAttribute('palette', 'neutral');
```

The lookup prefers matching elements in the chart's light DOM and falls back to managed internal configuration elements in its shadow root. The animation and ARIA lookups also recognize their shorter aliases.

The method does not return legend, tooltip, truncation, state, or label properties. Use an explicit child element when configuring those components. Separate methods include `chart.getTooltipElement()` for the managed item tooltip, `chart.getLegendTooltipElement()` for the managed legend tooltip, and `chart.getStateElement()` for the state overlay; a static chart (`isInteractive: false`) or a chart registered with `features.tooltip: false` mounts no built-in tooltip hosts and returns `null` from `getTooltipElement()` and `getLegendTooltipElement()`, while custom tooltip elements mounted in `<slot name="tooltip">` continue to receive `show(payload, context)`, `moveToPointer(clientX, clientY, containerRect)`, and `hide(target)` (`target: 'item' | 'legend'`).

## Extend the rendering pipeline

`chart.config.layers` accepts built-in names and custom rendering functions. A custom function receives a `ChartRenderContext` with the chart data/model state, dimensions, scales, theme, resolved `i18n`, SVG groups, and helpers for labels, tooltips, events, fills, and thresholds.

```js
chart.config = {
  ...chart.config,
  layers: [
    'grid',
    'axes',
    'bars',
    'markers',
    'labels',
    (ctx) => {
      ctx.renderLabel(ctx.layerGroup, {
        id: 'source-note',
        type: 'custom',
        text: 'Source: quarterly report',
        x: 0,
        y: ctx.innerHeight + 36,
        anchor: 'start'
      });
    },
    'legends'
  ]
};
```

That example uses the bar chart's built-in layer names. Select the pipeline for the chart being extended. `<mc-chart-layer>` and `<mc-custom-layer>` provide declarative composition options, while model and presentation modules can be imported for more direct integration.

## Learn more

- [Custom Layers guide](https://jingcai86.github.io/modern-charts/#/guide/layers)
- [Universal Labels guide](https://jingcai86.github.io/modern-charts/#/guide/custom-labels)
- [Tooltips guide](https://jingcai86.github.io/modern-charts/#/guide/tooltips)
- [Patterns and Gradients guide](https://jingcai86.github.io/modern-charts/#/guide/patterns)
- [Accessibility guide](https://jingcai86.github.io/modern-charts/#/guide/accessibility)
- [Chart State guide](https://jingcai86.github.io/modern-charts/#/guide/chart-state)
- [AutoSize reference](AutoSize)

[Home](Home) · [Features](Features) · [Chart Components](Chart-Components) · [Studio and Guides](Studio-and-Guides) · [Internationalization](Internationalization) · [AI Context](AI-Context)
