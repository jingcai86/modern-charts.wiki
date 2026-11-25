# Internationalization

All ten chart types share a framework-neutral i18n service. Import it from `modern-charts` or `modern-charts/core`, configure application defaults once, and override them for individual charts with `config.i18n`.

Try the [Internationalization Studio guide](https://jingcai86.github.io/modern-charts/#/guide/i18n) for live number, timezone, RTL, and accessibility examples.

## Defaults and resolution

| Setting | Default | Purpose |
| --- | --- | --- |
| `locale` | `en-US` | BCP 47 locale used by `Intl.NumberFormat` and `Intl.DateTimeFormat`, such as `de-DE`, `fr-FR`, or `ar-EG`. |
| `timeZone` | Runtime local timezone | Timezone for formatted dates. Use `UTC` or an explicit IANA timezone such as `Europe/Berlin` for reproducible output. |
| `direction` | `ltr` | Explicit `ltr` or `rtl` text and UI direction. |
| `messages` | English built-in messages | Partial `ChartMessages` overrides for chart UI and accessibility text. |

Per-chart settings override global settings. Missing message keys inherit global messages and then English defaults. Setting a locale selects formatting conventions; supply message overrides for translated text. Provide your own translated chart titles, series names, categories, and other data labels.

`configureI18n()` replaces the global overrides and refreshes connected charts. Call `configureI18n({})` to restore defaults. Invalid locale, timezone, or direction settings throw before replacing a valid global configuration.

## Application defaults and per-chart overrides

```js
import { configureI18n } from 'modern-charts/core';
import 'modern-charts/bar';

configureI18n({
  locale: 'de-DE',
  timeZone: 'Europe/Berlin',
  messages: {
    loading: 'Wird geladen…',
    empty: 'Keine Daten',
    zoomIn: 'Vergrößern',
    value: 'Wert',
    tableValue: 'Wert',
    ariaBarCategory: '{{label}} in {{category}}: {{value}}'
  }
});

const chart = document.createElement('mc-bar-chart');
chart.style.cssText = 'display:block;width:100%;height:360px';
chart.config = {
  indexBy: 'quarter',
  keys: ['Revenue'],
  data: [
    { quarter: 'Q1', Revenue: 1234.56 },
    { quarter: 'Q2', Revenue: 1580.5 }
  ]
};
document.body.appendChild(chart);

// Override this chart's formatting and direction; other charts keep the defaults above.
chart.config = {
  ...chart.config,
  i18n: { locale: 'ar-EG', direction: 'rtl', timeZone: 'UTC' }
};
```

The last assignment still inherits the configured global message overrides. Add `i18n.messages` to override individual messages for that chart. Explicit loading/empty text and custom label, tooltip, and ARIA callbacks retain precedence over built-in message templates.

## Formatters and custom layers

Use `chart.resolveI18n()` for an existing chart's resolved context or `createChartI18n()` for a formatter context that combines global defaults with explicit overrides:

```js
import { createChartI18n } from 'modern-charts/core';

const i18n = createChartI18n({ locale: 'de-DE', timeZone: 'UTC' });

i18n.formatNumber(1234.56); // 1.234,56
i18n.formatPercent(0.125, { maximumFractionDigits: 1 }); // 12,5 %
i18n.formatNumber(1234.56, { style: 'currency', currency: 'EUR' });
i18n.formatDate(new Date('2026-01-05T00:00:00Z'), {
  year: 'numeric', month: 'long', day: 'numeric'
});
i18n.message('legendItem', { label: 'Revenue' });
```

`formatPercent()` accepts a ratio: `0.25` means 25%. `formatNumber()` accepts standard `Intl.NumberFormatOptions`, including currency and explicit precision. `formatDate()` accepts `Intl.DateTimeFormatOptions` and uses the context's timezone unless overridden in those options. Exact spacing and localized output can vary with the runtime's locale data.

Custom rendering layers receive the same resolved context as built-in layers through `ctx.i18n`:

```js
const localizedSummary = {
  name: 'localized-summary',
  render(ctx) {
    const text = document.createElementNS('http://www.w3.org/2000/svg', 'text');
    text.setAttribute('x', '8');
    text.setAttribute('y', '18');
    text.setAttribute('fill', ctx.theme.textColor);
    text.textContent = ctx.i18n.formatNumber(1234.56, {
      style: 'currency', currency: 'EUR'
    });
    ctx.layerGroup.appendChild(text);
  }
};

chart.config = {
  ...chart.config,
  layers: [...chart.defaultLayers, localizedSummary]
};
```

The context exposes `formatNumber()`, `formatPercent()`, `formatDate()`, `message()`, and the resolved `locale`, `timeZone`, `direction`, and `messages`.

## Messages, accessibility, and RTL

Message templates use `{{name}}` placeholders. Built-in keys cover chart titles and descriptions, loading and empty states, tooltip values and totals, zoom controls, legend descriptions, marker annotations and thresholds, ARIA item labels and roles, and accessible data-table captions and headers. See the [source `ChartMessages` interface and English defaults](https://github.com/jingcai86/modern-charts/blob/main/src/core/i18n.ts) for the full key list and available template placeholders.

Set `direction: 'rtl'` explicitly for RTL text and UI. Labels, text anchors, and legends adapt to that direction. Numeric source data, scale order, and raw numeric event values keep their original meaning; changing direction does not reverse the chart's data or geometry. Supply localized strings and message templates alongside the direction setting.

In the Studio's **Attributes & Config → Common → Internationalization** controls, locale and timezone inputs validate before changing the chart. Incomplete values preserve the last valid configuration; clearing either input removes its per-chart override so it inherits the application default. The dedicated i18n guide uses local chart overrides, so its presets leave application-wide i18n defaults intact.

Continue with [Studio and Guides](Studio-and-Guides), [Component Architecture](Component-Architecture), or [AI Context](AI-Context). Return to [Home](Home).
