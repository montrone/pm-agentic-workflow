# PM Agentic Workflow — project instructions

This project runs a product manager's workflow, from discovery through validated requirements, inside Claude Code.

## Working agreements
- The PM owns every output. Skills produce first drafts. The PM reviews, edits and signs off before anything reaches engineering or a client.
- Never invent evidence. Every user need, pain point or quote must trace to a source file. If something is an assumption, label it `ASSUMPTION` and add it to the open questions.
- Cite sources inline as `[source: <file name>]` so a reviewer can check the claim.
- Prefer plain language a business stakeholder can read. No jargon without a one-line definition.

## Where files go
- Raw inputs (transcripts, notes, research): `work/<initiative>/inputs/`
- Generated artifacts: `work/<initiative>/` numbered in workflow order:
  `01-discovery-synthesis.md`, `01b-support-ticket-insights.md`, `01c-synthetic-panel.md`, `personas/`, `02-product-brief.md`, `03-prd.md`, `04-requirements-review.md`, `05-prototype/`, `06-prototype-critique.md`, `release/`
- If the user does not name an initiative folder, ask for one or use `work/scratch/`.

## The workflow
**Discover**
1. `/discovery-synthesis` — turn interviews and notes into problems, evidence and open questions
2. `/support-ticket-insights` — mine support and help-desk data for recurring pain (optional, when data exists)
3. `/synthetic-persona-panel` — rehearse discovery and approximate hard-to-reach users with independent persona agents (optional; output is hypotheses, never evidence)

**Define**
4. `/product-brief` — one-page brief: problem, users, outcome metric, bets, risks
5. `/prd-writer` — PRD with user stories and testable acceptance criteria
6. `/requirements-review` — independent review by the `requirements-reviewer` agent against `rubrics/requirements-rubric.md`

**Validate**
7. Prototype — build a clickable prototype from the PRD (any tool; Claude Code works well)
8. `/prototype-critique` — the `prototype-critic` agent walks the prototype as target personas before real user testing

**Launch**
9. `/release-artifacts` — release notes, user guide, in-app guidance and a sales and support kit, from the PRD and what actually shipped

`/pm-workflow` runs synthesis, brief, PRD and review in sequence and stops for PM review between steps.

## Synthetic data rule
Output from `/synthetic-persona-panel` is labeled `SYNTHETIC`. Never cite it as user evidence in a synthesis, brief or PRD. Use it to form hypotheses and better questions for real users.

## Quality checks
- The reviewer agent's accuracy is measured with `/review-evals` against the labeled set in `evals/`. Re-run it after any change to the rubric or the reviewer agent.
