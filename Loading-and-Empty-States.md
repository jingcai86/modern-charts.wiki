# Loading and Empty States

Every chart includes a `<mc-chart-state>` overlay (`features.chartState: true` by default) whose renderer loads as a separate async chunk.

![Animated loading, ready, and empty state transitions](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/loading-empty-states.gif)

## State lifecycle

A chart is always in one of three states (`chart.chartState`):

- `'loading'`: Active when `chart.loading = true` or the `loading` HTML attribute is present (sets `aria-busy="true"` and `:state(loading)`).
- `'empty'`: Active when `loading` is `false` and `chart.data` is `null`, `[]`, or contains no plottable values (sets `:state(empty)`).
- `'ready'`: Active when plottable data is rendered.

```js
chart.addEventListener('mc-state-change', (event) => {
  console.log(event.detail); // { state, previousState, chartType }
});
```

## Smooth transitions, slots, and styling

- **Transitions**: `<mc-chart-state>` animates entry, exit, and `loading` ↔ `empty` switches via `@starting-style`, `transition-behavior: allow-discrete`, and Web Animations API transitions while dimming `.mc-chart-svg` during loading and revealing chart layers on recovery.
- **Custom slots**: Project custom markup into `slot="loading"` and `slot="empty"`:

```html
<mc-line-chart loading>
  <div slot="loading">Syncing telemetry stream…</div>
  <div slot="empty">No data for the selected date range</div>
</mc-line-chart>
```

- **CSS parts & variables**: Style `::part(state)`, `::part(state-indicator)`, and `::part(state-message)` or set `--mc-state-bg`, `--mc-state-color`, `--mc-state-font`, `--mc-state-spinner-color`, `--mc-state-spinner-size`, and `--mc-state-transition-duration`.

## Opting out (`features.chartState: false`)

Pass `features: { chartState: false }` at registration to skip downloading and displaying the built-in overlay while keeping `chart.loading`, `chart.chartState`, `aria-busy`, and `mc-state-change`.

See the [Loading & Empty States guide](https://jingcai86.github.io/modern-charts/#/guide/chart-state).

[Home](Home) · [Features](Features) · [Feature Bootstrapping](Feature-Bootstrapping) · [Tooltips](Tooltips)
