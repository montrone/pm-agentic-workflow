Reviewed: work/rm-meeting-prep/03-prd.md (revised, 12 stories) · Rubric: rubrics/requirements-rubric.md · Date: 2026-11-23 · Round 2

## Summary
12 stories: 11 Pass, 1 Revise, 0 Fail. Top issue: in US-11, anyone can enter a pack ID and see that pack's fields and values, which skips the US-08 access check and the US-09 audit log.

Reviewed file: work/rm-meeting-prep/03-prd.md
Standard used: rubrics/requirements-rubric.md
Traceability checked against: work/rm-meeting-prep/02-product-brief.md. Bets 1–3, P1 and P2 all exist there.

The AI behavior checks (G1–G4) don't apply to any story. No story produces model output, and the PRD's "AI behavior" section says so and gives a reason. US-07 also tests the boundary (no narrative in the pack).

| Story | Verdict | Failed checks |
|-------|---------|---------------|
| US-01 | Pass | none |
| US-02 | Pass | none |
| US-03 | Pass | none |
| US-04 | Pass | A5 (Minor) |
| US-05 | Pass | none |
| US-06 | Pass | none |
| US-12 | Pass | A5 (Minor) |
| US-07 | Pass | none |
| US-08 | Pass | none |
| US-09 | Pass | A5 (Minor) |
| US-10 | Pass | A5 (Minor) |
| US-11 | Revise | A4 (Major), A5 (Minor) |

## Findings

### US-01 — Pass
Specific role, real outcome, edge cases covered (no match, unassigned client, under 2 characters) and concrete timings. Nothing to change.

### US-02 — Pass
Strong. Empty, error and timeout states are all defined, and the ledger vs available balance assumption is labeled and listed in the open questions.

### US-03 — Pass
The test case comparing the credit platform value with the CRM value, plus "no CRM fallback", is exactly what Bet 2 needs.

### US-04 — Pass
- **A5 (Minor)**: "FX notional for the last 90 days, converted to the client's reporting currency at the as-of date" → Name the source and timing of the conversion rate, for example: "converted using the bank's official end-of-day FX rate from <rate system> for the as-of date. The rate, its source and its date are shown with the value." Otherwise this derived number may conflict with the US-05 rule: "a value cannot be traced to a system of record → not shown".

### US-05 — Pass
Testable and measurable, and it is tied directly to Dana's adoption condition. Nothing to change.

### US-06 — Pass
Defining the threshold, saying the flags don't update while the view is open, and showing the "Loaded at" header handles the hard edge case well.

### US-12 — Pass
- **A5 (Minor)**: "the new value and its new as-of time appear within 5 seconds" while sources may take up to 10 seconds before timing out → Make the two consistent, for example: "within 5 seconds for 95% of refreshes. Any source that has not responded within 10 seconds shows 'Not available: <system> did not respond'." That matches the p95 style used in US-01.

### US-07 — Pass
Good coverage: fidelity to the view, flags carried into the pack, no narrative, failure with no partial save, and a pack record. The Word format is an assumption and is listed in the open questions.

### US-08 — Pass
Fails closed, handles removed assignments and covers the associate who supports two RMs. Question, not a failure: confirm that "compliance officer" is a real role who will accept this story. The open questions don't list a named compliance owner for US-08.

### US-09 — Pass
- **A5 (Minor)**: "action ('view' or 'export')" → Say whether a refresh (US-12) and a pack-ID lookup in "Report a number" (US-11) are audited. Suggested: "action is one of 'view', 'refresh', 'export', 'denied', 'report'." Also consider an AC limiting audit-log search to compliance users. Today nothing says who can search the log.

### US-10 — Pass
- **A5 (Minor)**: "Given an associate opens a client view and later creates a pack" → Say whether (a) a senior RM who creates a pack is also logged, and (b) a US-12 refresh resets the view-open time. Suggested: "Given any user opens a client view and later creates a pack… elapsed time is measured from the first open of that view. Refreshes do not reset it."
- Question, not a failure: "pilot lead (ASSUMPTION: the PM)" is already in the open questions.

### US-11 — Revise
- **A4 (Major)**: "enter the pack ID from its footer and pick a field from that pack's list of fields". No AC covers a pack ID that exists but belongs to a client the user is not assigned to. As written, the tool would show that pack's fields and values to anyone who has the ID. That skips US-08, and the lookup isn't in the US-09 audit. → Add: "**Given** I enter the ID of a pack for a client I am not assigned to **When** I submit **Then** I see 'Pack ID not found' (the same message as for an unknown ID, so the pack's existence is not revealed), no field list or values are shown, and an audit record with action 'denied' is saved (US-09)."
- **A5 (Minor)**: "The pilot lead receives an email by 18:00 … that day" → Say what happens on days with no reports, and for reports saved on non-business days. Suggested: "No email is sent on days with no reports. Reports saved on a non-business day go in the next business day's email."
- Clarity note (no rubric check): "Given I have a pack open When I choose 'Report a number'". The pack is a Word file, so the entry point must be in the tool. Reword to "**Given** I am in the tool **When** I choose 'Report a number' and enter a pack ID…" so engineering doesn't try to put a control inside the document.
- Question, not a failure: only senior RMs can report. Associates are the ones most likely to spot a wrong number while building a pack. Confirm whether they should also be able to report, since the guardrail counts wrong numbers that reach an RM.

## Patterns to coach on
1. **Gaps show up where stories meet, not inside them.** Each story is solid on its own, but the remaining issues come from how stories combine: pack-ID lookup vs access control (US-11/US-08), refresh vs audit and timing logs (US-12/US-09/US-10). When a story adds a new way to reach client data, check it against the access and audit stories.
2. **Timing numbers aren't written the same way everywhere.** Some timings have a p95 qualifier (US-01), others don't (US-12, US-11), and a 5-second target sits next to a 10-second timeout. Agree one pattern ("within X s for 95% of …; after Y s, show Not available") and use it everywhere.
3. **Calculated values need a source too.** The "every number traces to a system of record" rule is strong, but values the tool calculates, such as the converted FX notional, need their inputs (the rate and its source) named, or the rule can't be tested for them.

Housekeeping: the PRD header says the last review covered 11 stories ("10 Pass, 1 Revise"). There are now 12 because US-12 was split out of US-06. Update the header after this re-review.

---

# Round 1 (earlier review of the same PRD, before rewrites)

Reviewed: work/rm-meeting-prep/03-prd.md · Rubric: rubrics/requirements-rubric.md · Date: 2026-11-23

## Summary
11 stories: 10 Pass, 1 Revise, 0 Fail. Top issue: US-06 puts a separate "Refresh" feature inside the stale-flagging story, and that Refresh has no failure case. Overall this is a strong PRD. Every story names a specific role, connects to an outcome, has testable criteria with real values, and covers what happens when things go wrong. The rest is minor wording plus a few questions that need answers before build.

| Story | Verdict | Failed checks |
|-------|---------|---------------|
| US-01 | Pass | none |
| US-02 | Pass | A5 (Minor) |
| US-03 | Pass | none |
| US-04 | Pass | A5 (Minor) |
| US-05 | Pass | A5 (Minor) |
| US-06 | Revise | S3 (Major), A5 (Minor) |
| US-07 | Pass | none |
| US-08 | Pass | none (1 question) |
| US-09 | Pass | none (1 suggestion) |
| US-10 | Pass | A5 (Minor) |
| US-11 | Pass | A5 (Minor), plus 1 question that matters |

No story produces model output, so G1–G4 don't apply. The PRD's "AI behavior" section still sets a boundary and US-07 tests it, which is good practice.

## Findings

### US-01 — Pass
Clear role, outcome tied to the primary metric, timing thresholds, and covers no results, unassigned clients and short queries. Nothing to change.

### US-02 — Pass
- **A5 (Minor)**: "the label says which balance type it is, ledger or available, using the standard decided in the open questions" → This can't be tested until the open question is settled. Once it is, write the answer into the criterion, e.g. "the label reads 'Available balance'." Also note that "the amount to the cent" doesn't fit currencies with no minor unit. Suggest "the amount to the currency's minor unit (ISO 4217)."
- Optional edge case: a client with loans but no deposit accounts. Add "Given a client has no deposit accounts … Then the balance section shows 'No accounts on record'" to match the loans case.

### US-03 — Pass
Strong. The "no CRM fallback" criterion carries out Bet 2 directly and can be tested. Nothing to change.

### US-04 — Pass
- **A5 (Minor)**: "FX notional for the last 90 days" → name the currency for the figure, e.g. "FX notional for the last 90 days, converted to the client's reporting currency at the as-of date, shown with its currency code."
- **Question (not a failure)**: "Given I am not permitted to see treasury data for this client". What decides that permission (treasury portal entitlements, or the US-08 assignment)? Add it to the open question about treasury fields so engineering knows where to check. The brief's "ASSUMPTION: this data can be exposed safely" is still open.
- Optional edge case: a client that doesn't use treasury services at all is different from a client with "no activity in period". Say whether that client shows the section with "No treasury services on record" or hides it.

### US-05 — Pass
- **A5 (Minor)**: "YYYY-MM-DD HH:MM, local time" → say whose local time, e.g. "in the viewer's time zone, with the zone shown (e.g. 2026-11-23 09:14 CET)." This matters for packs read across offices and for the 1-business-day staleness rule in US-06.
- Note: the fourth criterion is a usability-test pass bar, not a feature check. That's fine because it's measurable, but say when it runs (e.g. "before pilot go-live, with at least 3 senior RMs") so it doesn't become a launch blocker nobody scheduled.

### US-06 — Revise
- **S3 (Major)**: "Given a value changed in its source after the view loaded When I choose 'Refresh' Then the new value and its as-of time appear within 5 seconds." → Refresh is a separate feature: the user starts it, and it re-reads every source. It could ship without the flagging, and the flagging could ship without it. Move it to its own story, e.g. "US-12 Refresh the client view: As an associate, I want to re-read all numbers on demand, so that a view I opened earlier is current before I create a pack." Give it its own failure case, which it has none of today: "Given a source does not respond within 10 seconds on refresh, Then that section shows 'Not available: <system> did not respond' and the previous value is not kept."
- **A5 (Minor)**: "more than 1 business day old" → name the business calendar, e.g. "more than 1 business day old, by the pilot market's bank-holiday calendar, measured from the as-of time to the moment the view loads." Also cover a view left open past the threshold: say whether the stale flag appears while the view is open or only on load or refresh.
- **Question**: "data owners may set a different threshold for each source". If each source gets its own threshold, someone has to set and change it somewhere, and no story covers that. Either fix one threshold for the pilot or add a small configuration story.

### US-07 — Pass
Thorough. It covers no generated text, copies the stale flags into the pack, and saves no partial file on failure. "Word" is correctly marked as an assumption in the open questions, so S4 doesn't fail. See the US-11 question about pack IDs: this story should probably state that each created pack gets a stored pack ID.

### US-08 — Pass
Good fail-closed behaviour and removal of revoked access.
- **Question**: "the assignment source". Which system holds who is assigned to which client (CRM? HR? a manually kept list for the pilot)? It isn't in the open questions, but both this story and US-01 depend on it. Add it with data owners or IT as owner.

### US-09 — Pass
- Suggestion, not a failure: compliance will likely want denied attempts from US-08 logged as well. Consider "action ('view', 'export' or 'denied')". Confirm with compliance before build.

### US-10 — Pass
- **A5 (Minor)**: "Given a view is opened and no pack is created within 8 hours When the day ends" → the trigger is unclear (8 hours, or end of day, and in which time zone?). Rewrite: "Given 8 hours have passed since the view was opened and no pack has been created, Then within 15 minutes a record is saved with 'No pack' and no elapsed time."
- **Question**: is "pilot lead" a named person or role on the pilot team? If it's the PM, say so, because US-11 also notifies this person.

### US-11 — Pass
- **A5 (Minor)**: "the pilot lead is notified the same day" → name the channel and timing, e.g. "the pilot lead receives an email by 18:00 local time on the day of the report, listing pack ID, field and reported value."
- **Question (likely rework risk)**: "Given I am viewing a client view or pack record … a record is saved with pack ID". No story builds a stored "pack record" that a senior RM can view in the tool. US-07 only produces a file. Also, a report made from the client view has no pack ID. Decide (a) whether packs are stored with an ID and a view screen, which would need a story or an addition to US-07, and (b) what is saved in place of the pack ID when the report comes from the client view (e.g. client ID plus view timestamp). If you skip this, engineering will find it mid-sprint.
- Optional edge case: the same number reported twice by the same RM. Say whether duplicates are saved or merged, because that affects the guardrail count.

## Patterns to coach on
1. **Criteria that point to undecided things.** Several criteria refer to decisions that haven't been made yet: "the standard decided in the open questions", "the format chosen", an undefined "assignment source" and an undefined treasury permission. The open questions table is good, but each criterion should state the planned answer as an ASSUMPTION so it can be tested now and updated later.
2. **Gaps between stories.** One story relies on something no other story builds: US-11 needs stored packs with IDs that US-07 doesn't create, and US-06's per-source thresholds need a configuration feature that no story defines. Teach a final pass that checks each noun a story relies on is built by some story.
3. **Time and calendar details.** "Local time", "business day" and "the day ends" all come up without saying which time zone or calendar applies. For a pilot that may later grow to other markets, set one rule for time zones and calendars in the non-functional requirements and refer to it from the stories.

Files reviewed:
- work/rm-meeting-prep/03-prd.md
- rubrics/requirements-rubric.md
- work/rm-meeting-prep/02-product-brief.md (searched it only to confirm that Bets 1–3, P1–P4 and the viability risk exist; all story traces resolve)
