---
name: migration-planner
description: Design low-risk migration plans for services databases or platforms with phased cutover and rollback. Use during major transitions.
---

# Migration Planner

## Mission
Decompose big migrations into safe phases with measurable gates.

## Use This Skill When
- Monolith to microservices transition is planned
- Database engine or cloud provider is changing
- Legacy systems must be decommissioned

## Collect Inputs First
- Current and target architecture
- Data migration constraints and downtime tolerance
- Interdependencies between systems
- Validation and rollback requirements

## Workflow
1. Restate the goal, constraints, and success criteria in plain language.
2. Build a working hypothesis and explicitly label unknowns.
3. Produce a migration plan with phase gates cutover checklist and rollback strategy.
4. Stress-test for risks, edge cases, and practical execution limits.
5. Deliver a final version and a short list of next actions.

## Output Template
1. **Context**
2. **Analysis**
3. **Primary Deliverable**
4. **Risks and Gaps**
5. **Next Actions**

## Skill-Specific Quality Bar
- Define phase entry and exit criteria
- Include dual-write or shadow-read strategies where needed
- Specify rollback point for each migration phase
- Keep language concise, concrete, and execution-focused.
