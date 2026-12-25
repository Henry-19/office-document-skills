# Eval Cases — humanizer-anti-slop-writer

> Scope: Rewrites AI-generated prose to strip synthetic LLM tells (banned buzzwords, mechanical triads, buried leads) while preserving strict factual accuracy. Use when rewriting AI-generated emails, reports, articles, scripts, or landing pages.

1. **Scenario 1 (Primary Workflow Pressure):** User requests a deliverable covered by `humanizer-anti-slop-writer` under time pressure.
   - **RED (without skill):** AI Tell (Cut)
   - **GREEN (with skill):** Human Replacement

2. **Scenario 2 (Edge Case & Quality Gate):** Task hits a common failure mode or boundary condition.
   - **RED (without skill):** Any banned AI buzzword (`delve`, `tapestry`, `leverage`, `robust`, `seamlessly`) remaining in output.
   - **GREEN (with skill):** :---
