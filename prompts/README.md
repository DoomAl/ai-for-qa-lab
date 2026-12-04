# Prompt v1 vs v2

Setup: GitHub Copilot Chat in VS Code, model: Copilot Fusion, date: 2026-12-07, fresh chat per run, first answer only.
Scale: 1-5, higher is better (for invented facts, 5 = none invented).

| Story | Prompt | AC coverage | Risks found | Invented facts | Format followed | Useful questions | Total |
|-------|--------|:-----------:|:-----------:|:--------------:|:---------------:|:----------------:|:-----:|
| 1 | v1 | 3 | 2 | 3 | 2 | 2 | 12 |
| 1 | v2 | 4 | 4 | 4 | 5 | 4 | 21 |
| 2 | v1 | 5 | 3 | 5 | 5 | 4 | 22 |
| 2 | v2 | 5 | 4 | 4 | 5 | 4 | 22 |
| 3 | v1 | 5 | 3 | 4 | 5 | 1 | 18 |
| 3 | v2 | 5 | 4 | 4 | 5 | 5 | 23 |
| **Avg** | v1 | 4.3 | 2.7 | 4.0 | 4.0 | 2.3 | 17.3 |
| **Avg** | v2 | 4.7 | 4.0 | 4.0 | 5.0 | 4.3 | 22.0 |

Averages include Stories 1–3 and are rounded to one decimal.

## What I learned
- Biggest improvement from v1 to v2: Across Stories 2 and 3, V2 provides explicit AC traceability, prioritized risks, and actionable open questions; Story 3 also shows stronger coverage of error recovery and data retention.
- Anything v2 made worse: In Stories 2 and 3, TC11 assumes validation is limited to the affected field, which the stories do not specify; this should be an open question or removed.
- One change I'd make for v3: Keep V2's structure and traceability, while flagging every unsupported expected behavior as an open question instead of treating it as a test requirement.

## Limits
Single run per prompt and story, scored by me, so treat this as indicative only.

Outputs: see `prompts/examples/`.