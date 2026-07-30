# d3-visualization skill improvements — SkillsBench skill-lift

Submission for the Kaggle **skill-lift** hackathon
(https://www.kaggle.com/competitions/skill-lift), improving the
`d3-visualization` skill bundled with SkillsBench's `data-to-d3` task
(https://github.com/benchflow-ai/skillsbench).

## Contents

- `d3-visualization/` — the improved skill (final submitted version)
- `SKILL.md.original` — the original bundled skill, for diffing
- `PROJECT_REPORT.md` — full writeup: methodology, root causes, before/after
  evidence, and measured lift

## Result

Real `bench eval run` trials (Docker sandbox, `claude-sonnet-4-5`, real
Playwright-based verifier, no simulated results):

| Condition | Full-task pass rate |
|---|---|
| Before any fix | 0 / 6 trials (0%) |
| After all four fixes | 3 / 11 trials (~27%) |

See `PROJECT_REPORT.md` for the four root-caused failure modes and fixes.
