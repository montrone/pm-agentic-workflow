# PRD: RM client-meeting prep, current numbers in one place

**Owner:** PM · **Brief:** [02-product-brief.md](02-product-brief.md) (approved by PM 2026-11-23) · **Status:** Draft. Reviewed twice by `requirements-reviewer` on 2026-11-23: round 1 covered 11 stories (10 Pass, 1 Revise) and round 2 covered 12 (11 Pass, 1 Revise). The PM approved the rewrites from both rounds, and they are applied. Not re-reviewed since round 2.

Plain-language terms used in this document:
- **RM**: relationship manager.
- **Associate**: an associate RM who builds packs for one or more senior RMs.
- **Pack**: the prep document for one client review.
- **System of record**: the system the bank treats as the official source for a number. The credit platform is the system of record for limits and covenants, and the CRM is not.
- **As-of time**: when a number was read from its system of record.

## Outcome
| Metric | Baseline | Target | How measured |
|--------|----------|--------|--------------|
| Hours to prepare one client review (primary) | Self-reported: ~2.5 h for a senior RM, 3–4 h for an associate. **No measured baseline.** | ASSUMPTION: 50% lower than the measured baseline | Time-sample of 5–10 RMs and associates before and during the pilot |
| Wait for treasury usage data (secondary) | About 48 h on average across 10 Q3 tickets | Same day | Ticket timestamps compared with data availability in the tool |
| Wrong or stale numbers reaching an RM or client (guardrail) | At least 5 logged tickets in Q3 (a floor, not a rate) | Zero unflagged in the pilot | US-11 reports, plus a spot-check against the systems of record |

[source: 02-product-brief.md, Outcome]

**Prerequisite (not a story):** measure the prep-time baseline, split into gathering vs thinking and writing, before the pilot starts.

**Scope:** problem P1, for one mid-market commercial banking team. The product shows numbers only and **generates no text about clients**.

## User journey
Primary users: the associate, who builds packs, and the senior RM, who presents them. [source: 01-discovery-synthesis.md, Segments]

| Step | Today | Target | Story |
|------|-------|--------|-------|
| 1. Pick the client | The RM sends the associate a list on Monday | Associate opens the client in one tool | US-01 |
| 2. Gather balances and loan exposure | Export from the core system, then fix merged columns in Excel (logged 6 times in Q3) | Shown current in the client view | US-02 |
| 3. Gather credit limits and covenants | Read from the CRM, which has not synced since May, or from the credit platform | Read from the credit platform only | US-03 |
| 4. Gather treasury usage | Ticket to Treasury Ops, wait about 48 h | Shown in the client view, self-serve | US-04 |
| 5. Check the numbers | The RM reviews the pack, and errors are carried forward from last quarter's pack | Source and as-of time on every number. Stale or missing numbers are flagged, and the view can be refreshed | US-05, US-06, US-12 |
| 6. Build the pack | Copy last quarter's pack and update it, 3–4 h | Export a pack from the current view | US-07 |
| 7. Protect client data | Informal | Only assigned clients are visible, and every view and export is logged | US-08, US-09 |
| 8. Prove it worked | Not measured | In-tool time and RM-reported errors are logged | US-10, US-11 |

[source: 01-discovery-synthesis.md, P1, P2]

Notes, "what changed since last time" and talking points stay as they are today.

## User stories

### US-01 Find and open an assigned client
**As an** associate in the pilot team, **I want** to search for a client I support and open that client's view, **so that** prep starts in one place instead of four or five systems (primary metric).

**Acceptance criteria**
- **Given** I support client "Acme Co" **When** I type "Acme" in client search **Then** Acme Co appears in the results within 3 seconds for 95% of searches in the pilot. Selecting it opens the client view.
- **Given** the client view is open **When** it finishes loading **Then** the client name, client ID and the oldest as-of time shown appear at the top. The view loads within 5 seconds for 95% of loads.
- **Given** my search matches no client I support (including clients that exist but are not assigned to me) **When** I search **Then** I see "No clients found" and no other client's name.
- **Given** fewer than 2 characters are typed **When** I search **Then** no search runs and I see "Type at least 2 characters".

**Traces to:** Bet 1.

### US-02 See balances and loan exposure from the core system
**As an** associate, **I want** a client's current account balances and loan exposure shown in the client view, **so that** I no longer export and clean core-system files by hand (Bet 1, primary metric).

**Acceptance criteria**
- **Given** a client has 3 deposit accounts and 2 loans in the core system **When** I open the client view **Then** I see 3 balances and 2 loan exposure figures. Each shows its currency code, the amount to the currency's minor unit (ISO 4217) and its as-of time, and each equals the core-system value at that as-of time.
- **Given** a balance is shown **When** I read its label **Then** the label reads "Available balance". ASSUMPTION: available, not ledger, until leadership sets the standard (see open questions).
- **Given** a client has loans but no deposit accounts **When** I open the view **Then** the balance section shows "No accounts on record".
- **Given** a client has no loans **When** I open the view **Then** the loan section shows "No loans on record", not 0 and not blank.
- **Given** the core system errors or does not respond within 10 seconds **When** I open the view **Then** both sections show "Not available: core system did not respond". No previously stored number is shown in their place, and the other sections still load.

**Traces to:** Bet 1, P1.

### US-03 See credit limits and covenants from the credit platform
**As an** associate, **I want** each client's credit limits and covenant status read from the credit platform, **so that** a stale CRM limit never reaches a pack (Bet 2, guardrail metric).

**Acceptance criteria**
- **Given** a client has a line of credit of 3,000,000 in the credit platform and 2,500,000 in the CRM **When** I open the client view **Then** the limit shows 3,000,000 with the source "Credit platform". No CRM value appears anywhere in the view.
- **Given** a client has 2 covenants **When** I open the view **Then** each shows its name, status (met, breached or waived), next test date, source and as-of time.
- **Given** a client has no credit facilities **When** I open the view **Then** the section shows "No credit facilities on record".
- **Given** the credit platform does not respond within 10 seconds **When** I open the view **Then** the section shows "Not available: credit platform did not respond". The CRM is not used as a fallback.

**Traces to:** Bet 2, P2. [source: 01-discovery-synthesis.md, P2, root causes]

### US-04 See treasury usage without a request
**As an** associate, **I want** a client's treasury usage shown in the client view, **so that** I stop waiting about 48 hours for a Treasury Ops report (Bet 3, secondary metric).

**Acceptance criteria**
- **Given** a client uses treasury services **When** I open the client view **Then** I see at least these three fields, each with the source "Treasury portal" and an as-of time:
  - FX trade count for the last 90 days.
  - FX notional for the last 90 days, converted to the client's reporting currency using the bank's official end-of-day FX rate for the as-of date. The value shows its currency code, and the rate, the rate's source system and the rate date are shown with it (US-05). ASSUMPTION: the rate system is still to be named. If no rate can be read, the converted value shows "Not available: no FX rate".
  - Payments volume, month to date.

  These are the fields associates requested in Q3 tickets. More fields can be added once they are confirmed with Treasury Ops.
- **Given** a client uses treasury services but had no activity in the period **When** I open the view **Then** each field shows 0 and the label "No activity in period".
- **Given** a client does not use any treasury services **When** I open the view **Then** the section shows "No treasury services on record" and no fields.
- **Given** I am not permitted to see treasury data for this client (ASSUMPTION: decided by treasury portal entitlements, checked in addition to the US-08 assignment) **When** I open the view **Then** the section shows "You do not have access to treasury data for this client" and no treasury numbers.
- **Given** the treasury portal does not respond within 10 seconds **When** I open the view **Then** the section shows "Not available: treasury portal did not respond" and the other sections still load.

**Traces to:** Bet 3. ASSUMPTION: this data can be read safely. [source: 01-discovery-synthesis.md, P1]

### US-05 Show the source and as-of time for every number
**As a** senior RM, **I want** every number to show where it came from and when, **so that** I can check a pack faster than I could build it (adoption bar, guardrail metric).

**Acceptance criteria**
- **Given** the client view is open **When** I look at any number **Then** its system name, its as-of time to the minute in the viewer's time zone with the zone shown (YYYY-MM-DD HH:MM TZ, for example 2026-11-23 09:14 EST) and its source field name are visible on the page or one click away.
- **Given** a client view with 20 numbers **When** a tester counts the numbers missing a source or as-of time **Then** the count is 0.
- **Given** a value cannot be traced to a system of record **When** the view builds **Then** the value is not shown, and the field shows "Not available: no traceable source".
- **Given** a usability test held before pilot go-live with at least 3 senior RMs, where each RM checks 10 numbers against their source systems **When** the time is compared with gathering the same 10 numbers by hand **Then** checking takes at most 50% of the gathering time, and all 10 numbers match. ASSUMPTION: the 50% threshold.

**Traces to:** Bet 1, P2. Dana's condition for dropping a tool: "if it takes longer to check than to do it myself". [source: 01-discovery-synthesis.md, Constraints]

### US-06 Flag stale or missing numbers
**As a** senior RM, **I want** stale or missing numbers marked, **so that** an old figure is never presented to a client as current (guardrail metric).

**Acceptance criteria**
- **Given** a number's as-of time is more than 1 business day old, counted from the as-of time to the moment the view loads or refreshes **When** the view loads or refreshes **Then** the number shows "Stale: last updated YYYY-MM-DD HH:MM TZ". ASSUMPTION: one fixed threshold of 1 business day for all sources during the pilot. Business days and time zones follow the rule in the non-functional requirements.
- **Given** a view stays open past the threshold **When** no refresh has happened **Then** the stale flags do not change while the view is open. The view header shows "Loaded at YYYY-MM-DD HH:MM TZ" so the user can see how old the view is.
- **Given** the view has any stale or unavailable numbers **When** it loads **Then** a banner at the top gives the count (for example "2 stale, 1 not available") and lists each one.
- **Given** a value is missing **When** the view loads **Then** the field shows "Not available", never 0 or blank.
- Stale and unavailable states are conveyed by text, not by colour alone.

**Traces to:** P2, Bet 2.

### US-12 Refresh the client view
*Split out of US-06 after the 2026-11-23 review.*

**As an** associate, **I want** to re-read every number in an open client view on demand, **so that** a view I opened earlier is current before I create a pack (guardrail metric).

**Acceptance criteria**
- **Given** a value changed in its source after the view loaded **When** I choose "Refresh" **Then** the new value and its new as-of time appear within 5 seconds for 95% of refreshes, and the "Loaded at" time in the header updates. A source that has not responded within 10 seconds is handled by the next criterion.
- **Given** a source does not respond within 10 seconds during a refresh **When** I choose "Refresh" **Then** that section shows "Not available: <system> did not respond". The previous value is not kept, and the other sections still update.
- **Given** a refresh is already running **When** I choose "Refresh" again **Then** no second refresh starts, and the control shows "Refreshing…" until the first one finishes.
- **Given** my access to the client was removed after the view loaded **When** I choose "Refresh" **Then** the access rules in US-08 apply and no data is shown.

**Traces to:** P2, Bet 1.

### US-07 Export a pack from the current view
**As an** associate, **I want** to export a pack containing exactly the numbers in the client view, **so that** I stop copying last quarter's pack and carrying its errors forward (primary and guardrail metrics).

**Acceptance criteria**
- **Given** the client view is open **When** I choose "Create pack" **Then** within 30 seconds I receive a file in the format chosen in the open questions. ASSUMPTION: Word. The file contains every number in the view, each with its source and as-of time.
- **Given** the view shows 25 numbers **When** I compare the pack with the view **Then** all 25 values are identical, and the pack contains no number that is not in the view.
- **Given** any number is stale or unavailable **When** I create the pack **Then** the pack keeps its label next to the number, and page 1 lists every flagged number.
- **Given** a pack is created **When** I open it **Then** it contains no narrative, summary or product suggestion about the client. The "Talking points" and "Notes" sections are empty.
- **Given** a pack is created **When** creation completes **Then** the pack is given a unique pack ID, which is printed in its footer. A pack record is stored with the pack ID, client ID, creator, creation time and every number with its source and as-of time. ASSUMPTION: the pack is stored as a record only, with no in-tool screen to browse past packs. US-11 uses this record.
- **Given** pack creation fails or takes more than 30 seconds **When** I choose "Create pack" **Then** I see "Pack could not be created. Try again", and no partial file or pack record is saved.

**Traces to:** Bet 1, P1, P2.

### US-08 Limit access to assigned clients
**As a** compliance officer, **I want** RMs and associates to open only the clients they are assigned to, **so that** client data stays within approved access rules and the pilot can pass compliance review (viability risk).

**Acceptance criteria**
- **Given** a user is not assigned to client "Beta Ltd" **When** they open Beta Ltd by direct link **Then** they see "You do not have access to this client" and no Beta Ltd data. Search behaviour is defined in US-01.
- **Given** an associate supports two senior RMs **When** the associate searches **Then** clients of both RMs can be found.
- **Given** a user's assignment is removed **When** they next open that client or refresh its view **Then** access is denied and no cached data is shown.
- **Given** the assignment source cannot be reached **When** any user opens a client **Then** access is denied (fail closed) and the user sees "Access could not be checked. Try again later".

**Traces to:** Viability and feasibility risks.

### US-09 Log every client view and pack export
**As a** compliance officer, **I want** every client view and pack export recorded, **so that** I can show who saw which client's data and when (viability risk).

**Acceptance criteria**
- **Given** a user opens a client view or creates a pack **When** the action completes **Then** within 1 minute an audit record exists with user ID, client ID, action and a timestamp (ISO 8601, UTC). The action is one of "view", "refresh" (US-12), "export", "report" (US-11, including the pack-ID lookup) or "denied".
- **Given** a user who is not in the compliance role **When** they try to open or search the audit log **Then** they see "You do not have access to the audit log" and no records.
- **Given** a user is denied access under US-08 or US-11 **When** the denial is shown **Then** within 1 minute an audit record exists with action "denied" and the same fields. ASSUMPTION: compliance wants denied attempts logged; confirm before build.
- **Given** compliance searches the log by client ID and date range **When** the search runs **Then** every matching record is returned, and the results can be downloaded as CSV.
- **Given** the audit log cannot be written **When** a user tries to open a view or create a pack **Then** the action is blocked and the user sees "This action could not be recorded. Try again later".

**Traces to:** Viability risk.

### US-10 Log in-tool build time for the pilot
**As the** pilot lead (ASSUMPTION: the PM), **I want** the time from opening a client view to creating its pack logged, **so that** I can track in-tool time alongside the prep-time time-sample (primary metric).

**Acceptance criteria**
- **Given** any user (associate or senior RM) opens a client view and later creates a pack **When** the pack is created **Then** a record is saved with user ID, client ID, view-open time, pack-created time and elapsed minutes. Elapsed time is measured from the first open of that view, and refreshes (US-12) do not reset it.
- **Given** several packs are created from one open view **When** each is created **Then** each record measures from the view-open time, and the records are numbered 1, 2 and so on.
- **Given** a view was opened and 8 hours have passed with no pack created from it **When** the 8 hours are up **Then** within 15 minutes a record is saved with "No pack" and no elapsed time.
- **Given** the pilot lead exports the log **When** the CSV downloads **Then** the column `in_tool_minutes` is headed "In-tool time (not total prep time)". An empty log exports headers only, with no error.

**Traces to:** Outcome; kill criteria.

### US-11 Report a wrong or stale number in a pack
**As a** senior RM or associate, **I want** to report a number in a pack that I find wrong or stale, **so that** the pilot can show whether accuracy dropped (guardrail metric, kill criteria).

**Acceptance criteria**
- **Given** I am in the tool **When** I choose "Report a number", enter the pack ID from the pack's footer and pick a field from that pack's list of fields **Then** a report is saved with pack ID, field, the value shown, its source system, my user ID and a timestamp. I can optionally add the correct value.
- **Given** I am in the client view with no pack **When** I choose "Report a number" and pick a field **Then** a report is saved with client ID and the view's "Loaded at" time in place of a pack ID, plus the same other details.
- **Given** I enter a pack ID that does not exist **When** I submit **Then** I see "Pack ID not found", and nothing is saved.
- **Given** I enter the ID of a pack for a client I am not assigned to (US-08) **When** I submit **Then** I see "Pack ID not found", the same message as for an unknown ID, so the pack's existence is not revealed. No field list or values are shown, and an audit record with action "denied" is saved (US-09).
- **Given** I submit a report **When** it is saved **Then** I see "Reported. Thank you" within 3 seconds for 95% of reports. The pilot lead receives an email by 18:00 in the pilot market's time zone that business day, listing the pack ID or client ID, the field and the reported value. Reports saved after 18:00 or on a non-business day go in the next business day's email. No email is sent on a day with no reports.
- **Given** I report the same field on the same pack (or the same view load) that I already reported **When** I submit **Then** I see "You already reported this number", and no duplicate is saved. The guardrail counts each wrong number once.
- **Given** I try to submit without choosing a field **When** I submit **Then** I see "Choose the number you are reporting", and nothing is saved.

**Traces to:** Guardrail metric; kill criterion "any wrong number reaches an RM unflagged".

## AI behavior
No story produces model-generated output. The view and the pack contain only values read from systems of record, with labels fixed in advance. This is deliberate, because content generated about clients triggers a model risk review that takes about six weeks. [source: 01-discovery-synthesis.md, Constraints]
- **Boundaries:** the product must not generate narrative, summaries or product suggestions about clients (tested in US-07). Adding any of these needs a new PRD and a model risk review.
- **Low confidence and traceability:** these are handled without a model, through "Not available" and "Stale" states (US-05, US-06) and source labels on every number.
- **Eval:** not applicable. Accuracy is measured by number-to-source checks (US-05) and the guardrail metric (US-11).

## Non-functional requirements
- **Security and privacy:** client data stays inside approved bank systems and is never sent to external services. Which fields each system exposes must be confirmed with data owners and compliance.
- **Audit:** covered by US-09. Retention period: ASSUMPTION, compliance to set it.
- **Performance:** covered in US-01, US-06 and US-07. A failure in one source must not stop other sections loading.
- **Time and calendar rule:** all times are stored in UTC. They are shown in the viewer's time zone with the zone code. "Business day" means a working day on the pilot market's bank-holiday calendar. Stories refer to this rule instead of saying "local time".
- **Data freshness:** values are read from systems of record when the view opens, not from stored copies. If a source lags, its as-of time shows the lag and US-06 applies.
- **Accessibility:** states are conveyed by text, not colour alone. ASSUMPTION: the bank's accessibility standard applies; confirm which one.

## Out of scope
- P3: what changed since last time, and treasury officer notes. This is the cheapest next step, because the notes already exist in the treasury portal.
- P4: choosing which product to raise.
- Generated narrative, summaries or product suggestions about clients.
- Fixing the core-export defect or the CRM credit sync. The product reads around both.
- Markets and segments beyond the pilot team.

[source: 02-product-brief.md, Scope]

## Open questions
| Question | Owner | Needed by |
|----------|-------|-----------|
| What is the measured prep time, and how is it split between gathering and thinking? | PM | Before pilot |
| Which balance should be shown, ledger or available? No standard exists today. US-02 assumes available | Market head or RM leadership | Before US-02 build |
| Which system holds client assignments (who supports which client)? US-01 and US-08 depend on it | Data owners, IT | Before US-01 build |
| What decides permission to see treasury data: treasury portal entitlements, the US-08 assignment, or both? US-04 assumes both | Treasury Ops, compliance | Before US-04 build |
| Are pack records enough for the pilot, or do RMs need a screen to browse past packs? US-07 assumes records only | PM with RMs | Before US-07 build |
| Does compliance want denied access attempts logged? US-09 assumes yes | Compliance lead (TBD) | Before US-09 build |
| Who in compliance owns and accepts US-08 (access) and US-09 (audit)? | Compliance lead (TBD) | Before US-08 build |
| Which system provides the official end-of-day FX rate used in US-04? | Treasury Ops, data owners | Before US-04 build |
| Is the pilot lead the PM? US-10 and US-11 assume so | PM | Before pilot |
| Can each system (core, credit platform, treasury portal) be read when the view opens, and who owns each? | Data owners, IT | Before build |
| Which treasury fields beyond the three in US-04 do associates need? May they see them? | Treasury Ops, compliance | Before US-04 build |
| Does a numbers-only view avoid the six-week model risk review? | Model risk | Before build |
| Pack format: is Word right, or do associates need Excel or PDF? | PM with associates | Before US-07 build |
| Thresholds marked ASSUMPTION: 50% time target, 50% check-time ratio, 1-business-day staleness for every source, 3 s, 5 s, 10 s and 30 s timings, 18:00 report email, audit retention | PM, engineering, compliance | Before sprint planning |
| Is the pain the same in other markets? | PM | Before scaling beyond the pilot |
