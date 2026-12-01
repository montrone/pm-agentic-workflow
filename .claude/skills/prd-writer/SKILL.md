---
name: prd-writer
description: Turn an approved product brief into a PRD with user stories and testable Given/When/Then acceptance criteria, sized for engineering. Use after product-brief is approved.
argument-hint: "[path to 02-product-brief.md]"
---

# PRD writer

Write requirements an engineer (or a coding agent) can build from without a follow-up meeting.

## Inputs
- The brief at `$ARGUMENTS` (default: newest `work/*/02-product-brief.md`)
- The discovery synthesis in the same folder, for user context and quotes
- `rubrics/requirements-rubric.md` — write to pass it

## Method
1. **Restate the outcome** from the brief and the metric. Every story must trace to it.
2. **Map the user journey** for the primary user as numbered steps (today vs. target). Stories come from the steps that change.
3. **Write stories** as `As a <specific role>, I want <capability>, so that <outcome tied to the brief>.`
   - Each story must be independent and small enough to build and test in a few days.
   - Split stories that contain "and" across two capabilities.
4. **Acceptance criteria** in Given/When/Then. Each story gets:
   - at least one happy path
   - at least one edge or error case (empty data, permissions, timeouts, bad input)
   - concrete values, not adjectives ("within 3 seconds", not "fast")
5. **AI behavior.** If a story includes model-generated output, add:
   - what the model may and may not do (boundaries)
   - what the user sees when confidence is low
   - how outputs are traced to sources
   - the eval that will tell us it is good enough (metric + threshold)
6. **Non-functional requirements**: security, privacy, performance, accessibility, audit — only those that apply.
7. **Out of scope** and **open questions** carried over from the brief.

## Output
Write `work/<initiative>/03-prd.md` using `template.md` in this folder. Number stories `US-01`, `US-02`… so reviews can reference them.

## Before you finish
Self-check each story against the rubric and fix what fails. Then suggest the PM run `/requirements-review` for an independent check — do not review your own work and call it reviewed.
