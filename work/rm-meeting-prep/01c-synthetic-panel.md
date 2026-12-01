# Synthetic persona panel: RM client-meeting prep

> **SYNTHETIC — hypotheses to validate, not user evidence**
> Do not cite this file in `01-discovery-synthesis.md`, the brief or the PRD. Every finding below is a question for real people, tickets or data.

*Draft for PM review. Panel run 2026-10-22. Five persona agents answered independently. Profiles are in `personas/`.*

## How to read this
- **The questions are my draft and have not been approved by the PM.** You asked me to proceed without pausing. Review them in section 6 before you reuse them with real people.
- **The agreement is weaker than it looks.** Every profile was built from the same three interviews and the same 30 tickets. When two personas say "show me where each figure came from", they are repeating Dana's line from the profile, not independently arriving at it. Treat agreement on grounded points as an echo. Treat divergence and new angles as the useful output.
- **Most answers were "(guess)".** The agents rightly declined to invent anecdotes. No persona gave a real "last time" story. That shows how much of each profile is assumed, especially for the three voices no one has interviewed.

## Panel
| Persona | Why included | Mostly grounded or assumed? |
|---------|--------------|-----------------------------|
| Kenji A., Treasury Management Officer | Missing voice: creates the notes and reports prep depends on | Assumed. No treasury officer interviewed. |
| Elena V., Model Risk reviewer | Missing voice: gates launch (six-week review) | Assumed apart from the six-week review and "early, not at the end". |
| Gareth L., Senior RM, Southeast | Skeptic. Different region and tenure from Dana | Half grounded (Dana's "wrong once" bar), half assumed |
| Aisha M., Associate RM, Midwest, three RMs | Main user type, more volume than Marcus | Mostly grounded in Marcus and tickets |
| Tomás B., Newer RM, smaller clients, no associate | Gap in synthesis: newer RMs, other markets | Mostly assumed |

## 1. Where the personas agree (mostly echoes of the grounding)
- **Every figure needs its source and date.** All three RM personas and the model risk reviewer said it. This is grounded in Dana's request, so it adds no new weight.
- **One wrong number ends trust.** Gareth ("I'm done"), Aisha ("I'd be the one blamed") and Tomás ("looks junior"). Grounded in Dana, Priya and tickets.
- **Client data handling comes before features.** Raised by four of five. Grounded in Marcus.
- **Nobody could name a recent tool that worked.** Four of five could not give an example of a new tool changing their work. This is likely a limit of the profiles rather than a finding.

## 2. Where they diverge
| Topic | Split | What it suggests (hypothesis) |
|-------|-------|-------------------------------|
| Who checks the draft | Gareth checks everything himself. Aisha signs off for three RMs. Tomás wants to review before "anyone else sees it". | Checking may fall to the associate in practice, not the RM. Is the check owner the buyer's assumption? |
| What a note is for | Kenji writes fast for himself and the team. Elena writes for an adversarial reader in two years. Aisha writes "defensively". Gareth would "say less" if someone read them. | Notes are written for different readers. Making notes machine-readable could change how people write them, and not for the better. |
| Attitude to AI | Gareth: hunt for the error. Elena: "against unexamined AI", not AI. Tomás: eager. Aisha: interested but anxious about her role. | Adoption risk differs by role. The skeptic's bar is accuracy; the associate's is job security; the newer RM's is being seen as dependent. |
| Tool burden | Kenji: no spare time for more writing. Others: want less gathering. | A tool that pulls from treasury notes may need treasury officers to write differently. They may resist. |

## 3. Surprises compared with `01-discovery-synthesis.md`
Each is a hypothesis, not a finding.

1. **Treasury officers may not know RMs expect their notes in the CRM.** Kenji said "I didn't know RMs expected them in the CRM." Ticket HD-24058 and HD-24163 show the RM side. The synthesis treats notes as an RM-side gap, but the writer-side may be unaware. *Source: Kenji, assumed.*
2. **Model risk may be open to a staged approval, if stage one is bounded.** Elena asked for "a bounded first stage with a named owner". This echoes the synthesis's open question about a numbers-only pilot. She says no lighter review has been decided. *Source: Elena, assumed.*
3. **"Retrieved facts" and "generated text" must be visibly separate.** Elena's central concern. Not raised in any interview. If true, it affects the design of any draft brief. *Source: Elena, assumed.*
4. **Newer RMs may fear being seen as dependent on the tool.** Tomás worried his market head would read heavy use as "not ready". Not in any interview. *Source: Tomás, assumed.*
5. **Associates may fear for their role.** Aisha: "if a tool does my job, what am I for?" Marcus asked only whether the RM would trust the pack. *Source: Aisha, assumed.*
6. **Seniors may not know about the CRM credit-limit sync fault.** Gareth "may not know". If true, a tool that reads the CRM will teach seniors about the fault by showing them wrong numbers. See ticket theme 3a. *Source: Gareth, assumed.*
7. **A client's FX need may reach no one.** Kenji could not say how he passes leads on. Ticket HD-24163 shows one real case. *Source: Kenji, assumed, plus ticket.*

## 4. Validation plan
| # | Hypothesis | How to test | With whom |
|---|-----------|-------------|-----------|
| H1 | Treasury officers don't know RMs look for their notes in the CRM, and have no routine to pass on leads | Ask for the last time a client mentioned a new need; ask where they log it and who reads it | 3–5 treasury officers |
| H2 | Treasury officers would resist changing how they write notes | Ask what they'd give up or change; observe one note being written | Same treasury officers |
| H3 | Model risk would approve a bounded first stage (for example numbers only, no generated text) faster than six weeks | Ask what a lighter review needs and what the last similar tool needed; get the real submission checklist | Model risk reviewer, early |
| H4 | Separating retrieved figures from generated text is a hard requirement for model risk | Show a low-fidelity example and ask what they'd need to test it | Model risk reviewer |
| H5 | Associates, not RMs, do most of the checking, and bear the blame | Ask who checks the last three packs and who gets told about errors | 4–6 associates and their RMs |
| H6 | Associates and newer RMs worry about being replaced or judged for using the tool | Ask neutral questions about role and career; do not mention AI first | Associates, newer RMs |
| H7 | Senior RMs don't know about the CRM credit-limit sync fault | Ask where they take a client's credit limit from, and whether they've ever doubted it | 4–5 senior RMs; CRM and credit platform owners |
| H8 | Seniors in other markets share Dana's bar ("wrong once, I'm done") | Ask for the last time a tool let them down | RMs in at least two other markets |
| H9 | Treasury notes are written for different readers, so one format won't fit | Collect three real notes from different writers (redacted) and compare | Treasury officers, RMs |

## 5. Gaps this panel cannot close
- No persona gave a real incident. Frequency, severity and timing need real data (time sample, incident log, tickets).
- Priya's 11%→15% cross-sell link was not tested here. No persona is in a position to answer it.
- IT, data owners, compliance and credit officers were not on the panel.

## 6. Questions for the next real interview
**Draft questions used in this panel, pending PM approval.** They follow the "tell me about the last time" pattern.
1. Tell me about the last time you met a commercial client. What happened before, during and after?
2. Tell me about the last time something a client said needed to reach a colleague. How did it get there?
3. Walk me through the last time you prepared for (or were asked for numbers ahead of) a client review.
4. Tell me about a time information about a client was wrong, out of date or missing in a meeting. What happened next?
5. How do you decide what goes in your notes, and who do you expect to read them?
6. Tell me about the last time a new tool or system changed how you work.
7. When a tool uses client information to produce something for someone else, what concerns you, and what have you seen go wrong?

**Changes I'd make for real interviews**
- **Q1** failed for model risk and associates, who aren't in the room. Open with the role's own last task: "Tell me about the last thing you reviewed / built / logged".
- **Q7 leads toward worry.** Real users will answer with concerns because the question asks for them. Replace it with "Tell me about the last time you had to decide whether to trust a figure someone else produced."
- **Add for treasury officers:** "Where do your notes go after you write them, and who have you heard read them?"
- **Add for model risk:** "Tell me about the last tool you approved quickly and the last one that took longest. What made the difference?"
- **Add for associates and newer RMs:** "Tell me about the last time you were corrected on something you prepared. What did you change afterward?"
- **Ask for artifacts:** "Can you show me the last pack / note / submission (redacted)?" Real documents beat recalled stories, and the panel could not provide them.

## Appendix: full transcripts

### Kenji A. — Treasury Management Officer (SYNTHETIC)
**Q1. Last time you met a commercial client?**
I don't have a specific meeting in my head, so I'll describe how it usually goes (guess). Before, I check the portal for the client's treasury setup and usage. During, we talk cash management, FX and payments. After, I log it in the portal activity log. Whether I join the RM's review or go alone depends on the client (guess).

**Q2. Last time something a client said needed to reach their RM?**
A client mentioned a new FX need, and I don't think the RM ever heard. I'm not sure how I passed it on. It might have been an email or a hallway word (guess). My notes sit in the portal, not the CRM, so nobody sees them there.

**Q3. Last time someone asked you for a report or numbers before a client review?**
Usage summaries, FX counts, payments volume. Same asks every time. They go through Ops, not me directly. I'm not sure how Ops prioritises them (guess). Waits are long, around two days. If it's urgent I'd probably pull what I can from the portal myself.

**Q4. Information wrong, out of date or missing in a meeting?**
I can't give a real case without making one up. What I'd expect is the RM walking in without knowing about an FX conversation I had, then me looking like the reason they were surprised. I'd rather that never be on me.

**Q5. What goes in your notes, and who reads them?**
I write for myself and the treasury team, quickly. Rates, volumes, setup details, sometimes sensitive client treasury information. I didn't know RMs expected them in the CRM. I have no spare time for longer notes.

**Q6. Last time a new tool changed how you work?**
I can't point to one with confidence. Generally, anything new that means more admin gets my guard up. The portal has its own access process, and I wouldn't want another system to maintain. I'd welcome it if it cut the report requests.

**Q7. Concerns when a tool uses client information to produce something for someone else?**
Mainly exposure. My notes might reach people who shouldn't see treasury detail. I'd also worry the summary quotes me wrongly, or that it changes what I'm expected to write. I haven't seen it go wrong myself (guess).

**What I'd need to see before I trusted or used this:** Clear rules on who can see my notes and what gets pulled from them. Proof it won't add to my writing load.

*(Note: the agent's replies give shortened question labels. Wording of Q2–Q3 was adapted per role, for example "report or numbers ahead of a client review" for the treasury officer and model risk reviewer. Q1 for model risk offered a fallback ("last thing you reviewed"). Model risk's Q7 was replaced with a question about the last project sent for review, so its numbering differs from the common set.)*

### Elena V. — Senior reviewer, Model Risk Management (SYNTHETIC)
**Q1. Last client meeting, or last review of something used in one?**
I don't meet commercial clients. I sit outside the business. The last thing I reviewed for client use was a pack of generated talking points. I read the intended use, checked where the numbers came from, and asked what tested them. Afterward, I sent back questions and waited for evidence. I can't give you more detail than that (guess).

**Q2. Last time someone asked for numbers ahead of a client review?**
That's not my work. Relationship managers or their analysts would pull those. If someone asked me, I'd ask who owns the numbers, what the source is, and whether it's in the model inventory. I wouldn't produce them myself.

**Q3. Client information wrong, out of date or missing in a meeting?**
I wouldn't be in the room. I'd hear about it afterward, as an incident. I'd ask whether a tool caused it, whether anyone could trace the error to a source, and whether the same thing could recur. I don't have a specific case to cite (guess).

**Q4. What goes in your notes, and who reads them?**
My review notes are for the file. They'll be read by auditors, regulators and my own second-line colleagues. So I write what I tested, what I couldn't, and the conditions of approval. I assume someone will read them in two years, adversarially.

**Q5. Last time a new tool changed how you work?**
I'm not sure I can give a real example (guess). Generally, I'm not against AI. I'm against unexamined AI. A tool is good if its scope is bounded and I can test it. It's bad if it arrives half-defined and I'm asked for a quick yes.

**Q6. Concerns when a tool uses client information to write for others?**
Mostly, I can't tell retrieved facts from generated text. If I can't separate them, I can't say what I tested. Then there's client data handling: what gets sent where. What I've seen go wrong, specifically, I can't say. I'd worry about a wrong number reaching a client.

**Q7. Last project that came to you for review?**
Usually late. The business has built the thing and wants a fast sign-off. A full review runs about six weeks, and I have a queue. I'd rather see it early, with a defined use, inputs, outputs and an owner. I can't give you one specific project (guess).

**What I'd need to see before I trusted or used this:** A bounded first stage with a named owner, clear inputs and outputs, and generated text kept visibly separate from retrieved facts. I'd also want to know what a lighter review looks like for a low-risk tool, because I don't think that's been decided.

*(Note: Elena's set dropped the "something a client said needs to reach a colleague" question and added "the last project that came to you for review" as Q7, so her numbering differs from the other four.)*

### Gareth L. — Senior Relationship Manager, Commercial Banking (SYNTHETIC)
**Q1. Last client meeting**
I can't give you a specific one. The profile doesn't have one, so this is what I'd typically do (guess). Before, I pull numbers from four or five systems and skim the CRM notes. During, I talk to the CFO about their business and look for where we can help. After, I write a few lines in my own file, and maybe the CRM if I get to it.

**Q2. Something a client said reaching a colleague**
I'm not sure of a specific case (guess). Usually I tell the colleague myself, by phone or email. Treasury officers keep their notes elsewhere, so it's patchy. Nothing carries the information for me. If I forget to pass it on, it doesn't get passed on.

**Q3. Last client review prep**
(guess) My associate builds the pack. I check the numbers myself, because I'm the one in front of the CFO. I read the history, and I rely on what I remember about the client. I don't trust a pack I haven't checked.

**Q4. Information wrong, out of date or missing**
I don't have a specific story in the profile. If a number is wrong in front of a CFO, I'm the one who looks bad, not the system. I'd fix it in the room, then check the source afterwards. I may not know about the credit-limit field problem (guess). If I found it, I'd stop trusting that field.

**Q5. Notes: what goes in, who reads them**
My notes are short and for me. The CRM notes are inconsistent across the team, mine included. I don't expect anyone to read them closely. If I knew a tool or a colleague would read them, I'd write them differently, and probably say less.

**Q6. A new tool that changed how I work**
Honestly, I've seen more tools launched and abandoned than adopted. The good ones are rare. The bad ones are dashboards nobody checks, and being told they'll save time before they have. I'll hunt for an error. If it's wrong once on a number, I'm done.

**Q7. Tools using client info to produce something for others**
It's accuracy first. A wrong number with my name on it is a problem for me. After that comes compliance, meaning who sees client data and where it goes. I haven't seen a specific failure (guess). I'd expect a summary to sound confident while getting a limit or covenant wrong.

**What I'd need to see before I trusted or used this:** It has to be right on the numbers when I test it, and show where each figure came from. Checking it must take less time than doing the job myself, and compliance has to have signed off.

### Aisha M. — Associate RM, Commercial Banking (SYNTHETIC)
**Q1. Last client meeting: before, during, after?**
I don't usually attend the meetings. I support three RMs, so I'll describe the last one I prepared for. Before, I built the pack: I copied last quarter's, updated it, and sent it to the RM. During, I'm not in the room, so I'm not sure what happens (guess: they flip to the pages they trust). After, I sometimes get follow-ups by email or a quick chat. Whether those get captured properly depends on the RM.

**Q2. Last time something a client said needed to reach a colleague?**
I can't recall a specific one with confidence. I'd guess it went by email or a message to the RM, or someone mentioned it in passing. I don't think there's a standard way. If it needs treasury, I put in a request. I'd rather not invent details, because I'm not sure how that one actually travelled.

**Q3. Last time preparing for a client review?**
I copy last quarter's pack and update it. I export from the core system, and the columns come out merged and garbled every time, so I clean them in Excel. Then I request the treasury report and wait a day or two. Meanwhile I run my own checklist for common errors. Each RM wants slightly different formatting, so I adjust per person.

**Q4. A time information was wrong, out of date or missing?**
Balances are the usual culprit. There's no standard for ledger versus available balance, so numbers can differ between sources. If I catch it before the meeting, I fix it and tell the RM what changed. If it reached the client, that's the nightmare, and I'd be the one blamed. I can't give you a specific case without making it up.

**Q5. How do you decide what goes in notes, and who reads them?**
I'm not sure I have a formal rule. I write what the RM will need: limits, exposure, and what's different since last time. I assume the RM reads them, maybe a colleague later. Honestly, I write them defensively, so that nobody can say I left something out.

**Q6. Last time a new tool changed how you work?**
Nothing specific is in my head to describe, so I won't make something up. Copilot is the nearest example, and it can't see core banking data, so it helps little with the pack. What I'd say is that I'm interested but nervous. If a tool does my job, what am I for? And if it's wrong, I take the blame, not the tool.

**Q7. Concerns when client information is used to produce something for someone else?**
First, I can't paste client data into unapproved tools, full stop. Second, wrong numbers or stale ones look confident when written up nicely. The RM or client reads it and trusts it. Third, who checks it? I'd be the one signing off. I haven't seen a specific failure myself that I can describe, only the risk.

**What I'd need to see before I trusted or used this:** Approved for client data, with every figure showing its source and date. A clear "what's different since last time" I can check quickly, with my name not left holding the risk.

### Tomás B. — Newer RM, smaller commercial clients (SYNTHETIC)
**Q1. Last client meeting: before, during, after?**
I can't recall a specific meeting from the profile, so this is a guess. Before, I scramble for the numbers across a few systems and ask someone "which balance do I show?" During, I try to look prepared. After, I probably jot notes when I can find time, since prospecting competes with prep. (guess)

**Q2. Last time something a client said needed to reach a colleague?**
I'm not sure of a specific case. I'd guess I'd message the treasury officer directly or mention it in passing. I know notes from treasury officers and colleagues often don't reach me, so I assume it works the other way too. (guess)

**Q3. Last client review prep?**
I do my own prep, with no associate. I pull what I can, copy a colleague's brief format, and ask the helpdesk when I don't know where covenant status lives. With 45 clients, it's rushed. I don't have a precise recent example.

**Q4. Wrong, out-of-date or missing information in a meeting?**
The fear is real: I don't want to quote a wrong figure and look junior. I don't have a specific story. I'd probably say "let me confirm and follow up," then chase it afterward. (guess)

**Q5. What goes in notes, and who reads them?**
I'm not sure. I'd guess I write what helps me look prepared next time, and maybe what my market head would want on cross-sell. I don't know if colleagues actually read them. (guess)

**Q6. Last new tool or system?**
I can't give a specific one. In general, I'm keen if it makes me look prepared. I worry about looking dependent on it, or being caught with a wrong figure it gave me, and I have little say in market-wide tooling decisions.

**Q7. Concerns when a tool uses client info to produce something for others?**
Compliance rules on client data come first. Then accuracy, because my name is on it. I haven't seen it go wrong myself. I'd want to review it before it goes anywhere, and to know where each figure came from.

**What I'd need to see before I trusted or used this:** Every figure shown with its source and date, and a way to check or edit it before anyone else sees it. Also confirmation that it meets compliance rules, and that my market head won't read heavy use as a sign I'm not ready.

*Agent's own note: this persona is synthetic and mostly assumed. No newer RM has been interviewed, so these answers are hypotheses to test, not evidence.*
