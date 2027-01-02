# PIPELINE — the stages a change passes
Run by the coordinator (coordinator/workflows/feature.md). Some roles are not started from the finished diff; the coordinator starts each at a fixed point: product's user-outcome before the architect, when a request adds, renames or simplifies something a user sees (CD6); designer, then ux on the mockup, before the architect, when a view's layout changes or a list's entries gain a part (CD7); architect before any code is written, when the task file has no design note and the change spans more than one module (CD3); docs after the authors' last commit and before the gate, when a step records a decision or changes what a user sees.
From the gate on, `python3 <playbook>/bin/stages <base>..HEAD [--project DIR]` decides: it reads the project's agent/PIPELINE.md (lines `path pattern -> stage[, stage]`; stamped from templates/project/agent/PIPELINE.md) and prints the due stages in the order below. A `stages: WARN` line (stderr) names what to do first: a `Disagree:` without an answer gets one (coordinator/rules.md, CD8); no task known: name it with `--task`; changed work no pattern matches: map those folders in agent/PIPELINE.md (`-> gate` for files that need no review). Then run it again before trusting the list. A stage it does not print is skipped, never added by judgment (CD2). An `architect` line it prints is logged, not run; a `docs` line starts docs before the gate only if docs has not run for this change.
Each stage starts only after the one before it printed its pass line. A fail line goes back to the change's author (backend or frontend) with the report path; after the fix the pipeline restarts at the gate.

## Stages, in order: stage — who — cheap gate first — pass line — skipped when
1. architect — architect, workflows/design.md — the task file has a design note? — `VERDICT: pass` — a design note exists, or the change stays inside one module (CD3).
2. docs — docs, workflows/decision-record.md — a step records a decision or changes what a user sees? — `VERDICT: pass` — neither.
3. gate — scripts only: the `checks` line of agent/TOOLS.md, the lint, the project's guards; no model reads what a script can check (TK4) — each tool's OK line — never: due for every non-empty range.
4. reviewer — reviewer, workflows/diff-review.md — `bin/code-review` mechanical checks — `VERDICT: pass` — no code changed (docs, data or assets only).
5. qa — qa, workflows/black-box-pass.md — the build starts and its smoke test passes — `VERDICT: pass` — no behaviour changed.
6. ux — ux, workflows/screen-review.md — screenshots of the changed screens exist — `VERDICT: pass`, or the user accepted each open high and medium finding — no screen changed.
7. product — product, workflows/public-face.md — the changed public surfaces exist as files (rendered page, notes, screenshots)? — `VERDICT: pass` — no public text, picture or release note changed.
8. release — release, workflows/release.md — the release command's own checks — `VERDICT: pass` once the checks are green (its hosted run too, if any) — nothing ships and no CI file changed.

## Findings and fixes
- qa, ux and product findings get a verdict (coordinator/skills/finding-triage.md) before a fix or the user sees them (DL9); a product fail on a public text goes to docs.
- Reviewer findings go to the author as they are; the reviewer changes no file but its report (CR2).
- One independent read on the final tree, not one per intermediate commit (DL12): stages run on `<base>..HEAD` of the finished change.
- Machinery inside a stage (suites, virtual machines, hosted checks) is one command printing a short table (TK5).
