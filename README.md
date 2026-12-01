# PM Agentic Workflow for Claude Code

A Claude Code skill pack that runs a product manager's workflow, from raw discovery interviews to reviewed, build-ready requirements, with the PM in the loop at every decision point.

It is built for coaching: each skill encodes a practice I want PMs to adopt (evidence-backed synthesis, outcome metrics, testable acceptance criteria, independent review), so the tool teaches the habit while it does the work.

▶️ **Demo video:** *coming soon*

## The workflow

```mermaid
flowchart LR
    subgraph Discover
    A["Interviews & notes"] --> B["discovery-synthesis"]
    T["Support tickets"] --> TI["support-ticket-insights"]
    TI --> B
    B -.-> P["synthetic-persona-panel<br>(hypotheses only)"]
    end
    subgraph Define
    B -->|"PM review"| C["product-brief"]
    C -->|"PM approves problem,<br>metric, kill criteria"| D["prd-writer"]
    D --> E["requirements-review<br>(reviewer agent)"]
    end
    subgraph Validate
    E -->|"PM accepts fixes"| F["Prototype"]
    F --> G["prototype-critique<br>(critic agent)"]
    P -.->|"personas"| G
    G --> H["Real user testing"]
    end
    subgraph Launch
    H --> R["release-artifacts"]
    end
    E -.->|"measured by"| I["review-evals"]
```

| Command | What it does | Output |
|---------|-------------|--------|
| `/discovery-synthesis <inputs>` | Clusters interviews into ranked problems with frequency, severity, quotes, who-pays vs. who-uses, bias check and open questions | `01-discovery-synthesis.md` |
| `/support-ticket-insights <tickets>` | Mines support and help-desk exports for recurring pain: themes, volume, trend, severity, redacted examples, and what it confirms or adds to discovery | `01b-support-ticket-insights.md` |
| `/synthetic-persona-panel <initiative>` | Builds grounded persona profiles (including missing voices and a skeptic) and interviews each with its own `synthetic-persona` agent; outputs hypotheses and a validation plan, labeled SYNTHETIC | `personas/`, `01c-synthetic-panel.md` |
| `/product-brief <synthesis>` | One-page brief: one problem, outcome metric with baseline, bets as hypotheses, four product risks, kill criteria | `02-product-brief.md` |
| `/prd-writer <brief>` | PRD with numbered user stories, Given/When/Then criteria, edge cases, and an AI-behavior block (boundaries, low confidence, traceability, eval) for any model output | `03-prd.md` |
| `/requirements-review <prd>` | Hands the PRD to the `requirements-reviewer` agent in a clean context; scores every story against the rubric | `04-requirements-review.md` |
| `/prototype-critique <prototype>` | `prototype-critic` agent walks the prototype as real personas and checks acceptance-criteria coverage before user testing | `06-prototype-critique.md` |
| `/release-artifacts <initiative>` | From the PRD and a release scope file: release notes, task-based user guide, in-app guidance copy, and a sales and support kit, covering only what shipped | `release/` |
| `/pm-workflow <initiative>` | Runs steps 1–4 in order, pausing for PM sign-off between steps | all of the above |
| `/review-evals` | Measures the reviewer agent against a labeled story set | `evals/results/<date>.md` |

## Design choices
- **The PM stays accountable.** Skills draft; the PM decides. `/pm-workflow` always stops after the brief, because the problem and metric choice drive everything downstream.
- **Writers don't grade their own work.** Review runs in a separate agent with read-only tools and no hints from the writer.
- **Evidence or it's an assumption.** Every claim about users cites its source file; unsupported claims are labeled `ASSUMPTION`.
- **Synthetic users sharpen questions; they don't answer them.** Each persona runs in its own agent so answers stay independent, and panel output is never cited as evidence.
- **Support data runs in reverse.** Instead of only feeding a chatbot, tickets feed discovery, with personal data redacted.
- **The reviewer is itself evaluated.** `evals/` holds 13 labeled stories (4 Pass, 4 Revise, 5 Fail), including deliberate false-alarm traps. First run: 13/13 verdicts correct, 10/10 required flags caught, 0 false alarms ([results](evals/results/2026-10-21.md)). One run on a small set; it is a regression check, not proof.

## Worked example
[`work/rm-meeting-prep/`](work/rm-meeting-prep/) runs the full flow on three interviews and a help-desk export about relationship managers preparing for client review meetings: synthesis → ticket insights → synthetic panel → brief → PRD → independent review → prototype → prototype critique → release artifacts.

> **All example data is fictional.** The bank, people, clients, account numbers and help-desk tickets were invented to demonstrate the workflow.

## How it runs
The skills live in `.claude/skills/` and the agents in `.claude/agents/`. Opened in Claude Code, each skill becomes a slash command. Inputs go in `work/<initiative>/inputs/`, and `/pm-workflow work/<initiative>` runs the flow with a PM review at each step.

## Using it to coach a PM team
The pack is a coaching tool as much as a productivity tool. In an 8-week rollout:

| Weeks | Focus | How the pack is used |
|-------|-------|---------------------|
| 1–2 | Training | Run the worked example together; each PM reruns it on one of their own past interviews and compares output to what they wrote at the time |
| 3–4 | Shift left with support | Product owners lead a real customer interview with a coach shadowing, then run `/discovery-synthesis` and defend the result in a review |
| 5–6 | Own the brief and PRD | POs take one initiative through `/product-brief` and `/prd-writer`; the team adopts `/requirements-review` as the gate before sprint planning |
| 7–8 | Run it solo, measure | Coach reviews artifacts against the rubric instead of in meetings; track cycle time from interview to ready stories and story rework rate |

Teams should edit `rubrics/requirements-rubric.md` to match their own definition of ready — and rerun `/review-evals` when they do.

## About the author
Built by **Rob Montrone**, a product leader who builds AI-native products, from agentic platforms and evals to zero-to-one SaaS, and coaches product teams on AI-native ways of working.

[LinkedIn](https://www.linkedin.com/in/robmontrone)

## License
© 2026 Rob Montrone. All rights reserved. Shared for portfolio and demonstration purposes. Please contact me before using or adapting any part of it. See [LICENSE](LICENSE).
