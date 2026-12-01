# Discovery synthesis: RM client-meeting prep

*Draft for PM review, 2026-11-23. This draft adds the Q3 help-desk tickets. All source files are labelled fictional demo data. Interview numbers are what people said, not measured figures. Ticket counts are counts of tickets someone chose to log, not incident rates.*

**Sources (N = 4):**
| # | File | Who | Notes |
|---|------|-----|-------|
| 1 | interview-01-senior-rm.md | Dana R., Senior RM, Commercial Banking (mid-market), 14 yrs | 2026-10-05, 35 min. 38 clients, ~100 reviews a year |
| 2 | interview-02-associate-rm.md | Marcus T., Associate RM, 1.5 yrs, supports two senior RMs | 2026-10-07, 30 min. Builds 4–6 prep packs a week |
| 3 | interview-03-market-head.md | Priya S., Market Head, Northeast (22 RMs, 9 associates), owns tech and ops budget | 2026-10-09, 25 min. Budget holder |
| 4 | helpdesk-tickets-2026-q3.csv | 30 help-desk tickets, 2026-07-02 to 2026-09-29. 22 from associate RMs, 8 from senior RMs | Behavioural data. At least two tickets come from interviewees (Marcus, Dana), so this source partly overlaps the interviews |

## Summary
Preparing for a client review means pulling numbers and notes from four or five systems. Each meeting takes a senior RM about 2.5 hours and an associate 3–4 hours. All four sources show this. The help-desk data adds two things the interviews could not. First, **stale or mismatched numbers are a recurring system problem, not a one-off**: 5 tickets in one quarter, and in one of them a client corrected the RM during the meeting. One root cause is a CRM credit field that has not synced since May. Second, **associates wait about two days for every treasury report**: 10 tickets, an average of about 48 hours and up to 71. The budget holder wants the saved time reinvested in cross-sell. We still have no one from treasury, model risk, compliance or the data-owning teams, and those groups can block or unblock this.

## Problems, ranked

### P1. "I spend hours gathering numbers from several systems before I can think about the client."
- **Frequency:** 4 of 4 sources. Three interviews, plus 17 of 30 tickets: 10 about treasury reports, 6 about broken core exports and 1 asking for a prep tool.
- **Severity:**
  - Dana: about 2.5 hours for a client she knows well, plus about 1 more hour if the market head joins. About 100 reviews a year.
  - Marcus: 3–4 hours per pack and 4–6 packs a week.
  - Treasury reports: 10 tickets routed to the Treasury Ops queue. The 5 first requests took 30–44 hours to resolve and the 5 follow-up "still waiting" tickets took 48–71 hours. The average across all 10 is about 48 hours. This is our arithmetic on the `hours_to_resolve` column.
  - Core export: the same "merged columns" defect was logged 6 times in 3 months. It is a known issue with no fix, only a workaround.
  - Priya, a guess she never measured: 2–3 hours a meeting across about 1,900 reviews a year. That implies roughly 3,800–5,700 hours a year. This is our arithmetic on her estimate.
- **Today's workaround:**
  - Associates copy last quarter's pack from a shared drive.
  - They export from the core system using the legacy CSV option, then clean the file in Excel with Text to Columns.
  - They request treasury reports by ticket and wait for them.
  - A senior RM asked the help desk whether any tool exists. The ticket was closed as "not an IT issue". No team owns this problem today.
- **Who has it / who pays:** RMs and associates have the problem, and associates carry most of the legwork (22 of 30 tickets). The market head holds the budget. She wants the saved time moved to client contact and cross-sell. They want a draft they can trust. Both groups want less gathering.
- **Evidence:**
  - "That's four or five systems. It took me about two and a half hours, and that's for a client I know well." [source: interview-01-senior-rm.md]
  - "Exporting. The core system exports to a format I have to clean in Excel." [source: interview-02-associate-rm.md]
  - "Requested treasury report Monday, still waiting Wednesday. Meeting is tomorrow." [source: helpdesk-tickets-2026-q3.csv, HD-24052]
  - "Prep for each review takes me half a day across 5 systems. Is there any tool for this?" [source: helpdesk-tickets-2026-q3.csv, HD-24140]
  - "The prep time is eaten by gathering data, so there's no time left to think." [source: interview-03-market-head.md]
- **Feature hints heard:** "If the numbers were just there, current, in one place." (Marcus). Dana asked for a draft brief that pulls the numbers. We record both as hints. The underlying job is to get current numbers without collecting them by hand.

### P2. "I can't be sure the numbers in a pack are right, and a stale one reaches the client."
*Moved up from P3. The tickets turn a single anecdote into a recurring pattern with a system cause.*
- **Frequency:** 4 of 4 sources.
  - Marcus described one incident in his interview.
  - Dana and Priya raised the risk as a fear.
  - 5 tickets: 3 credit limits that did not match and 2 stale exposure figures.
  - 1 more ticket shows there is no agreed definition of which balance to use.
- **Severity:**
  - In HD-24085 the client corrected the RM during the meeting.
  - In HD-24126 the RM caught a wrong figure on the morning of the meeting. This is the same August incident Marcus described, so it is not a separate case.
  - Dana and Priya both said one wrong number in front of a client ends use of any tool.
- **Root causes seen in the data:**
  - The CRM line-of-credit field has not synced with the credit platform since May. The credit platform is the system of record [source: helpdesk-tickets-2026-q3.csv, HD-24040]. This shows up 3 times across different clients.
  - Packs are built from a prior quarter's pack or export. The help desk closed both stale-exposure tickets as "no system fault" (HD-24085, HD-24243).
  - Nobody has defined whether a pack should show the ledger balance or the available balance: "Referred to RM; no standard defined" [source: helpdesk-tickets-2026-q3.csv, HD-24170].
- **Today's workaround:** The RM reviews the pack before the meeting. Mismatches are fixed by hand. The help desk routes these tickets but does not treat them as faults. The pain is high and mostly hidden.
- **Who has it / who pays:** The RM carries the reputational risk. Priya carries the franchise risk, and she asked an RM to log one incident. The associate builds the pack but cannot see the error.
- **Evidence:**
  - "Loan exposure in my prep pack was last quarter's figure. Client corrected me in the meeting. Embarrassing." [source: helpdesk-tickets-2026-q3.csv, HD-24085]
  - "sometimes last quarter's pack had a mistake and I carry it forward without knowing." [source: interview-02-associate-rm.md]
  - "If it makes something up, I'm the one in front of the CFO." [source: interview-01-senior-rm.md]
  - "RMs won't use it if it's wrong in front of a client even once. Trust is everything." [source: interview-03-market-head.md]
- **Feature hints heard:** Dana wants it to "tell me where it got each thing so I can check it". We read this as the job of verifying a pack quickly. The tickets add a point: any tool has to read from the system of record, not from the CRM copy.

### P3. "I walk into a meeting without knowing what changed since last time or what my colleagues already discussed with the client."
- **Frequency:** 4 of 4 sources.
  - Dana and Marcus describe it directly.
  - Priya names treasury notes as a gap.
  - 2 tickets from senior RMs could not find treasury officer notes.
- **Severity:**
  - Dana says it happens about once a quarter for her and more often for newer RMs. She describes lost credibility.
  - In HD-24163 a client had told a treasury officer about a new FX need. That is a missed cross-sell signal. No dollar value was given.
  - Marcus says "what's different?" is the question his RM always asks.
- **Today's workaround:** Read CRM call notes, which are written inconsistently. Treasury officer notes live in the treasury portal's activity log, not the CRM [source: helpdesk-tickets-2026-q3.csv, HD-24058]. So the notes are there, but RMs don't know to look in a second system.
- **Who has it / who pays:** RMs feel it. Priya sees it as a quality gap. Treasury officers write the notes and were not interviewed.
- **Evidence:**
  - "I've walked into meetings and the client said "as I told your colleague last month" and I had no idea." [source: interview-01-senior-rm.md]
  - "Client said they told our treasury officer about a new FX need. Nothing in CRM. Where are TO notes?" [source: helpdesk-tickets-2026-q3.csv, HD-24163]
  - "because that's what my RM actually asks me: "what's different?"" [source: interview-02-associate-rm.md]
  - "Treasury officers. They meet the same clients and their notes are a big gap." [source: interview-03-market-head.md]
- **Feature hints heard:** "tell me what changed since last time" (Dana), and a view of changes since the last pack (Marcus). The job is to see what is new and what other bankers have already said to the client.

### P4. "I don't have time left to work out which product to raise with this client."
- **Frequency:** 2 of 4 sources. Only Priya states it as a problem. Dana mentions choosing "two or three things I want to raise" but does not say she lacks time for it. The tickets do not touch it, apart from the indirect HD-24163.
- **Severity:** Priya links it to a cross-sell rate of about 11% against her hoped-for 15%. That figure is her estimate and has not been checked against any data. The link between prep time and cross-sell is her belief, not something the evidence shows.
- **Today's workaround:** Dana picks a product from her own knowledge. The pack template's product list is out of date (HD-24221).
- **Who has it / who pays:** Priya holds the budget and the growth target. RMs did not raise this as a pain.
- **Evidence:** "RMs go in prepared on the numbers but not on the opportunity." [source: interview-03-market-head.md]
- **Feature hints heard:** None stated. Treat this as a hypothesis.

### Smaller pain seen only in tickets
- **Access lockouts just before client meetings:** 2 treasury portal lockouts for senior RMs (HD-24033, HD-24199) and 1 lost shared-drive permission (HD-24110). These are low in volume but always time-critical.
- **New staff can't find where data lives:** for example, which system holds covenant status (HD-24090). This matches Marcus: "I don't know where everything lives yet." [source: interview-02-associate-rm.md]

## Constraints that shape any solution
- **Model risk review:** "anything generating content about clients goes through our model risk review, which takes about six weeks." [source: interview-03-market-head.md]
- **Compliance and data handling:** "We can't paste client data into just anything." [source: interview-02-associate-rm.md]
- **Adoption bar:** Dana would drop a tool "If it's wrong once on a number. Or if it takes longer to check than to do it myself." [source: interview-01-senior-rm.md]
- **Funding bar:** "A pilot with one or two teams. Show me prep time down and no drop in accuracy." [source: interview-03-market-head.md]
- **Systems of record:** the credit platform, not the CRM, is the source for limits and covenants. Treasury officer notes live in the treasury portal [source: helpdesk-tickets-2026-q3.csv, HD-24040, HD-24058, HD-24090]. Any tool that reads the CRM copy will inherit the May sync gap.
- **Existing AI tools:** Copilot in Outlook and Teams "can't see the core banking data". [source: interview-02-associate-rm.md]

## Segments and differences
- **Associate vs senior:**
  - Associates log 22 of the 30 tickets. Their tickets are about gathering: treasury reports, exports and where data lives.
  - Seniors' tickets are about consequences in front of the client: stale numbers in a meeting, missing notes, and lockouts minutes before a call.
  - So the associate feels the time cost and the senior feels the trust cost.
- **Polish for leadership:** Dana adds about an hour when the market head attends. She is the only source that mentions this.
- **Buyer vs user:** Priya wants proof that time goes down with no loss of accuracy. Dana wants checking to be fast. Both point to numbers that can be traced back to their source.
- **No regional or segment comparison is possible.** All sources appear to come from one commercial banking market.

## Gaps and bias check
- **Missing voices:**
  - Treasury officers and Treasury Ops. They own 10 of 30 tickets' worth of delay and the notes gap.
  - Model risk and compliance, who gate the launch.
  - Credit officers.
  - Data owners for the core system, CRM sync and treasury portal.
  - Other markets and segments.
  - Clients.
  - Newer RMs.
- **Proxy voices:** Priya speaks for 31 people with figures nobody has measured. Dana speaks for "newer RMs".
- **Ticket data limits:**
  - It covers one quarter.
  - People log only what they think IT can fix. The prep-time ticket was closed as out of scope, which suggests many similar complaints are never logged.
  - At least 2 tickets come from our interviewees, and HD-24126 is the same incident Marcus described. Do not count it twice.
  - Ticket names and account numbers are deliberately left out of this document.
- **Sample size:** three interviews, one per role. Agreement among them is not the same as prevalence.
- **Possible leading:** the interviewer raised AI tools with Marcus. Nobody brought up AI unprompted.

## Open questions
| Question | Why it matters | Who can answer |
|----------|---------------|----------------|
| How long does prep really take, measured? (ASSUMPTION: 2–3 hours a meeting, per Priya's guess) | The business case rests on cutting this time | Time-sample of 5–10 RMs and associates |
| Does better prep lift cross-sell, or do other factors explain 11% vs 15%? (ASSUMPTION from Priya) | Without this, the outcome metric is a belief | Priya, sales analytics |
| Can treasury usage data be read directly instead of requested? Why does it take about 2 days? | It is the largest single wait in the data | Treasury Ops |
| Will the CRM credit sync be fixed, or must a tool read the credit platform directly? | It sets how accurate any pack can be | CRM and credit platform data owners |
| Which balance should a pack show, ledger or available? | There is no standard today (HD-24170). A tool needs one | Priya or RM leadership |
| How often do wrong numbers reach clients? (5 logged tickets in a quarter is a floor, not a rate) | It sets the baseline for "no drop in accuracy" | Associates and RMs, a short incident log during the pilot |
| What would model risk need to see? Could a numbers-only pilot run before the six-week review? | It sets the timeline and scope | Model risk, early |
| Would treasury officers change where or how they write notes? | It decides whether P3 is a search problem or a process problem | Treasury officers |
| Is the pain the same in other markets and segments? | It decides whether the work scales beyond a pilot | RMs from other markets, help-desk data from other markets |
