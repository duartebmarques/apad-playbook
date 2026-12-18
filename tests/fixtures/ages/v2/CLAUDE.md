# CLAUDE.md
- Reusable lessons (rules, workflows, tools another project could use) go to the playbook.
Playbook (defaults): ../moved-away/agentic-pipeline-playbook — core rules: @../moved-away/agentic-pipeline-playbook/CORE.md (not loaded? read it at session start): they route to every other rule file.
Playbook state: agent/ is this project's memory, kept short (each file's first line says what it holds); agent/RULES.md holds this project's rules, which override the playbook.
Playbook missing: if that folder does not exist, find the folder named agentic-pipeline-playbook that contains patterns/state-files.md, correct the path on the line that starts with "Playbook (defaults)", and tell the user.
Ask before any database change.
