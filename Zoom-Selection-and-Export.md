# Zoom, Selection and Export

Viewport zoom, item selection, and CSV data export are opt-in bootstrap features (`default: false`). Enable the ones your application needs when registering charts:

```js
import { registerModernCharts } from 'modern-charts';

await registerModernCharts({
  features: {
    zoom: true,
    selection: true,
    csvExport: true
  }
});
```

## Viewport zoom and pan

When `features.zoom: true` is enabled, configure viewport roaming via `chart.config.view` or `<mc-view-layer>`:

```js
chart.config = {
  ...chart.config,
  view: {
    zoomable: true,
    pannable: true,
    showControls: true,
    brush: false,
    slider: false,
    minZoom: 1,
    maxZoom: 8
  }
};
```

- **Programmatic API**: `chart.zoomIn()`, `chart.zoomOut()`, `chart.resetZoom()`, `chart.setZoom(scale, panX, panY)`, and `chart.toggleZoom(force?)` (locks or unlocks wheel/drag/brush zooming while keeping the current viewport).
- **Custom toolbar slots**: Override button icons with `slot="zoom-in-icon"`, `slot="zoom-out-icon"`, `slot="zoom-reset-icon"`, or append custom actions into `slot="zoom-controls-extra"`.

See the [Zoom Controls & Viewport Lock guide](https://jingcai86.github.io/modern-charts/#/guide/view-zoom).

---

## Interactive item selection

When `features.selection: true` is enabled, set `selectable: true` (or the `selectable` HTML attribute) on any of the ten chart types:

```js
chart.config = {
  ...chart.config,
  selectable: true,
  selectionMode: 'multi' // 'single' (default) | 'multi'
};

chart.addEventListener('mc-selection-change', (event) => {
  console.log(event.detail.selectedIds, event.detail.selectedItems);
});
```

- **Pointer & keyboard**: Click or press `Enter` / `Space` on a focused chart mark to toggle selection; press `Escape` to clear selection.
- **Programmatic API**: `chart.selectedIds`, `chart.selectedItems`, `chart.selectItem(id)`, `chart.deselectItem(id)`, `chart.clearSelection()`.
- **Styling**: Selected marks receive `[data-selected="true"]` and `.mc-item--selected`, customizable via `--mc-selected-stroke` and `--mc-selected-stroke-width`.

See the [Interactive Item Selection guide](https://jingcai86.github.io/modern-charts/#/guide/selection).

---

## CSV data export

When `features.csvExport: true` is enabled, every chart can serialize its data to RFC 4180 CSV or trigger a browser download:

```js
const csvString = chart.toCsv({
  filename: 'quarterly-spend.csv',
  includeHeaders: true
});

// Triggers download and dispatches cancelable 'mc-export' event
chart.exportCsv({ filename: 'quarterly-spend.csv' });
```

- **Customization**: Configure `columns`, `headers`, `delimiter`, `lineEnding`, `bom`, `formatValue`, `serializer`, or `handler` in `chart.config.csvExport` or per call.
- **Event**: Listen to `mc-export` (`event.preventDefault()` cancels the default file download while still returning the serialized `CsvExportPayload`).

See the [Customizable CSV Data Export guide](https://jingcai86.github.io/modern-charts/#/guide/csv-export).

[Home](Home) · [Features](Features) · [Feature Bootstrapping](Feature-Bootstrapping) · [Studio and Guides](Studio-and-Guides)
