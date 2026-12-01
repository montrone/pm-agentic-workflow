---
name: pm-workflow
description: Run the end-to-end PM workflow on a folder of discovery inputs — synthesis, brief, PRD, independent requirements review — pausing for PM review between each step. Use when starting a new initiative from raw interviews.
argument-hint: "[initiative folder, e.g. work/rm-meeting-prep]"
disable-model-invocation: true
---

# End-to-end PM workflow

Runs steps 1–4 of the workflow in `CLAUDE.md` for the initiative at `$ARGUMENTS`. Inputs are expected in `$ARGUMENTS/inputs/`.

## Steps
1. Run the `discovery-synthesis` skill on `$ARGUMENTS/inputs/`.
   **Pause.** Show the summary and the open questions. Ask: "Anything to correct before I write the brief?"
2. Run the `product-brief` skill on the synthesis.
   **Pause.** Ask the PM to confirm the problem, metric and kill criteria. These are decisions, not drafts.
3. Run the `prd-writer` skill on the approved brief.
4. Run the `requirements-review` skill on the PRD.
   **Pause.** Show the verdict table and ask whether to apply the suggested rewrites.

## Rules
- Never skip a pause. The PM's judgment between steps is the point of the workflow.
- If the PM says "run it all," still stop once after the brief, because problem and metric choices change everything downstream.
- At the end, list the files created and the open questions still unresolved.
