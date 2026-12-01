---
name: product-brief
description: Write a one-page product brief (problem, users, outcome metric, scope bets, risks, kill criteria) from a discovery synthesis. Use after discovery-synthesis and before writing a PRD.
argument-hint: "[path to 01-discovery-synthesis.md]"
---

# Product brief

A one-page brief that gets leadership, design and engineering aligned on *why* before anyone writes *what*.

## Inputs
Read the discovery synthesis at `$ARGUMENTS` (default: the newest `work/*/01-discovery-synthesis.md`). If there is no synthesis, stop and suggest running `/discovery-synthesis` first. Do not write a brief from opinion alone.

## Rules
- **One problem.** Pick the top-ranked problem unless the PM says otherwise. Name the others under "Not now".
- **Outcome, not output.** The success metric is a change in user or business behavior (cycle time, conversion, retention, error rate), with a baseline from the synthesis and a target. If there is no baseline, say so and make measuring it the first task.
- **Bets, not features.** Describe 2–3 solution bets as hypotheses: "We believe <capability> for <user> will <change> because <evidence>."
- **Kill criteria.** State what result in the first test would make us stop or pivot. This is what makes AI-speed prototyping safe.
- **Risks** across the four product risks: value, usability, feasibility, viability. One line each, with how we'll test it.
- Fit on one page. If it doesn't fit, the scope is too big.

## Output
Write `work/<initiative>/02-product-brief.md` using `template.md` in this folder. Cite the synthesis for every claim about users.

## Before you finish
Tell the PM which assumptions the brief leans on hardest and suggest the cheapest way to test the riskiest one.
