# Prototype critique: RM meeting prep

Prototype: `work/rm-meeting-prep/05-prototype/index.html`
PRD: `work/rm-meeting-prep/03-prd.md`
Produced by the prototype-critic agent. First draft for PM review.

## Summary
The prototype is ready for user testing, with limits. It does well on the trust questions: source, as-of time and stale or missing labels are text-based and sit next to every number. It can't test the PRD's speed or the associate's pack workflow, because there is no loading or latency, no export, and no associate sign-in. The top issue is that "Build pack" only shows an on-screen page. Marcus-type users can't judge whether it replaces the 3–4 hour build, and Dana-type users can't judge whether the pack is usable in front of a CFO.

The critic read `index.html` and did not run it. It traced the demo data against the logic by hand. The prototype clock is Wed 21 Oct 2026, so Harbourline's 19 Oct limit-increase item is 2 business days old and correctly shows as stale.

## Persona walkthroughs

### Dana R., Senior RM, 38 clients, ~100 reviews a year [source: 01-discovery-synthesis.md, interview-01-senior-rm.md]
Her goal is a checkable draft. Her bar: she drops a tool "if it's wrong once on a number, or if it takes longer to check than to do it myself."

| Step | What they see | Friction | Severity |
|---|---|---|---|
| Land on the search page | "Find a client" with a search box | The hint text names Harbourline, Northfield, Calder and the unassigned "Meridian". In a real session this gives away the test design and pre-loads the answer. | Med |
| Search "Harbourline" | Result buttons appear on each keystroke; Enter does nothing | Results are instant, so the 3-second claim can't be felt. Enter doing nothing is a minor surprise. | Low |
| Open the client view | The name, ID and "Most recent number as of" sit at the top. A banner reads "1 number stale", with the item listed. | This is strong, and it mirrors the incident behind P3. "Most recent number as of" could be read as "everything is that fresh". It is the newest number, not the oldest. | Med |
| Check numbers against sources | Each row shows Source · field and "As of ...". The stale row has an amber text tag. | Meets her "tell me where it got each thing" need. Labels like "Ledger balance" and "Outstanding principal" are probably familiar to her. The EUR currency account shows USD only, with no native amount or FX rate or time. A conversion is a number whose source she can't check. | Med |
| Read the credit items | "Facility renewal $3,500,000, In review" | It's unclear whether the amount is the facility size or the requested change. | Low |
| Click "Build pack" | A paper-style page with flag box, tables and empty Notes and Talking points | She would try to type in the dashed boxes. They are not editable. She would look for Print or Download and find none. There is no print stylesheet, so the purple prototype bar and app header would print. | High |
| Hit browser Back | Leaves the prototype entirely | There is no history handling, so she loses her place. | Med |
| Ask "what's different since last time?" | Nothing | This is P2, correctly out of scope. Dana raised it herself, so expect it in the session. | Low |

### Marcus T., Associate RM, 4–6 packs a week, waits 1–2 days for treasury reports [source: interview-02-associate-rm.md]
His goal is to stop copying last quarter's pack. His bar: an RM must trust a machine-built pack.

| Step | What they see | Friction | Severity |
|---|---|---|---|
| Sign in | Fixed as "Dana Whitfield (RM)" | There is no associate role and no two-RM assignment (US-08 criterion 2). Marcus can't see "his" clients. The treasury-without-a-request benefit (US-03) is shown to an RM, not to the person who has the pain. | High |
| Open Northfield | The banner reads "3 not available". The treasury rows say "Treasury portal did not respond", with "As of: not read". | Clear and honest, and no zeros are shown. There is no retry or refresh control, so his obvious next move (try again) is missing. | High |
| Open Calder (clean) | No banner, and the pack says "All numbers current." | This is the best happy path. | Low |
| Build a pack | Same tables, with source and as-of per row | There is no file format and no way to put it into the shared-drive template. In the pack, "Not available" rows drop the reason, which appears only in the flag box. | High |
| Look for the time saved | Nothing | There is no timer or in-tool time (US-09), so the 3–4 h comparison can only come from observation. | Low |
| Spot his August error (stale limit) | Harbourline's limit-increase item is flagged stale in the view and the pack | Good fit. Staleness is judged by date only, so a 09:30 item from 3 days ago and one from 3 days ago at 23:59 behave the same. That is fine for a prototype. | Low |

### Priya S., Market Head, budget holder [source: interview-03-market-head.md]
Her funding bar: "prep time down and no drop in accuracy." Her trust bar: "RMs won't use it if it's wrong even once."

| Step | What they see | Friction | Severity |
|---|---|---|---|
| Sees the proto bar and footer | "All clients and numbers fictional." "Nothing here is generated text." | Clear that there is no AI. This reassures her given the six-week model risk review. | Low |
| Looks for pilot evidence | No time or accuracy logging, and no "Report a wrong number" (US-09) | Out of the declared scope (US-01 to US-07). She can't see how success would be proven. | Med |
| Looks for access control | "No clients found" for Meridian, and no audit visibility | Unassigned clients are hidden, as US-01 says. US-08 says an unassigned direct link should show "You do not have access". The two stories disagree and the prototype follows US-01. | Med |
| Looks for AI or cross-sell | Nothing | This is the hoped-for opportunity (P4), deliberately out of scope. Her disappointment is a real risk to buy-in. | Low |

## Acceptance criteria coverage
| Story | Criterion | Status | Evidence |
|---|---|---|---|
| US-01 | Search shows assigned client, selecting opens the view, within 3 s | Partly met | `showResults` filters on `assigned`. Latency isn't simulated. |
| US-01 | Name, ID and latest as-of at top; loads within 5 s | Partly met | `renderView` header meta. No load timing. |
| US-01 | No match shows "No clients found" and no other client names | Met | `.empty`; Meridian is filtered out. |
| US-01 | All sources down shows "Source systems unavailable. Try again later" with retry | Not met | No such state or data. `latestAsOf(c)` returns null and `fmtTime(null)` would throw if every item were null. |
| US-02 | 3 balances and 2 loans with currency, cent amount, as-of | Met | Harbourline data and `fmtValue`. The EUR account is shown converted to USD, with no rate or source time. |
| US-02 | No loans shows "No loans on record" | Met | Calder, `SECTIONS.empty`. |
| US-02 | Core error shows "Not available: Core system did not respond" | Not met | The mechanism exists in `rowHtml`, but no client has a core failure. |
| US-03 | Treasury fields with source and as-of | Met | Harbourline treasury rows. |
| US-03 | No-permission message | Not met | No such state. |
| US-03 | Portal unreachable shows "Not available" and the rest loads | Met | Northfield. |
| US-04 | Type, amount, status, source, as-of | Met | `rowHtml(it, true)`. |
| US-04 | "No open credit items" | Met | Northfield. |
| US-04 | Credit source unreachable | Partly met | The code path is shared, but no demo data exercises it. |
| US-05 | Source, as-of to the minute, and field visible with no more than one click | Met | `.src` block on every row and in the pack. |
| US-05 | Zero numbers missing a source or as-of | Met | `asof` is null only for "Not available" rows, which show "As of: not read". |
| US-05 | Untraceable number is not shown | Met | `state()` returns na if the value or as-of is null. |
| US-05 | 10-number check beats doing it by hand | Needs users | Not testable from code. |
| US-06 | "Stale: last updated ..." for items older than 1 business day | Met | `businessDaysOld`, `tagFor`. |
| US-06 | Reload shows new value | Not met | Static data and no refresh control. |
| US-06 | Missing shows "Not available", never 0 or blank | Met | `rowHtml`. |
| US-06 | Top banner with counts and a list | Met | `flagSummary`, `role="status"`. |
| US-07 | "Create pack" yields a document within 30 s | Partly met | The button is labelled "Build pack". It renders on screen only, with no downloadable document or format. |
| US-07 | Pack values identical to the view | Met | Same data and `fmtValue`. |
| US-07 | Stale and Not available kept, listed first | Met | `flagbox`, `packTable`. |
| US-07 | No narrative, empty notes and talking points | Met | Blank dashed boxes, but not editable. |
| US-08 | Unassigned shows "You do not have access"; audit; assignment removal | Not met | No UI. Conflicts with US-01 as written. |
| US-09 | Time log and "Report a wrong or stale number" | Not met | Out of declared scope. |
| NFR | State conveyed by text, not colour alone | Met | Tags carry text labels. |
| NFR | One source failing doesn't block the others | Met | Northfield. |

## Heuristic pass
- **Next action:** Clear on search and view. There is no retry or refresh, no export from the pack, and the notes boxes look fillable but aren't.
- **System status:** No loading, no "read at" refresh and no in-progress state. Pack timestamps use a fixed fake clock.
- **Plain language:** Good, and "Not available" is used consistently. "Ledger balance" and "Treasury usage summary › FX notional" are banker terms, likely fine for these users.
- **Error prevention and recovery:** "No clients found" is clear. There is no recovery path for unavailable data. Browser Back leaves the app, and "New search" clears the query.
- **AI labelling:** The prototype states that no AI or generated text is present, and the proto bar and watermark mark it as fictional. Nothing needs source labelling beyond the per-number source.
- **Accessibility:**
  - Good: the search has a label, results are real buttons, the focus ring is visible, and `aria-live` is set on results and `role="status"` on the banner.
  - Gaps: no focus move or page title change when the view changes. The view rows are a `ul` styled as a grid, so column headers aren't tied to values for screen readers. The pack uses a real table. The notes boxes are unlabelled. The pack has a `min-width: 600px` and scrolls sideways on mobile.

## Fix before testing
1. Make the pack testable: add Print or Download (CSV or PDF), a print stylesheet that hides the app chrome, and make the notes and talking-points areas editable or clearly labelled as blank for handwriting. Rename "Build pack" to "Create pack", or change the PRD.
2. Add a second sign-in (Marcus, associate, assigned via two RMs) so the associate stories US-03 and US-07 and US-08 criterion 2 can be walked.
3. Remove the "Prototype hint" paragraph from the screen for real sessions, or move it to a facilitator-only note. Tell participants they can search any name.
4. Add a retry or refresh control and a short simulated loading state, so recovery and the speed claim can be reacted to. Add one "all sources down" client, which fixes the `latestAsOf` null crash and covers US-01 criterion 4. Add a "no treasury access" case for US-03.
5. Resolve the US-01 and US-08 conflict on unassigned clients, either "No clients found" or "You do not have access". Decide it in the PRD before testing.
6. Show the EUR figure, rate and rate time for the currency account, or label the row clearly as converted. Clarify whether credit amounts are facility size or requested change.
7. Add history handling or a "back" cue so browser Back doesn't eject testers. Move focus to the client heading on view change and use a real table or ARIA grid for rows.

## Questions to ask real users
1. Before you open anything, how would you check that the first number on this page is right? Show me. (Tests US-05 and Dana's "longer to check than do myself" bar.)
2. What does "Stale: last updated 19 Oct, 16:45" make you do? Would you send this pack as is?
3. Treasury says "Not available". What would you do in the next 5 minutes? Would you still use the rest of the pack?
4. Is "more than 1 business day" the right staleness line for balances, treasury and credit items, or does it differ by source?
5. (Associates) Walk me through what you do with this pack next. What format and template do you need?
6. For the EUR account, what do you need to see to trust the USD figure?
7. What is missing that you would still open another system to find? Does "what changed since last time" outrank anything on this page?
8. (Priya-type) What would you need to see in a pilot to believe prep time dropped and accuracy didn't fall? Is a numbers-only product still worth funding without the cross-sell help?
9. How would you feel about each view being logged to your name?

### What the code tells us and what only users can tell us
- **Known from code:** the source, as-of and stale labels are always present and text-based. Unassigned clients are never shown. No generated text exists. One source failing doesn't break the others.
- **Only users can tell:** whether the labels are quick to check, whether the 1-business-day line is right, whether the pack format works, whether time actually drops, and whether trust survives a missing treasury section. The prototype also can't show desirability, or whether a numbers-only view is enough without P2 and P4.
