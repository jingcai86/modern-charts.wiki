# Features

`modern-charts` combines Web Components with D3 layout math and Pretext off-DOM text measurement. Applications can import individual chart entry points and choose which optional feature chunks to load at registration.

- **D3 (`d3`)**: Computes scales, SVG path/arc geometry, hierarchy and Sankey layouts, color interpolation, and zoom math while the Web Components own the DOM and layer lifecycle.
- **Pretext (`@chenglou/pretext`)**: Measures, wraps, and truncates chart text in pure JavaScript without querying the live DOM, eliminating layout thrashing and synchronous reflows during rendering.

## Capability guides

| Area | Summary | Wiki page |
| --- | --- | --- |
| **Feature Bootstrapping** | Control lazy browser downloads for `zoom`, `csvExport`, `selection`, `chartState`, and `tooltip`. | [Feature Bootstrapping](Feature-Bootstrapping) |
| **Chart Components** | Data shapes, default layer pipelines, per-chart subpaths, and SSR mounting for all 10 charts. | [Chart Components](Chart-Components) |
| **Tooltips & Chart States** | Lazy-loaded `<mc-tooltip>`, custom `slot="tooltip"`, and `<mc-chart-state>` loading/empty transitions. | [Tooltips and Chart States](Tooltips-and-Chart-States) |
| **Zoom, Selection & Export** | Opt-in viewport zoom/pan/brush, single/multi item selection, and RFC 4180 CSV export. | [Zoom, Selection and Export](Zoom-Selection-and-Export) |
| **Animations & Dynamic Updates** | Keyed item-join transitions across all 10 chart types, motion presets, and live streaming. | [Animations and Dynamic Updates](Animations-and-Dynamic-Updates) |
| **Themes, Patterns & Labels** | 20-color palettes, light/dark appearance, `<mc-def>` SVG patterns/gradients, `<mc-label>`, and `<mc-truncate>`. | [Themes, Patterns and Labels](Themes-Patterns-and-Labels) |
| **Responsive Sizing** | Container measurement, margins, and plot coordinate math. | [AutoSize](AutoSize) |
| **Internationalization** | Global and per-chart locale, timezone, message templates, `Intl` formatters, and RTL layout. | [Internationalization](Internationalization) |
| **Component Architecture** | Shared Web Components, declarative child elements, and custom layer functions. | [Component Architecture](Component-Architecture) |

## Quick configuration example

```js
import { registerBarChart } from 'modern-charts/bar';

await registerBarChart({
  features: { zoom: true, selection: true, csvExport: true }
});

const chart = document.querySelector('mc-bar-chart');
chart.config = {
  data: [
    { quarter: 'Q1', Cloud: 142, Edge: 94 },
    { quarter: 'Q2', Cloud: 168, Edge: 118 }
  ],
  indexBy: 'quarter',
  keys: ['Cloud', 'Edge'],
  palette: 'neutral',
  themeMode: 'system',
  selectable: true,
  selectionMode: 'multi',
  view: { zoomable: true, pannable: true, showControls: true },
  markers: [{ type: 'line', axis: 'y', value: 'average', label: 'Avg', stroke: '#f59e0b' }],
  animate: true,
  motionConfig: 'gentle'
};
```

See [Studio and Guides](Studio-and-Guides) for interactive examples or return to [Home](Home).
