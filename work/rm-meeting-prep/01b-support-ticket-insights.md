# Support ticket insights: RM client-meeting prep

*Draft for PM review. Source: `helpdesk-tickets-2026-q3.csv` (30 tickets). Names, client names and account numbers are redacted as `[name]`, `[client]`, `[account]`. Counts were tallied by hand from the file, because the script run was not approved in this session. Re-check any number you plan to quote.*

## 1. Data profile
| Item | What the file shows |
|------|---------------------|
| Tickets | 30, ids HD-24011 to HD-24243. No duplicate ids, no blank fields. |
| Date range | 2 Jul to 29 Sep 2026 (one quarter). By month: Jul 12, Aug 9, Sep 9. |
| Channels | Portal 20, Email 5, Phone 5 |
| Requester role | Associate RM 22, Senior RM 8 |
| Agent categories | Reporting 10, Access 9, Data 6, Other 3, Training 2 |
| Time to resolve | 720 hours in total, median 19 hours, range 1 to 72 |
| Fields present | ticket_id, opened, channel, category, requester_role, subject, description, resolution, hours_to_resolve |
| Fields missing | Requester id (so we can't count unique people), client segment, priority, escalation flag, reopened/linked-ticket flag, system or product affected, status |

**Data quality issues**
- **Categories mislead.** All 6 "Core export garbled" tickets are filed under *Access*, but nobody lost access; the export format is broken. Two "Training" tickets are really missing standards or documentation (see theme 6). Three "Other" tickets belong to three different themes.
- **Resolution time is ambiguous.** For treasury report requests the resolution is "Routed to Treasury Ops queue" yet the hours run 30 to 44. We can't tell whether the clock measures routing or waiting for the report. The "delayed" follow-ups (48 to 71 hours) suggest it includes the wait. ASSUMPTION: the clock runs until the report arrives.
- **Repeat contacts can't be linked.** Without a requester id we can't tell whether "Core export garbled" ×6 is one person or six. All we know is the role.
- **Personal data was present in free text** (requester or colleague names in 4 tickets, an extension number, client names in 4 tickets, account numbers in 2 tickets). It is incidental to the analysis and is redacted here, but the raw CSV should be handled as client-confidential.
- **Helpdesk bias.** Tickets only show problems an RM chose to raise with IT. Pain RMs absorb quietly never shows up here. One ticket (HD-24140) was closed as "not an IT issue" for exactly this reason.

## 2. Ranked themes
Each ticket is assigned to one theme by reading its description, not by its category.

| Rank | Theme | Tickets | Share | Trend (Jul / Aug / Sep) | Median hours | Who | Likely root cause |
|------|-------|---------|-------|-------------------------|--------------|-----|-------------------|
| 1 | Treasury usage reports are slow to arrive | 10 | 33% | 4 / 3 / 3, flat | 46 | Associate RM 9, Senior RM 1 | Process problem (manual request queue) |
| 2 | Core system export opens garbled | 6 | 20% | 2 / 2 / 2, flat | 4 | Associate RM 6 | Product defect (known, unfixed) |
| 3 | Wrong or stale numbers in the pack | 5 | 17% | 2 / 1 / 2, flat | 22 | Associate RM 3, Senior RM 2 | Data problem (CRM sync) plus process problem (copy-forward) |
| 4 | Treasury officer call notes can't be found | 2 | 7% | 1 / 1 / 0 | 19 | Senior RM 2 | Process problem (notes live in a different system) |
| 5 | Locked out of the treasury portal before a meeting | 2 | 7% | 1 / 0 / 1 | 2 | Senior RM 2 | Access process (password reset) |
| 6 | Don't know where data lives or which definition to use | 3 | 10% | 1 / 2 / 0 | 2 | Associate RM 2, Senior RM 1 | Training gap and missing standard |
| 7 | Pack template and shared drive problems | 2 | 7% | 1 / 0 / 1 | 38 (5 and 72) | Associate RM 2 | Process problem (no template owner routine) |

Trends: with three months and counts this small, "flat" means no visible change. We can't call anything rising or falling.

## 3. Theme detail

### Theme 1. Treasury usage reports are slow to arrive (10 tickets, 33%)
- **Volume:** 10 of 30. Five are requests (HD-24019, 24077, 24131, 24178, 24214) and five are chasers about a request already made (HD-24052, 24102, 24148, 24192, 24229).
- **Severity:** This theme holds 478 of the 720 total resolution hours (66%). Median 46 hours, mean 48, range 30 to 71. Four of the ten took more than 48 hours (HD-24102, 24148, 24192, 24229). Every ticket ties to a client meeting or review pack with a deadline.
- **Who:** Associates, 9 of 10. The one senior RM request was for a single account.
- **Root cause hypothesis:** Process problem. The helpdesk routes every request to the Treasury Ops queue, and there is no self-service. Requests are for the same things each time (usage summaries, FX counts or notional for 90 days, payments volume).
- **Examples:**
  - "Requested treasury report Monday, still waiting Wednesday. Meeting is tomorrow." [ticket: HD-24052]
  - "Need FX trade counts last 90 days for 3 clients for review packs next week." [ticket: HD-24077]
  - "Treasury report for review pack not received after 3 days." [ticket: HD-24148]
- **Signal or noise:** Signal. Present every month, across two request types, with no sign of a fix.

### Theme 2. Core system export opens garbled (6 tickets, 20%)
- **Volume:** 6 of 30 (HD-24011, 24071, 24118, 24155, 24185, 24236), two per month.
- **Severity:** Fast to resolve (3 to 6 hours) but it comes back every time. One requester says "Same issue as last time" and another asks "Is there a fix coming?" The answer in HD-24118 is "Known issue; legacy CSV workaround". Each use costs an associate a Text to Columns cleanup, and the first ticket says balances were needed for a pack the next day.
- **Who:** Associates only, 6 of 6.
- **Root cause hypothesis:** Product defect. IT knows about it and has only a workaround. Filed as *Access*, so it is easy to miss in category reports.
- **Examples:**
  - "Core system export for client [client] opens with merged columns in Excel. Need balances for review pack tomorrow. - [name]" [ticket: HD-24011]
  - "Export from core system again has merged columns. Same issue as last time." [ticket: HD-24071]
  - "Merged columns in core export. Is there a fix coming?" [ticket: HD-24118]
- **Signal or noise:** Signal for a defect, but the cost per ticket is small. The larger cost is the unlogged cleanup each time, which tickets can't measure.

### Theme 3. Wrong or stale numbers in the pack (5 tickets, 17%)
Two distinct causes sit under one theme:
- **3a. CRM credit limit not synced (HD-24040, 24126, 24207).** Mean 24 hours. The credit platform is the system of record; the CRM field "not synced since May" (HD-24040, July) was still "not synced" in HD-24207 (September). Corrected manually each time.
- **3b. Pack copied from the previous quarter (HD-24085, 24243).** Both are Senior RMs. Resolution: "no system fault". The numbers were out of date because the pack was built from an old export.
- **Severity:** Money and credibility. In HD-24085 a client corrected the RM in the meeting. In HD-24126 the RM caught the error the morning of the meeting. For the other three tickets the text doesn't say whether the error reached the client.
- **Root cause hypothesis:** 3a is a data problem (a sync that has been broken since May). 3b is a process problem: copying a prior pack forward carries errors and omissions forward.
- **Examples:**
  - "Line of credit limit in CRM shows 2.5M but credit platform shows 3M for [client]. Which is right?" [ticket: HD-24040]
  - "Loan exposure in my prep pack was last quarter's figure. Client corrected me in the meeting. Embarrassing. [name] asked me to log it." [ticket: HD-24085]
  - "Exposure in pack didn't include new asset finance drawdown from last week." [ticket: HD-24243]
- **Signal or noise:** Signal. Five logged cases in three months, from both roles.

### Theme 4. Treasury officer call notes can't be found (2 tickets, 7%)
- **Volume:** 2 (HD-24058, 24163), both Senior RMs, 18 to 20 hours.
- **Cause:** Treasury officer notes are kept in the treasury portal's activity log, not in the CRM. Both RMs expected them in the CRM.
- **Examples:**
  - "Treasury officer met client last month but I can't find notes in CRM. Where do TO notes live?" [ticket: HD-24058]
  - "Client said they told our treasury officer about a new FX need. Nothing in CRM. Where are TO notes?" [ticket: HD-24163]
- **Signal or noise:** Small count, but the second ticket describes a possible missed sales lead. Only RMs who bothered to ask would appear here, so it likely understates the problem.

### Theme 5. Locked out of the treasury portal before a meeting (2 tickets, 7%)
- **Volume:** 2 (HD-24033, 24199), both Senior RMs, resolved in 3 and 1 hours, both urgent (client review at 2pm; call in 30 minutes).
- **Signal or noise:** Probably noise for this initiative. Fixed quickly, and the requester ids are missing so this could be one person. It does show that RMs open the treasury portal right before meetings.

### Theme 6. Don't know where data lives or which definition to use (3 tickets, 10%)
- **Volume:** 3 (HD-24090, 24170, 24140).
- **Details:**
  - HD-24090: a new associate asked which system holds covenant status.
  - HD-24170: "Ledger vs available balance for review pack - which one do RMs want?" Resolution: "Referred to RM; no standard defined".
  - HD-24140: a senior RM says prep "takes me half a day across 5 systems" and asks whether any tool exists. Closed as "not an IT issue" in 1 hour.
- **Root cause hypothesis:** Training gap and a missing standard. There's no agreed pack definition for balances.
- **Examples:**
  - "Not really a ticket. Prep for each review takes me half a day across 5 systems. Is there any tool for this?" [ticket: HD-24140]
  - "New to team. Which system holds covenant status for commercial loans?" [ticket: HD-24090]
- **Signal or noise:** Low count, but HD-24140 is the only ticket that states the whole problem, and HD-24170 points to a decision the PRD must make.

### Theme 7. Pack template and shared drive problems (2 tickets, 7%)
- **Volume:** 2 (HD-24110, 24221). Associates.
- **Details:** HD-24110: permissions broke after a team folder move (fixed in 5 hours). HD-24221: "The review pack template on shared drive still has the old product list." The template owner was notified, and the ticket took 72 hours, the longest in the file.
- **Signal or noise:** Two unrelated events. Notable only because the template is the base for copy-forward packs (see 3b).

## 4. Link to discovery synthesis
Compared with `01-discovery-synthesis.md`. Tickets show what breaks, not what the RM is trying to achieve.

| Discovery problem | Tickets say | Verdict |
|-------------------|-------------|---------|
| **P1.** Hours gathering numbers from several systems | HD-24140 (senior RM): "half a day across 5 systems". Themes 1 and 2 are two of the specific frictions: waiting for treasury reports, and cleaning core exports. | **Confirms.** Cleanup is now shown as a known, recurring defect, not only a habit. |
| **P1 detail.** Associate waits "1 to 2 days" for a treasury report | Median 46 hours, range 30 to 71; 4 of 10 over 48 hours | **Extends.** The wait is at the top of, and often beyond, the range the associate gave. |
| **P2.** Don't know what colleagues discussed with the client | Theme 4: two senior RMs can't find treasury officer notes; one involves a new FX need the client says they raised | **Confirms** the treasury gap. Tickets can't show the "what changed since last time" part. |
| **P3.** Can't be sure the numbers are right | Theme 3: 5 logged cases in 3 months from both roles; one reached the client | **Confirms and strengthens.** The synthesis counted 1 incident; tickets show 5, and the CRM sync issue is a systemic cause, not a one-off. |
| **P4.** No time to pick the product to raise | HD-24163 (a missed FX need) is the only link; FX data requests (HD-24077, 24178) suggest RMs do look at product usage. This is inference. | **Weak or no evidence.** Tickets neither confirm nor contradict it. |
| Synthesis: "the associate's August pack showed an old line-of-credit limit, caught by the RM" | HD-24126 (August, associate) matches this description | **Corroborates** the interview incident. |

**New from tickets, not in the synthesis**
1. The CRM credit-limit field has been out of sync since May and was still wrong in September. Any tool that reads the CRM will inherit that error; the credit platform is the system of record [ticket: HD-24040, HD-24207].
2. The core export defect is known and unfixed [ticket: HD-24118].
3. There is no standard for which balance (ledger or available) goes in a pack [ticket: HD-24170]. A trusted draft needs this decided.
4. Two stale-exposure incidents came from copying a prior pack, with "no system fault" [ticket: HD-24085, HD-24243]. This matches the copy-forward workaround in the interviews.

**Contradictions:** None found. HD-24140's "half a day" is more than the 2.5 hours the senior RM gave in interview. It is one unmeasured estimate against another, so it is not a contradiction.

## 5. Open questions
| Question | Why it matters | Who can answer |
|----------|---------------|----------------|
| Is the 30 to 71 hour clock measuring routing time or time to receive the report? | Sets the true size of theme 1 | Helpdesk lead |
| Are the core export tickets one associate or several? | A single user is a nuisance; many users is a platform defect | Helpdesk (requester ids) |
| Why has the CRM credit-limit sync been broken since May, and who owns the fix? | Determines whether a prep tool can pull from the CRM or must pull from the credit platform | CRM and credit platform owners |
| What does Treasury Ops do when a request arrives, and how many such requests come outside the helpdesk? | The helpdesk only sees requests routed through it | Treasury Ops |
| Which balance should a review pack show? | Needed for requirements | Senior RMs, the market head's team |
| How many wrong numbers reach clients that never become tickets? | Tickets count only what RMs chose to log | RMs in interview; any incident log |
| What do RMs actually do when the treasury report is late? (skip it, call someone, send the client a partial pack?) | Tickets show the wait, not the consequence | Associates and RMs |
| Why are the same RMs and associates not raising prep time as a ticket? | HD-24140 was closed as "not an IT issue"; there is no channel for this | Interviews |

## 6. Interview questions this suggests
- "Think of the last time a treasury report was late. What did you do?"
- "Walk me through what you do when the export opens with merged columns. How long does it take, and do you ever skip it?"
- "Have you ever found a number in a pack you didn't trust? How did you find out?"
- "Where do you look for what a treasury officer has said to a client?"
