# agentic-pipeline-playbook
Default rules, templates and tools that make coding agents work as a pipeline: design, build, review, test, release.
This file is for people. Agents get their rules from CORE.md, which each project's CLAUDE.md loads into every session.

## Layout
- CORE.md: core rules for every task, and routes to the rule file for each kind of step.
- patterns/: rule files, each read only when its route matches the next step.
- agents/: role profiles (coordinator, builders, reviewers, testers) and the pipeline they run.
- templates/project/: the state files and CLAUDE.md stamped into each project.
- bin/: tools (new-project, gate, adoption-check, route-gate, breaches, record, notes-check, task, brief, state-folder, run-checks, test-plan, land, lock, strays, stages, report-defect, playbook-lint, selftest).
- tests/scenarios.md: scenarios that prove each rule is needed.

## Use
- New project: `bin/new-project <folder>`, then fill the stamped files until `python3 bin/adoption-check <folder> --new` prints OK.
- Existing project: ask an agent to adopt it (patterns/adopting-a-project.md).
- Change the playbook: CONTRIBUTING.md.
