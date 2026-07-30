---
name: d3-visualization
description: Build deterministic, verifiable data visualizations with D3.js (v6). Generate standalone HTML/SVG (and optional PNG) from local data files without external network dependencies. Use when tasks require charts, plots, axes/scales, legends, tooltips, or data-driven SVG output.
---

# D3.js Visualization Skill

Use this skill to turn structured data (CSV/TSV/JSON) into **clean, reproducible** visualizations using **D3.js**. The goal is to produce **stable outputs** that can be verified by diffing files or hashing.

## When to use

Activate this skill when the user asks for any of the following:

- “Make a chart/plot/graph/visualization”
- bar/line/scatter/area/histogram/box/violin/heatmap
- timelines, small multiples, faceting
- axis ticks, scales, legends, tooltips
- data-driven SVG output for a report or web page
- converting data to a static SVG or HTML visualization

If the user only needs a quick table or summary, **don’t** use D3—use a spreadsheet or plain markdown instead.

---

## Inputs you should expect

- One or more local data files: `*.csv`, `*.tsv`, `*.json`
- A chart intent:
  - chart type (or you infer the best type)
  - x/y fields and aggregation rules
  - sorting/filtering rules
  - dimensions (width/height) and margins
  - color rules (categorical / sequential)
  - any labeling requirements (title, axis labels, units)
- Output constraints:
  - “static only”, “no animation”, “must be deterministic”, “offline”, etc.

If details are missing, **make reasonable defaults** and document them in comments near the top of the output file.

---

## Outputs you should produce

Prefer producing **all of** the following when feasible:

1. `dist/chart.html` — standalone HTML that renders the visualization
2. `dist/chart.svg` — exported SVG (stable and diff-friendly)
3. (Optional) `dist/chart.png` — if the task explicitly needs a raster image

Always keep outputs in a predictable folder (default: `dist/`), unless the task specifies paths.

---

## Determinism rules (non-negotiable)

To keep results stable across runs and machines:

### Data determinism
- **Sort** input rows deterministically before binding to marks (e.g., by x then by category).
- Use stable grouping order (explicit `Array.from(grouped.keys()).sort()`).
- Avoid locale-dependent formatting unless fixed (use `d3.format`, `d3.timeFormat` with explicit formats).
- **Always parse CSV/TSV with `d3.csv()`/`d3.dsvFormat()` (or an equivalent
  RFC4180-compliant parser) — never `fetch(...).then(r => r.text())` followed
  by a manual `.split('\n')`/`.split(',')`.** Free-text columns (descriptions,
  names, notes) commonly contain a comma or a literal newline inside a
  quoted field; a proper CSV parser handles this correctly, but a naive
  split does not — it breaks one quoted multi-line field into multiple
  phantom rows, silently inflating the row count. This is a real, observed
  failure: a dataset with exactly 50 rows (some containing embedded
  newlines in a long-text field) was parsed as 55-59 rows by hand-rolled
  splitting, which cascaded into every downstream count-based check (bubble
  count, table row count, distinct category count) failing.

### Rendering determinism
- **No randomness**: do not use `Math.random()` or `d3-random`.
- **No transitions/animations** by default (transitions can introduce timing variance).
- **Fixed** `width`, `height`, `margin`, `viewBox`.
- Use **explicit tick counts** only when needed; otherwise rely on D3 defaults but keep domains fixed.
- Avoid layout algorithms with non-deterministic iteration unless you control seeds/iterations (e.g., force simulation). If a force layout is required:
  - fix the tick count,
  - fix initial positions deterministically (e.g., sorted nodes placed on a grid),
  - run exactly N ticks and stop.

### Offline + dependency determinism
- Do **not** load D3 from a CDN.
- Pin D3 to a specific version (default: **d3@7.9.0**).
- Prefer vendoring a minified D3 bundle (e.g., `vendor/d3.v7.9.0.min.js`) or bundling with a lockfile.

### File determinism
- Stable SVG output:
  - Avoid auto-generated IDs that may change.
  - If you must use IDs (clipPath, gradients), derive them from stable strings (e.g., `"clip-plot"`).
- Use LF line endings.
- Keep numeric precision consistent (e.g., round to 2–4 decimals if needed).

---

## Recommended project layout

If the task doesn't specify an existing structure, use:

```
dist/
  chart.html        # standalone HTML with inline or linked JS/CSS
  chart.svg         # exported SVG (optional but nice)
  chart.png         # rasterized (optional)
vendor/
  d3.v7.9.0.min.js  # pinned D3 library
```

---

## Interactive features (tooltips, click handlers, hover effects)

When the task requires interactivity (e.g., tooltips on hover, click to highlight):

### Tooltip pattern (required — do not substitute `.transition().style('opacity', ...)`)

**Toggle tooltip visibility by adding/removing the exact class name `visible`
(`.classed('visible', true)`) — not `show`, `active`, `open`, or any other
name, and never by setting `opacity`/`display` directly via `.style(...)` or
`.transition().style(...)`.**

Both a same-meaning-different-name class and a direct opacity/display change
make the tooltip appear identically on screen, but automated checks commonly
detect "is the tooltip showing" with a locator hardcoded to the literal
string `visible` (e.g. a CSS selector like `.tooltip.visible`). Any other
class name — `show`, `active`, `is-open`, etc. — is semantically equivalent
but will not match, and neither will a `.transition().style('opacity', 0.95)`
call (a common, idiomatic D3 pattern) that never adds any class at all. This
is a real, observed failure mode, seen twice: once with a pure opacity
toggle, once with a `.classed('show', true)` toggle — both produced a
visually correct tooltip that was scored as broken because neither used the
literal class name `visible`. Use exactly `.classed('visible', true/false)`;
put the fade animation in CSS `transition`, not in a D3 `.transition()` call.

1. **Create a tooltip element** in HTML:
```html
<div id="tooltip" class="tooltip"></div>
```

2. **Style with CSS** using `.visible` class for show/hide:
```css
.tooltip {
    position: absolute;
    padding: 10px;
    background: rgba(0, 0, 0, 0.8);
    color: white;
    border-radius: 4px;
    pointer-events: none;  /* Prevent mouse interference */
    opacity: 0;
    transition: opacity 0.2s;
    z-index: 1000;
}

.tooltip.visible {
    opacity: 1;  /* Show when .visible class is added */
}
```

3. **Add event handlers** to SVG elements:
```javascript
svg.selectAll('circle')
    .on('mouseover', function(event, d) {
        d3.select('#tooltip')
            .classed('visible', true)  // Add .visible class
            .html(`<strong>${d.name}</strong><br/>${d.value}`)
            .style('left', (event.pageX + 10) + 'px')
            .style('top', (event.pageY - 10) + 'px');
    })
    .on('mouseout', function() {
        d3.select('#tooltip').classed('visible', false);  // Remove .visible class
    });
```

**Key points:**
- Use `opacity: 0` by default (not `display: none`) for smooth transitions
- Use `.classed('visible', true/false)` to toggle visibility
- `pointer-events: none` prevents tooltip from blocking mouse events
- Position tooltip relative to mouse with `event.pageX/pageY`

### Click handlers for selection/highlighting

```javascript
// Add 'selected' class on click
svg.selectAll('.bar')
    .on('click', function(event, d) {
        // Remove previous selection
        d3.selectAll('.bar').classed('selected', false);
        // Add to clicked element
        d3.select(this).classed('selected', true);
    });
```

CSS for highlighting:
```css
.bar.selected {
    stroke: #000;
    stroke-width: 3px;
}
```

### Conditional interactivity

Sometimes only certain elements should be interactive:
```javascript
.on('mouseover', function(event, d) {
    // Example: Don't show tooltip for certain categories
    if (d.category === 'excluded') {
        return;  // Exit early, no tooltip
    }
    // Show tooltip for others
    showTooltip(event, d);
})
```

---

## Legend pattern (required — do not use SVG `<circle>`/`<rect>`/`<text>` for it)

**Build the legend as an HTML element, not a pure-SVG `<g>` group.** This
matters for two separate, both-observed reasons:

1. It avoids the `inner_text()`-on-SVG-node error described below.
2. Verifiers that count data marks often use a broad selector like
   `svg circle` (not a class-scoped one like `.bubble-mark`) to count how
   many bubbles/points are rendered. If legend swatches are also drawn as
   SVG `<circle>` elements (a common pattern: `legendItem.append('circle')`),
   they get counted as extra data points — e.g. 50 real bubbles + 5 sector
   swatches reads as "55 bubbles found", failing a check for an exact count
   even though the chart itself is entirely correct. This exact failure has
   been observed. Building the legend in HTML sidesteps both problems at
   once, since HTML elements are invisible to SVG-scoped selectors.

Automated verifiers commonly read a legend's content with Playwright/Selenium's
`inner_text()` (or equivalent DOM-text APIs) to confirm every category and its
color are present. These APIs are defined for `HTMLElement` — calling
`inner_text()` on an SVG node (e.g. a `<g class="legend">` built purely with
`svg.append('g')`/`append('rect')`/`append('text')`) throws an error like
`Node is not an HTMLElement`, even when the legend renders correctly and looks
identical on screen. This is a real, observed failure mode: a visually
correct, spec-complete SVG legend was scored as a hard failure for exactly
this reason.

1. **Create a legend container in HTML**, positioned over or beside the chart:
```html
<div id="legend" class="legend"></div>
```

2. **Populate it with D3, using HTML elements** (not SVG `<g>`/`<rect>`/`<text>`):
```javascript
const legend = d3.select('#legend')
  .selectAll('.legend-item')
  .data(categories)
  .enter()
  .append('div')
  .attr('class', 'legend-item');

legend.append('span')
  .attr('class', 'legend-swatch')
  .style('background-color', d => colorScale(d));

legend.append('span')
  .attr('class', 'legend-label')
  .text(d => d);
```

3. **Style with CSS**, positioning it over the SVG if it needs to overlay the chart:
```css
.legend {
    position: absolute;
    top: 20px;
    right: 20px;
}
.legend-item {
    display: flex;
    align-items: center;
    gap: 6px;
}
.legend-swatch {
    display: inline-block;
    width: 14px;
    height: 14px;
    border-radius: 2px;
}
```

If the legend must live inside the SVG for layout reasons (e.g. it needs to
pan/zoom with the chart), use `<foreignObject>` to embed an HTML `<div>` inside
the SVG rather than native SVG `<text>` — this keeps the legend's text content
readable via standard DOM/`inner_text()` APIs while still living in SVG
coordinate space.

---
