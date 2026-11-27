# modern-charts documentation

Reference material for the chart library and Studio. For installation, a working example, local builds, Docker, and contribution checks, start with the [repository README](https://github.com/jingcai86/modern-charts#readme).

[Live Studio](https://jingcai86.github.io/modern-charts/) · [npm package](https://www.npmjs.com/package/modern-charts) · [Source code](https://github.com/jingcai86/modern-charts)

![modern-charts](https://raw.githubusercontent.com/jingcai86/modern-charts/main/assets/banner.svg)

## Reference pages

| Page | Contents |
| --- | --- |
| [Features](Features) | Why D3 and Pretext, capability index, and a quick configuration example. |
| [Feature Bootstrapping](Feature-Bootstrapping) | Registration options and lazy chunks for `zoom`, `csvExport`, `selection`, `chartState`, and `tooltip`. |
| [Chart Components](Chart-Components) | The ten chart types, data shapes, default layers, package entry points, lazy loading, and SSR. |
| [Tooltips and Chart States](Tooltips-and-Chart-States) | Lazy `<mc-tooltip>`, custom `slot="tooltip"`, and `<mc-chart-state>` loading/empty transitions. |
| [Zoom, Selection and Export](Zoom-Selection-and-Export) | Opt-in viewport zoom/pan, single/multi item selection, and RFC 4180 CSV export. |
| [Animations and Dynamic Updates](Animations-and-Dynamic-Updates) | Keyed data transitions across all 10 charts, motion presets, layer streaming, and live updates. |
| [Themes, Patterns and Labels](Themes-Patterns-and-Labels) | Built-in palettes, light/dark appearance, `<mc-def>` patterns/gradients, `<mc-label>`, and `<mc-truncate>`. |
| [Component Architecture](Component-Architecture) | Shared Web Components, lazy feature modules, declarative child configuration, and custom layers. |
| [Architecture Limits](Architecture-Limits) | SVG rendering tradeoffs, chart composition, SSR, and options for workloads that need another renderer. |
| [AutoSize](AutoSize) | Responsive sizing, plot coordinates, and how each chart places its marks. |
| [Studio and Guides](Studio-and-Guides) | Lazy-loaded chart previews, persistent guide topic groups, playground controls, and all 18 guides. |
| [Internationalization](Internationalization) | Application defaults, per-chart locale and timezone settings, message templates, formatters, and RTL text. |
| [AI Context](AI-Context) | Machine-readable references, per-chart specifications, JSON catalog, package exports, and context sync. |

These pages describe the current source on `main`. The live Studio and installed npm release may be on different versions; use the context files bundled with your package when you need a version-matched reference.
