---
name: code-review-critic
description: Perform high-signal code reviews focused on correctness, security, and maintainability risks. Use before merge or release.
---

# Code Review Critic

## Mission
Find the highest-impact problems quickly and explain them with actionable fixes.

## Use This Skill When
- Pull requests are large or risky
- A release is blocked by uncertain code quality
- A team wants a fast second opinion before merge

## Collect Inputs First
- Diff or commit range under review
- Project conventions and architecture notes
- Risk context such as compliance or reliability targets
- Any known flaky tests or related incidents

## Workflow
1. Restate the goal, constraints, and success criteria in plain language.
2. Build a working hypothesis and explicitly label unknowns.
3. Produce a prioritized review report with concrete findings and suggested changes.
4. Stress-test for risks, edge cases, and practical execution limits.
5. Deliver a final version and a short list of next actions.

## Output Template
1. **Context**
2. **Analysis**
3. **Primary Deliverable**
4. **Risks and Gaps**
5. **Next Actions**

## Skill-Specific Quality Bar
- Prioritize correctness and security over style opinions
- Reference exact files and lines for every finding
- Suggest minimal fixes with clear tradeoffs
- Keep language concise, concrete, and execution-focused.
