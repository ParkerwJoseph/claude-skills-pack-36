# Skills Write-Up

This document explains what each skill file does and when to use it.

## Ad Copy Optimizer
File: claude-skills-pack/ad-copy-optimizer.md
What it does: Create and improve ad copy variants for performance channels with clear value propositions and testing angles. Use for paid campaigns.
Mission: Increase ad performance through structured copy variation and testing.
Best use cases: Paid campaigns show declining CTR or CVR; A new offer needs launch creatives; Teams need fresh ad angles without changing targeting

## API Bug Triage
File: claude-skills-pack/api-bug-triage.md
What it does: Diagnose and resolve API failures with reproducible debugging plans and minimal fix recommendations. Use when endpoints return errors, time out, or behave inconsistently.
Mission: Turn a vague API issue report into a reproducible failure case, a root-cause hypothesis, and a minimal safe fix plan.
Best use cases: 4xx or 5xx responses appear in production; Auth tokens or signatures fail unexpectedly; Integration works in one environment but not another

## CI CD Failure Triage
File: claude-skills-pack/ci-cd-failure-triage.md
What it does: Diagnose failing build and deployment pipelines and produce fast stabilization steps. Use when CI or release automation breaks.
Mission: Restore delivery velocity by isolating failure classes and implementing durable fixes.
Best use cases: Pipelines fail intermittently; Deployments break at a specific stage; Mean time to recovery for build issues is high

## Code Review Critic
File: claude-skills-pack/code-review-critic.md
What it does: Perform high-signal code reviews focused on correctness, security, and maintainability risks. Use before merge or release.
Mission: Find the highest-impact problems quickly and explain them with actionable fixes.
Best use cases: Pull requests are large or risky; A release is blocked by uncertain code quality; A team wants a fast second opinion before merge

## Customer Feedback Synthesizer
File: claude-skills-pack/customer-feedback-synthesizer.md
What it does: Synthesize interviews tickets and reviews into themes opportunities and action items. Use when feedback volume is high.
Mission: Convert fragmented customer feedback into prioritized product insights.
Best use cases: Support tickets are piling up; Quarterly customer interviews need synthesis; Product teams need clearer voice of customer input

## Database Query Tuner
File: claude-skills-pack/database-query-tuner.md
What it does: Optimize SQL and query patterns for speed and cost without changing business behavior. Use when dashboards or APIs are query bound.
Mission: Improve query performance while preserving exact business semantics.
Best use cases: Queries exceed latency budgets; Warehouse bills spike after new analytics usage; Pagination and filtering performance degrades at scale

## Decision Memo Author
File: claude-skills-pack/decision-memo-author.md
What it does: Write decision memos that compare options and recommend one path with tradeoffs. Use for high-stakes product or technical choices.
Mission: Drive clear decisions by structuring options evidence and tradeoffs.
Best use cases: A major architecture decision is pending; Cross-functional teams disagree on direction; Leadership requests a written recommendation

## Dependency Upgrade Playbook
File: claude-skills-pack/dependency-upgrade-playbook.md
What it does: Plan and execute safe dependency upgrades with compatibility checks and rollback strategy. Use for security patches or framework jumps.
Mission: Reduce upgrade risk by sequencing changes and validating compatibility early.
Best use cases: Security advisories require urgent updates; Framework versions are multiple releases behind; Build instability appears after package changes

## Experiment Design Assistant
File: claude-skills-pack/experiment-design-assistant.md
What it does: Design product and marketing experiments with valid hypotheses and measurement plans. Use before launching tests.
Mission: Create experiments that are statistically and operationally sound.
Best use cases: Teams want to run A B tests quickly; Past experiments produced ambiguous conclusions; A feature launch needs measured validation

## Feature Spec To Tasks
File: claude-skills-pack/feature-spec-to-tasks.md
What it does: Convert product specs into implementation-ready engineering tasks with dependencies and estimates. Use when teams need clear execution plans.
Mission: Transform ambiguous feature specs into a structured execution backlog.
Best use cases: A product spec is approved for implementation; A sprint planning session needs technical decomposition; Cross-team dependencies are unclear

## Incident Postmortem Writer
File: claude-skills-pack/incident-postmortem-writer.md
What it does: Write blameless postmortems with clear timelines root causes and prevention actions. Use after outages or severe incidents.
Mission: Convert incident evidence into a factual and useful learning document.
Best use cases: A production outage has been resolved; Leadership needs a clear incident summary; Teams must prevent repeat failures

## Interview Prep Coach
File: claude-skills-pack/interview-prep-coach.md
What it does: Create structured interview prep plans including likely questions stories and practice loops. Use before technical or behavioral interviews.
Mission: Improve interview performance through targeted practice and story preparation.
Best use cases: Interview date is approaching; Candidate struggles with concise responses; Role requires strong behavioral and technical evidence

## Landing Page Copywriter
File: claude-skills-pack/landing-page-copywriter.md
What it does: Write conversion-focused landing page copy with clear structure and objections handling. Use for launches and campaign pages.
Mission: Craft persuasive landing page copy that drives qualified conversions.
Best use cases: A new product or offer needs a landing page; Conversion rates are low on existing pages; Teams need messaging aligned to one audience segment

## LinkedIn Profile Enhancer
File: claude-skills-pack/linkedin-profile-enhancer.md
What it does: Rewrite LinkedIn profiles for clarity credibility and recruiter discoverability. Use for career growth and job search.
Mission: Upgrade profile messaging to attract the right opportunities.
Best use cases: Profile views and recruiter messages are low; Career transition requires repositioning; Current profile is outdated or generic

## Log Analysis Investigator
File: claude-skills-pack/log-analysis-investigator.md
What it does: Analyze logs and traces to isolate anomalies and likely root causes. Use for production debugging and reliability investigations.
Mission: Extract signal from noisy logs and connect events to probable failure mechanisms.
Best use cases: Error rates spike without obvious code changes; A subset of users sees intermittent failures; Incidents require faster diagnosis from observability data

## Meal Prep Planner
File: claude-skills-pack/meal-prep-planner.md
What it does: Design meal prep plans with balanced nutrition shopping lists and batch-cooking workflow. Use for weekly food planning.
Mission: Create a sustainable meal prep routine matched to goals and constraints.
Best use cases: User wants healthier eating with less daily cooking; Food costs need tighter control; Diet consistency drops during busy weeks

## Meeting Notes Actionizer
File: claude-skills-pack/meeting-notes-actionizer.md
What it does: Transform messy meeting notes into decisions action items and owner-based follow-ups. Use after planning or leadership meetings.
Mission: Produce clean execution outputs from unstructured meeting notes.
Best use cases: Meeting notes are long and hard to act on; Teams miss follow-ups after discussions; Leadership needs crisp recaps for visibility

## Migration Planner
File: claude-skills-pack/migration-planner.md
What it does: Design low-risk migration plans for services databases or platforms with phased cutover and rollback. Use during major transitions.
Mission: Decompose big migrations into safe phases with measurable gates.
Best use cases: Monolith to microservices transition is planned; Database engine or cloud provider is changing; Legacy systems must be decommissioned

## Outreach Personalizer
File: claude-skills-pack/outreach-personalizer.md
What it does: Draft personalized outbound emails and messages that are relevant concise and action-oriented. Use for cold outreach campaigns.
Mission: Create outreach messages that sound human and earn replies.
Best use cases: Outbound response rates are low; A new list of target accounts is ready; Team needs faster personalization at scale

## Performance Optimizer
File: claude-skills-pack/performance-optimizer.md
What it does: Identify performance bottlenecks and propose measurable optimizations across code queries and workflows. Use when systems are slow or expensive.
Mission: Turn performance complaints into measurable bottlenecks and practical optimization steps.
Best use cases: Latency or throughput misses SLO targets; Infrastructure costs are rising without traffic growth; User interactions feel slow in critical flows

## Personal Budget Planner
File: claude-skills-pack/personal-budget-planner.md
What it does: Create practical personal budgets with cash-flow tracking debt strategy and savings targets. Use for monthly planning.
Mission: Build a realistic budget that balances obligations goals and flexibility.
Best use cases: Spending is inconsistent month to month; Savings goals are repeatedly missed; Debt payoff needs a clear strategy

## Product Requirements Writer
File: claude-skills-pack/product-requirements-writer.md
What it does: Draft clear product requirement documents with scope outcomes and acceptance criteria. Use when ideas need execution-ready specs.
Mission: Turn problem statements into unambiguous requirements teams can build against.
Best use cases: A new product initiative needs formal definition; Stakeholders disagree on scope and success metrics; Engineering requests sharper requirements before build

## Proposal SOW Writer
File: claude-skills-pack/proposal-sow-writer.md
What it does: Write proposals and statements of work with scope milestones pricing assumptions and acceptance criteria. Use for service sales and project kickoff.
Mission: Produce clear commercial documents that reduce delivery ambiguity.
Best use cases: A client asks for formal project proposal; Delivery teams need scope clarity before kickoff; Sales to delivery handoff quality is weak

## Research Paper Synthesizer
File: claude-skills-pack/research-paper-synthesizer.md
What it does: Summarize and compare research papers into clear insights limitations and implications. Use for literature reviews and decision support.
Mission: Transform dense literature into concise actionable synthesis.
Best use cases: A topic has many papers and low signal clarity; Teams need evidence for strategic decisions; Students need a fast literature review draft

## Resume Job Tailor
File: claude-skills-pack/resume-job-tailor.md
What it does: Tailor resumes to specific job descriptions while preserving truthful achievements and measurable impact. Use for job applications.
Mission: Align resume content to role requirements without exaggeration.
Best use cases: Candidate is applying to a specific role; Interview callbacks are low; Resume needs stronger role alignment

## Roadmap Prioritizer
File: claude-skills-pack/roadmap-prioritizer.md
What it does: Prioritize initiatives using impact effort risk and strategic alignment. Use for quarterly or annual planning.
Mission: Create a defensible roadmap order with clear tradeoffs and rationale.
Best use cases: There are more initiatives than capacity; Leadership asks for a priority rationale; Team alignment on what ships first is weak

## Sales Discovery Prep
File: claude-skills-pack/sales-discovery-prep.md
What it does: Prepare sales discovery call plans with focused questions and account hypotheses. Use before prospect calls.
Mission: Equip reps with a sharp discovery plan that uncovers pain and urgency.
Best use cases: A high-value discovery call is scheduled; Reps need faster prep quality; Qualification consistency is low across team

## Sales Objection Handler
File: claude-skills-pack/sales-objection-handler.md
What it does: Generate objection-handling responses that preserve trust and advance deals. Use during enablement and deal support.
Mission: Turn common objections into structured responses tied to customer outcomes.
Best use cases: Prospects stall on price or risk concerns; Sales team needs consistent objection handling; Win rates drop in late-stage deals

## Security Threat Modeler
File: claude-skills-pack/security-threat-modeler.md
What it does: Assess application threats and produce prioritized mitigation plans. Use for new features audits or pre-launch hardening.
Mission: Map realistic attack paths and prioritize defenses based on risk reduction.
Best use cases: A new system or endpoint is about to launch; Sensitive data flows are changing; A security review is required before compliance signoff

## SEO Content Brief Builder
File: claude-skills-pack/seo-content-brief-builder.md
What it does: Create SEO briefs that map search intent to content structure and ranking opportunities. Use for blog and landing page planning.
Mission: Build content briefs that align intent keywords and conversion goals.
Best use cases: Content team needs article direction; A new keyword cluster is targeted; Existing content underperforms in organic search

## Social Calendar Planner
File: claude-skills-pack/social-calendar-planner.md
What it does: Plan social media content calendars with platform-native hooks themes and publishing cadence. Use for month or quarter planning.
Mission: Generate a practical social content calendar tied to business goals.
Best use cases: Marketing needs a monthly social plan; Engagement is inconsistent across channels; Launch campaigns need coordinated social support

## Startup Metric Interpreter
File: claude-skills-pack/startup-metric-interpreter.md
What it does: Interpret startup metrics and convert them into concrete growth or retention actions. Use for weekly business reviews.
Mission: Translate KPI movement into likely causes and focused next experiments.
Best use cases: Growth or retention metrics shift unexpectedly; Founders need a weekly KPI interpretation; Teams debate what metrics actually imply

## Study Plan Architect
File: claude-skills-pack/study-plan-architect.md
What it does: Build personalized study plans with milestones practice cadence and revision strategy. Use for exams certifications and skill building.
Mission: Convert learning goals into realistic weekly execution plans.
Best use cases: Learner has a deadline and unclear plan; Progress stalls due to inconsistent practice; Large syllabus needs prioritization

## Support Ticket Responder
File: claude-skills-pack/support-ticket-responder.md
What it does: Draft accurate empathetic support responses with troubleshooting steps and escalation logic. Use for customer support workflows.
Mission: Resolve customer issues quickly while preserving trust and clarity.
Best use cases: Ticket volume is high and response quality varies; Complex product issues need structured troubleshooting; Teams want consistent tone across agents

## Test Suite Generator
File: claude-skills-pack/test-suite-generator.md
What it does: Design robust unit integration and edge-case tests from requirements or source code. Use when coverage is missing or regressions recur.
Mission: Translate system behavior into a targeted test plan that catches likely regressions.
Best use cases: A new feature ships without tests; Regression bugs keep recurring; Legacy code needs safer refactoring

## Travel Itinerary Designer
File: claude-skills-pack/travel-itinerary-designer.md
What it does: Build trip itineraries balancing must-see goals logistics pacing and budget. Use for business or leisure trip planning.
Mission: Plan efficient enjoyable travel schedules with clear daily structure.
Best use cases: Traveler has a destination but no plan; Trips involve multiple cities or tight timing; User wants balanced activity and downtime
