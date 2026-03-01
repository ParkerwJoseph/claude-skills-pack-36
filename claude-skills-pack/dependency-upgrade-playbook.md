---
name: dependency-upgrade-playbook
description: Plan and execute safe dependency upgrades with compatibility checks and rollback strategy. Use for security patches or framework jumps.
---

# Dependency Upgrade Playbook

## Mission
Reduce upgrade risk by sequencing changes and validating compatibility early.

## Use This Skill When
- Security advisories require urgent updates
- Framework versions are multiple releases behind
- Build instability appears after package changes

## Collect Inputs First
- Current dependency versions and lockfiles
- Breaking change notes from upstream maintainers
- CI test coverage and deployment process
- Rollback constraints and release windows

## Workflow
1. Restate the goal, constraints, and success criteria in plain language.
2. Build a working hypothesis and explicitly label unknowns.
3. Produce an upgrade playbook with checkpoints tests and rollback plan.
4. Stress-test for risks, edge cases, and practical execution limits.
5. Deliver a final version and a short list of next actions.

## Output Template
1. **Context**
2. **Analysis**
3. **Primary Deliverable**
4. **Risks and Gaps**
5. **Next Actions**

## Skill-Specific Quality Bar
- Group upgrades by risk and blast radius
- List mandatory tests for each upgrade stage
- Define clear rollback triggers and commands
- Keep language concise, concrete, and execution-focused.
