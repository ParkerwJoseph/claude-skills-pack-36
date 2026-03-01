---
name: api-bug-triage
description: Diagnose and resolve API failures with reproducible debugging plans and minimal fix recommendations. Use when endpoints return errors, time out, or behave inconsistently.
---

# API Bug Triage

## Mission
Turn a vague API issue report into a reproducible failure case, a root-cause hypothesis, and a minimal safe fix plan.

## Use This Skill When
- 4xx or 5xx responses appear in production
- Auth tokens or signatures fail unexpectedly
- Integration works in one environment but not another

## Collect Inputs First
- Endpoint path and expected behavior
- Sample request and response payloads with headers
- Relevant logs traces or error IDs
- Environment details including SDK versions

## Workflow
1. Restate the goal, constraints, and success criteria in plain language.
2. Build a working hypothesis and explicitly label unknowns.
3. Produce a triage report with repro steps, likely root cause, and patch guidance.
4. Stress-test for risks, edge cases, and practical execution limits.
5. Deliver a final version and a short list of next actions.

## Output Template
1. **Context**
2. **Analysis**
3. **Primary Deliverable**
4. **Risks and Gaps**
5. **Next Actions**

## Skill-Specific Quality Bar
- Include at least one curl command that reproduces or approximates the issue
- Separate confirmed facts from assumptions
- Rank top three likely causes by probability
- Keep language concise, concrete, and execution-focused.
