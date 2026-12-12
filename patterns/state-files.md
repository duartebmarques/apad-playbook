# state-files (BF)
- BF1 WHEN work will take more than one commit -> create agent/tasks/<name>.md with Goal, Owner (your role), State, Done-when and Log; append a dated Log line per Done-when item, before the next step. Why: a killed session resumes from the Log.
  Check: yours = created by you this session, or its Owner is your role (from the user or agent/RULES.md; none given: `main`); another role's task is not yours.
- BF2 WHEN you write a date or time -> take it from the clock (`date '+%F %H:%M'`) instead of estimating. Why: guessed times are far off.
- BF3 WHEN you defer or reject an idea -> add `- [todo] <idea> — <expected gain>` to agent/ideas/BACKLOG.md, or mark it `[rejected]` with the reason. Why: the reason prevents a retry.
- BF4 WHEN you measure an experiment -> write `agent/experiments/NNN-<name>.md` (hypothesis, change, method, result, verdict) and append one agent/results.csv row per run. Why: results stay comparable across sessions.
- BF5 WHEN you learn a lesson or a fact about this project -> add it to agent/LEARNINGS.md (rule or `- fact:` line); if it fits other projects, add `- proposal (playbook): <observed failure>; remedy: <remedy>` there for the playbook's maintainers instead of editing a playbook copy. Why: lessons left in chat are lost.
  Not when: your session is the playbook's own (started in its development clone, or in a project whose CLAUDE.md or agent/RULES.md states that it maintains the playbook): follow `<playbook>/CONTRIBUTING.md`.
- BF6 WHEN you find a defect you leave unfixed -> add it to agent/KNOWN_ISSUES.md with the build, input and environment it was seen in. Why: unscoped issues get over-generalised.
- BF7 WHEN you learn a cross-project fact about the user or machine -> store it in your agent program's user-level notes; if it has none, as a `- fact:` line in agent/LEARNINGS.md. Why: other projects need it too.
- BF8 WHEN you rename or move a file, folder or repository -> fix all references in the same change (`grep -rIl '<old name>' .`); for a shared repository also in the projects, configs and wrappers that use it, then leave a link at the old path. Why: stale references fail silently.
- BF9 WHEN you finish a note, record or tool -> check a new session could redo the work from it alone; short bullets, each fact once, links not copies. Why: files are the only memory.
- BF10 WHEN a written rule was broken once or a script can check it -> add an automatic check (script, git hook or test) that fails on the violation and name it in the rule. Why: notes are advisory; checks are enforced.
