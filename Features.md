# Features

`modern-charts` combines Web Components with D3 layout math and Pretext off-DOM text measurement. Applications can import individual chart entry points and choose which optional feature chunks to load at registration.

![Modular Feature Bootstrapping and Async Chunks](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/feature-bootstrapping.svg)

- **D3 (`d3`)**: Computes scales, SVG path/arc geometry, hierarchy and Sankey layouts, color interpolation, and zoom math while the Web Components own the DOM and layer lifecycle.
- **Pretext (`@chenglou/pretext`)**: Measures, wraps, and truncates chart text in pure JavaScript without querying the live DOM, eliminating layout thrashing and synchronous reflows during rendering.

## Feature pages

| Feature area | Default bootstrap included | Summary | Wiki page |
| --- | --- | --- | --- |
| **Feature Bootstrapping** | — | Control lazy browser downloads for optional feature chunks at registration. | [Feature Bootstrapping](Feature-Bootstrapping) |
| **Chart Components** | — | Data shapes, default layer pipelines, subpaths, and SSR mounting for all 16 charts (10 Stable + 6 Beta). | [Chart Components](Chart-Components) |
| **Tooltips & `slot="tooltip"`** | `true` | Lazy `<mc-tooltip>`, custom `slot="tooltip"`, and item vs. legend target events. | [Tooltips](Tooltips) |
| **Loading & Empty States** | `true` | Lazy `<mc-chart-state>` overlay, smooth entry/exit transitions, custom slots, and `mc-state-change`. | [Loading and Empty States](Loading-and-Empty-States) |
| **Viewport Zoom & Pan** | `false` | Opt-in wheel/drag/brush/slider roaming, custom toolbar slots, and `chart.toggleZoom()`. | [Viewport Zoom and Pan](Viewport-Zoom-and-Pan) |
| **Item Selection** | `false` | Opt-in single- and multi-select across all 16 charts with pointer, keyboard, and `mc-selection-change`. | [Item Selection](Item-Selection) |
| **CSV Data Export** | `false` | Opt-in RFC 4180 CSV serialization (`toCsv()`, `exportCsv()`) with custom columns and formatters. | [CSV Data Export](CSV-Data-Export) |
| **Animations & Dynamic Updates** | — | Keyed item-join transitions across all 16 chart types, motion presets, and live streaming. | [Animations and Dynamic Updates](Animations-and-Dynamic-Updates) |
| **Themes, Patterns & Labels** | — | 20-color palettes, light/dark appearance, `<mc-def>` patterns/gradients, `<mc-label>`, and `<mc-truncate>`. | [Themes, Patterns and Labels](Themes-Patterns-and-Labels) |
| **Markers, Events & Accessibility** | — | Reference lines/thresholds, unified `chart.on()` events, W3C ARIA, keyboard roving, and static charts. | [Markers, Events and Accessibility](Markers-Events-and-Accessibility) |
| **Responsive Sizing** | — | Container measurement, margins, and plot coordinate math. | [AutoSize](AutoSize) |
| **Internationalization** | — | Global and per-chart locale, timezone, message templates, `Intl` formatters, and RTL layout. | [Internationalization](Internationalization) |
| **Component Architecture** | — | Shared Web Components, declarative child elements, and custom layer functions. | [Component Architecture](Component-Architecture) |

See [Studio and Guides](Studio-and-Guides) for interactive examples or return to [Home](Home).
