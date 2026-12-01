---
name: support-ticket-insights
description: Mine support tickets, help-desk logs, call-center notes or chat transcripts for recurring user pain points, with counts, severity, trends and redacted examples. Use during discovery when historical support data exists, especially for users who are hard to interview.
argument-hint: "[file or folder of ticket exports: CSV, JSON or text]"
---

# Support ticket insights

Most teams use support data to feed a chatbot that answers users. This skill runs the reverse pathway: it reads what users struggle with and turns it into discovery evidence.

## Inputs
Ticket exports at `$ARGUMENTS`. Typical fields: id, date, channel, category, user role or segment, subject, description, resolution, time to resolve. Work with whatever fields exist and list the ones that are missing.

## Privacy first
- Never copy names, emails, phone numbers, account or card numbers, or client names into the output. Replace them with `[name]`, `[account]`, `[client]`.
- If the export contains obviously sensitive personal data beyond what the analysis needs, stop and tell the PM before continuing.

## Method
1. **Profile the data.** Ticket count, date range, channels, segments, and data quality issues (blank descriptions, duplicate tickets, catch-all categories).
2. **Read, don't trust categories.** Agents' category fields are often wrong or too broad. Assign each ticket to a theme from its description, then compare with the original category.
3. **Theme the pain.** For each theme:
   - Volume: count and share of tickets
   - Trend: rising, flat or falling across the date range
   - Severity: time to resolve, escalations, repeat contacts, money or risk mentioned
   - Who: roles or segments most affected
   - Root cause hypothesis: product gap, data problem, training gap or process problem
   - 2–3 redacted examples, quoted from the ticket text with the ticket id
4. **Separate signal from noise.** Note themes that are one noisy user, one bad week, or an incident already fixed.
5. **Link to discovery.** If a discovery synthesis exists in the same initiative, mark which problems the tickets confirm, contradict or add. Tickets show what breaks; they rarely show what users are trying to achieve, so list questions for interviews.

## Output
Write `work/<initiative>/01b-support-ticket-insights.md` with: data profile, ranked themes table, a section per theme, the link to discovery, and open questions. Cite tickets as `[ticket: <id>]`.

## Before you finish
Spot-check five quoted examples against the source rows and confirm redaction. Tell the PM the top theme, how confident the numbers are, and what the data can't tell them.
