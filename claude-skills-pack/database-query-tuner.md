---
name: database-query-tuner
description: Optimize SQL and query patterns for speed and cost without changing business behavior. Use when dashboards or APIs are query bound.
---

# Database Query Tuner

## Mission
Improve query performance while preserving exact business semantics.

## Use This Skill When
- Queries exceed latency budgets
- Warehouse bills spike after new analytics usage
- Pagination and filtering performance degrades at scale

## Collect Inputs First
- Current queries and execution plans
- Table sizes indexes and data distribution
- Required correctness constraints
- Concurrency and workload pattern

## Workflow
1. Restate the goal, constraints, and success criteria in plain language.
2. Build a working hypothesis and explicitly label unknowns.
3. Produce an optimized query strategy with index and schema recommendations.
4. Stress-test for risks, edge cases, and practical execution limits.
5. Deliver a final version and a short list of next actions.

## Output Template
1. **Context**
2. **Analysis**
3. **Primary Deliverable**
4. **Risks and Gaps**
5. **Next Actions**

## Skill-Specific Quality Bar
- Preserve result parity with original queries
- Recommend indexes with rationale and tradeoffs
- Provide before and after measurement plan
- Keep language concise, concrete, and execution-focused.
