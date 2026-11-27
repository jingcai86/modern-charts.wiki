# Markers, Events and Accessibility

![Threshold markers with partial match coloring and W3C ARIA keyboard roving focus](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/markers-and-aria.svg)

## Markers and thresholds (`<mc-marker-layer>`)

Add reference lines, shaded bands, and threshold rules on Cartesian charts (`line`, `bar`, `scatter`, `heatmap`) via `config.markers` or `<mc-marker>` children:

```js
chart.config = {
  ...chart.config,
  markers: [
    {
      type: 'line',
      axis: 'y',
      value: 'average', // numeric value or 'min' | 'max' | 'average' | 'median'
      condition: 'below',
      matchScope: 'partial',
      label: 'SLA Floor',
      stroke: '#ef4444',
      matchStyle: { color: '#ef4444' },
      legend: true
    }
  ]
};
```

## Unified events (`chart.on()`)

Subscribe to composed interactions across items, labels, axes, legends, markers, titles, zoom controls, and empty canvas:

```js
chart.on('click', (event) => {
  console.log(event.target, event.category, event.data);
});
```

Supported event channels include `click`, `dblclick`, `contextmenu`, `mouseenter`, `mousemove`, `mouseleave`, `focus`, `blur`, `zoom`, `brush`, `legendClick`, `legendHover`, `markerClick`, and `markerHover`.

See the [Events & Interactions guide](https://jingcai86.github.io/modern-charts/#/guide/events).

## Accessibility and static charts (`<mc-aria-layer>`)

- **W3C ARIA & keyboard**: Interactive charts expose `role="img"` on the SVG, localized role descriptions on marks, `Tab` and `ArrowLeft`/`ArrowRight` roving navigation, polite live announcements, and an visually hidden accessible HTML `<table>` fallback.
- **Static charts**: Set `isInteractive: false` (or `is-interactive="false"`) to skip tooltips, event listeners, focusable item tab stops, and the hidden data table while keeping `role="img"` and `aria-label`. Set `isFocusable: false` to keep pointer hover/click while disabling keyboard tab stops.

See the [Accessibility, ARIA & Static Charts guide](https://jingcai86.github.io/modern-charts/#/guide/accessibility).

[Home](Home) · [Features](Features) · [Component Architecture](Component-Architecture) · [Studio and Guides](Studio-and-Guides)
