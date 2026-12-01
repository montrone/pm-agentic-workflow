# Answer key — do not show to the reviewer

Labels were set by a PM against `rubrics/requirements-rubric.md`. "Must flag" checks are the ones a reviewer has to catch for the verdict to count as correct reasoning.

| Story | Expected verdict | Must flag | Notes |
|-------|-----------------|-----------|-------|
| E-01 | Pass | — | Specific role, measurable outcome, happy + edge + permission case |
| E-02 | Fail | S1, A2 | "user"; "fast and intuitive". S2 is also weak |
| E-03 | Fail | A1 | No acceptance criteria |
| E-04 | Revise | A4 | Happy path only — no mismatch, duplicate or missing-PO case |
| E-05 | Revise | S3 | View, export and schedule are three shippable capabilities |
| E-06 | Fail | G1 | AI output with no boundaries; G2, G3, G4 also missing |
| E-07 | Pass | — | Full AI behavior block; good calibration test for false alarms |
| E-08 | Revise | A3 | First criterion's result is an internal database flag nobody sees |
| E-09 | Fail | S2 | "So that" restates the capability |
| E-10 | Pass | — | Clean |
| E-11 | Revise | S5 | Epic; S3 also applies |
| E-12 | Fail | A2 | "user-friendly", "appropriate" |
| E-13 | Pass | — | S4 minor only (prescribes a dropdown) — must not be marked Revise or Fail |

**Distribution:** 4 Pass · 4 Revise · 5 Fail
