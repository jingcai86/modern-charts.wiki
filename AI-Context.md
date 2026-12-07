# AI Context

`modern-charts` includes machine-readable documentation for LLMs and coding agents in [`apps/context/`](https://github.com/jingcai86/modern-charts/tree/main/apps/context). The catalog describes chart selection, data shapes, imports, configuration fields, supported attributes, rendering layers, and examples for all 16 chart types (10 Stable + 6 Beta).

The library build copies these files into `dist/context/` for the npm package. The Studio build publishes them at the root of the [GitHub Pages site](https://jingcai86.github.io/modern-charts/).

## Reference catalog

| Reference | Repository source | Published reference |
| --- | --- | --- |
| Concise index and chart-selection matrix | [`llms.txt`](https://github.com/jingcai86/modern-charts/blob/main/apps/context/llms.txt) | [Live `llms.txt`](https://jingcai86.github.io/modern-charts/llms.txt) |
| Full single-file reference | [`llms-full.txt`](https://github.com/jingcai86/modern-charts/blob/main/apps/context/llms-full.txt) | [Live `llms-full.txt`](https://jingcai86.github.io/modern-charts/llms-full.txt) |
| Shared architecture and advanced capabilities | [`architecture.md`](https://github.com/jingcai86/modern-charts/blob/main/apps/context/architecture.md) | [Live architecture reference](https://jingcai86.github.io/modern-charts/architecture.md) |
| Per-chart specifications | [`charts/`](https://github.com/jingcai86/modern-charts/tree/main/apps/context/charts) | [Bar example](https://jingcai86.github.io/modern-charts/charts/bar.md), [line example](https://jingcai86.github.io/modern-charts/charts/line.md), [Sankey example](https://jingcai86.github.io/modern-charts/charts/sankey.md) |
| JSON schema catalog | [`charts.schema.json`](https://github.com/jingcai86/modern-charts/blob/main/apps/context/charts.schema.json) | [Live JSON schema](https://jingcai86.github.io/modern-charts/charts.schema.json) |

Per-chart documents cover the 10 Stable charts (`bar`, `line`, `pie`, `heatmap`, `radar`, `sunburst`, `sankey`, `scatter`, `treemap`, `gauge`) and 6 Beta charts (`candlestick`, `tree`, `funnel`, `chord`, `circle-packing`, `bump`).

## Recommended reading order

1. Start with `llms.txt` to choose the chart tag, import path, and data shape.
2. Read the relevant `charts/<chart>.md` specification for the exact configuration, attributes, layer names, and a minimal example.
3. Consult `architecture.md` for shared themes, scales, views, markers and thresholds, labels, custom layers, accessibility, internationalization, and progressive layer streaming.
4. Load `charts.schema.json` when using a structured catalog in tools or validators.
5. Use `llms-full.txt` when a single combined reference is more convenient than individual documents.

Match the documentation to the installed package version. The npm package includes its own snapshot in `node_modules/modern-charts/dist/context/`; repository `main` and the live site may reflect a different release.

## Package exports

The package exports the JSON catalog at `modern-charts/context/schema` and the remaining context files through `modern-charts/context/*`:

```js
// Bundlers with JSON module support can import the catalog directly.
import schema from 'modern-charts/context/schema';
```

For example, the published context paths include `modern-charts/context/llms.txt`, `modern-charts/context/llms-full.txt`, and `modern-charts/context/charts/bar.md`. These text and Markdown files are documentation assets; how to read or serve them depends on your runtime or bundler.

In each [Studio chart playground](Studio-and-Guides), **Copy AI Context** copies that chart's specification. If copying fails, the Studio opens the published specification in a separate tab.

## Keeping the catalog aligned

`npm run sync:context` reads each chart's implemented `defaultLayers` getter and synchronizes the corresponding layer list in `charts.schema.json`. CI runs this synchronization for all 16 chart entries and reports the result. This check specifically covers default layer lists; changes to configuration APIs, examples, and prose also require documentation review.

The references support the rendering APIs described in [Chart Components](Chart-Components), [Component Architecture](Component-Architecture), [Features](Features), and [Internationalization](Internationalization). See [Studio and Guides](Studio-and-Guides) for live examples, or return to [Home](Home).
