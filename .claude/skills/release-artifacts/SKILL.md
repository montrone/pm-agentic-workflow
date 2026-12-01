---
name: release-artifacts
description: Turn a PRD and a release scope into post-release drafts — release notes, a user guide section, in-app guidance copy, and a sales and support kit — describing only what actually shipped. Use when a release is ready to go out.
argument-hint: "[initiative folder] [release scope file]"
---

# Release artifacts

The PRD already holds most of what customers, support and sales need to know. This skill reuses it so launch content is consistent and fast, and only describes what really shipped.

## Inputs
- The PRD in the initiative at `$ARGUMENTS`
- A release scope file (default `work/<initiative>/release/scope.md`) listing: release name and date, stories shipped, stories deferred, known issues, and audience (internal, pilot or general)
- The discovery synthesis and brief, for user language and the problem being solved

If there is no release scope file, stop and ask the PM for one. Never infer what shipped from the PRD alone.

## Rules
- Describe only shipped stories. For each claim, the acceptance criteria are the source of truth for behavior.
- Write in the users' own words from discovery, not internal story titles or jargon.
- Lead with the problem solved, not the feature list.
- State known issues and limits plainly. Hiding them costs trust and creates support tickets.
- No promises about deferred items or dates unless the scope file states them.

## Output
Write to `work/<initiative>/release/`:
1. `release-notes.md` — headline, what's new (one short paragraph per shipped capability, benefit first), known issues, how to get help
2. `user-guide.md` — task-based steps ("How to prepare for a client review"), with what the user sees at each step and what to do when something is missing or stale
3. `in-app-guidance.md` — a table of placement (screen, element), trigger (first visit, empty state, error), copy (under 25 words each), and the story it supports
4. `sales-support-kit.md` — one-paragraph positioning, three proof points tied to the brief's outcome metric, an FAQ, likely objections with honest answers, and a support triage guide for the known issues

## Before you finish
Check every capability mentioned against the scope file's shipped list and remove anything that didn't ship. List the claims the PM should verify with engineering before publishing.
