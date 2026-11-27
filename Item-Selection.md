# Item Selection

Single-select and multi-select item selection across all ten chart types is loaded on demand when `features.selection: true` is enabled at registration (`default: false`).

![Animated multi-select item selection and mc-selection-change event](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/item-selection.gif)

## Enable and configure

```js
import { registerBarChart } from 'modern-charts/bar';

await registerBarChart({ features: { selection: true } });

const chart = document.querySelector('mc-bar-chart');
chart.config = {
  ...chart.config,
  selectable: true,
  selectionMode: 'multi' // 'single' (default) | 'multi'
};

chart.addEventListener('mc-selection-change', (event) => {
  console.log(event.detail.selectedIds, event.detail.selectedItems);
});
```

HTML attributes `selectable` and `selection-mode="single | multi"` are also supported.

## Interaction and programmatic API

- **Pointer & keyboard**: Click a mark or focus it via `Tab` / arrow keys and press `Enter` or `Space` to toggle selection. Press `Escape` to clear the active selection.
- **Programmatic methods**:
  - `chart.selectedIds`: Currently selected item IDs (`string[]`).
  - `chart.selectedItems`: Array of `SelectedChartItem` descriptors (`id`, `label`, `value`, `seriesId`, `category`, `datum`).
  - `chart.selectItem(id)` / `chart.deselectItem(id)` / `chart.clearSelection()`.
- **Styling**: Selected items receive `[data-selected="true"]` and `.mc-item--selected`, while unselected peers dim when a selection is active. Customize outlines with `--mc-selected-stroke` and `--mc-selected-stroke-width`.

See the [Interactive Item Selection guide](https://jingcai86.github.io/modern-charts/#/guide/selection).

[Home](Home) · [Features](Features) · [Feature Bootstrapping](Feature-Bootstrapping) · [Viewport Zoom and Pan](Viewport-Zoom-and-Pan) · [CSV Data Export](CSV-Data-Export)
