# change — backend workflow
Use when: a design step changes server, tool or data code.
1. Read the step, its done-when and the modules it names; read each producer and consumer of a value you change (CQ3).
2. Write or extend the test that shows the step's done-when; run it and see it fail for the right reason (TE4).
3. Make the smallest change that passes it: fix the producer, not one input (CQ1); keep system-specific calls behind the per-system layer (CQ11); start subprocesses with argument lists (CQ12).
4. Wire the capability into what users drive in the same change (TE14).
5. Run the self-test on a tree holding only your changes (CO13); on a failure fix the cause (CO16). If it takes over about 5 minutes, do not run it: run the suites of what you changed, commit as `wip:` on a topic branch and hand back its `run-checks` command (TK7).
6. Commit as `type(scope): summary` (step 5 may ask for `wip:`) with why and what was tested; push to the own remote.
7. Run `python3 <playbook>/bin/stages <base>..HEAD` and put its output in the report.
Verdict: last line `VERDICT: pass — <what works now>; <commit ids>; due: <stages>; left: <run-checks command or none>` or `VERDICT: fail — <what is blocked>`.
