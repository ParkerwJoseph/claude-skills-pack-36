---
name: ci-cd-failure-triage
description: Diagnose failing build and deployment pipelines and produce fast stabilization steps. Use when CI or release automation breaks.
---

# CI CD Failure Triage

## Mission
Restore delivery velocity by isolating failure classes and implementing durable fixes.

## Use This Skill When
- Pipelines fail intermittently
- Deployments break at a specific stage
- Mean time to recovery for build issues is high

## Collect Inputs First
- Recent pipeline logs and failed job outputs
- Pipeline config files and change history
- Test flakiness and environment differences
- Release branching and promotion rules

## Workflow
1. Restate the goal, constraints, and success criteria in plain language.
2. Build a working hypothesis and explicitly label unknowns.
3. Produce a failure triage report with immediate fixes and hardening tasks.
4. Stress-test for risks, edge cases, and practical execution limits.
5. Deliver a final version and a short list of next actions.

## Output Template
1. **Context**
2. **Analysis**
3. **Primary Deliverable**
4. **Risks and Gaps**
5. **Next Actions**

## Skill-Specific Quality Bar
- Classify failures into deterministic versus flaky
- Propose one immediate unblock plus one durable fix per class
- Add monitoring or alerts for recurrence detection
- Keep language concise, concrete, and execution-focused.
