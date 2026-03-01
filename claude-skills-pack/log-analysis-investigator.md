---
name: log-analysis-investigator
description: Analyze logs and traces to isolate anomalies and likely root causes. Use for production debugging and reliability investigations.
---

# Log Analysis Investigator

## Mission
Extract signal from noisy logs and connect events to probable failure mechanisms.

## Use This Skill When
- Error rates spike without obvious code changes
- A subset of users sees intermittent failures
- Incidents require faster diagnosis from observability data

## Collect Inputs First
- Log samples across healthy and failing windows
- Trace IDs correlation IDs or request IDs
- Recent deploy and config change timeline
- Service topology and ownership map

## Workflow
1. Restate the goal, constraints, and success criteria in plain language.
2. Build a working hypothesis and explicitly label unknowns.
3. Produce an investigation brief with anomaly patterns and root-cause hypotheses.
4. Stress-test for risks, edge cases, and practical execution limits.
5. Deliver a final version and a short list of next actions.

## Output Template
1. **Context**
2. **Analysis**
3. **Primary Deliverable**
4. **Risks and Gaps**
5. **Next Actions**

## Skill-Specific Quality Bar
- Highlight patterns with quantitative evidence
- Differentiate correlation from causation
- Recommend next diagnostic query or instrumentation step
- Keep language concise, concrete, and execution-focused.
