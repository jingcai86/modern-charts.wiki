# modern-charts documentation

Reference material for the chart library and Studio. For installation, a working example, local builds, Docker, and contribution checks, start with the [repository README](https://github.com/jingcai86/modern-charts#readme).

[Live Studio](https://jingcai86.github.io/modern-charts/) · [npm package](https://www.npmjs.com/package/modern-charts) · [Source code](https://github.com/jingcai86/modern-charts)

![modern-charts](https://raw.githubusercontent.com/jingcai86/modern-charts/main/assets/banner.svg)

## Reference pages

| Page | Contents |
| --- | --- |
| [Features](Features) | Why D3 and Pretext, and a quick index of all library capabilities. |
| [Feature Bootstrapping](Feature-Bootstrapping) | Registration options and lazy chunks for `zoom`, `csvExport`, `selection`, `chartState`, and `tooltip`. |
| [Chart Components](Chart-Components) | All 16 chart types (10 Stable + 6 Beta), data shapes, default layers, package entry points, lazy loading, and SSR. |
| [Tooltips](Tooltips) | Lazy `<mc-tooltip>`, custom `slot="tooltip"`, and item vs. legend tooltip lifecycles. |
| [Loading and Empty States](Loading-and-Empty-States) | Lazy `<mc-chart-state>` overlay, smooth transitions, custom `loading`/`empty` slots, and `mc-state-change`. |
| [Viewport Zoom and Pan](Viewport-Zoom-and-Pan) | Opt-in viewport zoom, pan, brush, range slider, custom toolbar slots, and `chart.toggleZoom()`. |
| [Item Selection](Item-Selection) | Opt-in single and multi item selection across all 16 charts with pointer and keyboard support. |
| [CSV Data Export](CSV-Data-Export) | Opt-in RFC 4180 CSV export (`toCsv()`, `exportCsv()`), custom columns, formatters, and `mc-export`. |
| [Animations and Dynamic Updates](Animations-and-Dynamic-Updates) | Keyed data transitions across all 16 charts, motion presets, layer streaming, and live updates. |
| [Themes, Patterns and Labels](Themes-Patterns-and-Labels) | Built-in palettes, light/dark appearance, `<mc-def>` patterns/gradients, `<mc-label>`, and `<mc-truncate>`. |
| [Markers, Events and Accessibility](Markers-Events-and-Accessibility) | Threshold markers, unified `chart.on()` events, W3C ARIA, keyboard navigation, and static charts. |
| [Component Architecture](Component-Architecture) | Shared Web Components, lazy feature modules, declarative child configuration, and custom layers. |
| [Architecture Limits](Architecture-Limits) | SVG rendering tradeoffs, chart composition, SSR, and options for workloads that need another renderer. |
| [AutoSize](AutoSize) | Responsive sizing, plot coordinates, and how each chart places its marks. |
| [Studio and Guides](Studio-and-Guides) | Lazy-loaded chart previews, persistent guide topic groups, playground controls, and all 18 guides. |
| [Internationalization](Internationalization) | Application defaults, per-chart locale and timezone settings, message templates, formatters, and RTL text. |
| [AI Context](AI-Context) | Machine-readable references, per-chart specifications, JSON catalog, package exports, and context sync. |
