Reviewed: work/rm-meeting-prep/03-prd.md · Rubric: rubrics/requirements-rubric.md · Date: 2026-12-01

## Summary
12 stories: 10 Pass, 2 Revise, 0 Fail. Top issue: access is checked on view, refresh and report, but not when a pack is created from a view that is already open. A user whose assignment was removed could still export that client's data (US-08).

File reviewed: work/rm-meeting-prep/03-prd.md
Rubric applied: rubrics/requirements-rubric.md

| Story | Verdict | Failed checks |
|-------|---------|---------------|
| US-01 | Pass | none |
| US-02 | Pass | none |
| US-03 | Pass | A5 (Minor) |
| US-04 | Revise | S3 (Major); A5 (Minor) |
| US-05 | Pass | none |
| US-06 | Pass | A5 (Minor) |
| US-12 | Pass | none |
| US-07 | Pass | A5 (Minor) |
| US-08 | Revise | A4 (Major) |
| US-09 | Pass | A5 (Minor) |
| US-10 | Pass | A5 (Minor) |
| US-11 | Pass | A5 (Minor) |

The G1–G4 checks do not apply. No story produces model-generated output, and the "AI behavior" section states the boundary ("must not generate narrative, summaries or product suggestions") and tests it in US-07. That is enough.

## Findings

### US-01 — Pass
Specific role, real outcome, latency thresholds, and the no-match, unassigned and short-query cases are all covered. No issues.

### US-02 — Pass
Good edge coverage: no accounts, no loans, timeout with no stale fallback. The ledger vs available question is correctly marked ASSUMPTION and listed in open questions.

### US-03 — Pass
- **A5 (Minor)**: "status (met, breached or waived)" → Add: "If the credit platform returns any other status, show it exactly as the platform returns it, with the label 'Unrecognised status'." Otherwise engineering will have to guess when it meets a status such as "pending test".

### US-04 — Revise
- **S3 (Major)**: "FX notional for the last 90 days, converted to the client's reporting currency using the bank's official end-of-day FX rate … ASSUMPTION: the rate system is still to be named." → Move the conversion into its own story. US-04a: "Then FX notional for the last 90 days is shown per trade currency, each with its currency code." US-04b: "Convert FX notional to the client's reporting currency", with the rate, rate source and rate-date criteria and the "Not available: no FX rate" case. Right now the whole treasury story, and with it Bet 3 and the secondary metric, cannot be finished until an unnamed second system is found. The three treasury fields could ship without it.
- **A5 (Minor)**: "I see at least these three fields" → "I see exactly these three fields." With "at least", engineering can add treasury fields that compliance has not approved yet. The open question asks "May they see them?"
- **A5 (Minor)**: "Payments volume, month to date" → Say whether this is a count or an amount. If it is an amount, say which currency and whether it is converted. Example: "Payments count, month to date, from the 1st of the month to the as-of time."
- **A5 (Minor)**: "the client's reporting currency" → Name the system and field that holds it, or add it to the open questions. The test needs this value.

### US-05 — Pass
The source, as-of format, zero-missing count and untraceable-value cases are all testable. The usability criterion includes its threshold and labels it ASSUMPTION.

### US-06 — Pass
- **A5 (Minor)**: "more than 1 business day old, counted from the as-of time" → Define how the age is counted. Example: "Stale if the view loads after the end of the next business day following the as-of time. For example, as-of Friday 09:00 becomes stale after Monday 23:59." Testers and engineers could read "1 business day" as 24 working hours or as the next working day, and those give different results across weekends and holidays.

### US-12 — Pass
Strong. It covers concurrent refresh, timeout without keeping old values, and access removal. No issues.

### US-07 — Pass
- **A5 (Minor)**: "Given the view shows 25 numbers" → Add: "Given every number in the view is unavailable, When I create the pack, Then the pack is created, page 1 lists every flagged number, and no number appears without its label." Engineering needs to know whether an all-unavailable pack is allowed.
- Note: the format is still an ASSUMPTION ("ASSUMPTION: Word"). It is already in open questions, so this is fine, but the file test can't be finalised until the format is decided.

### US-08 — Revise
- **A4 (Major)**: "Given a user's assignment is removed **When** they next open that client or refresh its view **Then** access is denied" → Add: "Given my assignment to a client is removed while its view is open, When I choose 'Create pack' or 'Report a number', Then access is denied, no file or record is created, I see 'You do not have access to this client', and an audit record with action 'denied' is saved (US-09)." As written, US-07 and US-11 do not re-check access, so a pack can be exported from a view that was loaded earlier. That is the compliance exposure this story exists to prevent.
- Question, not a failure: does a "compliance officer" role exist with a named person? The open questions list "Compliance lead (TBD)". Confirm someone will accept US-08 and US-09 before build.

### US-09 — Pass
- **A5 (Minor)**: "Given a user opens a client view or creates a pack **When** the action completes" → "Given a user opens, refreshes, exports or reports on a client, or is denied access…". The Given lists two actions, but the action list that follows names five.
- **A5 (Minor)**: "Given the audit log cannot be written **When** a user tries to open a view or create a pack **Then** the action is blocked" → Extend this to refresh and report-a-number. Otherwise those actions can run without being logged.

### US-10 — Pass
- **A5 (Minor)**: "elapsed minutes" → Say how minutes are rounded, for example "whole minutes, rounded down". Also say who besides the pilot lead may export the log. The log holds user IDs and client IDs.

### US-11 — Pass
- **A5 (Minor)**: "no duplicate is saved. The guardrail counts each wrong number once" → The duplicate check only blocks the same user ("that I already reported"). If an associate and an RM both report the same field on the same pack, it counts twice. Rewrite: "The guardrail metric counts unique pack ID (or client ID plus Loaded-at time) and field pairs, however many users report them."
- **A5 (Minor)**: "I can optionally add the correct value" → Give the format and limits, for example "a number in the field's currency, up to 2 decimal places, or free text up to 200 characters".
- Question: the daily email contains client IDs and reported values. Confirm it goes only to internal bank mail, in line with the NFR rule that data is "never sent to external services".

## Patterns to coach on
1. **Unresolved dependencies built into stories.** The FX rate system (US-04), the pack format (US-07) and the assignment system (US-01, US-08) are all still undecided. Labelling them ASSUMPTION is right. Where the dependency is a separate system, also split it into its own story so it can't block the rest of the story.
2. **Access and audit rules need to cover every action.** View, refresh, export and report all read client data. Each one should state that it re-checks access (US-08), that it is logged, and that it is blocked if the audit write fails (US-09). Today these lists differ from story to story.
3. **Units and counting rules left open.** "Payments volume", "1 business day old", "elapsed minutes" and "counts each wrong number once" each need a one-line definition so the test and the metric are calculated the same way.

The PRD notes it has not been re-reviewed since round 2. This is effectively round 3, and none of the post-round-2 edits introduced blocking failures.
