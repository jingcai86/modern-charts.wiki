# CSV Data Export

RFC 4180 CSV serialization and browser download across all ten chart types is loaded on demand when `features.csvExport: true` is enabled at registration (`default: false`).

![RFC 4180 CSV data export pipeline](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/csv-export-flow.svg)

## Serialize or download CSV

```js
import { registerBarChart } from 'modern-charts/bar';

await registerBarChart({ features: { csvExport: true } });

const chart = document.querySelector('mc-bar-chart');

// Return RFC 4180 CSV string without downloading
const csv = chart.toCsv({
  filename: 'quarterly-spend.csv',
  includeHeaders: true
});

// Trigger browser file download and dispatch cancelable 'mc-export' event
chart.exportCsv({ filename: 'quarterly-spend.csv' });
```

## Custom columns, formatters, and handlers

Configure defaults on `chart.config.csvExport` (or `chart.config.export`) or pass options per call:

- `columns` & `headers`: Select, reorder, or rename exported columns.
- `delimiter` & `lineEnding`: Defaults to `","` and `"\r\n"`; set `bom: true` for Excel UTF-8 compatibility.
- `formatValue(value, context)`: Format numeric, date, or null values before escaping.
- `serializer(payloadContext)`: Supply a custom CSV builder.
- `handler(payload)`: Intercept the export payload; calling `event.preventDefault()` on `mc-export` also suppresses the browser download.

See the [Customizable CSV Data Export guide](https://jingcai86.github.io/modern-charts/#/guide/csv-export).

[Home](Home) · [Features](Features) · [Feature Bootstrapping](Feature-Bootstrapping) · [Viewport Zoom and Pan](Viewport-Zoom-and-Pan) · [Item Selection](Item-Selection)
