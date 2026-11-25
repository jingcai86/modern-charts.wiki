# Studio and Guides

The [live Studio](https://jingcai86.github.io/modern-charts/) provides a chart gallery, a dedicated playground for each of the ten chart types, and interactive documentation guides.

![Studio chart playground](https://raw.githubusercontent.com/jingcai86/modern-charts/main/assets/studio-playground.png)

## Gallery and navigation

The home route, [`#/`](https://jingcai86.github.io/modern-charts/#/), has two tabs:

- **Chart Types** contains ten SVG chart previews with interactions and animation disabled. Each card is a link named by its chart title. Select a card or focus it and press Enter to open the playground.
- **Guides & Resources** contains the interactive guides and the [AI Context (`llms.txt`) resource](https://jingcai86.github.io/modern-charts/llms.txt).

The Studio remembers the selected home tab. Detail and guide pages also provide a navigation dropdown to switch pages.

### Automatic lazy loading

Studio loads each chart module when its gallery card approaches the viewport. A direct playground visit loads the selected chart on demand. The preview and playground reuse the same registration, and Studio yields between preview renders. Guide code loads when you first open a guide. Studio includes its styles in the initial HTML.

In your own app, choose when to start loading a chart by dynamically importing its package entry point. [Lazy-load a chart in your app](Chart-Components#lazy-load-a-chart-in-your-app).

## Theme and Appearance

The two independent selectors at the top right of the header control:

| Selector | Options | Effect |
| --- | --- | --- |
| **Theme** | Shadcn, Material, Bootstrap, Ant Design, Neutral | The default chart color palette. Each built-in palette contains twenty colors; Neutral begins with mid gray (`#737373`). |
| **Appearance** | System, Light, Dark | Light or dark chart and Studio surfaces. System follows the operating system preference. |

Both preferences are saved separately and synchronized across Studio tabs. Theme changes apply to gallery and chart playground configurations and to guide examples that inherit the selected palette. Explicit colors, custom themes, and instructional guide examples can override the default. The header links directly to the [Themes & Palettes guide](https://jingcai86.github.io/modern-charts/#/guide/themes).

The default Line and Bar examples show series in the selected palette, including Neutral. Their threshold markers can still highlight matching values. Studio's Heatmap defaults to `colorScheme: 'theme'` so its cells and color legend follow the active palette. Select a named scheme such as `viridis` for a fixed ramp.

The selectors use matching branded styling, with enhanced native select pickers where the browser supports customizable selects and a styled fallback elsewhere.

## Chart playgrounds

Open a chart at `#/chart/:id`, such as the [bar playground](https://jingcai86.github.io/modern-charts/#/chart/bar). Each page has four sections:

1. **Live Chart Stage** displays the interactive chart, layer toggle chips, **Stream AI Layers**, and **Replay Animation**. Streaming reveals the chart's rendering layers step by step.
2. **Attributes & Config** exposes chart-specific options and shared capabilities in collapsible categories. The **All**, **Chart-specific**, and **Common** filters combine with text search. **Expand All** and **Minimize All** affect the currently visible categories. Search also matches property descriptions and opens matching categories; clearing it restores their previous disclosure state.
3. **Web Component HTML Markup** edits the chart tag's supported attributes and its `chart.config` object, including `data`. Controls and markup synchronize with the live chart. **Randomize Data**, **Copy AI Context**, and **Reset Default** provide common actions. An incomplete or malformed config shows **Waiting for valid chart.config** feedback while preserving the last valid chart. Existing callback functions are represented by `[Function]` placeholders and preserved by the editor; it parses configuration literals rather than executing arbitrary JavaScript.
4. **Live Unified Event Inspector**, beside the markup editor, shows the latest event and a recent event stream. It records `click`, `mouseenter`, and `focus` across data items, axes, legends, markers, titles, and empty canvas. Use **Clear** to reset the log.

Each of the four section headings has an info icon (`ⓘ`). Hover, focus, or click it to read the section help; press Escape to dismiss it. Attribute rows keep their property paths, supported HTML attribute badges, and current control values compact. Hover a property path to read its description.

Playground configurations persist while navigating between Studio routes in the current session. **Reset Default** restores that chart's defaults using the current global Theme and Appearance preferences.

## Interactive guides

The guides combine explanations, live chart examples, and editable configuration, CSS, or supported HTML examples where applicable. Reference code snippets have Copy controls.

| Guide | Topics |
| --- | --- |
| [Custom Layers](https://jingcai86.github.io/modern-charts/#/guide/custom-layers) | Ordered `config.layers` pipelines; inline render functions; named layers; declarative custom layers; `ctx.thresholds`. |
| [Themes & Palettes](https://jingcai86.github.io/modern-charts/#/guide/themes) | Five built-in palettes; independent appearance; `generateColorPalette()` and directional `generateGradientPalette()`; custom brand tokens. |
| [Working with D3](https://jingcai86.github.io/modern-charts/#/guide/d3) | `ctx.d3`, computed scales, SVG generators, statistical overlays, and custom layers. |
| [Custom Labels](https://jingcai86.github.io/modern-charts/#/guide/custom-labels) | Universal `<mc-label>` formatters, Pretext measurement and wrapping, SVG and `<foreignObject>` rendering, icons, badges, and `labelRenderer`. |
| [Unified Tooltips](https://jingcai86.github.io/modern-charts/#/guide/tooltips) | Reusable `<mc-tooltip>`; custom formatter and HTML/DOM renderers; item-anchored and pointer-following positioning, keyboard focus, and styling. |
| [Label Truncation & Overflow](https://jingcai86.github.io/modern-charts/#/guide/truncation) | `<mc-truncate>`; Pretext measurement; ellipsis truncation and wrapping; character caps; text rotation; full-text overflow tooltips. |
| [Events & Interactions](https://jingcai86.github.io/modern-charts/#/guide/events) | `chart.on()` and composed custom DOM events across items, axes, legends, markers, titles, zoom controls, and canvas. |
| [Accessibility, ARIA & Static Charts](https://jingcai86.github.io/modern-charts/#/guide/accessibility) | Keyboard navigation, screen-reader labels, live announcements, hidden data-table fallback, reduced motion, and `isInteractive` / `isFocusable`. |
| [Server-Side Rendering](https://jingcai86.github.io/modern-charts/#/guide/ssr) | Server-rendered chart hosts and data tables, browser initialization, and plain HTML and Next.js examples. |
| [Internationalization (i18n)](https://jingcai86.github.io/modern-charts/#/guide/i18n) | Locale-aware numbers, percentages, currency and dates; timezones; translated messages and ARIA; RTL labels and legends. |
| [Dynamic Updates & Streaming](https://jingcai86.github.io/modern-charts/#/guide/dynamic-updates) | Sliding-window data updates, `chart.data`, batched `setConfig()`, randomize/add/remove actions, resizing, and framework integration snippets. |
| [Loading & Empty States](https://jingcai86.github.io/modern-charts/#/guide/chart-state) | Shared `<mc-chart-state>` overlays, automatic empty detection, loading and empty slots, CSS `::part()` hooks, and `mc-state-change`. |
| [Patterns & Gradients](https://jingcai86.github.io/modern-charts/#/guide/patterns) | Chart-scoped SVG fills; dots, lines, squares, crosshatch, and custom patterns; directional gradients; `<mc-def>` and threshold-split fills. |

For responsive container measurements, margins, and plot coordinates, see the [AutoSize reference](AutoSize).

See [Chart Components](Chart-Components) for chart capabilities, [Component Architecture](Component-Architecture) for shared layers, [Internationalization](Internationalization) for the i18n API, and [AI Context](AI-Context) for coding-agent references. Return to [Home](Home) or [Features](Features).
