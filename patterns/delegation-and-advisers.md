# delegation-and-advisers (DL)
- DL1 WHEN a job needs over about 5 tool calls or one change over many files -> delegate it to the fitting role (agents/README.md) unless it needs context only you hold; brief only what `python3 <playbook>/bin/brief <role> <task file>` prints (the profile's path, its `Gets`). Why: a brief repeating the profile costs twice.
  Check: screens and server code are two steps, one per role; a job that waits on a process gets SG8 and SG10 named.
- DL2 WHEN you pick a helper's model -> take the smallest tier that fits (the role's `Tier`), keep the decisions yourself, name the model when launching; with none, use your own. Why: the coordinator's budget is scarcest.
- DL3 WHEN you start several helpers -> run them one after another in agents/PIPELINE.md order; in parallel only independent jobs you would wait on. Why: parallel bursts cost more and repeat findings.
- DL4 WHEN a helper must hand back a report -> have it file it and reply at once with verdict line, path and, after a push, the hosted run's address, which you watch (DP11) instead of the helper; relay at most 3 lines. Why: finished work lies unseen while a helper waits.
- DL5 WHEN you need design, roadmap or step-order advice -> brief an adviser: one narrow question about the class of problem, all facts inline, "advisory only; read no repository", the decisions you want. Why: fact-only briefs are cheap and focused.
- DL6 WHEN you plan a large refactor or migration -> ask an adviser (DL5) for step order, target structure and top risks before editing code. Why: reordering mid-migration is costly.
- DL7 WHEN a feature is ready for testing -> start the qa role (agents/qa/PROFILE.md) with a journey, launch command and what to probe, not your conclusion; screenshots to the ux role (agents/ux/skills/screen-review.md). Why: output-only testers find what tests miss.
  Check: acceptance: tour fails unless each control the page defines shows usable once; dialogs shot to the end per size and OS; stand-ins redraw on resize; touch keys on width.
- DL8 WHEN a tester runs while development continues -> give it a frozen copy (`git archive HEAD | tar -x -C <scratch folder>`) with its own ports and state; name its commit in the brief. Why: a moving tree breaks findings.
- DL9 WHEN a tester or critic reports findings -> have a helper with product access give each a verdict (agents/coordinator/skills/finding-triage.md) before the user or a fix sees it; file them in agent/review/ with verdict and status. Why: black-box reports mix product faults with tour gaps.
  Check: real ones go to the code's author, then a fresh tester; an artifact is answered by fixing the tour or setup that let it through.
- DL10 WHEN the user operates a live run themselves -> only observe: read its evidence, log what ran and what was missing; change no code until asked. Why: code changes mid-run spoil the user's test.
- DL11 WHEN you start a headless model -> cap the run budget; drop parent-session variables and API keys the user did not set. Why: stray keys cost money; parent variables mark it nested.
- DL12 WHEN a change is finished -> run one independent review and test pass on the final range (`<base>..HEAD`, its stages from `bin/stages`) instead of one per intermediate commit. Why: intermediate reviews judge code later commits replace.
- DL13 WHEN a change belongs in a repository other than your session's own -> hand it to a helper that first runs CO1 there and commits it, instead of editing it yourself. Why: a session applies only its own project's rules.
  Not when: it is the playbook and your session is not its own (BF5): every session loads it live, so hand over a BF5 proposal instead.
  Ex: a session of project A would edit, commit or push repository B.
- DL14 WHEN a later stage needs evidence an earlier one made (screenshots, logs, test output) -> write it under agent/ (or the folder agent/TOOLS.md names), not a temporary scratch folder. Why: a restart or cleanup clears scratch, and the later stage judges nothing.
  Check: the files are still there after a new session starts.
