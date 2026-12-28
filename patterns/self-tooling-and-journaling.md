# self-tooling-and-journaling (ST)
- ST1 WHEN you do the same check or task a second time -> make it a script with a verdict line (TK1) and list it in agent/TOOLS.md at once. Why: the next run is free and repeatable.
- ST2 WHEN a multi-step procedure recurs -> write a short procedure file (when to use, numbered steps, stop condition) and name it in agent/TOOLS.md. Why: written steps get followed.
- ST3 WHEN two projects need the same capability -> build it once as a shared tool and give each project a thin wrapper. Why: one fix then reaches all projects.
- ST4 WHEN a run's result will be reported or relied on -> log the exact command (variables expanded), inputs and output location in the task file. Why: a result nobody can rerun is only a claim.
- ST5 WHEN you plan or watch a long unattended run -> log the wall-clock time of every step, estimate from those times, and on an overrun read the log before touching the process. Why: the log shows where the time went.
  Check: a run during which the machine stalled (a 1 s sleep took many) is void, neither passed nor failed: run it again.
- ST6 WHEN you decide whether code is dead -> use a reachability tool that parses real syntax from every entry point and answers "live" when unsure; without one, treat it as live while `grep -rIn '<name>' .` finds a use outside its definition and tests. Why: reading misses callers.
- ST7 WHEN that tool reports dead code -> confirm each item with `grep -rIn '<name>' .` before deleting it; delete the tests that exercise only it. Why: the tool lists candidates, not facts.
- ST8 WHEN a script you write waits for several results (lock, local checks, hosted run) -> print at once what each wait is for and who holds it, watch all together, end the run at the first failure. Why: a red result stays unseen behind another wait.
