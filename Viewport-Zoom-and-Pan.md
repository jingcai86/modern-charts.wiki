# Viewport Zoom and Pan

Viewport zoom, pan, brush selection, and range sliders are loaded on demand when `features.zoom: true` is enabled at registration (`default: false`).

![Viewport zoom toolbar, brush selection, and range slider](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/viewport-zoom.svg)

## Enable and configure

```js
import { registerLineChart } from 'modern-charts/line';

await registerLineChart({ features: { zoom: true } });

const chart = document.querySelector('mc-line-chart');
chart.config = {
  ...chart.config,
  view: {
    zoomable: true,
    pannable: true,
    showControls: true,
    brush: false,
    slider: false,
    direction: 'x', // 'x' | 'y' | 'xy'
    minZoom: 1,
    maxZoom: 8
  }
};
```

You can also configure viewport behavior declaratively with `<mc-view-layer zoomable pannable show-controls></mc-view-layer>`.

## Programmatic controls and custom toolbar slots

- **Methods**: `chart.zoomIn()`, `chart.zoomOut()`, `chart.resetZoom()`, `chart.setZoom(scale, panX, panY)`, and `chart.toggleZoom(force?)` (locks or unlocks wheel/drag/brush zooming while preserving the current transform).
- **Toolbar slots**: Customize button icons with `slot="zoom-in-icon"`, `slot="zoom-out-icon"`, and `slot="zoom-reset-icon"`, or append custom toolbar buttons into `slot="zoom-controls-extra"`.
- **Events**: Listen to `mc-zoom`, `mc-brush`, and `mc-view-reset` via `chart.on()` or `addEventListener()`.

See the [Zoom Controls & Viewport Lock guide](https://jingcai86.github.io/modern-charts/#/guide/view-zoom).

[Home](Home) · [Features](Features) · [Feature Bootstrapping](Feature-Bootstrapping) · [Item Selection](Item-Selection) · [CSV Data Export](CSV-Data-Export)
