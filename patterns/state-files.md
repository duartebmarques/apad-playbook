# state-files (BF)
- BF1 WHEN work will take more than one commit -> run `python3 <playbook>/bin/task begin <name> --goal "<sentence>"`, fill agent/tasks/<name>.md; mark each Done-when item proven `[x]` with a dated Log line before the next step. Why: a killed session resumes from the Log.
  Check: yours = created by you this session, or its Owner is your role (from the user or agent/RULES.md; none given: `main`).
- BF2 WHEN you write a date or time -> take it from the clock (`date '+%F %H:%M'`). Why: guessed times are far off.
- BF3 WHEN you defer or reject an idea -> add `- [todo] [asked|idea] <idea> — <expected gain>` to agent/ideas/BACKLOG.md (`[asked]`: by the user; `[idea]`: by an agent, you included), asked lines first; or mark it `[rejected]` with the reason. Why: the reason prevents a retry.
- BF4 WHEN you measure an experiment -> write `agent/experiments/NNN-<name>.md` (hypothesis, change, method, result, verdict) and append one agent/results.csv row per run. Why: results stay comparable across sessions.
- BF5 WHEN you learn a lesson or a fact about this project -> add it to agent/LEARNINGS.md (rule or `- fact:` line; a habit: BF10); if it fits other projects, add `- proposal (playbook): <observed failure>; remedy: <remedy>` there instead of editing a playbook copy. Why: lessons left in chat are lost.
  Not when: your session is the playbook's own (started in its development clone, or in a project whose CLAUDE.md or agent/RULES.md says it maintains the playbook): follow `<playbook>/CONTRIBUTING.md`.
- BF6 WHEN you leave a defect unfixed or cover it with a quick fix -> add it to agent/KNOWN_ISSUES.md with the build, input and environment it was seen in and, for a quick fix, the full fix still due. Why: unscoped issues get over-generalised.
- BF7 WHEN you learn a cross-project fact about the user or machine -> store it in your agent program's user-level notes; if it has none, as a `- fact:` line in agent/LEARNINGS.md. Why: other projects need it too.
  Not when: how the user wants work done (BF14).
- BF8 WHEN you rename or move a file, folder or repository -> fix all references in the same change (`grep -rIl '<old name>' .`); for a shared repository also in the projects, configs and wrappers that use it, then leave a link at the old path. Why: stale references fail silently.
- BF9 WHEN you finish a note, record or tool -> check a new session could redo the work from it alone; each fact once, links not copies. Why: files are the only memory.
- BF10 WHEN a written rule was broken once or a script can check it -> add an automatic check that fails on the violation (script, git hook, test, guard row in agent/guards.json: `bin/route-gate`) or, for a tool-call habit, a lesson (agent/lessons.json: `bin/route-gate-lessons`); name it in the rule. Why: notes are only advice.
  Check: `bin/breaches` names each rule broken twice without one; `bin/breaches add <id>` records a breach you notice.
- BF11 WHEN you find a defect in this playbook or in the program that runs you, not in the project -> run `python3 <playbook>/bin/report-defect --component playbook|host|<product> --where <rule id or file> --kind <kind>` (`--help` lists them); on SKIP, follow BF6. Why: typed records reach the maintainers without private words.
- BF12 WHEN you choose or list the next tasks -> do what `python3 <playbook>/bin/task next --take` names: begun work, wishes, then ideas. Why: new work leaves begun tasks behind.
  Not when: a defect breaks what users rely on now: fix it first.
- BF13 WHEN a task waits for user or device, is part of another or has a backlog line -> write `Needs you: <one sentence>` (until answered), `Waits for: <system or device>` or `Part of: <task>` in its file; end its backlog line with `(task: <name>)`. Why: overviews read these.
- BF14 WHEN the user corrects what you built or how you work -> in the same unit of work change the product, add a lesson (BF10), a rule to agent/RULES.md (AU3) or the playbook proposal (BF5). Why: a note on one machine reaches no other.
  Check: a commit holds it; a user-level note is not enough.
