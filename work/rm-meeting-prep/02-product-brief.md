# Product brief: RM client-meeting prep, current numbers in one place

**Owner:** PM · **Status:** Draft, awaiting PM sign-off on the problem, metric and kill criteria · **Date:** 2026-11-23

## Problem
Before a client review, relationship managers (RMs) and associates gather balances, loan exposure, treasury usage and notes from four or five systems by hand. A senior RM says it takes about 2.5 hours and an associate says 3–4 hours. Every treasury report is a ticket that takes about 48 hours on average, and up to 71. The packs built this way are not reliable. In one quarter there were 5 tickets about stale or mismatched numbers. In one of those, a client corrected the RM during the meeting, and one cause is a CRM credit field that has not synced since May. [source: 01-discovery-synthesis.md, Summary, P1, P2]

## Who
- **Primary user:** associates who build the packs (22 of 30 tickets), and the RMs who present them and carry the trust risk. [source: 01-discovery-synthesis.md, Segments]
- **Buyer / budget holder:** Priya, Market Head, Northeast (22 RMs, 9 associates). She will fund "A pilot with one or two teams. Show me prep time down and no drop in accuracy." [source: 01-discovery-synthesis.md, Constraints]

## Outcome
| Metric | Baseline | Target | How measured |
|--------|----------|--------|--------------|
| Hours to prepare one client review (primary) | Self-reported only: ~2.5 h for a senior RM, 3–4 h for an associate. **No measured baseline.** [source: 01-discovery-synthesis.md, P1] | ASSUMPTION: 50% lower than the measured baseline. PM to confirm | Time-sample of 5–10 RMs and associates before the pilot, repeated with the pilot teams |
| Wait for treasury usage data (secondary) | About 48 h on average, across 10 tickets in Q3 [source: 01-discovery-synthesis.md, P1] | Same day | Ticket timestamps compared with when data is available in the tool |
| Wrong or stale numbers reaching an RM or client (guardrail) | At least 5 logged tickets in Q3. This is a floor, not a rate [source: 01-discovery-synthesis.md, P2] | Zero unflagged in the pilot | Pilot incident log, plus a spot-check of pack numbers against the systems of record |

**First task:** measure the prep-time baseline. Without it, the pilot cannot show that prep time went down, and that is the funding bar.

## Bets
1. We believe a single client view that reads current numbers from the systems of record and shows the source next to each number will cut gathering time for associates and RMs without losing accuracy. All four sources named gathering as the cost, and Dana wants it to "tell me where it got each thing so I can check it". [source: 01-discovery-synthesis.md, P1, P2]
2. We believe that reading credit limits and covenants from the credit platform, not the CRM copy, will remove the stale-limit errors associates carry forward today. 3 of the 5 accuracy tickets trace to the CRM field that has not synced since May. [source: 01-discovery-synthesis.md, P2]
3. We believe self-serve treasury usage data for associates will remove the roughly 2-day wait, because 10 of 30 tickets are treasury report requests or chasers. ASSUMPTION: this data can be exposed safely. [source: 01-discovery-synthesis.md, P1]

## Scope
- **In:** P1, current numbers without manual collection, for one mid-market commercial banking team. It covers balances, exposure, credit limits, covenants and treasury usage, with the source and an "as of" date on every number. The first version shows numbers only and generates no text about clients.
- **Not now:**
  - P3, what changed since last time and what treasury officers told the client. The notes exist in the treasury portal, so this is the cheapest next step.
  - P4, choosing which product to raise. Only Priya's belief supports it.
  - Generated summaries about clients, which trigger the six-week model risk review.
  - Fixing the core-export defect or the CRM sync. We route around both. [source: 01-discovery-synthesis.md, P3, P4, Constraints]

## Risks
| Risk | What could be wrong | How we'll test it |
|------|--------------------|-------------------|
| Value | Once measured, gathering may be a small share of prep time. Saved time may not become client time. | A baseline time-sample that splits gathering from thinking and writing |
| Usability | RMs drop a tool "If it's wrong once on a number. Or if it takes longer to check than to do it myself." | A prototype test that times an RM checking a pack against its sources |
| Feasibility | Read access to the core system, credit platform and treasury portal is unknown. Treasury data may only exist through Treasury Ops. | Data-owner and Treasury Ops conversations. List the fields and confirm each can be read |
| Viability | Model risk review or compliance may block it, or a review may take about 6 weeks | Ask model risk now whether a numbers-only view with no generated text needs the full review |

## Kill criteria
Stop or pivot if any of these is true after the first test with pilot RMs and associates:
- Measured prep time falls by less than 30%. ASSUMPTION: PM to confirm the threshold.
- Any wrong number reaches an RM unflagged in the test set, or checking a pack takes as long as building one.
- The baseline shows gathering is under a third of prep time. ASSUMPTION: PM to confirm.
- Model risk will not allow a numbers-only view without the full review, and treasury data cannot be read directly.

## Open questions
- What is the measured prep time, and how is it split between gathering and thinking?
- Can treasury usage data be read directly? Why does a report take about 2 days?
- Which balance should a pack show, ledger or available? No standard is defined today.
- What would model risk need to see for a numbers-only view?
- Does the pain look the same outside this market?

*Source for all open questions: 01-discovery-synthesis.md, Open questions.*
