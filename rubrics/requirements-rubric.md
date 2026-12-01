# Requirements rubric

Used by the `requirements-reviewer` agent and by PMs reviewing each other's stories. A story **passes** only if it has no **blocking** failures.

## Story checks
| ID | Check | Severity | Fails when |
|----|-------|----------|-----------|
| S1 | Specific user | Blocking | The role is "user", "customer" or missing |
| S2 | Real outcome | Blocking | The "so that" is missing, restates the capability, or doesn't connect to a business or user outcome |
| S3 | Single capability | Major | The story bundles two or more capabilities that could ship separately |
| S4 | Solution-neutral where it matters | Minor | It prescribes UI or technology without a reason |
| S5 | Sized to build | Major | It is an epic: clearly more than a few days of work |
| S6 | Traceable | Minor | No link to a problem or bet in the brief |

## Acceptance criteria checks
| ID | Check | Severity | Fails when |
|----|-------|----------|-----------|
| A1 | Present | Blocking | There are no acceptance criteria |
| A2 | Testable | Blocking | Uses unmeasurable words: fast, easy, intuitive, user-friendly, seamless, robust, appropriate, as needed |
| A3 | Observable result | Major | The "Then" describes an internal state nobody can verify |
| A4 | Edge cases | Major | Only the happy path is covered |
| A5 | Concrete values | Minor | Missing thresholds, limits or formats that the test would need |

## AI behavior checks (only for stories with model output)
| ID | Check | Severity | Fails when |
|----|-------|----------|-----------|
| G1 | Boundaries | Blocking | Nothing says what the model must not do |
| G2 | Low confidence handling | Major | No defined behavior when the model is unsure or has no source |
| G3 | Traceability | Major | Outputs can't be traced to their sources |
| G4 | Eval defined | Major | No metric and threshold for "good enough" |

## Verdicts
- **Pass** — no blocking or major failures (minor issues are noted but don't block)
- **Revise** — at least one major failure, no blocking failures
- **Fail** — any blocking failure
