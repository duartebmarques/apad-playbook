# coordinator rules (CD)
- CD1 WHEN a stage prints a fail line -> send the change back to its author with the report path, then restart the pipeline at the gate after the fix. Why: a fix can break what an earlier stage passed.
- CD2 WHEN `bin/stages` leaves a stage from the gate on out -> skip that stage and log the stages output in the task file instead of running it by judgment (architect and docs start earlier, by CD3 and agents/PIPELINE.md). Why: judged stages drift toward always or never.
- CD3 WHEN a task file has no design note and its change spans more than one module -> start the architect before any code is written. Why: a design found in review costs a full loop.
- CD4 WHEN a role hands back -> append its verdict line and report path to the task file's Log before the next stage starts; a change lacking a system's check result (its hosted run, if any) is no pass. Why: a new session resumes from the Log alone.
- CD5 WHEN you hand a fix to a role -> pick the role by the layer of the files it changes (server or data: backend; screens: frontend; specs, help, public texts: docs), not by who holds the context. Why: a fix sent by context skips its layer's tests.
- CD6 WHEN the user's request adds, renames or simplifies something a user sees and the task file states no user outcome -> start product (agents/product/workflows/user-outcome.md) before the architect; its acceptance checks become the task's Done-when. Why: a feature built to the builder's reading is tested against the wrong goal.
  Not when: a fix that restores behaviour the spec already states.
- CD7 WHEN the user asks for a mockup or variants, a view's layout changes, or a list's entries gain a part -> start designer, then a fresh ux on its pictures, then show the user the files; their choice settles the design frontend builds. Why: a layout first judged when built gets kept.
  Not when: only a text changes, a lone button outside a list's entries is added, or a fix restores a layout the user chose.
- CD8 WHEN a role's hand-back holds a `Disagree:` line -> before the next role starts, log it in the task file with `Answer: changed, <what>` or `Answer: kept, because <reason>` and send that to the same role, which replies once; still split: the user gets both views and decides. Why: a doubt nobody answers ships as a defect.
  Check: `bin/stages <range> --task <name>` warns while a task holds more `Disagree:` than `Answer:`.
- CD9 WHEN the user names a fault that a role passed or left out -> before the work goes on, repair the cause (the role's text, its brief or its evidence), log which, and let a fresh one judge again. Why: the same blind spot passes the next change.
  Not when: the cause is a playbook text and your session is not the playbook's own: log a BF5 proposal, then go on.
  Check: the new brief does not name the fault; a changed ux text passed scenario S45 first.
- CD10 WHEN a design adds a noticeable part the user did not ask for (a local server, a browser engine, a large download) -> name it and the lightest alternative in one message and get their yes before it is built. Why: a design rejected on sight wastes the build.
  Check: only the steps that need it wait; the others go on.
