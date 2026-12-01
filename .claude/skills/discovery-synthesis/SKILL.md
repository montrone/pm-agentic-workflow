---
name: discovery-synthesis
description: Synthesize customer interview transcripts, call notes and research into ranked problems with evidence, segments, quotes and open questions. Use when a PM has raw discovery inputs and needs a synthesis before writing a brief.
argument-hint: "[folder or files with interview transcripts/notes]"
---

# Discovery synthesis

Turn raw discovery inputs into a synthesis a PM can defend in front of stakeholders.

## Inputs
Read every file in `$ARGUMENTS`. If no path was given, ask which folder holds the inputs. List each source file at the top of the output with a one-line description (who, role, date if known).

## Method
1. **Extract observations.** For each source, pull out concrete observations: what people do today, where it breaks, workarounds, time or money spent, emotions, and verbatim quotes. Keep the source for each.
2. **Cluster into problems.** Group observations into distinct problems. Name each problem from the user's point of view ("I can't see X before Y"), not as a feature.
3. **Score each problem** on:
   - Frequency: how many sources mention it (n of N)
   - Severity: time, money or risk at stake, using numbers people gave
   - Current workaround: what they do today, and how painful it is
   - Who has the problem vs. who has the budget. Flag when they differ — this is the most common reason validated products don't sell.
4. **Separate jobs from solutions.** When a participant asks for a feature, record the underlying job and keep the feature request as a hint, not a requirement.
5. **Check for bias.** Note who is missing from the sample (roles, segments, regions, budget holders) and any proxy voices (sales, internal staff speaking for customers).
6. **Open questions.** List what the evidence does not answer yet, and which participant type could answer it.

## Output
Write to `work/<initiative>/01-discovery-synthesis.md` using `template.md` in this folder. Every problem and quote carries `[source: file]`. Keep it to what a stakeholder can read in 10 minutes.

## Before you finish
- Re-read each quote against its source. Remove any you cannot find verbatim.
- Tell the PM, in two or three lines, the top problem, the biggest evidence gap, and who to interview next.
