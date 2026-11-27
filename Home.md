# modern-charts documentation

Reference material for the chart library and Studio. For installation, a working example, local builds, Docker, and contribution checks, start with the [repository README](https://github.com/jingcai86/modern-charts#readme).

[Live Studio](https://jingcai86.github.io/modern-charts/) · [npm package](https://www.npmjs.com/package/modern-charts) · [Source code](https://github.com/jingcai86/modern-charts)

![modern-charts](https://raw.githubusercontent.com/jingcai86/modern-charts/main/assets/banner.svg)

## Reference pages

| Page | Contents |
| --- | --- |
| [Features](Features) | Feature bootstrapping, configuration, scales, zoom, item selection, CSV export, markers, legends, palettes, typography, tooltips, state overlays, animation, accessibility, and an extended configuration example. |
| [Chart Components](Chart-Components) | The ten chart types, data shapes, default layers, package entry points, feature bootstrapping, lazy loading, and server-rendered apps. |
| [Component Architecture](Component-Architecture) | Shared Web Components, lazy feature chunks, custom slots (`slot="tooltip"`, `slot="loading"`, `slot="empty"`), declarative child configuration, managed layers, and custom rendering. |
| [Architecture Limits](Architecture-Limits) | SVG rendering tradeoffs, chart composition, SSR, and options for workloads that need another renderer. |
| [AutoSize](AutoSize) | Responsive sizing, plot coordinates, and how each chart places its marks. |
| [Studio and Guides](Studio-and-Guides) | Lazy-loaded chart previews, persistent guide topic groups, Theme and Appearance, playground controls, sandboxed callback execution, and all eighteen interactive guides. |
| [Internationalization](Internationalization) | Application defaults, per-chart locale and timezone settings, message templates, formatters, and RTL text. |
| [AI Context](AI-Context) | Machine-readable references, per-chart specifications, JSON catalog, package exports, and context synchronization. |

These pages describe the current source on `main`. The live Studio and installed npm release may be on different versions; use the context files bundled with your package when you need a version-matched reference.
