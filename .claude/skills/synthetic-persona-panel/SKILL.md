---
name: synthetic-persona-panel
description: Build synthetic user personas from discovery evidence, jobs to be done and public context, then run a panel interview where each persona answers independently. Use to sharpen hypotheses and interview guides, rehearse discovery, or approximate hard-to-reach users before real research. Output is labeled synthetic and never counts as evidence.
argument-hint: "[initiative folder] [optional: questions or roles to simulate]"
---

# Synthetic persona panel

Some users are hard to reach: a machinist on a factory floor, a farmer in harvest season, a model risk reviewer. A panel of synthetic personas lets a PM rehearse discovery and pressure-test ideas before spending scarce time with real people.

## The rule that matters
**Synthetic answers are hypotheses, not evidence.** Never cite them in `01-discovery-synthesis.md` or as support for a brief or PRD. Every finding from the panel becomes a question to validate with real users, a support-ticket check, or data.

## Steps
1. **Gather grounding** from the initiative at `$ARGUMENTS`: the discovery synthesis, interview inputs, support-ticket insights if present, and anything the PM provides (role descriptions, public material, forum posts). Note what each persona is grounded in.
2. **Pick 3–6 personas.** Include:
   - the main user types from discovery
   - at least one voice the synthesis lists as missing (budget holder, approver, adjacent team)
   - at least one skeptic or reluctant adopter
   Vary seniority, region, segment or context so the panel isn't six versions of one person.
3. **Write one profile per persona** to `work/<initiative>/personas/<slug>.md` with: role and context, jobs to be done (functional, emotional, social), current workflow and workarounds, pains, incentives and how they're measured, constraints, vocabulary they'd use, attitude to new tools, and **Grounded in:** the sources used. Mark anything not grounded in a source as `(assumed)`.
4. **Draft 6–8 questions** with the PM, or use theirs. Use open discovery questions about past behavior ("Tell me about the last time…"), not leading or yes/no questions.
5. **Run the panel.** Use the **synthetic-persona** agent once per persona, in parallel, giving each only its profile path and the questions. Separate agents keep answers independent; one model voicing everyone produces groupthink.
6. **Synthesize** into `work/<initiative>/01c-synthetic-panel.md`:
   - a banner at the top: `SYNTHETIC — hypotheses to validate, not user evidence`
   - where personas agree and where they diverge
   - surprises compared with the discovery synthesis
   - a validation plan: each hypothesis, how to test it, and with whom
   - improved questions for the next real interview
   - the full transcripts in an appendix

## Coaching note
Use the panel as a rehearsal partner for new interviewers: they practice their guide on the panel, then compare what real users said. The gap between the two is the lesson.
