# Skill-Lift Submission: `d3-visualization` skill improvements

## Summary

This submission improves the `d3-visualization` skill (bundled with SkillsBench's
`data-to-d3` task) by fixing four distinct, verifier-observed failure modes that
were sinking an otherwise-correct solution to a 0.0 reward. Measured lift on the
`data-to-d3` task, using `claude-agent-acp` with `claude-sonnet-4-5`, in a Docker
sandbox, via `bench eval run`:

| Condition | Full-task pass rate |
|---|---|
| Before any fix (baseline `d3-visualization` skill, and no-skill) | 0 / 6 trials (0%) |
| After all four fixes below | 3 / 11 trials (~27%) |

All trials used the real BenchFlow harness end-to-end (Docker sandbox, real
model calls, real Playwright-based verifier) — no simulated or hand-scored
results.

## Methodology

1. Ran the task's bundled skill as-is (with-skill) against the task's own
   verifier, multiple trials, both Haiku and Sonnet.
2. For every failure, read the actual verifier stdout/traceback and the
   agent's own generated code (via ACP trajectory logs) to find the true
   root cause — not just "the model failed," but the specific mismatch
   between what the agent produced and what the verifier checks for.
3. Edited `SKILL.md` to close each specific gap, phrased as an explicit,
   unambiguous requirement (not a soft suggestion) once a soft version was
   tried and found insufficient.
4. Re-ran trials after each fix to confirm the specific failure mode
   actually stopped recurring, before moving to the next one.

## The four fixes

### 1. Legend built in SVG breaks `inner_text()`-based verifiers

**Observed:** An agent built a fully spec-compliant, visually correct D3
legend as `svg.append('g').attr('class','legend')` with `<rect>`/`<text>`
children (idiomatic D3). The verifier queries the legend via
`page.locator('[class*="legend"]').first.inner_text()` to confirm every
category and color are listed. Playwright's `inner_text()` is only defined
for `HTMLElement`, not SVG nodes — it throws `Node is not an HTMLElement`,
scoring a correct legend as a hard failure.

**Fix:** Added an explicit "Legend pattern (required)" section instructing
agents to build the legend as an HTML `<div>` (mirroring the skill's
existing HTML-overlay tooltip pattern), with a `<foreignObject>` fallback if
it must live inside the SVG's coordinate space.

### 2. Tooltip visibility toggled via style/opacity, or via the wrong class name

**Observed twice, two different ways:**
- One agent toggled the tooltip via `.transition().style('opacity', 0.95)`
  — a common, idiomatic D3 pattern that never adds any CSS class at all.
- Another agent did use a class toggle, but named it `.classed('show', true)`
  instead of `.classed('visible', true)`.

Both produce a visually correct, working tooltip. The verifier's locator
(`.tooltip.visible, #tooltip.visible, [role="tooltip"][class*="visible"]`)
only matches the literal string `visible` — neither approach satisfies it.

**Fix:** Strengthened the tooltip section to explicitly require the exact
class name `visible` (not just "a class"), with both observed failure
variants documented as the rationale.

### 3. SVG legend swatches inflate unrelated bubble-count checks

**Observed:** A separate check counts data marks via the broad selector
`svg circle`. When the legend swatches were also drawn as SVG `<circle>`
elements (`legendItem.append('circle')`), they were counted alongside the
real data bubbles — e.g. 50 real stocks + 5 sector-legend dots = "55 bubbles
found", failing an exact-count assertion even though the chart was entirely
correct.

**Fix:** Documented this cascade explicitly in the legend section, so
fixing #1 (HTML-based legend) is understood to also fix this — since HTML
elements are invisible to `svg`-scoped selectors.

### 4. Hand-rolled CSV parsing breaks on legitimate embedded newlines

**Observed:** One agent, instead of using `d3.csv()`, wrote:
```js
const text = await response.text();
const lines = text.trim().split('\n');
```
The task's real `stock-descriptions.csv` has exactly 50 data rows, but its
`longBusinessSummary` column contains long free text with literal embedded
newlines inside quoted fields (valid, standard CSV — confirmed via Python's
`csv` module and `pandas`, both correctly parsing 50 rows). A naive
`.split('\n')` splits on those embedded newlines too, producing 55-59
phantom "rows" — which cascaded into failures on every downstream
count-based check (bubble count, table row count, distinct sector-color
count).

**Fix:** Added an explicit requirement to always use `d3.csv()`/
`d3.dsvFormat()` (or an equivalent RFC4180-compliant parser), never a manual
`fetch().then(text => text.split(...))`, with this exact failure documented
as the rationale.

## What's still open

Even after all four fixes, legend and tooltip failures still recur in a
minority of trials — not because the guidance is wrong (when followed, it
works), but because the model doesn't apply it 100% of the time. That's an
instruction-following consistency gap rather than a skill-content gap, and
harder to close with more skill text alone.

## Files

- `d3-visualization/SKILL.md` — the improved skill (diff-able against the
  original bundled version in `tasks/data-to-d3/environment/skills/`)
- `d3-visualization/` — full skill directory as submitted
