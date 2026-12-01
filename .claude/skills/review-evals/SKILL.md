---
name: review-evals
description: Measure how accurately the requirements-reviewer agent applies the rubric by running it on the labeled eval set and scoring it against the answer key. Use after changing the rubric or the reviewer agent.
disable-model-invocation: true
---

# Reviewer evals

An agent that reviews requirements needs its own quality check. This skill runs it on stories with known answers.

## Steps
1. Use the **requirements-reviewer** agent on `evals/stories.md`. Give it only that path. It must never see `evals/answer-key.md`.
2. Read `evals/answer-key.md` yourself, after the agent has returned.
3. Score:
   - **Verdict accuracy** — share of stories where the agent's verdict matches the expected one
   - **Must-flag recall** — share of "Must flag" checks the agent flagged on the right story
   - **False alarms** — Pass stories the agent marked Revise or Fail
   - **Misses** — Fail stories the agent marked Pass
4. Write `evals/results/<YYYY-MM-DD>.md` with a summary table, a row per story (expected, got, match, flags missed) and a short diagnosis of each mismatch: is the agent wrong, or is the label or rubric ambiguous?
5. Report the four numbers to the PM and the most likely fix.

## Thresholds
- Verdict accuracy ≥ 85% and no misses on Fail stories → the reviewer is fit for team use.
- Below that → fix the rubric wording or the agent prompt, then rerun. Don't change labels just to make the score go up; change a label only when two PMs agree it was wrong.
