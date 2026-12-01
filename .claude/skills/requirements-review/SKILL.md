---
name: requirements-review
description: Get an independent review of a PRD or set of user stories by the requirements-reviewer agent, scored against the team rubric, and save the report. Use before handing requirements to engineering.
argument-hint: "[path to PRD or stories file]"
---

# Requirements review

The writer should never grade their own work. This skill hands the requirements to a separate agent with a fresh context.

## Steps
1. Confirm the file at `$ARGUMENTS` exists (default: newest `work/*/03-prd.md`).
2. Use the **requirements-reviewer** agent. Give it the file path and nothing else — no summary of the stories, no hints about which are good. A clean context is the point.
3. Save the agent's report verbatim to `04-requirements-review.md` in the same folder, with a header line: `Reviewed: <file> · Rubric: rubrics/requirements-rubric.md · Date: <today>`.
4. Show the PM the summary table and the top three fixes.

## Then ask the PM
"Do you want me to apply the suggested rewrites to the PRD?" Only edit the PRD if they say yes, and list each change you made. Accepting a rewrite is the PM's decision.
