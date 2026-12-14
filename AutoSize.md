# AutoSize

`autoSize` controls two things across all 18 chart types:

1. **Dynamic 4-side & Pretext layout (`autoSize: true`)**: observes container resizes (`ResizeObserver`), owns all four margin sides automatically (ignoring user-specified `margin`), and runs a zero-DOM Pretext pre-measurement pass so wrapped multi-row (`top`/`bottom`) and multi-column (`left`/`right`) legends **and** rotated or wrapped Cartesian X-axis tick labels automatically expand or release margins before painting.
2. **Frozen layout snapshot (`autoSize: false`)**: locks outer dimensions, all four margin sides, inner plot size, and plot origin (`#frozenLayout`) so container CSS resizes, legend position changes, legend wrapping, legend visibility toggles, label overflow changes, titles, view controls, and layer toggles **never move or resize the plot** unless explicit `width`, `height`, or `margin` overrides are supplied.

---

## 1. Container resize · dynamic auto-margins vs. frozen scale

Follow a grouped bar chart with three regional sales series across Q1 and Q2 — with **no hardcoded `margin`** — as its container narrows from `600 × 320 px` to `360 × 320 px`.

![Before resizing: grouped bar chart at 600 by 320 px with automatic margins 20/24/72/52, a 524 by 228 plot, and one legend row.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-before.svg?v=4side-freeze)

| After resizing · `autoSize: true` | After resizing · `autoSize: false` |
| --- | --- |
| ![After resizing to 360 by 320 with AutoSize on: Pretext measures 2 legend rows, bottom margin expands 72 to 94 px, plot adapts to 284 by 206, bars narrow to 36.5 px.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-on.svg?v=4side-freeze) | ![After resizing to 360 by 320 with AutoSize off: frozen 600 by 320 viewBox scales uniformly to 60% with 64 px letterbox gaps.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-off.svg?v=4side-freeze) |
| ![Animated width slider resizing 600 to 360 px with AutoSize on showing dynamic margin.bottom expansion from 72 to 94 px at the wrap breakpoint.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-resize-on.gif?v=4side-freeze) | ![Animated width slider resizing 600 to 360 px with AutoSize off showing frozen 600 by 320 viewBox scaled down to 60%.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-resize-off.gif?v=4side-freeze) |

| State | CSS box | SVG `viewBox` | Auto margins (`T/R/B/L`) | Plot dimensions | Legend rows |
| --- | --- | --- | --- | --- | --- |
| Before resize (either mode) | 600 × 320 | `0 0 600 320` | `20 / 24 / 72 / 52` | 524 × 228 | 1 |
| After resize, `autoSize: true` | 360 × 320 | `0 0 360 320` | `20 / 24 / 94 / 52` | 284 × 206 | 2 |
| After resize, `autoSize: false` | 360 × 320 | `0 0 600 320` | `20 / 24 / 72 / 52` (frozen) | 524 × 228 | 1 |

With `autoSize: true`, narrowing past `456 px` wraps the third legend entry onto row 2; Pretext measures the taller `60 px` legend box before drawing and expands `margin.bottom` from `72` to `94 px` in a single refinement pass — so you no longer need to hardcode worst-case margins. With `autoSize: false`, the frozen `600 × 320` `viewBox` scales uniformly to `60%` (`360 × 192 px`) with `64 px` of empty letterbox space above and below. Call `chart.resize()` to re-measure explicitly in either mode.

---

## 2. Config & legend changes · why nothing moves when `autoSize: false`

`autoSize` governs more than `ResizeObserver`. Follow a **fixed `520 × 300 px` donut chart** across five live configuration changes (`legend.wrap`, `legend.enabled`, `legend.position`, and `title`):

| `autoSize: true` · Dynamic 4-side reflow | `autoSize: false` · Frozen snapshot (0 px drift) |
| --- | --- |
| ![Animated comparison on a fixed 520 by 300 donut chart with autoSize enabled reflowing margins, radius, and center across 5 legend and title changes.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-config-on.gif?v=4side-freeze) | ![Animated comparison on a fixed 520 by 300 donut chart with autoSize disabled keeping margins 20/80/74/80, radius 87 px, and center (260, 123) locked across all 5 changes.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-config-off.gif?v=4side-freeze) |
| ![Four static states of the 520 by 300 donut chart with autoSize enabled.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-config-on.svg?v=4side-freeze) | ![Four static states of the 520 by 300 donut chart with autoSize disabled.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-config-off.svg?v=4side-freeze) |

### Exact 5-state donut geometry (`520 × 300 px`)

| Config change | `autoSize: true` (Dynamic reflow) | `autoSize: false` (Frozen `#frozenLayout`) |
| --- | --- | --- |
| **1. Start:** `bottom`, `wrap: true` | Margins `20/80/74/80` · Plot `360×206` · R **87 px** · Center `(260, 123)` · 2 rows at `y=212` | Snapshot locked: `20/80/74/80` · Plot `360×206` · R **87 px** · Center `(260, 123)` · 2 rows at `y=212` |
| **2. `legend.wrap: false`** | `bottom: 74 → 52` · Plot `360×228` · R **98 px** (+11) · Center `(260, 134)` · Track moves to `y=234` | Locked: `20/80/74/80` · R **87 px** · Center `(260, 123)` · 1 row stays anchored at **`y=212`** |
| **3. `legend.enabled: false`** | `bottom: 74 → 20` · Plot `360×260` · R **114 px** (+27) · Center `(260, 150)` | Locked: `20/80/74/80` · R **87 px** · Center `(260, 123)` · Legend hides in place |
| **4. `legend.position: 'right'`** | `bottom → 20`, `right: 80 → 212` · Plot `228×260` · R **98 px** · Center shifts left `(194, 150)` | Locked: `20/80/74/80` · R **87 px** · Center stays **`(260, 123)`** · Legend renders in-bounds at right edge (`x=308`) |
| **5. `title` + `position: 'top'`** | `top: 20 → 100` (36 title + 60 legend + 4 gap) · Plot `360×180` · R **74 px** · Center `(260, 190)` | Locked: `20/80/74/80` · R **87 px** · Center stays **`(260, 123)`** · Title & legend render inside top bounds |

### Complete trigger-by-trigger comparison matrix

| Trigger / Change | `autoSize: true` | `autoSize: false` |
| --- | --- | --- |
| **Container CSS resize** | `ResizeObserver` re-runs the full pipeline when resolved width or height changes. | Observer disconnected; browser uniformly scales the saved `viewBox` (even after subsequent `setConfig()` redraws). |
| **Switching `autoSize`** | `false → true` clears `#frozenLayout` and recalculates all 4 sides cleanly (ignoring any user `margin`). In Studio, manual margin sliders disable while `autoSize` is on and display the live resolved margins. | `true → false` snapshots the exact current layout into `#frozenLayout` — zero jump on toggle; explicit `margin` now applies. |
| **`legend.wrap` (`true ↔ false`)** | Pretext pre-measures wrapped rows/columns and refines the legend side's margin in 1 pass, resizing the plot and moving the track. | Skips margin reflow. Wrapping changes only the legend's own height/width — **the legend's anchor and the plot never move**. |
| **`legend.enabled` / `legend: false` / `legends` layer** | Hiding releases legend margin back to base/axis clearance so the plot grows; showing reserves it again. | Hides or shows the legend in place; margins and plot size stay frozen. |
| **`legend.position` (twelve perimeter positions)** | Releases the old side and reserves the new side outside axes, markers, and titles (including heatmap color legends and multi-series gauges). Moving between slots on the same side keeps the plot in place. | Renders the legend at the requested edge inside SVG bounds (with full legible column width when the side's frozen margin wasn't expanded) while keeping the plot/pie completely stationary. |
| **`legend.padding` / `fontSize` / `maxItemWidth` / `align`** | Re-measures via Pretext and adjusts the legend side's margin automatically. | Updates legend styling in place; margins and plot stay frozen. |
| **Rotated / wrapped X-axis ticks (`labelOverflow`)** | Pretext pre-measures Cartesian X-axis ticks (`__measureAxesOnly`) and expands bottom/top clearance, rotated left/right overhang, `xTitle`, and bottom/top legends (including heatmap color legends) with safe caps (`≤ 48%` height, `≤ 25%` width). Default single-line `truncate` ticks remain unchanged. | Keeps frozen margins unchanged; long wrapped or rotated X ticks can clip unless explicit `margin` overrides are supplied. |
| **Chart `title`** | Reserves a top outer title band (`getChartTitleBand`) anchored via `getChartTitleY` above top axes and top legends. | Renders or hides the title in place without changing `margin.top` or moving the plot. |
| **Floating `view.showControls`** | Reserves `38 px` bottom clearance on edge-filling charts (`tree`, `treemap`, `sankey`, `funnel`) when no bottom axis or bottom legend already covers it. | Toggles controls in place; `margin.bottom` stays frozen. |
| **Narrow containers (`< 420 px`)** | Compacts default horizontal margins to ≤ `44%` of width and scales `legendInnerClearance` proportionally. | No automatic compaction; frozen margins stay untouched. |
| **Explicit `width`, `height`, `margin`, or `chart.resize()`** | Explicit `width`/`height` and `chart.resize()` still apply; **`margin` is ignored** because `autoSize` owns all four margin sides. | **Always apply.** Explicit `width`/`height`/`margin`, `chart.resize()`, and chart-specific plot-space deltas (such as bar `outerLabels.padding`) update the locked box. Removing an explicit margin side restores its frozen `baselineMargin`. |

---

## 3. Rotated & wrapped X-axis ticks · Pretext tick clearance

Long category names using `wrap`, `rotate`, `both`, or `rotate-wrap-truncate` need more vertical (and, when rotated, horizontal) clearance than single-line truncated ticks. With `autoSize: true`, `MCBaseChart` runs a zero-DOM Pretext dry-run across Cartesian X-axis ticks (`__measureAxesOnly = true`) before painting so rotated and multi-line X ticks, `xTitle`, and bottom/top legends (including heatmap color legends) fit inside the SVG with **zero manual `margin`**.

| `autoSize: true` · Tick-aware margins (`0 px` clip) | `autoSize: false` · Frozen `margin.bottom: 34` (clips ticks) |
| --- | --- |
| ![Animated comparison on a 520 by 266 bar chart with autoSize enabled cycling through truncate, wrap, rotate -45 degrees, and both, expanding bottom margin from 34 to 63, 126, and 86 px with 0 px clipping.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-ticks-on.gif?v=tick-clearance) | ![Animated comparison on a 520 by 266 bar chart with autoSize disabled keeping bottom margin locked at 34 px and clipping wrapped ticks by 21 px, rotated ticks by 83 px, and rotated-truncated ticks by 43 px.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-ticks-off.gif?v=tick-clearance) |

### Exact 4-strategy geometry (`520 × 266 px` bar chart)

| Overflow strategy (`maxWidth: 82`) | `autoSize: true` (Pretext tick clearance) | `autoSize: false` (Frozen `margin.bottom: 34`) |
| --- | --- | --- |
| **`truncate`** (default) | Margins `20/24/34/52` · Plot `444×212` · **0 px clip** (unchanged) | Margins `20/24/34/52` · Plot `444×212` · 0 px clip |
| **`wrap`** (`maxLines: 3`) | `bottom: 34 → 63` · Plot `444×183` · **0 px clip** | Locked `20/24/34/52` · Plot `444×212` · clipped **20–21 px** |
| **`rotate`** (`maxRotation: -45`) | `bottom: 34 → 126` · Plot `444×120` · **0 px clip** | Locked `20/24/34/52` · Plot `444×212` · clipped **83 px** |
| **`both`** (rotate + truncate) | `bottom: 34 → 86` · Plot `444×160` · **0 px clip** | Locked `20/24/34/52` · Plot `444×212` · clipped **43 px** |

- **Top & bottom X-axes**: works for `xScale.position: 'bottom'`, `'top'`, and `'both'`, automatically clearing `xTitle` and bottom/top legends (both categorical legends and heatmap color legends).
- **Horizontal overhang**: when rotated edge ticks tilt past `x = 0` (`maxRotation < 0`) or `x = innerWidth` (`maxRotation > 0`), `margin.left` / `margin.right` expand automatically so the first and last tick labels stay inside the SVG.
- **Safe caps**: measured vertical X-axis clearance caps at `48%` of chart height (`32%` per side when `xScale.position: 'both'`), and rotated horizontal overhang caps at `25%` of chart width so the inner plot never collapses on short containers.

---

## 4. Decision flow & unified 8-step layout pipeline

| 1. Dynamic layout vs. frozen snapshot | 2. Unified 4-side & Pretext layout pipeline |
| --- | --- |
| ![Decision flow routing container resizes and config updates through autoSize true versus resolveFrozenChartLayout.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-flow-trigger.svg?v=tick-clearance) | ![Eight-step unified layout pipeline with Pretext measurement-only legend and X-axis tick pass, up to 2-pass refinement, frozenLayout snapshot, and track-anchored rendering.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-flow-steps.svg?v=tick-clearance) |

On the first plottable render (and whenever `chart.resize()` is called), `MCBaseChart` runs the full 8-step pipeline and snapshots `{ width, height, margin, baselineMargin, baseMargin, legendInnerClearance, explicitSides }` into `#frozenLayout`:

1. **Resolve outer size** — independent width/height resolution (`config → HTML attr → host → parent → fallback`), rounded and clamped to ≥ `160 × 140`.
2. **Resolve 4-side margins** — starts from chart base defaults when `autoSize: true` (ignoring user `margin`), or merges explicit `config.margin` / `margin` attribute when `autoSize: false`; then stacks active Cartesian axes, Pretext-measured outside marker annotations, top outer title band, 4-side legend baseline, floating view controls, and `< 420 px` horizontal compaction.
3. **Set `viewBox` & plot origin** — sets `viewBox="0 0 width height"`, translates `rootGroup` by `(margin.left, margin.top)`, and clamps `innerWidth` / `innerHeight` to ≥ `40 px`.
4. **Build chart model, scales & markers** — runs `prepareContext()` so scales, bars, radii, and markers are ready.
5. **Pre-render Pretext measurement (`autoSize: true` only)** — runs the built-in `legends` layer (`__measureLegendOnly = true`) and Cartesian `axes` layer (`__measureAxesOnly = true`) in measurement-only mode (zero DOM writes) to obtain exact wrapped legend `boxWidth`/`boxHeight` and rotated/wrapped X-axis tick clearances.
6. **Margin refinement (≤ 2 pure-JS passes)** — feeds measured legend and X-axis clearances back into `resolveChartLayout()`. If any margin changed, updates `rootGroup` and `innerWidth`/`innerHeight` and rebuilds scales/models; if `innerWidth` also shifted (e.g. side legend or rotated horizontal overhang), runs one final re-check pass so margins and scales converge cleanly.
7. **Snapshot `#frozenLayout`** — locks the resolved outer size, 4 margins, and `legendInnerClearance` so turning `autoSize` off (or keeping it off) never jumps or drifts.
8. **Draw layers & direct track-anchored legend** — renders chart layers, positions `xTitle` and legends cleanly outside expanded X-axis ticks, and anchors legends directly to their margin track (or inside SVG bounds if margins are frozen).

---

## 5. Step-by-step math & legend anchoring rules

| Auto-resolved geometry (`360 × 320`) | 1-pass convergence, direct anchoring & radial bottleneck |
| --- | --- |
| ![Annotated 360 by 320 SVG of the grouped bar chart with automatic margins 20/24/94/52, a 284 by 206 plot at (52, 20), and two legend rows anchored at SVG y = 252.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-anatomy-plot.svg?v=4side-freeze) | ![Three layout guarantees: 1-pass Pretext convergence, direct track anchoring without wrap drift, and radial min(innerWidth, innerHeight) sizing.](https://raw.githubusercontent.com/wiki/jingcai86/modern-charts/images/auto-size-anatomy-legend.svg?v=4side-freeze) |

1. **Pass-1 4-side margins (`360 × 320`)**: Base defaults (`20/24/20/24`) + active axes (`left: 52`, `legendInnerClearance.bottom: 26`) + 1-row legend baseline (`26 + 38 + 8 = 72`) produce pass-1 plot width `360 − 52 − 24 = 284 px`. Narrow compaction (`width < 420`) checks `52 + 24 = 76 ≤ floor(360 × 0.44) = 158`, so horizontal margins stay intact.
2. **Pretext dry-run packing**: Subtracting default horizontal legend padding (`12 + 12`) leaves `260 px` usable width. With Arial 12 px + 10 px swatch + 5 px gap, the three entries measure `127`, `89`, and `112 px` (`itemGap: 14`, `rowGap: 8`):
   - At `600 px` (`500 px` usable): `127 + 14 + 89 + 14 + 112 = 356 ≤ 500` → **1 row** (`boxHeight = 36`, baseline `38` → `margin.bottom = 72`).
   - At `360 px` (`260 px` usable): Row 1 fits `127 + 14 + 89 = 230 ≤ 260`; `Asia Pacific Sales` (`112 px`) wraps to Row 2 → **`boxHeight = 16 + 8 + 16 + 8 + 12 = 60 px`**.
3. **Why refinement converges in 1 exact pass**: Expanding `margin.bottom` (`72 → 26 + 60 + 8 = 94 px`) changes `innerHeight` (`228 → 206 px`) while leaving `innerWidth` (`284 px`) completely unchanged — so horizontal row breaks cannot shift again. Symmetrically, expanding `margin.left`/`right` for a multi-column vertical legend changes `innerWidth` while leaving `innerHeight` (the vertical column wrap height) unchanged.
4. **Bar geometry**: Across `innerWidth = 284` with `padding: 0.2`, `step = 284 ÷ 2 = 142`, `band = 113.6`, and bar width `(113.6 − 4) ÷ 3 = 36.5 px` (down from `68.5 px` at `600 px`). Y maps `[0, 100]` onto `[206, 0]`.
5. **Direct 4-side track anchoring (zero wrap drift)**: Legends never add a `(slotSize − boxSize) / 2` centering offset. Each side anchors directly to its margin track (`bottom`: `innerHeight + innerClearance.bottom`, `top`: `-margin.top + titleBandHeight`, `right`: `innerWidth + innerClearance.right`, `left`: `-margin.left + 4`). Toggling `legend.wrap` changes only the legend's own height/width, **never its own anchor**; only `autoSize` margin reflow moves the track.
6. **Radial chart bottleneck (`min(innerWidth, innerHeight)`)**: Pie, Sunburst, Radar, Chord, and Radial Bar derive `outerRadius` from `Math.min(innerWidth, innerHeight)`. On a **landscape** box (`innerWidth > innerHeight`), top/bottom legend wrapping or hiding changes `innerHeight` and directly grows or shrinks `outerRadius`. On a **portrait** box (`innerWidth < innerHeight`), `innerWidth` caps the radius — so bottom legend changes shift vertical center `cy`, while `left`/`right` legends change `innerWidth` and directly resize the radius.

| Quarter | Series | Value | `600 × 320` plot `(x, y, w, h)` | `360 × 320` plot (`autoSize: true`) |
| --- | --- | ---: | --- | --- |
| Q1 | North America Sales | 50 | `(26.2, 114, 68.5, 114)` | `(14.2, 103, 36.5, 103)` |
| Q1 | Europe Sales | 25 | `(96.7, 171, 68.5, 57)` | `(52.7, 154.5, 36.5, 51.5)` |
| Q1 | Asia Pacific Sales | 75 | `(167.3, 57, 68.5, 171)` | `(91.3, 51.5, 36.5, 154.5)` |
| Q2 | North America Sales | 75 | `(288.2, 57, 68.5, 171)` | `(156.2, 51.5, 36.5, 154.5)` |
| Q2 | Europe Sales | 50 | `(358.7, 114, 68.5, 114)` | `(194.7, 103, 36.5, 103)` |
| Q2 | Asia Pacific Sales | 100 | `(429.3, 0, 68.5, 228)` | `(233.3, 0, 36.5, 206)` |

---

## 6. Try the examples

### Responsive bar chart (zero hardcoded margins)

```html
<button type="button" id="narrow-sales">Switch between 600 px and 360 px</button>
<div id="sales-frame" style="width: 600px; height: 320px;">
  <mc-bar-chart id="sales"></mc-bar-chart>
</div>

<script type="module">
  import 'modern-charts/bar';

  const frame = document.querySelector('#sales-frame');
  const chart = document.querySelector('#sales');
  const keys = ['North America Sales', 'Europe Sales', 'Asia Pacific Sales'];

  // No hardcoded margin: autoSize expands margin.bottom from 72 to 94 px at 360 px.
  // Change autoSize to false to compare with the frozen snapshot behavior.
  chart.setConfig({
    autoSize: true,
    indexBy: 'quarter',
    keys,
    data: [
      { quarter: 'Q1', [keys[0]]: 50, [keys[1]]: 25, [keys[2]]: 75 },
      { quarter: 'Q2', [keys[0]]: 75, [keys[1]]: 50, [keys[2]]: 100 }
    ],
    groupMode: 'grouped',
    layout: 'vertical',
    padding: 0.2,
    innerPadding: 2,
    theme: { fontFamily: 'Arial' },
    colors: ['#2563eb', '#10b981', '#f59e0b'],
    yScale: { type: 'linear', min: 0, max: 100, nice: false, tickCount: 2 },
    layers: ['axes', 'bars', 'legends'],
    enableLabels: false,
    outerLabels: false,
    legend: { position: 'bottom', wrap: true, fontSize: 12 },
    animate: false
  });

  document.querySelector('#narrow-sales').addEventListener('click', () => {
    frame.style.width = frame.style.width === '600px' ? '360px' : '600px';
  });
</script>
```

### Fixed-box donut chart (freezing vs. reflowing legend changes)

```html
<div style="width: 520px; height: 300px;">
  <mc-pie-chart id="region-donut"></mc-pie-chart>
</div>

<script type="module">
  import 'modern-charts/pie';

  const chart = document.querySelector('#region-donut');
  chart.setConfig({
    autoSize: true,
    innerRadius: 0.54,
    data: [
      { id: 'North America', value: 420 },
      { id: 'Europe West', value: 310 },
      { id: 'Asia Pacific', value: 245 },
      { id: 'Latin America', value: 185 },
      { id: 'Middle East', value: 140 }
    ],
    legend: { position: 'bottom', wrap: true, enabled: true, fontSize: 12 },
    enableArcLabels: false,
    enableArcLinkLabels: false,
    animate: false
  });

  // Turning autoSize off locks margins (20/80/74/80), outerRadius (87 px),
  // and center (260, 123). Moving the legend right keeps the donut stationary:
  // chart.setConfig({ ...chart.config, autoSize: false, legend: { position: 'right' } });
</script>
```

### Rotated & wrapped X-axis ticks (zero manual margin)

```html
<div style="width: 520px; height: 266px;">
  <mc-bar-chart id="dept-spend"></mc-bar-chart>
</div>

<script type="module">
  import 'modern-charts/bar';

  const chart = document.querySelector('#dept-spend');
  // No manual margin needed: autoSize measures rotated/wrapped X-axis ticks with
  // Pretext and expands bottom/top/side margins automatically.
  chart.setConfig({
    autoSize: true,
    indexBy: 'dept',
    keys: ['Spend'],
    data: [
      { dept: 'Cloud Platform Engineering', Spend: 214 },
      { dept: 'Applied Machine Learning', Spend: 186 },
      { dept: 'Security & Compliance Ops', Spend: 129 },
      { dept: 'Developer Experience Tools', Spend: 158 }
    ],
    labels: [
      {
        target: 'axis-tick',
        fontSize: 11,
        overflow: { strategy: 'rotate', maxWidth: 82, maxRotation: -45 }
      }
    ],
    legend: { enabled: false },
    animate: false
  });
</script>
```

All **18 charts** support `autoSize: true`, the HTML `auto-size` attribute, and the `chart.autoSize` property. The configuration value takes precedence over the HTML attribute. The library default is `false`. Give the host or its container a measurable CSS width and height.

---

## 7. How width, height, and margins are resolved

The sizing order applies independently to width and height. The first positive value wins:

| Priority | Source |
| --- | --- |
| 1 | Numeric `chart.config.width` or `chart.config.height` |
| 2 | Numeric `width` or `height` HTML attribute |
| 3 | Chart host measurement (`clientWidth`/`clientHeight`, then rounded `getBoundingClientRect`) |
| 4 | Immediate parent measurement |
| 5 | Fallback: width `640`; height `max(280, round(width × 0.56))` with `autoSize: true`, or `380` with `autoSize: false`. |

Final SVG dimensions are rounded and clamped to at least `160 × 140`. The host stylesheet also applies `min-height: 240px` by default.

```text
innerWidth  = max(40, width  - margin.left - margin.right)
innerHeight = max(40, height - margin.top  - margin.bottom)
```

Use `chart.resolveDimensions()` to inspect the live resolved `width`, `height`, `innerWidth`, `innerHeight`, and all four `margin` sides from application code. While `autoSize: true`, user-specified `config.margin` and the HTML `margin` attribute are ignored so computed clearances own all four sides; turn `autoSize` off to supply explicit manual margins. In the [live Studio](https://jingcai86.github.io/modern-charts/), Chart Detail pages disable manual margin sliders while `autoSize` is on and display the live resolved margins directly.

---

## 8. How each of the 18 charts uses the plot

| Chart | Position calculation |
| --- | --- |
| **Line** | X scale spans `innerWidth`; Y scale maps bottom-to-top across `innerHeight`. Lines, areas, and points render in plot coordinates. |
| **Bar** | A band scale allocates categories while a value scale maps baselines, groups, or stacks. Horizontal layout swaps axes; `outerLabels` adds headroom on the value side. |
| **Scatter** | X and Y scales place points within the plot; optional bubble sizing and jitter offset coordinates inside the plot bounds. |
| **Candlestick** | A band scale spaces time periods across `innerWidth` while a padded price scale maps high-low wicks and open-close candle bodies vertically. |
| **Heatmap** | Column and row band scales divide the plot into cells (square cells use the smaller bandwidth). Color legends reserve clearance on any of the 4 sides outside axes and titles. |
| **Pie & Donut** | Center is `(innerWidth / 2, innerHeight / 2)` with base `outerRadius = max(30, min(innerWidth, innerHeight) / 2 − 16)`. |
| **Radar** | Spokes radiate from the plot center using `min(innerWidth, innerHeight)` with radial padding reserved for axis labels. |
| **Sunburst** | Hierarchical partition arcs span angles by value and rings by depth around the plot midpoint, bounded by `min(innerWidth, innerHeight)`. |
| **Treemap** | Tiles hierarchical rectangles across `innerWidth` and the height remaining below any drilldown breadcrumb, reserving bottom clearance for floating view controls. |
| **Sankey** | Stages spread along the flow axis while nodes stack across the cross axis, with bottom clearance reserved above floating view controls. |
| **Gauge** | Values map to sweep angles constrained by both plot dimensions, arc bands, and subtitle; multi-series gauges share the unified 4-side legend pipeline. |
| **Tree** | Hierarchy nodes and links spread along horizontal, vertical, or radial layouts with branch/leaf label padding and bottom floating-control clearance. |
| **Circle Packing** | Packs nested circles centered in `min(innerWidth, innerHeight)`, reserving top space for drilldown breadcrumbs when zoomed. |
| **Funnel** | Ordered stages span the primary axis while segment widths scale symmetrically around the plot center (or swap axes horizontally), with bottom floating-control clearance. |
| **Chord** | Category arcs form a ring centered on the plot midpoint sized from `min(innerWidth, innerHeight)`, with ribbons spanning inside the inner radius. |
| **Bump** | Ordered steps map across X and ranks map top-to-bottom on Y, reserving side margins for optional start and end series labels. |
| **Box Plot** | A band scale allocates categories while a padded value scale maps whiskers, Q1–Q3 IQR boxes, medians, and outliers (swapped in horizontal layout). |
| **Radial Bar** | Concentric category rings span between `innerRadius` and `outerRadius` around the plot midpoint, with outer padding for circular ticks and category start labels. |

---

## Related documentation

[Interactive AutoSize Guide](https://jingcai86.github.io/modern-charts/#/guide/auto-size) · [Chart Components](Chart-Components) · [Component Architecture](Component-Architecture) · [Studio and Guides](Studio-and-Guides) · [Shared layout source](https://github.com/jingcai86/modern-charts/blob/main/src/core/chart-layout.ts) · [Legend anchoring source](https://github.com/jingcai86/modern-charts/blob/main/src/core/legend-items.ts)
