# feature — coordinator workflow
Use when: the user asks for a change that needs more than one role.
1. Create or open the task file (BF1); write the goal and the done-when.
2. The request adds or renames something a user sees and the task states no user outcome: start product's user-outcome first (CD6). It changes how a view is laid out or adds a control to one: the designer's mockup, filled like a real user's screen, is chosen by the user before the frontend starts.
3. No design note and the change spans more than one module: start the architect before any code (CD3); put its open questions to the user in one message and go on with the unblocked steps.
4. For each design step start its author (backend or frontend) with what `python3 <playbook>/bin/brief <role> <task file> --step <n> --range <base>..HEAD` prints (DL1), one at a time (DL3), at its profile's tier (DL2). Run the `run-checks` command it hands back in the background, with `--task <task file's name>` so that its record counts for the task, also for a self-test of over about 5 minutes, which the author leaves to you; the step counts when that prints OK (TK7). Answer the `Disagree:` lines of each role, the architect's too, before the next one starts (CD8).
5. When the steps are committed: if a step records a decision or changes what a user sees, start docs. Then run `python3 <playbook>/bin/stages <base>..HEAD` once on the finished change (DL12) and log its output (CD2).
6. Run its due stages from the gate on, in its order (an `architect` line is logged, not run; a `docs` line starts docs first only if it has not run): the gate yourself (scripts only), each other stage by its role; after each, log the verdict line and report path (CD4).
7. A fail line: triage qa, ux and product findings first (skills/finding-triage.md), send the real ones to the author (a fresh one: TK8), restart at the gate (CD1).
8. When every due stage passed, run `bin/stages` once more: a `Disagree:` it warns of is answered first (CD8). Then update the state files (CO15), clean the tree, reply to the user (CO19).
Verdict: last line `VERDICT: pass — <stages passed>` or `VERDICT: fail — <stage>: <what is open>`.
