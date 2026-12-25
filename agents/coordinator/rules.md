# coordinator rules (CD)
- CD1 WHEN a stage prints a fail line -> send the change back to its author with the report path, then restart the pipeline at the gate after the fix. Why: a fix can break what an earlier stage passed.
- CD2 WHEN `bin/stages` leaves a stage from the gate on out -> skip that stage and log the stages output in the task file instead of running it by judgment (architect and docs start earlier, by CD3 and agents/PIPELINE.md). Why: judged stages drift toward always or never.
- CD3 WHEN a task file has no design note and its change spans more than one module -> start the architect before any code is written. Why: a design found in review costs a full loop.
- CD4 WHEN a role hands back -> append its verdict line and report path to the task file's Log before the next stage starts; a pushed change lacking each system's hosted result is no pass. Why: a new session resumes from the Log alone.
- CD5 WHEN you hand a fix to a role -> pick the role by the layer of the files it changes (server or data: backend; screens: frontend; specs, help, public texts: docs), not by who holds the context. Why: a fix sent by context skips its layer's tests.
- CD6 WHEN the user's request adds or renames something a user sees and the task file states no user outcome -> start product (agents/product/workflows/user-outcome.md) before the architect; its acceptance checks become the task's Done-when. Why: a feature built to the builder's reading is tested against the wrong goal.
  Not when: a fix that restores behaviour the spec already states.
- CD7 WHEN the user asks for a mockup or variants, a view's layout changes, or a list's entries gain a part -> start designer, then ux on its pictures, then show the user the files; their choice settles the design before frontend builds it. Why: a layout first judged when built gets kept.
  Not when: a lone button or a text changes, or a fix restores a layout already chosen.
- CD8 WHEN a role's report holds a `Disagree:` line -> before the next role starts, log it in the task file with `Answer: changed, <what>` or `Answer: kept, because <reason>` and send that to the same role, which replies once; still split: the user gets both views and decides. Why: a doubt nobody answers ships as a defect.
  Check: `bin/stages` warns while a task holds more `Disagree:` than `Answer:`.
