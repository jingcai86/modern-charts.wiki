# Features

modern-charts uses Web Components with D3-based chart layouts and Pretext text measurement. Chart-specific models and rendering layers share configuration, interaction, and accessibility capabilities. The runtime dependencies are `d3` and `@chenglou/pretext`; applications can import individual chart entry points.

See [Chart Components](Chart-Components) for chart-specific capabilities and [Component Architecture](Component-Architecture) for the registered elements. The [live Studio](https://jingcai86.github.io/modern-charts/) provides editable examples.

## Shared capabilities

| Area | Capabilities |
| --- | --- |
| Configuration | Assign `chart.config`, call `chart.setConfig()`, set supported HTML attributes, or compose configuration child elements. `chart.data` updates data independently. |
| Responsive sizing | Enable `autoSize: true` or use the `auto-size` attribute. In browsers with `ResizeObserver`, charts recalculate the plot when their resolved dimensions change. [AutoSize](AutoSize). |
| Loading and SSR | Import a single chart on demand, or deliver a sized chart host and HTML data table before the browser mounts the chart. [Lazy loading and browser mounting](Chart-Components#lazy-load-a-chart-in-your-app). |
| Scales and axes | Numeric, temporal, and categorical mappings; supported charts expose axis placement, titles, ticks, bounds, reversal, padding, nice domains, and clamping. See the [scale manager](https://github.com/jingcai86/modern-charts/blob/main/src/core/scale-manager.ts) and [public types](https://github.com/jingcai86/modern-charts/blob/main/src/core/types.ts) for supported modes. |
| Viewport interaction | Zoom, pan, brush selection, slider ranges, direction constraints, and optional viewport controls through `<mc-view-layer>` and `config.view`, where supported. |
| Markers and thresholds | Reference lines, shaded areas, and coordinate points; numeric values or statistical presets (`min`, `max`, `average`/`mean`, `median`); labels, outside annotations, legend entries, and conditional item/partial styling. |
| Legends | Categorical, continuous, and piecewise legends; placement on each side; series visibility and focus; color filtering and calculable handles where supported by the chart. |
| Palettes and appearance | Five built-in twenty-color palettes: `shadcn`, `material`, `bootstrap`, `antd`, and grayscale `neutral`, whose first color is `#737373`. `palette` chooses series colors independently from `themeMode: 'light' \| 'dark' \| 'system'`. Custom `colors` and theme tokens can override defaults. |
| Color generation and fills | `generateColorPalette()`, `generateGradientPalette()`, SVG patterns and gradients, declarative `<mc-def>`, and directional or threshold-split fills. |
| Labels and overflow | Shared `<mc-label>` and `<mc-truncate>` components use Pretext measurement for SVG and `foreignObject` labels, wrapping, ellipsis truncation, rotation, and full-text tooltips. |
| Tooltips | Shared `<mc-tooltip>` with item-anchored or pointer-following placement, keyboard-focus support, formatter callbacks, custom DOM/HTML renderers, and templates. |
| Events | `chart.on()` / `chart.off()` subscriptions and composed DOM events for chart items, labels, axes, legends, markers, zoom/brush interactions, and chart states. |
| Animation | Duration/easing motion presets, staggered entry, replay, and progressive layer streaming. The animation engine respects reduced-motion preferences. |
| Internationalization | Application-wide and per-chart locale, timezone, direction, message templates, and `Intl` number/date formatting. See [Internationalization](Internationalization). |
| Accessibility and static rendering | Item keyboard navigation, ARIA descriptions, live announcements, accessible data tables, focus settings, and `isInteractive: false` static rendering. |
| Loading and empty states | Shared `<mc-chart-state>` overlays, automatic empty detection, configurable messages, custom slots, CSS parts, and state-change events. |

Capability availability depends on the data model, selected rendering layers, and chart-specific implementation.

## Extended configuration example

After creating a bar chart as shown in the [README](https://github.com/jingcai86/modern-charts#use), extend its configuration:

```js
chart.config = {
  ...chart.config,
  groupMode: 'grouped',
  palette: 'neutral',
  themeMode: 'system',
  xScale: { type: 'band', position: 'bottom', padding: 0.28 },
  yScale: { type: 'linear', position: 'left', min: 0, nice: true },
  markers: [
    {
      type: 'line',
      axis: 'y',
      value: 'average',
      label: 'Average spend',
      stroke: '#f59e0b',
      lineStyle: 'dashed',
      legend: true
    }
  ],
  view: {
    zoomable: true,
    pannable: true,
    brush: false,
    slider: false
  },
  animate: true,
  motionConfig: 'gentle',
  ariaLabel: 'Quarterly Cloud and Edge spending',
  isInteractive: true,
  isFocusable: true,
  labelMode: 'foreignObject',
  layers: ['grid', 'axes', 'bars', 'markers', 'labels', 'legends']
};

chart.on('click', (event) => {
  console.log(event.target, event.data);
});
```

`setConfig()` replaces the supplied configuration rather than deeply merging it; spread existing values when retaining them. Explicit callback functions can customize labels, tooltips, ARIA text, and rendering layers.

The full library supplies a curated D3 namespace through `ctx.d3`; per-chart entry points supply chart-focused subsets. If a custom layer needs more of D3, register the namespace explicitly:

```js
import * as d3 from 'd3';
import { registerChartD3 } from 'modern-charts/core';

registerChartD3(d3);
```

Continue with [Studio and Guides](Studio-and-Guides), [AI Context](AI-Context), or [Home](Home).
