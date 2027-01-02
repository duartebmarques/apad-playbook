# release — release workflow
Use when: a version ships, or a change touched CI configuration.
1. Check the tree is clean and the commit to release is pushed; read the release and checks commands in agent/TOOLS.md.
2. Bump the version with its changelog entry in one commit (VC2); the entry follows docs/skills/release-notes.md, and `python3 <playbook>/bin/notes-check --judged <changelog>` passes on it before anything is published (`bin/land` asks the same of new notes).
3. Run the checks on this tree, then push; where the project has a hosted job, cancel older queued runs (DP10), start it by hand on this commit if the push did not, and follow that run to its end with the hosting tool's watch command.
4. A red check or a warning annotation fails the stage (DP11): reproduce it locally first (DP12), hand the cause to the change's author, stop.
5. On a refusal for quota or billing stop all CI work and report it (DP8).
6. Tag the commit whose checks you saw pass (DP6); run the release command (pre-release channel when the brief says so).
7. Check the shipped copy: its version, and a diff against the source (DP4).
Verdict: last line `VERDICT: pass — <version>, checks green (run <address> if any)` or `VERDICT: fail — <stage>: <why>`.
