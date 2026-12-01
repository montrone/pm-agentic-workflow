# Sales and support kit: Client Numbers View (Pilot Release 1)

*Draft for PM review. Fictional example. Internal pilot only. Release 2026-11-16, 2 Northeast commercial banking teams.*

## Positioning
Client Numbers View gives relationship managers and associates one place to see a client's current balances, loan exposure, treasury usage and open credit items, with the source system and read time next to every number. It replaces gathering from four or five systems, cleaning exports and waiting 1–2 days for a treasury report. It shows only values read from source systems and writes no text about clients. [source: 03-prd.md, Scope and AI behavior; 01-discovery-synthesis.md, P1]

## Proof points tied to the outcome metric
The brief's outcome is **hours to prepare one client review**, with a guardrail of no increase in wrong or stale numbers. **There is no measured baseline yet, and this release does not log time automatically.** Do not quote time saved. Say what the pilot will measure. [source: 02-product-brief.md, Outcome]

1. **Gathering moves into one view.** Balances, loans, treasury usage and credit items load together, so the manual pull and Excel clean-up the interviews described are not needed for these numbers. [source: interview-02-associate-rm.md]
2. **No wait for treasury numbers.** Associates described a 1–2 day wait. The helpdesk file shows a median of 46 hours for treasury report tickets in Q3 2026 (10 tickets, a small sample). [source: 01b-support-ticket-insights.md, Theme 1] The view shows treasury usage on a daily 07:00 refresh.
3. **Every number can be checked, and old ones are flagged.** Source, read time and stale labels support the accuracy guardrail. Five wrong or stale number tickets were logged in Q3. [source: 01b-support-ticket-insights.md, Theme 3]

How the pilot proves it: a time-sample of 5–10 people before and during the pilot, plus a manual time log. [source: 03-prd.md, Outcome; release/scope.md]

## FAQ
**What does it show?** Balances, loan exposure, treasury usage and open credit items for clients you are assigned to.
**Where do the numbers come from?** Core system, treasury portal and credit platform. Each number shows its source and read time.
**How current is it?** Core and credit numbers show their own read times. Treasury refreshes daily at 07:00.
**What does "Stale" mean?** The number is more than one business day old.
**What does "Not available" mean?** The number is missing, could not be traced to a source, or the source did not respond.
**Can it build my pack?** Not in this release.
**Does it use AI?** It shows source values only and writes nothing about clients.
**Who can see a client?** Only assigned RMs and associates. Each client view is logged for compliance.
**Does it show the EUR amount?** Not yet. The EUR account appears converted to USD.

## Likely objections, honest answers
| Objection | Answer |
|---|---|
| "Will it save me time?" | The pilot measures this. There is no measured baseline yet, so we make no time claim. |
| "If one number is wrong, I'm done with it." | Every number shows source and read time, and stale or missing numbers are flagged. We cannot promise zero errors. The pilot checks sample numbers against sources. |
| "Treasury numbers are a day old." | Yes, they refresh once a day at 07:00. Same-day activity is not shown. |
| "Where's the pack?" | Pre-filled packs are deferred. No date is promised. |
| "Can't I just ask treasury?" | You can. This gives self-serve access to the usage fields without a request. |
| "I can't find a client." | You see only assigned clients. Ask your team lead to check your assignment. |
| "The EUR figure looks off." | It is converted to USD. The native amount and rate are not shown yet. |

## Support triage guide
| Report | Likely cause | What to do |
|---|---|---|
| Treasury numbers missing today's trades | Known issue: daily 07:00 refresh | Explain the limit and point to the as-of time. Direct to treasury for same-day activity. |
| EUR account amount differs from the core system | Known issue: shown converted to USD | Explain. The native EUR amount is in the core system. Do not log as a defect. |
| "No clients found" for a known client | Intended behavior for unassigned clients, or a typo | Check spelling, then the user's assignment. Do not confirm whether the client exists. |
| "Not available" on a section | Source did not respond, or a number was untraceable | Note the section and reason text. Ask the user to reload. Escalate if repeated. |
| "Stale" on a number the user believes is current | Source value older than 1 business day | Compare with the source. Escalate to the data owner if the source is current. |
| User says a number is wrong | Possible data defect | Collect client ID, label, as-of time and the source value. Escalate immediately; this threatens the accuracy guardrail. |
| "You do not have access…" | Assignment missing or removed | Direct to the team lead for assignment. Do not grant access ad hoc. |

Support channel: pilot support in Teams, 8:00–18:00 ET.
